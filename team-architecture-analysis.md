# Team 架构深度分析：Inbox 通信、主 Agent 与 Teammates 的交互机制

> 基于 scribe-engine 项目 (Rust) 对 team 子系统的实现分析

---

## 一、整体架构概览

Team 子系统设计了一个 **lead‑worker**（主从）架构，其中：

| 角色 | 说明 |
|---|---|
| **lead** | 主 agent，负责启动、分配任务、收集结果。是 `TeamManager` 的唯一持有者。 |
| **teammate** | 工作子 agent（worker），在独立线程中运行自己的 `AgentLoop`，处理自己的 inbox 消息。 |

核心文件：

| 文件 | 职责 |
|---|---|
| `src/tools/team.rs` | 团队管理核心：`TeamManager`、`worker_loop`、所有 team 工具 handler |
| `src/tools/task.rs` | `task` 工具：生成一次性 subagent（子任务） |
| `src/tools/task_registry.rs` | `TaskRegistry`：任务注册、状态跟踪、生命周期管理 |

---

## 二、Inbox 通信机制详解

### 2.1 什么是 Inbox？

**Inbox** 是 team 成员之间传递消息的**文件队列**。每个成员（包括 lead）都有一个对应的文件：

```
<team_dir>/inbox/
  ├── lead.jsonl        # lead 的收件箱
  ├── coder.jsonl       # teammate "coder" 的收件箱
  ├── tester.jsonl      # teammate "tester" 的收件箱
  └── ...
```

每个文件是 **JSONL** 格式（每行一个 JSON 对象），消息结构如下（代码见 `team.rs:48-54`）：

```rust
struct TeamMessage {
    #[serde(rename = "type")]
    msg_type: String,          // 目前固定为 "message"
    from: String,              // 发送者名称
    content: String,           // 消息体
    timestamp_unix_ms: u128,   // 时间戳
}
```

### 2.2 发送消息：`send()` / `broadcast()`

**`send()`** (`team.rs:294-310`)：向指定成员写入一条消息

1. 创建 `TeamMessage` 结构体
2. 打开目标 inbox 的 JSONL 文件（追加模式，线程安全通过 `io_lock` 互斥锁保护）
3. 写入一行 JSON

**`broadcast()`** (`team.rs:312-333`)：遍历所有成员，逐个发送相同消息。

### 2.3 读取并清空 Inbox：`drain_inbox()`

**`drain_inbox()`** (`team.rs:558-581`)：

1. 获取 `io_lock` 互斥锁（防止并发读写）
2. 读取完整的 `{name}.jsonl` 文件内容
3. **立即将文件内容清空**（`fs::write(&inbox_file, "")`）
4. 逐行解析 JSON 返回 `Vec<TeamMessage>`

> ⚠️ 这是一个**读-清空**操作：消息被 worker 读取后立即销毁，避免了消息重复处理。

### 2.4 Inbox 的同步保障

```rust
struct TeamManager {
    team_dir: PathBuf,
    config_path: PathBuf,
    inbox_dir: PathBuf,
    io_lock: Mutex<()>,                    // 全局 IO 互斥锁
    workers: Mutex<HashMap<String, WorkerHandle>>,  // worker 注册表
}
```

- `io_lock` 确保所有文件操作（读/写/清空）互斥
- `workers` 允许在持有 `io_lock` 锁的同一个代码块内同时修改 `config.json` 和 worker 注册表
- JSONL 格式的追加写天然支持并发写入场景

---

## 三、主 Agent 与 Teammates 的交互流程

### 3.1 核心数据流

```
┌─────────────┐          ┌──────────────┐          ┌─────────────┐
│   Lead      │          │ TeamManager  │          │  Teammate   │
│  (主agent)   │          │  (调度器)      │          │  (worker)   │
└──────┬──────┘          └──────┬───────┘          └──────┬──────┘
       │                        │                        │
       │  spawn_teammate()      │                        │
       │───────────────────────>│                        │
       │                        │  创建 Thread+AgentLoop  │
       │                        │───────────────────────>│
       │                        │   send("system","lead") │
       │                        │   "teammate is online"  │
       │                        │<─────────────────────── │
       │                        │                        │
       │  send_teammate_message()                        │
       │───────────────────────>│                        │
       │                        │ append to coder.jsonl  │
       │                        │                        │
       │                        │   drain_inbox("coder") │  ← 轮询
       │                        │<─────────────────────── │
       │                        │                        │
       │                        │   AgentLoop 处理消息     │
       │                        │   send(coder, "lead")   │
       │                        │<─────────────────────── │
       │                        │                        │
       │  read_teammate_inbox()  │                        │
       │<───────────────────────│                        │
       │                        │                        │
       │  shutdown_teammate()   │                        │
       │───────────────────────>│                        │
       │                        │  AtomicBool→shutdown    │
       │                        │───────────────────────>│
       │                        │  worker_loop break      │
       │                        │  send("system","lead")  │
       │                        │  "has shut down"        │
       │                        │<─────────────────────── │
```

### 3.2 交互模式详解

#### 模式 A：spawn_teammate — 启动持久 worker

**调用路径**：lead 调用 `spawn_teammate` 工具 → TeamManager 处理

**过程**（`team.rs:190-279`）：

1. **名称校验**：`normalize_member_name()` 确保名称只包含字母、数字、`_`、`-`
2. **任务绑定**：`resolve_task_binding()` — 可选地将 teammate 绑定到一个注册 task，支持 `strict`（找不到则失败）和 `best_effort`（找不到则忽略）模式
3. **状态注册**：将新成员写入 `config.json`，状态设为 `Working`
4. **创建 WorkerHandle**：包含一个 `Arc<AtomicBool>` 用于信号通知关闭
5. **启动独立线程**（`thread::spawn`），运行 `worker_loop()`：
   - 发送 "is online" 通知给 lead
   - **执行初始 assignment**：调用 `agent_loop.run_subagent()` 来处理初始 prompt
   - 将结果发送到 lead 的 inbox
   - 状态切换为 `Idle`
   - 进入 `inbox 轮询循环`

#### 模式 B：send_teammate_message — 点对点通信

**调用路径**：lead 调用 `send_teammate_message` → `manager.send()`（`team.rs:294-310`）

- 默认 `from` 为 `"lead"`（代码 `team.rs:669-671`）
- 消息直接追加写入目标 inbox 文件
- worker 在下一次轮询中读取并处理

#### 模式 C：worker_loop — 持久轮询循环

**核心循环**（`team.rs:430-483`）：

```rust
loop {
    // 1. 检查 shutdown 信号
    if shutdown.load(Ordering::Relaxed) { break; }
    
    // 2. 读取并清空 inbox（非阻塞）
    let messages = self.drain_inbox(name)?;
    if messages.is_empty() {
        thread::sleep(400ms);  // 空闲轮询间隔
        continue;
    }
    
    // 3. 状态→Working，构造 prompt
    //    （包含 team 协调合约 + 任务上下文 + inbox 消息）
    
    // 4. 运行子 agent
    agent_loop.run_subagent(&prompt, child_registry)?;
    
    // 5. 结果发送给 lead，状态→Idle
    self.send(name, "lead", &output);
}
```

> 空闲时每 400ms (`TEAM_LOOP_IDLE_MS`) 轮询一次 inbox。

#### 模式 D：team_huddle — 批量并行（fan-out/fan-in）

**调用路径**：lead 调用 `team_huddle` → `team_huddle_json()`（`team.rs:341-378`）

这是最简洁的并行工作模式：

1. **Fan-out**：遍历成员列表，逐个调用 `spawn_teammate()`
2. **同步等待**：`wait_for_members_idle()` — 周期性查询 `config.json` 中成员状态，直到所有成员达到 `Idle` 或 `Shutdown`
3. **Fan-in**：收集 lead inbox 中的所有回复消息
4. **返回**：JSON 格式的 `{spawned, lead_messages, status}`

> ⚠️ team_huddle 中的 teammates 是**一次性使用**的：它们处理完初始 assignment 后进入 Idle，但 lead 不会再持续管理它们。

#### 模式 E：shutdown_teammate — 优雅关闭

1. 找到对应的 `WorkerHandle`
2. 设置 `shutdown.store(true)`（AtomicBool）
3. worker_loop 在下一次循环检查时感知到关闭信号
4. 状态 → `Shutdown`
5. 发送 "has shut down" 通知到 lead inbox
6. 线程自然退出，从 `workers` 注册表中移除

---

## 四、与 task 工具的对比

| 特性 | `task` 工具 | `spawn_teammate` |
|---|---|---|
| **生命周期** | 一次性：执行一个子任务后结束 | 持久：worker 持续运行，等待 inbox 消息 |
| **执行方式** | 同步：等待 subagent 完成并返回 | 异步：在独立线程中运行 |
| **通信方式** | 无 inbox：直接返回 `task_id` + `summary` | 基于 inbox 文件：支持多次往返通信 |
| **任务绑定** | 自动生成/使用指定 `task_id` | 可选绑定到已有 task |
| **适用场景** | 委托独立子任务，只需一次结果 | 需要持续协作、多次交互的场景 |

> `task` 工具内部也使用 `AgentLoop::run_subagent()`，但不会创建 team，也不会持久运行。

---

## 五、架构设计亮点

### 5.1 文件级 IPC

不以共享内存、管道或网络 socket 来通信，而是用**文件系统**（JSONL 文件）作为消息队列：

- **优势**：不需要额外依赖；持久化到磁盘；方便调试检查
- **代价**：每次 IO 都有文件系统开销；消息大小受文件系统限制

### 5.2 无锁轮询 vs 事件驱动

Worker 采用**主动轮询**而非事件监听。设计上有意简化：

```rust
// team.rs:443
thread::sleep(Duration::from_millis(TEAM_LOOP_IDLE_MS));
```

好处是避免跨线程信号复杂度，坏处是有 ~400ms 的响应延迟。

### 5.3 状态持久化

`config.json` 记录了所有成员信息，允许在故障后恢复团队状态视图。

### 5.4 两套 AgentLoop 隔离

- **lead's AgentLoop**：运行在主管线程中，持有完整的工具集
- **每个 teammate 有独立的 Child AgentLoop**：通过 `child_registry` 获得受限或专属的工具集

这种隔离确保了 teammates 之间互不干扰。

---

## 六、交互的 Mermaid 时序图

```mermaid
sequenceDiagram
    participant Lead as Lead Agent
    participant TM as TeamManager
    participant FS as File System (inbox/)
    participant Worker as Teammate Worker Thread
    participant SubAgent as Teammate's AgentLoop

    Note over Lead,SubAgent: 1. 创建 teammate

    Lead->>TM: spawn_teammate(name, role, prompt)
    TM->>TM: normalize_member_name
    TM->>TM: resolve_task_binding (optional)
    TM->>FS: write config.json (members + status)
    TM->>FS: create inbox/{name}.jsonl
    TM-->>Worker: thread::spawn(worker_loop)

    Worker->>FS: send("system", "lead", "is online")
    Worker->>SubAgent: run_subagent(initial_prompt)
    SubAgent-->>Worker: output
    Worker->>FS: send(name, "lead", output)
    Worker->>TM: update_member_status(Idle)

    Note over Lead,SubAgent: 2. 发送消息到 worker

    Lead->>TM: send_teammate_message(to, content)
    TM->>FS: append to {to}.jsonl

    Note over Worker: 轮询循环 (每400ms)

    Worker->>FS: drain_inbox(name)
    FS-->>Worker: [messages...] (读后清空)
    Worker->>TM: update_member_status(Working)
    Worker->>SubAgent: run_subagent(inbox_prompt)
    SubAgent-->>Worker: response
    Worker->>FS: send(name, "lead", response)
    Worker->>TM: update_member_status(Idle)

    Note over Lead,SubAgent: 3. Lead 读取回复

    Lead->>TM: read_teammate_inbox("lead")
    TM->>FS: drain_inbox("lead")
    FS-->>TM: [messages...]
    TM-->>Lead: JSON

    Note over Lead,SubAgent: 4. 关闭 teammate

    Lead->>TM: shutdown_teammate(name)
    TM->>TM: shutdown.store(true)

    Worker->>TM: shutdown.load() == true
    Worker->>TM: update_member_status(Shutdown)
    Worker->>FS: send("system", "lead", "has shut down")
    Worker-->>Worker: thread exits
```

---

## 七、team_huddle 的交互流程

```mermaid
sequenceDiagram
    participant Lead as Lead Agent
    participant TM as TeamManager
    participant FS as File System
    participant W1 as Worker A (coder)
    participant W2 as Worker B (tester)

    Lead->>TM: team_huddle(members=[A,B], wait_ms=5000)

    par Fan-out: 并行启动
        TM-->>W1: spawn_teammate("coder", promptA)
        TM-->>W2: spawn_teammate("tester", promptB)
    end

    W1->>W1: worker_loop (executes promptA)
    W2->>W2: worker_loop (executes promptB)

    W1->>FS: send("coder", "lead", resultA)
    W2->>FS: send("tester", "lead", resultB)

    Note over TM: wait_for_members_idle([coder,tester], 5000ms)
    loop 每100ms轮询
        TM->>FS: read config.json → check status
        alt all Idle or Shutdown
            TM-->>TM: return
        else timeout
            TM-->>TM: return (timeout)
        end
    end

    TM->>FS: drain_inbox("lead")
    FS-->>TM: [resultA, resultB]

    TM-->>Lead: {spawned, lead_messages, status}
```

---

## 八、关键设计决策总结

### 为什么用文件系统做 IPC？

- **零依赖**：不需要 Redis / Kafka / MQ
- **可调试**：运维可以直接 cat `.team/inbox/lead.jsonl` 看到所有消息
- **持久性**：即使 lead 崩溃，inbox 消息不会丢失

### 为什么 worker 线程而不是 async/spawn？

- Rust 的 `thread::spawn` 在 agent 场景下更简单
- 每个 worker 是 CPU 密集型（LLM 调用），不适合 tokio 的协作调度
- worker 数量通常很小（一般 < 10 个）

### 为什么 team_huddle 中的 worker 不持久运行？

因为 team_huddle 是**一次性并行工作模式**——启动 → 工作 → 收集结果 → 结束。如果需要持久 worker，应显式使用 `spawn_teammate`。

---

## 九、代码索引速查

| 功能 | 文件 | 关键函数/行 |
|---|---|---|
| TeamManager 结构体 | `src/tools/team.rs:62-68` | `struct TeamManager` |
| 创建 teammate | `src/tools/team.rs:190-279` | `spawn_teammate()` |
| 发送消息 | `src/tools/team.rs:294-310` | `send()` |
| 广播消息 | `src/tools/team.rs:312-333` | `broadcast()` |
| 读取 inbox | `src/tools/team.rs:335-339` | `read_inbox_json()` |
| 清空 inbox | `src/tools/team.rs:558-581` | `drain_inbox()` |
| worker 主循环 | `src/tools/team.rs:380-486` | `worker_loop()` |
| team_huddle | `src/tools/team.rs:341-378` | `team_huddle_json()` |
| 等待组成员空闲 | `src/tools/team.rs:499-535` | `wait_for_members_idle()` |
| 关闭 teammate | `src/tools/team.rs:281-292` | `shutdown_teammate()` |
| 注册全部 team 工具 | `src/tools/team.rs:681-706` | `team_tool_handlers()` |
| 一次性子任务 | `src/tools/task.rs:49-113` | `task_handler()` |
| TaskRegistry | `src/tools/task_registry.rs` | `TaskRegistry` |
| 任务绑定解析 | `src/tools/team.rs:938-973` | `resolve_task_binding()` |
