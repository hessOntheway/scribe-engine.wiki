# LLM Module Architecture

## Overview

The **LLM module** (`src/llm/`) provides a unified interface for interacting with large language model providers. It defines a trait (`LlmClient`) that abstracts away provider-specific details, with a single concrete implementation (`OpenAiCompatClient`) that supports any OpenAI-compatible API.

## File Layout

| File | Responsibility |
|------|---------------|
| `src/llm/mod.rs` | Public trait definition (`LlmClient`), re-exports `openai::OpenAiCompatClient` |
| `src/llm/openai.rs` | Concrete implementation: `OpenAiCompatClient` struct, config parsing, request/response handling |

## The `LlmClient` Trait (`src/llm/mod.rs`)

The trait exposes two async methods:

```rust
#[async_trait]
pub trait LlmClient: Send + Sync {
    async fn create_chat_completion(
        &self,
        messages: &[Message],
        tools: &[serde_json::Value],
    ) -> Result<ChatCompletionResponse>;

    async fn create_chat_completion_with_audit_path(
        &self,
        messages: &[Message],
        tools: &[serde_json::Value],
        audit_path: String,
    ) -> Result<ChatCompletionResponse>;
}
```

- **`create_chat_completion`** — The base completion call.
- **`create_chat_completion_with_audit_path`** — Adds a local file path for persisting the raw request/response payload (used for debugging/auditing).
- The trait is object-safe (`Send + Sync`) so callers can hold it behind `Arc<dyn LlmClient>`.

### Shared Types

The module re-exports key types from `crate::types`:

- `ChatCompletionResponse`
- `Message`
- `ToolCall` (nested within `ChatCompletionResponse`)

These are defined in `src/types/mod.rs` and constitute the canonical "wire format" for LLM interactions.

## Concrete Implementation: `OpenAiCompatClient`

### Construction

```rust
pub struct OpenAiCompatClient { /* private fields */ }

impl OpenAiCompatClient {
    pub fn new(config: LlmConfig) -> Result<Self>;
}
```

The constructor takes an `LlmConfig` (from `src/config.rs`), which reads these environment variables:

| Env Variable | Default | Purpose |
|---|---|---|
| `LLM_API_KEY` | — | API authentication (passed as `Authorization: Bearer` header) |
| `LLM_PROVIDER` | — | Not used directly by LLM module; probably for future multi-provider routing |
| `LLM_BASE_URL` | `https://api.openai.com/v1` | API endpoint base URL |
| `LLM_MODEL` | `gpt-4o-mini` | Model identifier sent in request body |
| `LLM_MAX_TOKENS` | `8096` | `max_tokens` parameter in requests |
| `LLM_TEMPERATURE` | `0` | Sampling temperature |
| `LLM_TIMEOUT_SECS` | `120` | HTTP client timeout in seconds |

The client builds an internal `reqwest::Client` with the configured timeout and a default `Authorization` header.

### Request Flow

1. **`create_chat_completion`** builds a JSON body with `model`, `messages`, `max_tokens`, `temperature`, and optionally `tools`.
2. Sends a POST to `{base_url}/chat/completions`.
3. Deserializes the response into `ChatCompletionResponse`.
4. If `tools` are provided but omitted from the response, automatically triggers a *second request* (without tools) to get a text-only fallback — this ensures the model can always respond in natural language after a tool-use turn.

### Audit/Logging

When called with `create_chat_completion_with_audit_path`, the client writes the full request JSON (with API key redacted as `"<omitted>"`) and the full response JSON to the specified file path before returning.

## How Consumers Use the LLM Module

### 1. Main entry point (`src/main.rs`)

In the `Command::Ask` handler:

```rust
let llm_cfg = LlmConfig::from_env()?;
let llm: Arc<OpenAiCompatClient> = Arc::new(OpenAiCompatClient::new(llm_cfg)?);
```

This `Arc<OpenAiCompatClient>` is then used in two places:

- **`ConversationRuntime::new(Arc::clone(&llm), ...)`** — the top-level conversation loop that orchestrates the agent.
- **`AgentLoop::new(Arc::clone(&llm), max_steps)`** — a shared agent loop used by sub-agent tools (`task_handler`, `team_tool_handlers`).

Both `ConversationRuntime` and `AgentLoop` accept `Arc<dyn LlmClient>` — they only depend on the trait, not the concrete type.

### 2. Conversation Runtime (`src/runtime.rs`)

`ConversationRuntime` calls `llm.create_chat_completion_with_audit_path()` on line 83 to send the conversation history plus tool response to the LLM. It manages the full turn-by-turn loop with tool execution.

### 3. Compact sub-agent (`src/compact.rs`)

The `compact_conversation` function calls `llm.create_chat_completion_with_audit_path()` on line 164 to have the LLM summarize/compress a conversation history.

### 4. AgentLoop (used by task/team tools)

`AgentLoop` is defined in `src/runtime.rs` and implements `LlmClient` consumption for sub-agent tasks. It wraps an `Arc<dyn LlmClient>` and uses it to run agentic loops for delegated tasks.

## Dependency Graph

```
main.rs
 ├── LlmConfig::from_env()        (config.rs)
 ├── OpenAiCompatClient::new()    (llm/openai.rs)
 │
 ├── ConversationRuntime          (runtime.rs)
 │   └── llm.create_chat_completion_with_audit_path()
 │
 └── AgentLoop                    (runtime.rs)
     └── llm.create_chat_completion()
         └── (used by task_handler, team_tool_handlers)
     
compact.rs
 └── llm.create_chat_completion_with_audit_path()
```

## Where to Add a New Provider

To add support for Anthropic, Google, or another provider:

1. Create a new file `src/llm/{provider}.rs` implementing `LlmClient`.
2. Re-export it from `src/llm/mod.rs`.
3. Route construction based on `LlmConfig` (e.g., match on `LLM_PROVIDER`) in `main.rs` or a factory function.

The trait already provides the right abstraction boundary.

## Key Design Decisions

- **Trait over enum**: Cleaner for adding new providers without modifying existing code.
- **Audit path as separate method**: Keeps the hot path (no logging) simple while allowing debugging when needed.
- **Tool fallback**: The second request without tools prevents the model from getting "stuck" in tool-use mode.
- **No streaming**: All responses are fully buffered before returning — this keeps the trait interface simple and synchronous from the caller's perspective.
