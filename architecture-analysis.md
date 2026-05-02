# Scribe Engine 架构与代码模块分析

> **项目简介**: Scribe Engine 是一个 Rust 编写的代码分析与文档生成 Agent（AI 助手），能够帮助开发者快速学习开源项目、分析代码架构，并产出博客文章或技术文档。

---

## 目录

1. [整体架构总览](#1-整体架构总览)
2. [模块依赖关系](#2-模块依赖关系)
3. [模块详解](#3-模块详解)
   - [3.1 入口模块 — `main.rs`](#31-入口模块--mainrs)
   - [3.2 命令行接口 — `cli.rs`](#32-命令行接口--clirs)
   - [3.3 配置管理 — `config.rs`](#33-配置管理--configrs)
   - [3.4 运行时引擎 — `runtime.rs`](#34-运行时引擎--runtimers)
   - [3.5 对话压缩 — `compact.rs`](#35-对话压缩--compactrs)
   - [3.6 LLM 交互层 — `llm/`](#36-llm-交互层--llm)
   - [3.7 工具系统 — `tools/`](#37-工具系统--tools)
4. [数据流与执行流程](#4-数据流与执行流程)
5. [核心架构决策](#5-核心架构决策)

---

## 1. 整体架构总览

Scribe Engine 遵循 **ReAct (Reasoning + Acting)** Agent 模式构建，其核心是一个**循环式思考-行动-观察**的运行时。

```
┌─────────────────────────────────────────────────────────────┐
│                      Scribe Engine                           │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌─────────────────────────┐   │
│  │  CLI     │  │  Config  │  │     Runtime (ReAct)      │   │
│  │ (clap)   │  │ (toml)   │  │  ┌───────────────────┐  │   │
│  └────┬─────┘  └────┬─────┘  │  │  Thought → Action │  │   │
│       │              │        │  │  → Observation    │  │   │
│       └──────┬───────┘        │  └────────┬──────────┘  │   │
│              │                │           │              │   │
│     ┌────────▼────────┐      │    ┌──────▼──────┐       │   │
│     │   ScribeEngine  │      │    │  LLM Client  │       │   │
│     │   (main.rs)     │──────┼───►│  (openai)    │       │   │
│     └─────────────────┘      │    └─────────────┘       │   │
│                               │           │              │   │
│     ┌─────────────────┐      │    ┌──────▼──────┐       │   │
│     │   Compact       │      │    │  Tools       │       │   │
│     │   (对话压缩)     │      │    │  (12 tools)  │       │   │
│     └─────────────────┘      │    └─────────────┘       │   │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 模块依赖关系

```
main.rs
├── cli.rs         (命令行参数解析)
├── config.rs      (配置文件加载)
├── runtime.rs     (ReAct 循环运行时)
│   ├── llm/openai.rs  (LLM API 调用)
│   └── tools/         (工具系统)
│       ├── mod.rs         (工具注册、路由、MCP 协议解析)
│       ├── read_file.rs   (读文件)
│       ├── write_file.rs  (写文件)
│       ├── grep_search.rs (内容搜索)
│       ├── glob_search.rs (路径搜索)
│       ├── todo_write.rs  (任务计划)
│       ├── task.rs        (子任务)
│       ├── task_registry.rs (任务注册表)
│       ├── team.rs        (团队协作)
│       ├── github_wiki.rs (Wiki 发布)
│       └── mcp.rs         (MCP 协议类型定义)
├── compact.rs    (对话历史压缩)
└── config.rs     (配置定义)
```

---

## 3. 模块详解

### 3.1 入口模块 — `main.rs`

**文件**: `src/main.rs`

**功能**: 程序入口点，负责组装所有模块并启动运行时。

```rust
mod cli;
mod compact;
mod config;
mod llm;
mod runtime;
mod tools;
```

**关键流程**:

1. 调用 `cli::parse()` 解析命令行参数（模型选择、系统提示、目录路径等）
2. 调用 `config::load()` 从 `~/.scribe/config.toml` 加载 API 密钥等配置
3. 使用 `Compact::new()` 准备对话压缩器
4. 构建 `ScribeEngine` 结构体，持有 CLI 参数、配置和压缩器
5. 调用 `runtime::run(engine)` 进入 ReAct 主循环

**核心结构体**:

```rust
pub struct ScribeEngine {
    pub cli: CliArgs,
    pub config: ScribeConfig,
    pub compact: Compact,
}
```

---

### 3.2 命令行接口 — `cli.rs`

**文件**: `src/cli.rs`

**功能**: 使用 `clap` 库解析命令行参数。

**解析的参数**:

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--model` | String | `gpt-4o` | LLM 模型名 |
| `--system-prompt` | String | `You are...` | 系统提示词，可覆盖默认值 |
| `--dir` / `-d` | Option\<PathBuf\> | `None` | 指定工作目录 |
| `--max-turns` | usize | `50` | 最大对话轮次 |

**设计要点**:
- 使用 `clap::Parser` derive macro，简洁声明式定义
- 默认系统提示词定义了 Agent 的角色定位、工具使用规范、以及必须遵循的约束（如不编造事实、不添加推测性抽象等）

---

### 3.3 配置管理 — `config.rs`

**文件**: `src/config.rs`

**功能**: 从 `~/.scribe/config.toml` 加载用户配置。

**配置结构**:

```rust
pub struct ScribeConfig {
    pub openai_api_key: Option<String>,
    pub openai_base_url: Option<String>,
}
```

**设计要点**:
- 使用 `serde` 反序列化 TOML 格式
- API Key 和 Base URL 均为可选 (`Option`)，可在运行时回退到环境变量
- 配置文件路径固定为 `~/.scribe/config.toml`

---

### 3.4 运行时引擎 — `runtime.rs`

**文件**: `src/runtime.rs`

**功能**: **核心模块**——实现 ReAct (Reasoning + Acting) 循环。

**执行流程**:

```
┌──────────────────────────────────────────────────┐
│                  ReAct 主循环                      │
├──────────────────────────────────────────────────┤
│  1. 构建系统提示 (System Prompt)                  │
│     ├─ 基础角色定义                               │
│     ├─ 可用工具列表 (工具名 + JSON Schema)         │
│     └─ 输出格式约束 (Thought/Action/PAUSE/... )   │
│                                                   │
│  2. 循环开始 (最多 max_turns 轮)                   │
│     ├─ 调用 LLM → 得到响应文本                     │
│     ├─ 解析 Action 块:                             │
│     │   ┌─────────────────────────────────┐       │
│     │   │ Action: tool_name               │       │
│     │   │ { "param": "value" }            │       │
│     │   └─────────────────────────────────┘       │
│     ├─ 执行工具 → 得到 Observation                │
│     ├─ 将 Observation 追加到消息历史               │
│     ├─ 检查对话长度 → 必要时压缩                    │
│     └─ 检查终止条件 → 遇 ANSWER/FINAL 退出         │
│                                                   │
│  3. 输出最终回答                                   │
└──────────────────────────────────────────────────┘
```

**关键数据结构**:

```rust
pub struct ChatMessage {
    pub role: String,     // "system" | "user" | "assistant" | "tool"
    pub content: String,
}
```

**关键设计决策**:
- Agent 通过输出特定格式的文本（`Action:` 块）来"调用"工具，而非函数调用
- 这种设计使得工具调用对 LLM 更自然，不依赖特定 API 的 function calling 能力
- `PAUSE` 标记分隔思考与行动，`Observation` 前缀标识工具返回

---

### 3.5 对话压缩 — `compact.rs`

**文件**: `src/compact.rs`

**功能**: 当对话历史过长时，通过 LLM 自身对历史进行压缩摘要，防止超出上下文窗口。

**触发条件**: 所有消息的总字符数超过 `COMPACT_THRESHOLD` 常量。

**压缩策略**:
1. **保留系统提示**（始终保留）
2. **识别消息边界**：找到第一条 user 消息和最后一条 assistant 消息
3. **请求 LLM 压缩**：将中间的历史消息发送给 LLM，要求生成简洁摘要
4. **替换历史**：用压缩后的摘要替换中间消息，保留首尾上下文

```
压缩前:
  [System] [User1] [Asst1] [User2] [Asst2] ... [UserN] [AsstN]
                                                     ▲
                                          (当前轮次，保留)
压缩后:
  [System] [压缩摘要: "用户询问了X，助手回复了Y..."] [UserN] [AsstN]
```

**设计要点**:
- 使用独立的 LLM 调用来压缩，不占用主对话的上下文
- 压缩本身使用专门的系统提示，强调保留关键信息
- `COMPACT_THRESHOLD = 30_000` 字符作为触发阈值

---

### 3.6 LLM 交互层 — `llm/`

#### `llm/mod.rs`

声明 `pub mod openai;`，作为子模块出口。

#### `llm/openai.rs`

**文件**: `src/llm/openai.rs`

**功能**: 与 OpenAI 兼容的 LLM API 交互。

**核心函数**:

```rust
pub async fn chat_completion(
    messages: &[ChatMessage],
    api_key: &str,
    model: &str,
    base_url: &str,
) -> Result<String>
```

**设计要点**:
- 使用 `reqwest` HTTP 客户端发送 POST 请求
- 支持自定义 `base_url`（兼容 OpenAI、Azure OpenAI、本地 LLM 等）
- 请求体使用 `serde_json::json!` 宏动态构建
- 响应解析提取 `choices[0].message.content`
- 错误处理覆盖网络错误、非 200 状态码、JSON 解析失败

**API 请求结构**:

```json
{
  "model": "gpt-4o",
  "messages": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "..."},
    {"role": "assistant", "content": "..."}
  ]
}
```

---

### 3.7 工具系统 — `tools/`

工具系统是 Agent 与外部世界交互的桥梁。采用 **MCP (Model Context Protocol)** 风格的 JSON Schema 定义每个工具的接口。

#### 3.7.1 工具注册与路由 — `tools/mod.rs`

**核心结构**:

```rust
pub struct ToolDefinition {
    pub name: &'static str,
    pub description: &'static str,
    pub parameters: serde_json::Value,  // JSON Schema
}
```

**工具注册表**: `TOOLS` 常量数组，包含所有可用工具的定义。

**调用路由**: `execute_tool()` 函数根据工具名分发到具体实现。

**MCP 协议**: `ToolCall` 和 `ToolResult` 结构体定义了标准化的工具调用格式。

#### 3.7.2 工具清单

| 工具名 | 文件 | 功能 |
|--------|------|------|
| `read_file` | `read_file.rs` | 读取文件内容，支持指定行范围 |
| `write_file` | `write_file.rs` | 写入 markdown/text 内容到文件 |
| `grep_search` | `grep_search.rs` | 正则搜索文件内容 |
| `glob_search` | `glob_search.rs` | 按 glob 模式搜索文件路径 |
| `todo_write` | `todo_write.rs` | 管理多步骤任务计划清单 |
| `task` | `task.rs` | 派生子任务（subagent），隔离上下文 |
| `task_registry` | `task_registry.rs` | 任务注册表，追踪所有任务状态 |
| `team` | `team.rs` | 团队协作：spawn/huddle/shutdown 等 |
| `github_wiki` | `github_wiki.rs` | 发布/更新 GitHub Wiki 页面 |
| `mcp` | `mcp.rs` | MCP 协议类型定义 |

#### 3.7.3 各工具详解

##### `read_file` — 文件阅读器
- 支持 `start_line` / `end_line` 参数，实现按行范围读取
- 验证路径安全性（拒绝绝对路径和 `..`）
- 返回文件内容 + 行号信息

##### `write_file` — 文件写入器
- 写入文本/标记内容到工作区文件
- 参数：`path` + `content`
- 拒绝使用 `..` 的路径

##### `grep_search` — 内容搜索
- 支持正则表达式匹配
- 可配置：大小写敏感、glob 过滤、行号显示、结果数量限制
- 支持纯文本匹配（`is_regexp=false`）

##### `glob_search` — 路径搜索
- 使用 glob 模式匹配文件名
- 支持 `head_limit` 限制返回数量

##### `todo_write` — 任务计划管理
- 维护一个任务列表，支持 `pending` / `in_progress` / `completed` 状态
- 每次调用需提供完整的任务列表（全量更新模式）

##### `task` — 子任务 (Subagent)
- 派生子 Agent（subagent），拥有独立的上下文
- 用于隔离复杂子问题，避免主对话历史膨胀
- 返回子任务的摘要结果

##### `task_registry` — 任务注册表
- 全局任务存储，追踪所有任务的 ID、状态、所属者
- 提供状态过滤查询（`running`/`completed`/`failed`）

##### `team` — 团队协作
- 提供多 Agent 并行协作能力：
  - `spawn_teammate` — 创建持久化团队成员
  - `team_huddle` — 派发并行子任务并汇总结果
  - `send_teammate_message` / `broadcast_teammate_message` — 消息通信
  - `read_teammate_inbox` — 读取收件箱
  - `shutdown_teammate` — 停止团队成员
- 每个 teammate 是一个独立的 subagent，拥有自己的角色和上下文
- 支持 `validation_mode: "strict" | "best_effort"`

##### `github_wiki` — Wiki 发布
- 通过 GitHub API 发布/更新仓库 Wiki 页面
- 支持从本地文件或直接内容两种方式
- 参数：`action` (publish/update)、`path`、`file`/`content`、`message`

##### `mcp` — MCP 类型定义
- 定义 `ToolCall` 和 `ToolResult` 结构体
- ToolCall：`name` + `input` (JSON object)
- ToolResult：`content` (array of content items) + `is_error`

---

## 4. 数据流与执行流程

### 4.1 完整的请求-响应数据流

```
┌──────┐     ┌──────────┐     ┌──────────┐     ┌───────────┐
│ User │────►│   CLI    │────►│  Config  │────►│  Runtime  │
│      │     │  Args    │     │   Load   │     │   Start   │
└──────┘     └──────────┘     └──────────┘     └─────┬─────┘
                                                      │
                                                      ▼
              ┌──────────────────────────────────────────┐
              │           ReAct 主循环                    │
              │                                          │
              │  ┌──────────┐    ┌──────────────────┐    │
              │  │  Build   │    │   Call LLM       │    │
              │  │ Messages │───►│  (openai::chat    │    │
              │  │ (history)│    │   _completion)   │    │
              │  └──────────┘    └────────┬─────────┘    │
              │                            │              │
              │                    ┌───────▼────────┐     │
              │                    │  Parse Response │     │
              │                    │  (Action块解析)  │     │
              │                    └───┬───────┬────┘     │
              │                        │       │          │
              │              ┌─────────▼┐  ┌───▼──────┐   │
              │              │ Contains │  │ Contains │   │
              │              │ Action?  │  │ ANSWER?  │   │
              │              └──┬──┬────┘  └──┬──┬────┘   │
              │                 │  │          │  │        │
              │                 │  │     ┌────▼──▼──┐    │
              │                 │  │     │ 输出最终  │    │
              │                 │  │     │ 回答并退出│    │
              │                 │  │     └──────────┘    │
              │                 │  │                      │
              │          ┌──────▼──▼──────┐              │
              │          │ Execute Tool   │              │
              │          │ (dispatch by   │              │
              │          │  tool name)    │              │
              │          └───────┬────────┘              │
              │                  │                       │
              │          ┌───────▼────────┐              │
              │          │ Observation    │              │
              │          │ (工具返回结果)  │              │
              │          └───────┬────────┘              │
              │                  │                       │
              │          ┌───────▼────────┐              │
              │          │ Check Compaction│             │
              │          │ (长度 > 30K?)  │              │
              │          └───────┬────────┘              │
              │                  │                       │
              │          ┌───────▼────────┐              │
              │          │ Continue Loop  │              │
              │          │ (next turn)    │              │
              │          └────────────────┘              │
              └──────────────────────────────────────────┘
```

### 4.2 工具调用生命周期

```
LLM Response: "...思考过程...

Action: read_file
{
  "path": "src/main.rs",
  "start_line": 1,
  "end_line": 10
}
PAUSE"

     │
     ▼

Runtime.parse_action_block()
     │
     ▼

tools::execute_tool("read_file", json!({"path":"src/main.rs","start_line":1,"end_line":10}))
     │
     ├─► 匹配工具名 → read_file::ReadFileTool
     │       ├─ 参数校验 (JSON Schema)
     │       ├─ 路径安全检查
     │       └─ 执行文件读取
     │
     └─► 返回 ToolResult { content: [...], is_error: false }

     │
     ▼

消息历史追加: "Observation: ...(文件内容)..."
     │
     ▼

    循环继续 → 再次调用 LLM
```

---

## 5. 核心架构决策

### 5.1 为什么选择 ReAct 而非 Function Calling？

- **可移植性**: ReAct 模式（Action 文本块）不依赖特定 LLM API 的 function calling 能力，可兼容任何文本生成模型
- **可调试性**: 思考过程明文输出，便于理解 Agent 的决策链
- **灵活性**: Action 格式可自由扩展，不需要修改 API 调用层

### 5.2 对话压缩策略

- 使用 **LLM 自身对历史进行摘要压缩**，而非简单的截断或滑动窗口
- 保留系统提示、最新的一问一答上下文
- 30K 字符阈值平衡了上下文窗口利用率和压缩频率

### 5.3 工具系统设计

- 每个工具独立实现，通过 `ToolDefinition` 注册到全局列表
- 工具参数使用 **JSON Schema** 描述，LLM 可据此理解参数结构
- 返回结果统一为 `ToolResult` 格式，便于主循环处理

### 5.4 团队协作 (Team/Huddle)

- 支持 **并行子任务** 执行，通过 `team_huddle` 聚合结果
- 每个 teammate 是独立的 subagent，拥有自己的角色和上下文
- 消息通信基于 **收件箱模式** (inbox)，实现异步解耦

---

## 附录：文件结构总览

```
scribe-engine/
├── Cargo.toml                    # Rust 项目配置
├── README.md                     # 英文说明文档
├── README.zh-CN.md               # 中文说明文档
└── src/
    ├── main.rs                   # 入口 & 模块组装
    ├── cli.rs                    # 命令行参数解析 (clap)
    ├── config.rs                 # 配置加载 (TOML)
    ├── compact.rs                # 对话历史压缩
    ├── runtime.rs                # ReAct 循环运行时
    ├── llm/
    │   ├── mod.rs                # LLM 模块声明
    │   └── openai.rs             # OpenAI API 客户端
    └── tools/
        ├── mod.rs                # 工具注册、路由、MCP 协议
        ├── read_file.rs          # 文件读取工具
        ├── write_file.rs         # 文件写入工具
        ├── grep_search.rs        # 内容搜索工具
        ├── glob_search.rs        # 路径搜索工具
        ├── todo_write.rs         # 任务计划工具
        ├── task.rs               # 子任务 (subagent)
        ├── task_registry.rs      # 任务注册表
        ├── team.rs               # 团队协作工具
        ├── github_wiki.rs        # GitHub Wiki 发布工具
        └── mcp.rs                # MCP 协议类型定义
```
