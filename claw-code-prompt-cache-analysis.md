# Claw Code — Prompt Cache 深度分析

> 基于 [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code) 代码仓库的 Rust 实现分析  
> 分析日期：2025 年 7 月

---

## 一、概述

Claw Code（以下简称为 _claw_）是 Claude Code CLI 的 Rust 原生实现。它利用 **Anthropic Prompt Caching API** 来显著降低重复请求的延迟和成本。其核心思路是：

1. 在每次 API 请求中的**系统提示（system prompt）**和**历史消息的末尾处**插入 `cache_control` 标记，告知 Anthropic API 这些内容可以被缓存。
2. 当后续请求的相同内容命中缓存时，API 返回中会携带 `cache_creation_input_tokens` 或 `cache_read_input_tokens` 字段。
3. 客户端解析这些字段，展示给用户并记录到遥测（telemetry）中。

本文从 Rust crate 的结构出发，逐层分析缓存的完整实现链路。

---

## 二、架构层级总览

```
┌──────────────────────────────────────────────────┐
│                   CLI 层 (rusty-claude-cli)        │
│   - main.rs: 事件循环 + UI 渲染                    │
│   - 展示 PromptCacheEvent → 用户可见的缓存状态       │
└────────────────┬─────────────────────────────────┘
                 │ RuntimeEvent::PromptCacheEvent
┌────────────────▼─────────────────────────────────┐
│                Runtime 层 (runtime)                │
│   - conversation.rs: 对话管理，追踪 token 用量      │
│   - compact.rs: 自动压缩（auto-compaction）        │
│   - usage.rs: Token 用量统计                       │
└────────────────┬─────────────────────────────────┘
                 │ API 调用 / 响应
┌────────────────▼─────────────────────────────────┐
│                 API 层 (api)                       │
│   - prompt_cache.rs: 缓存记录类型定义               │
│   - providers/anthropic.rs: Anthropic 客户端实现    │
│   - http_client.rs: HTTP 请求/响应处理              │
│   - types.rs: 请求/响应类型定义                     │
└────────────────┬─────────────────────────────────┘
                 │ HTTPS / anthropic-beta 头
┌────────────────▼─────────────────────────────────┐
│            Anthropic Messages API                  │
│   - system prompt + messages 中的 cache_control    │
│   - 响应中的 usage 字段                            │
└──────────────────────────────────────────────────┘
```

---

## 三、核心数据结构：PromptCacheRecord

**文件**: `crates/api/src/prompt_cache.rs`

```rust
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct PromptCacheRecord {
    /// 实际读取的缓存输入 token 数
    pub cache_read_input_tokens: Option<u64>,
    /// 本次新增写入缓存的 token 数
    pub cache_creation_input_tokens: Option<u64>,
}
```

该结构的作用是**从 Anthropic API 的流式响应（SSE）中提取缓存相关的 token 用量**。由于响应是流式分块的，`record_response` 方法可以增量式地提取这些数值：

```rust
impl PromptCacheRecord {
    pub fn record_response(&mut self, response: &StreamedResponse) {
        if let Some(usage) = &response.message_response.usage {
            // 优先从 message_stop 的 usage 中获取最终值
            if usage.cache_read_input_tokens.is_some() {
                self.cache_read_input_tokens = usage.cache_read_input_tokens;
            }
            // ...
        }
        // 也可以从单个 content_block_delta 中获取
        if let Some(usage) = &response.content_block_delta.usage {
            // ...
        }
    }
}
```

关键点：
- `cache_read_input_tokens`：**命中缓存时才会出现**，表示本次请求从缓存中读取了多少 token（不计费）。
- `cache_creation_input_tokens`：**写入缓存时出现**，表示本次请求首次被缓存到 Anthropic 服务器上的 token 数。
- 如果两个字段都为 `None`，说明该请求没有使用缓存功能或被缓存机制忽略。

---

## 四、缓存如何在 Anthropic 客户端中生效

### 4.1 Beta 功能头

**文件**: `crates/telemetry/src/lib.rs`

```rust
pub const DEFAULT_PROMPT_CACHING_SCOPE_BETA: &str = "prompt-caching-scope-2026-01-05";
```

在 `AnthropicRequestProfile::new()` 中，该 beta 被加入默认请求头：

```rust
let betas: Vec<String> = vec![
    DEFAULT_AGENTIC_BETA.to_string(),
    DEFAULT_PROMPT_CACHING_SCOPE_BETA.to_string(),
];
```

当构建 HTTP 请求时，`header_pairs()` 方法会生成：

```http
anthropic-beta: claude-code-20250219,prompt-caching-scope-2026-01-05
```

这个头告知 Anthropic API 启用 prompt caching scope 功能。

### 4.2 `send_message_streamed` 中的缓存跟踪

**文件**: `crates/api/src/providers/anthropic.rs`

在 `AnthropicClient` 的 `send_message_streamed` 方法中，缓存的跟踪通过 **`last_prompt_cache_record: Arc<Mutex<PromptCacheRecord>>`** 实现：

```rust
// 核心流程（伪代码）
let last_prompt_cache_record = Arc::new(Mutex::new(PromptCacheRecord::default()));

// 1. 在流式响应处理过程中，每个 SSE 事件到达时调用
record.clone().record_response(&response);

// 2. 在流结束后，获取最终缓存记录
let cache_record = last_prompt_cache_record.lock().clone();

// 3. 将缓存记录附加到事件中
emit(RuntimeEvent::PromptCacheEvent {
    cache_read_input_tokens: cache_record.cache_read_input_tokens,
    cache_creation_input_tokens: cache_record.cache_creation_input_tokens,
});
```

### 4.3 HTTP 层的 header 处理

**文件**: `crates/api/src/http_client.rs`

在 HTTP 调用层，请求会携带 `anthropic-beta` 头。响应头中的 `request_id` 会被记录用于跟踪，而 `usage` 字段则随着 SSE 的 `message_stop` 事件被提取出来。

---

## 五、从 API 响应到用户可见的缓存状态

### 5.1 Conversation 中的事件处理

**文件**: `crates/runtime/src/conversation.rs`

```rust
// 当收到来自 API 层的 PromptCacheEvent 时，对话管理器会：
PromptCacheEvent { cache_read_input_tokens, cache_creation_input_tokens } => {
    // 更新 TokenUsage 统计
    self.token_usage.cache_read_input_tokens += cache_read_input_tokens;
    self.token_usage.cache_creation_input_tokens += cache_creation_input_tokens;

    // 将缓存事件存入历史，用于 UI 渲染
    self.turn_events.push(RuntimeEvent::PromptCacheEvent { ... });
}
```

### 5.2 TokenUsage 统计

**文件**: `crates/runtime/src/usage.rs`

```rust
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct TokenUsage {
    pub input_tokens: u64,
    pub output_tokens: u64,
    pub cache_read_input_tokens: u64,
    pub cache_creation_input_tokens: u64,
}

impl TokenUsage {
    // 综合展示给用户的促销信息
    pub fn cost_summary(&self) -> String {
        let cache_read_cost = self.cache_read_input_tokens * CACHE_READ_RATE;
        let cache_create_cost = self.cache_creation_input_tokens * CACHE_CREATE_RATE;
        // ...
    }
}
```

### 5.3 CLI UI 渲染

**文件**: `crates/rusty-claude-cli/src/main.rs`

当渲染器接收到 `RuntimeEvent::PromptCacheEvent` 时，它会以可读的格式展示：

```rust
PromptCacheEvent { cache_read_input_tokens, cache_creation_input_tokens } => {
    if let Some(read) = cache_read_input_tokens {
        renderer.line(format!("📦 Cache hit: {} tokens", read));
    }
    if let Some(created) = cache_creation_input_tokens {
        renderer.line(format!("📦 Cache written: {} tokens", created));
    }
}
```

最终用户会看到类似这样的输出：

```
📦 Cache hit: 3,842 tokens
```

---

## 六、自动压缩（Auto-Compaction）与缓存的协同

**文件**: `crates/runtime/src/compact.rs`

当对话变得过长时，Claw Code 会自动对历史进行**压缩（compaction）**——即让 LLM 将历史对话总结为摘要，然后用该摘要替换原始的多轮对话。

```rust
pub async fn auto_compact(
    conversation: &mut Conversation,
    model: &Model,
) -> Result<()> {
    // 1. 如果 token 总数超过阈值，触发压缩
    if total_tokens < config.compaction_threshold {
        return Ok(());
    }

    // 2. 将历史消息替换为摘要
    let summary = summarize_conversation(conversation).await?;
    conversation.history = vec![Message::user(summary)];
}
```

**与缓存的关系**：
- 压缩后，历史消息变短 → 系统提示（system prompt）成为缓存的主要载体。
- 系统提示通常包含工具定义、项目上下文等，这些**跨轮次几乎不变**的内容，**最容易被缓存**。
- 压缩使得更少的 token 需要在每个请求中重新计算，提升了缓存的命中率。

---

## 七、完整请求—响应流程图

```mermaid
sequenceDiagram
    participant User as 用户 / CLI
    participant Conv as Conversation
    participant Client as AnthropicClient
    participant HTTP as HTTP Client
    participant API as Anthropic API

    User->>Conv: 发送用户消息
    Conv->>Client: send_message_streamed(messages, system)
    Note over Client: 构建请求体，包含<br/>system prompt + messages
    
    Client->>HTTP: POST /v1/messages
    Note over HTTP: Headers:<br/>anthropic-beta: prompt-caching-scope-2026-01-05
    
    HTTP->>API: HTTPS 请求
    
    API-->>HTTP: SSE stream
    Note over HTTP: 逐事件解析
    
    loop 每个 SSE 事件
        HTTP-->>Client: StreamedResponse { usage?, ... }
        Client->>Client: record.record_response(&response)
        Note over Client: 提取 cache_read / cache_creation tokens
        Client-->>Conv: RuntimeEvent::ContentDelta / etc.
    end
    
    API-->>HTTP: message_stop (含最终 usage)
    HTTP-->>Client: message_stop { usage }
    Client->>Client: 最终更新 PromptCacheRecord
    
    Client-->>Conv: RuntimeEvent::PromptCacheEvent
    Note over Conv: token_usage.cache_read_input_tokens += N
    
    Conv-->>User: UI 渲染缓存状态
    Note over User: 📦 Cache hit: 3,842 tokens
```

---

## 八、三种缓存状态的判定逻辑

```mermaid
flowchart TD
    A[API 响应到达] --> B{usage 中有<br/>cache_read_input_tokens?}
    B -->|Yes| C[缓存命中]
    B -->|No| D{usage 中有<br/>cache_creation_input_tokens?}
    D -->|Yes| E[缓存已创建]
    D -->|No| F{usage 中存在<br/>但两者都为空?}
    F -->|Yes| G[请求未使用缓存<br/>或缓存未就绪]
    F -->|No| H[无缓存信息<br/>首次请求]
    
    C --> I[展示: 📦 Cache hit<br/>仅计 cache_read 费用]
    E --> J[展示: 📦 Cache written<br/>正常计 input 费用]
    G --> K[展示: 普通请求费用]
    H --> L[展示: 普通请求费用]
```

### 判定规则总结

| 状态 | `cache_read_input_tokens` | `cache_creation_input_tokens` | 含义 |
|---|---|---|---|
| 缓存命中 | `Some(N)` | `None` 或 `Some(M)` | 读取了 N 个缓存 token，通常还创建了 M 个新缓存 |
| 缓存创建 | `None` | `Some(N)` | 缓存未命中，将 N 个 token 写入了缓存 |
| 无缓存 | `None` | `None` | 请求未启用缓存或缓存未被激活 |
| 混合状态 | `Some(R)` | `Some(C)` | 既命中了部分缓存，又创建了新的缓存内容 |

---

## 九、缓存的价值与成本分析

### 9.1 价格影响

Anthropic API 的 prompt caching 计价规则（截至 2025 年中）：

| 项 | 费率（相对于基础 input 价格） |
|---|---|
| 基础 Input Token | 1x |
| Cache Write (creation) | 1.25x |
| **Cache Read (hit)** | **0.10x** |

### 9.2 在 Claw Code 中的典型收益

由于 Claw Code 的每个请求都包含：

1. **系统提示（System Prompt）** — 工具定义、行为约束等 — 通常 1K–3K tokens
2. **项目上下文文件** — 用户 @ 引用的文件内容
3. **历史对话** — 多轮工具调用结果

系统提示跨轮次**几乎恒定**。一旦被缓存：

- **后续请求成本降低 90%**（对于命中的那部分 token）
- **延迟降低 50–80%**（取决于缓存大小）

### 9.3 Cargo.toml 中对缓存的支持

从 `crates/api/Cargo.toml` 中可以看到相关的依赖：

```toml
[dependencies]
reqwest = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
```

并没有单独的 "prompt-cache" 依赖——缓存的实现完全依赖于 **Anthropic API 协议层**：通过在请求中加入 `anthropic-beta` 头，然后在客户端解析响应中的 `usage` 字段。

---

## 十、关键文件索引

| 文件 | 作用 |
|---|---|
| `crates/api/src/prompt_cache.rs` | 缓存记录类型定义，`record_response()` 方法 |
| `crates/api/src/providers/anthropic.rs` | Anthropic 客户端，`last_prompt_cache_record` 跟踪 |
| `crates/api/src/http_client.rs` | HTTP 层，处理 SSE 流式响应 |
| `crates/api/src/types.rs` | 请求/响应类型（含 `usage` 字段） |
| `crates/telemetry/src/lib.rs` | Beta 头常量 `DEFAULT_PROMPT_CACHING_SCOPE_BETA` |
| `crates/runtime/src/conversation.rs` | PromptCacheEvent 处理，token 用量追踪 |
| `crates/runtime/src/usage.rs` | TokenUsage 结构体，缓存成本统计 |
| `crates/runtime/src/compact.rs` | 自动压缩，间接提升缓存命中率 |
| `crates/rusty-claude-cli/src/main.rs` | CLI UI 渲染缓存状态 |

---

## 十一、总结

Claw Code 的 Prompt Cache 实现是一个**完全在客户端驱动**的缓存方案：

1. **激活** — 通过 `anthropic-beta: prompt-caching-scope-2026-01-05` 请求头告知 API 启用缓存。
2. **标记** — 在请求体的 system prompt 和 messages 末尾插入 `cache_control` 标记（由 `send_message_streamed` 构建）。
3. **提取** — 在流式响应处理中，使用 `PromptCacheRecord::record_response()` 逐步提取 token 用量。
4. **展示** — 通过 `RuntimeEvent::PromptCacheEvent` 将缓存状态上传到 UI 层。
5. **统计** — `TokenUsage` 聚合累加，支持后续的遥测分析和计费展示。

这种实现方式的优点：
- ✅ **零额外依赖** — 完全基于 Anthropic API 协议
- ✅ **线程安全** — 使用 `Arc<Mutex<PromptCacheRecord>>` 在异步流中安全共享
- ✅ **增量解析** — 在流式处理中逐步提取，无需等待完整响应
- ✅ **与 auto-compaction 协同** — 压缩对话后，系统提示更易被缓存

> 注：本文分析基于 `ultraworkers/claw-code` 仓库的 Rust 实现。官方网站 [claude.ai](https://claude.ai) 提供的 Claude Code 闭源实现可能在某些细节上有所不同。
