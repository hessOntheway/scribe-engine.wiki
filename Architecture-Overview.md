# Architecture Overview

> A comprehensive architectural analysis of the **scribe-engine** (package: `my_claw`) — a Rust-based CLI tool that integrates LLM-powered interactions, tool-calling, multi-agent orchestration, and GitHub Wiki management.

---

## Project Overview

**scribe-engine** is a CLI application built in Rust that serves as an intelligent assistant framework. It connects to OpenAI-compatible LLM APIs, provides a robust tool system (built-in + MCP servers), supports subagent task spawning, team-based multi-agent orchestration, and can publish documentation directly to GitHub Wikis.

### Key Capabilities

| Feature | Description |
|---|---|
| **LLM-powered Ask** | Interactive sessions with OpenAI-compatible models, supporting tool-calling |
| **Tool System** | Built-in tools + dynamic MCP (Model Context Protocol) server integration |
| **Subagent Tasks** | Spawn isolated subagents for parallel work with status tracking |
| **Team Orchestration** | Multi-agent collaboration with inbox/outbox communication |
| **Context Compaction** | Micro and auto compaction strategies to manage LLM context windows |
| **GitHub Wiki** | Create and update wiki pages programmatically |
| **Model Audit Log** | Record and review all LLM interactions |

---

## Architecture Diagram

```mermaid
graph TB
    subgraph "CLI Layer"
        CLI[cli.rs<br/>Clap CLI Parser]
    end

    subgraph "Configuration"
        CFG[config.rs<br/>GithubConfig<br/>LlmConfig<br/>ContextCompactConfig]
    end

    subgraph "Entry Point & Orchestration"
        MAIN[main.rs<br/>Entry Point]
        RT[runtime.rs<br/>ConversationRuntime<br/>AgentLoop]
    end

    subgraph "LLM Integration"
        LLM[llm/mod.rs<br/>LlmClient]
        OA[llm/openai.rs<br/>OpenAI Wire Format]
    end

    subgraph "Context Management"
        COMP[compact.rs<br/>micro_compact<br/>auto_compact]
    end

    subgraph "Tool System"
        TM[tools/mod.rs<br/>GlobalToolRegistry<br/>BuiltInTool]
        MCP[mcp_client<br/>MCP Server Integration]
    end

    subgraph "Task Management"
        TK[tools/task.rs<br/>task_handler]
        TR[tools/task_registry.rs<br/>TaskRegistry]
    end

    subgraph "Team Orchestration"
        TEAM[tools/team.rs<br/>TeamManager]
    end

    subgraph "Wiki Publishing"
        WIKI[tools/github_wiki.rs<br/>GithubWikiClient]
    end

    subgraph "External Services"
        LLM_API[OpenAI-compatible API]
        GH_WIKI[GitHub Wiki]
        MCP_SRV[MCP Servers]
    end

    MAIN --> CLI
    MAIN --> CFG
    MAIN --> RT
    MAIN --> TM
    MAIN --> TK
    MAIN --> TEAM
    MAIN --> WIKI

    RT --> LLM
    RT --> TM
    RT --> COMP

    LLM --> OA
    OA --> LLM_API

    TM --> MCP
    MCP --> MCP_SRV

    TK --> TR

    WIKI --> GH_WIKI
```

---

## Module-by-Module Analysis

### 1. `main.rs` — Entry Point

**File:** `src/main.rs`

The bootstrap of the application. It:

- Loads environment variables via `dotenvy`
- Parses CLI arguments with `clap`
- Dispatches to the appropriate command handler:
  - **Tools** — prints all registered tool schemas as JSON
  - **ToolCall** — executes a single tool by name with JSON input
  - **Publish** — creates a new GitHub Wiki page
  - **Update** — updates an existing GitHub Wiki page
  - **Ask** — launches the main LLM conversation loop
- Builds the tool registry, wiring up built-in tools, MCP plugin tools, task tools, and team tools
- Manages dependency injection via `Arc`-shared references (LLM client, registries, team manager)

```rust
// Key pattern: Arc-based shared ownership for concurrent access
let llm = Arc::new(OpenAiCompatClient::new(llm_cfg)?);
let shared_agent_loop = Arc::new(AgentLoop::new(Arc::clone(&llm), max_steps));
let task_registry = Arc::new(TaskRegistry::new());
```

### 2. `cli.rs` — CLI Definition

**File:** `src/cli.rs`

Defines the command-line interface using `clap`:

| Subcommand | Arguments | Description |
|---|---|---|
| `Tools` | — | Print all registered tool definitions as JSON |
| `ToolCall` | `--name`, `--input` | Execute a tool directly |
| `Publish` | `--path`, `--file`, `--message` | Create a GitHub Wiki page |
| `Update` | `--path`, `--file`, `--message` | Update a GitHub Wiki page |
| `Ask` | `--prompt`, `--max-steps` | Start interactive LLM session |

### 3. `config.rs` — Configuration

**File:** `src/config.rs`

Configuration is loaded from environment variables with sensible defaults:

```
GITHUB_USERNAME       — GitHub username for Wiki auth
GITHUB_PASSWORD       — GitHub password/token for Wiki auth
GITHUB_WIKI_OWNER     — (optional) Wiki repo owner, defaults to username
GITHUB_WIKI_REPO      — (optional) Wiki repo name, defaults to directory name
LLM_API_KEY           — LLM API key
LLM_BASE_URL          — (default: https://api.openai.com/v1)
LLM_MODEL             — (default: gpt-4.1-mini)
LLM_CONTEXT_COMPACT_ENABLED  — (default: true)
```

Key config structs:
- **`GithubConfig`** — username, password, owner, repo for wiki auth
- **`LlmConfig`** — api_key, base_url, model, audit log settings, context compaction settings
- **`ContextCompactConfig`** — enabled, micro_keep_recent_tool_results, auto_token_threshold, etc.

### 4. `runtime.rs` — Conversation Runtime & Agent Loop

**File:** `src/runtime.rs`

The central orchestration engine. Two key structures:

#### `ConversationRuntime`
- Holds the LLM client and tool registry
- `run_turn()`: sends the user prompt, processes LLM responses, handles tool calls

#### `AgentLoop`
- The core LLM conversation loop
- Sends messages to the LLM API
- Processes `tool_calls` in responses by executing tools and feeding results back
- Implements context compaction (micro-compact and auto-compact) to manage token usage
- Provides audit logging of all LLM interactions

```rust
// Simplified flow:
loop {
    let response = llm.send_message(&messages, &tools)?;
    if response.has_tool_calls() {
        for call in response.tool_calls {
            let result = registry.execute(&call.name, &call.args)?;
            messages.push(ToolResult { call, result });
        }
    } else {
        return response.content;
    }
}
```

### 5. `compact.rs` — Context Compaction

**File:** `src/compact.rs`

Manages LLM context window limits through two strategies:

| Strategy | Description | Parameters |
|---|---|---|
| **Micro Compact** | Compresses individual exchanges by removing excess whitespace and truncating verbose tool results | `keep_recent_tool_results`, `min_tool_result_chars` |
| **Auto Compact** | Monitors total estimated tokens and triggers compaction when approaching the threshold | `token_threshold` (50k default), `preserve_recent_messages` (4 default) |

- `estimate_tokens()` — rough estimation using `text.len() / 4`
- Compaction is configurable and can be disabled entirely

### 6. `llm/mod.rs` + `llm/openai.rs` — LLM Integration

**Files:** `src/llm/mod.rs`, `src/llm/openai.rs`

A clean abstraction layer over OpenAI-compatible chat completion APIs:

- **`LlmClient` trait** — defines `send_message()` interface
- **`OpenAiCompatClient`** — implements the trait for any OpenAI-compatible API
- **Wire format** — `ChatCompletionRequest`, `ChatCompletionResponse`, `Message` (with roles: system/user/assistant/tool), `ToolCallData`, `ToolDefinition`
- Handles serialization/deserialization of the OpenAI function-calling format

### 7. `tools/mod.rs` — Tool System

**File:** `src/tools/mod.rs`

A plugin-based tool architecture:

```rust
// Core trait
trait Tool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> String;
    fn schema(&self) -> serde_json::Value;
    fn execute(&self, input: &str) -> Result<String>;
}
```

- **`GlobalToolRegistry`** — composite registry holding built-in tools + MCP plugin tools
- **`BuiltInTool`** — enum of all native tools (read_file, write_file, grep_search, glob_search, github_wiki_publish, etc.)
- **MCP integration** — loads tools dynamically from MCP servers defined in `config/mcp_servers.json`
- Tools can be added/removed at runtime (e.g., `without_tool("task")` for child agents)

### 8. `tools/task.rs` + `tools/task_registry.rs` — Subagent Task System

**Files:** `src/tools/task.rs`, `src/tools/task_registry.rs`

Enables spawning isolated subagents for parallel computation:

- **`task()`** — spawns a subagent with its own prompt and fresh context, returns a `task_id`
- **`task_get()`**, **`task_list()`**, **`task_output()`** — query task status and results
- **`TaskRegistry`** — thread-safe (via `Arc<Mutex<>>`) store of `TaskInfo` entries
- Task statuses: `running`, `completed`, `failed`
- Child agents get a restricted tool registry (no `task` tool to prevent infinite recursion)

### 9. `tools/team.rs` — Team Orchestration

**File:** `src/tools/team.rs`

Multi-agent collaboration system:

| Tool | Description |
|---|---|
| `spawn_teammate(name, role, prompt, task_id)` | Launch a persistent worker with a role assignment |
| `shutdown_teammate(name)` | Gracefully stop a running teammate |
| `team_status()` | List all teammates and their current statuses |
| `team_huddle(members, wait_ms)` | Fan-out/fan-in: spawn multiple workers, wait for results, return structured summary |
| `send_teammate_message(to, content)` | Direct inbox messaging to a teammate |
| `broadcast_teammate_message(content)` | Send a message to all teammates |
| `read_teammate_inbox(name)` | Read and drain a teammate's inbox |

Uses an **inbox/outbox pattern** for asynchronous inter-agent communication, with persistence on disk.

### 10. `tools/github_wiki.rs` — Wiki Publishing

**File:** `src/tools/github_wiki.rs`

Provides GitHub Wiki integration via the `octocrab` crate:

- **`publish_page(path, file, message)`** — create a new wiki page from a local markdown file or direct content
- **`update_page(path, file, message)`** — update an existing wiki page
- Authenticates via HTTP Basic Auth (username + password/token)

---

## Execution Flow Diagram

```mermaid
sequenceDiagram
    actor User
    participant CLI as cli.rs
    participant MAIN as main.rs
    participant CFG as config.rs
    participant LLM as llm/openai.rs
    participant RT as runtime.rs
    participant REG as GlobalToolRegistry
    participant TASK as tools/task.rs
    participant TEAM as tools/team.rs
    participant COMP as compact.rs
    participant WIKI as tools/github_wiki.rs

    Note over User,WIKI: Command Dispatch

    User->>CLI: my_claw ask --prompt "Analyze this code"
    CLI->>MAIN: Cli::parse()

    MAIN->>CFG: LlmConfig::from_env()
    MAIN->>MAIN: build_registry() → builtins + MCP tools
    MAIN->>MAIN: task_handler() → subagent tools
    MAIN->>MAIN: team_tool_handlers() → team tools

    MAIN->>RT: ConversationRuntime::new(llm, registry, max_steps)

    Note over RT: LLM Conversation Loop

    RT->>LLM: send_message(messages, tools)
    LLM->>LLM: POST /chat/completions (OpenAI format)
    LLM-->>RT: ChatCompletionResponse

    alt Has tool_calls
        RT->>REG: execute("read_file", {"path":"src/main.rs"})
        REG-->>RT: "file content..."
        RT->>COMP: compact_context() if needed
        RT->>LLM: send_message(with tool result)
    else Text response
        RT-->>MAIN: final answer
        MAIN-->>User: print answer
    end

    Note over TASK,TEAM: Subagent spawning
    User->>CLI: (LLM decides to spawn task)
    RT->>REG: execute("task", {...})
    REG->>TASK: task_handler()
    TASK->>TASK: spawn subagent with fresh AgentLoop
    TASK-->>REG: Returns task_id
    REG-->>RT: "Task 123 spawned"

    Note over TEAM: Team huddle
    RT->>REG: execute("team_huddle", {members})
    REG->>TEAM: team_huddle()
    TEAM->>TEAM: spawn teammates, collect results
    TEAM-->>REG: Structured summary
    REG-->>RT: Results

    Note over WIKI: Wiki Publishing
    User->>CLI: my_claw publish --path "Architecture" --file "arch.md"
    CLI->>MAIN: Command::Publish
    MAIN->>WIKI: GithubWikiClient::publish_page()
    WIKI->>WIKI: octocrab wiki API
    WIKI-->>MAIN: success
    MAIN-->>User: "successfully synced wiki file: Architecture"
```

---

## Key Architectural Patterns

### 1. **Plugin-based Tool Architecture**
The `Tool` trait enables a clean separation between tool definition and execution. The `GlobalToolRegistry` composes tools from multiple sources (built-in + MCP), and tools can be dynamically added or removed contextually (e.g., child subagents don't get the `task` tool).

### 2. **Dependency Injection via Arc**
Shared state (LLM client, registries, team manager) is passed through the system using `Arc<T>`, enabling safe concurrent access without a global singleton.

### 3. **Recursive Agent Model**
Both the main conversation and subagent tasks use the same `AgentLoop`, creating a recursive architecture where agents can spawn child agents that are themselves fully capable LLM-powered tools.

### 4. **Two-Level Context Compaction**
- **Micro-compaction**: per-exchange compression (trim whitespace, truncate tool results)
- **Auto-compaction**: global monitoring of token usage, triggered at configurable thresholds

### 5. **Inbox/Outbox Communication**
Team members communicate through persistent inboxes, enabling asynchronous message passing and decoupled agent interactions.

---

## Data Flow Summary

```
User Input → CLI Parser → Command Dispatch → Runtime → LLM API
                                                         ↓
                                              Tool Call Response
                                                         ↓
                                              Tool Registry Execution
                                                         ↓
                                              (Built-in | MCP | Task | Team)
                                                         ↓
                                              Result fed back to LLM
                                                         ↓
                                              Final Response → User
```

---

*This architecture document was generated through automated code analysis of the scribe-engine codebase.*
