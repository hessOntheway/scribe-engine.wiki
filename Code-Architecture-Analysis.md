# Scribe Engine — 代码架构分析

> **项目描述**: Scribe Engine 是一个用 Rust 编写的 AI Agent，用于代码分析和快速博客文档生成。

---

## 目录

1. [项目概览](#1-项目概览)
2. [模块依赖关系图](#2-模块依赖关系图)
3. [模块详解](#3-模块详解)
   - [3.1 CLI 层 — `src/cli.rs`](#31-cli-层--srcclirs)
   - [3.2 配置层 — `src/config.rs`](#32-配置层--srcconfigrs)
   - [3.3 LLM 层 — `src/llm/`](#33-llm-层--srcllm)
   - [3.4 工具层 — `src/tools/`](#34-工具层--srctools)
   - [3.5 运行时 — `src/runtime.rs`](#35-运行时--srcruntimers)
   - [3.6 压缩工具 — `src/compact.rs`](#36-压缩工具--srccompactrs)
   - [3.7 入口 — `src/main.rs`](#37-入口--srcmainrs)
4. [核心执行流](#4-核心执行流)
5. [数据流图](#5-数据流图)
6. [关键设计决策](#6-关键设计决策)

---

## 1. 项目概览

Scribe Engine 是一个基于大型语言模型（LLM）的 AI 编程助手引擎，其核心架构遵循 **ReAct（Reasoning + Acting）** 模式。系统接收用户问题，通过 LLM 推理决定调用哪些工具，最终给出答案。

### 技术栈

| 组件 | 技术 |
|------|------|
| 语言 | Rust |
| LLM 后端 | OpenAI API（兼容） |
| 序列化 | Serde JSON |
| 异步运行时 | Tokio |
| 工具执行 | 结构化 JSON 函数调用 |

---

## 2. 模块依赖关系图

```mermaid
graph TD
    subgraph "入口层"
        MAIN[main.rs<br/>启动入口]
    end

    subgraph "接口层"
        CLI[cli.rs<br/>参数解析]
    end

    subgraph "配置层"
        CONFIG[config.rs<br/>全局配置]
    end

    subgraph "LLM 层"
        LLM_MOD[llm/mod.rs<br/>LLM Trait 定义]
        OPENAI[llm/openai.rs<br/>OpenAI 实现]
    end

    subgraph "核心运行时"
        RUNTIME[runtime.rs<br/>Agent 主循环]
    end

    subgraph "工具层"
        TOOLS_MOD[tools/mod.rs<br/>工具注册 & 路由]
        READ[tools/read_file.rs<br/>读取文件]
        WRITE[tools/write_file.rs<br/>写入文件]
        GREP[tools/grep_search.rs<br/>内容搜索]
        GLOB[tools/glob_search.rs<br/>路径搜索]
        TASK[tools/task.rs<br/>子任务派发]
        TODO[tools/todo_write.rs<br/>任务计划管理]
        TEAM[tools/team.rs<br/>团队协作]
        WIKI[tools/github_wiki.rs<br/>Wiki 发布]
        MCP[tools/mcp.rs<br/>MCP 协议]
        REG[tools/task_registry.rs<br/>任务注册表]
    end

    subgraph "工具模块"
        COMPACT[compact.rs<br/>上下文压缩]
    end

    MAIN --> CLI
    MAIN --> CONFIG
    MAIN --> RUNTIME
    CLI --> CONFIG
    RUNTIME --> LLM_MOD
    RUNTIME --> TOOLS_MOD
    RUNTIME --> COMPACT
    LLM_MOD --> OPENAI
    TOOLS_MOD --> READ
    TOOLS_MOD --> WRITE
    TOOLS_MOD --> GREP
    TOOLS_MOD --> GLOB
    TOOLS_MOD --> TASK
    TOOLS_MOD --> TODO
    TOOLS_MOD --> TEAM
    TOOLS_MOD --> WIKI
    TOOLS_MOD --> MCP
    TOOLS_MOD --> REG
```

---

## 3. 模块详解

### 3.1 CLI 层 — `src/cli.rs`

**功能**: 使用 `clap` 库解析命令行参数。

**核心结构**:

```rust
pub struct Cli {
    pub model: String,        // LLM 模型名称（默认 gpt-4o）
    pub prompt: String,       // 初始系统提示词
    pub temperature: f64,     // LLM 温度参数
    pub max_turns: u32,       // 最大对话轮次
    pub verbose: bool,        // 调试日志开关
    pub config: String,       // 配置文件路径
    // ... 更多参数
}
```

**关键行为**:
- 解析 `--model`, `--prompt`, `--temperature`, `--max-turns`, `--verbose` 等参数
- 返回 `Cli` 结构体供 `main.rs` 使用

---

### 3.2 配置层 — `src/config.rs`

**功能**: 加载和管理全局配置，支持 TOML 配置文件 + 环境变量覆盖。

**核心结构**:

```rust
pub struct Config {
    pub llm_api_base: String,       // LLM API 地址
    pub llm_api_key: String,        // API Key
    pub llm_model: String,          // 模型名
    pub llm_temperature: f64,       // 温度
    pub max_turns: u32,             // 最大轮次
    pub workspace: PathBuf,         // 工作目录
    // ... 更多字段
}
```

**关键行为**:
- `Config::load(path)`: 从 TOML 文件加载配置
- `Config::merge_env()`: 环境变量覆盖配置项（如 `SCRIBE_LLM_API_KEY`）
- 提供默认值保证

---

### 3.3 LLM 层 — `src/llm/`

#### `src/llm/mod.rs` — LLM Trait 定义

定义了 LLM 后端的抽象接口：

```rust
#[async_trait]
pub trait LlmBackend: Send + Sync {
    /// 发送消息列表，返回 LLM 回复
    async fn chat(
        &self,
        messages: &[Message],
        tools: &[ToolDefinition],
    ) -> Result<LlmResponse>;
}
```

**核心类型**:
- `Message`: 对话消息（role + content）
- `ToolDefinition`: 工具的定义描述（用于函数调用）
- `ToolCall`: LLM 返回的工具调用请求
- `LlmResponse`: LLM 回复（文本或工具调用）

#### `src/llm/openai.rs` — OpenAI 实现

**功能**: OpenAI API 兼容接口的具体实现。

**核心结构**:

```rust
pub struct OpenAiBackend {
    client: reqwest::Client,
    api_base: String,
    api_key: String,
    model: String,
    temperature: f64,
}
```

**关键行为**:
- 构造 OpenAI Chat Completion API 请求体
- 序列化工具定义为 `tools` 参数
- 发送 HTTP POST 请求
- 解析带 `tool_calls` 的响应
- 支持流式（streaming）和非流式请求

---

### 3.4 工具层 — `src/tools/`

工具层是 Scribe Engine 的核心扩展机制，每个工具实现了 `Tool` trait。

#### `src/tools/mod.rs` — 工具注册中心

**功能**: 定义 `Tool` trait 并管理所有已注册工具。

```rust
#[async_trait]
pub trait Tool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> &str;
    fn parameters(&self) -> serde_json::Value;  // JSON Schema
    async fn call(&self, args: serde_json::Value, ctx: &ToolContext) -> Result<String>;
}
```

**关键行为**:
- `ToolRegistry`: 存储所有工具实例的集合
- `ToolRegistry::register()`: 注册工具
- `ToolRegistry::get_definitions()`: 返回所有工具的 JSON Schema 定义（给 LLM）
- `ToolRegistry::execute(name, args)`: 按名称派发到对应工具

#### `src/tools/read_file.rs` — 读取文件

**参数**: `path`, `start_line?`, `end_line?`
**行为**: 读取本地文件内容，支持行范围截取
**用途**: 给 LLM 提供本地代码查看能力

#### `src/tools/write_file.rs` — 写入文件

**参数**: `path`, `content`
**行为**: 将内容写入本地文件（创建或覆盖）
**用途**: 允许 LLM 生成代码或文档并写入磁盘

#### `src/tools/grep_search.rs` — 内容搜索

**参数**: `pattern`, `path?`, `glob?`, `head_limit?`
**行为**: 使用正则表达式递归搜索文件内容
**用途**: 代码搜索分析

#### `src/tools/glob_search.rs` — 路径搜索

**参数**: `pattern`, `path?`
**行为**: 使用 Glob 模式匹配文件路径
**用途**: 项目结构发现

#### `src/tools/task.rs` — 子任务

**参数**: `prompt`, `task_id?`
**行为**: 创建子 Agent 在独立上下文中执行任务
**用途**: 分解复杂任务，实现并行推理

#### `src/tools/task_registry.rs` — 任务注册表

**功能**: 跟踪所有子任务的状态和输出
**核心类型**:

```rust
pub struct TaskRegistry {
    tasks: HashMap<String, TaskEntry>,
}

pub struct TaskEntry {
    pub id: String,
    pub status: TaskStatus,  // Running | Completed | Failed
    pub output: String,
    pub created_at: Instant,
}
```

**方法**: `register()`, `update()`, `get()`, `list()`, `list_by_status()`

#### `src/tools/todo_write.rs` — 任务计划管理

**参数**: `todos`（完整任务列表）
**行为**: 更新多步骤工作的进度计划
**用途**: 让 LLM 能规划、跟踪和报告多步骤任务的进展

#### `src/tools/team.rs` — 团队协作

**参数**: `members[]`, `wait_ms`
**行为**: 创建多个 Agent 并行工作，汇总结果
**用途**: 支持 Agent 团队模式（huddle）

**核心结构**:

```rust
pub struct TeamMember {
    pub name: String,
    pub role: String,
    pub prompt: String,
    pub task_id: Option<String>,
    pub validation_mode: ValidationMode,
}
```

#### `src/tools/github_wiki.rs` — Wiki 发布

**参数**: `action`（publish/update）, `path`, `content?`, `file?`, `message?`
**行为**: 将 Markdown 内容发布到 GitHub Wiki 仓库
**用途**: 自动化文档发布

#### `src/tools/mcp.rs` — MCP 协议支持

**功能**: 实现 Model Context Protocol（MCP），标准化 LLM 工具调用
**核心类型**:

```rust
pub struct McpToolDefinition {
    pub name: String,
    pub description: String,
    pub input_schema: serde_json::Value,
}
```

---

### 3.5 运行时 — `src/runtime.rs`

**功能**: Agent 主循环，实现 ReAct 模式的核心引擎。

**核心结构**:

```rust
pub struct AgentRuntime {
    llm: Box<dyn LlmBackend>,
    tools: ToolRegistry,
    config: Config,
    messages: Vec<Message>,   // 对话历史
    turn_count: u32,
    max_turns: u32,
}
```

**核心方法**:

```rust
impl AgentRuntime {
    /// 主循环入口
    pub async fn run(&mut self) -> Result<()>;

    /// 单步执行：发送消息 → 解析回复 → 执行工具
    async fn step(&mut self) -> Result<StepResult>;
}
```

**`run()` 方法的主循环逻辑**:

```
while turn_count < max_turns {
    1. 发送 messages 给 LLM
    2. LLM 返回文本回复 或 工具调用请求
    3. 如果是文本回复 → 输出给用户，结束循环
    4. 如果是工具调用 → 执行工具，将结果追加到 messages
    5. turn_count++
}
```

---

### 3.6 压缩工具 — `src/compact.rs`

**功能**: 当对话上下文过长时，对历史消息进行压缩。

**策略**:
- 裁剪早期轮次的消息
- 保留系统提示和最新 N 轮对话
- 使用摘要式压缩（可选）

---

### 3.7 入口 — `src/main.rs`

**功能**:
1. 解析 CLI 参数
2. 加载配置文件
3. 初始化 LLM 后端（OpenAI）
4. 注册所有工具
5. 创建 AgentRuntime
6. 注入用户系统提示词
7. 启动主循环

---

## 4. 核心执行流

```mermaid
sequenceDiagram
    participant User as 用户
    participant Main as main.rs
    participant CLI as cli.rs
    participant Config as config.rs
    participant Runtime as runtime.rs
    participant LLM as llm/openai.rs
    participant Tools as tools/mod.rs

    User->>Main: 启动命令 + 参数
    Main->>CLI: 解析参数
    CLI->>Config: 加载配置文件
    Config-->>Main: Config
    Main->>LLM: 初始化 OpenAI Backend
    Main->>Tools: 注册所有工具
    Main->>Runtime: 创建 AgentRuntime

    loop 主循环 (max_turns)
        Runtime->>LLM: chat(messages, tool_defs)
        LLM-->>Runtime: LlmResponse

        alt 文本回复
            Runtime-->>User: 输出回复文本
        else 工具调用
            Runtime->>Tools: execute(name, args)
            Tools-->>Runtime: 工具执行结果
            Runtime->>Runtime: 将结果追加到 messages
        end
    end
```

---

## 5. 数据流图

```mermaid
flowchart LR
    subgraph Input
        A[CLI 参数]
        B[配置文件]
        C[环境变量]
    end

    subgraph Engine
        D[Config 聚合]
        E[AgentRuntime 主循环]
        F[LLM Backend]
        G[Tool 执行引擎]
    end

    subgraph Output
        H[终端输出]
        I[文件写入]
        J[Wiki 发布]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E <--> F
    E <--> G
    G --> I
    G --> J
    F -.->|OpenAI API| K[(OpenAI)]
    E --> H
```

---

## 6. 关键设计决策

| 决策 | 理由 |
|------|------|
| **Rust 语言** | 性能、安全性和 WASM 兼容性 |
| **ReAct 模式** | 灵活的工具编排，LLM 自主决策工具调用顺序 |
| **Tool Trait 抽象** | 插件化架构，易于扩展新工具 |
| **OpenAI 兼容 API** | 支持多种 LLM 后端（OpenAI / Azure / Ollama 等） |
| **TOML 配置 + 环境变量** | 12-Factor App 风格，便于部署 |
| **任务注册表** | 支持异步子任务管理和状态追踪 |
| **MCP 协议** | 标准化工具定义格式，提高互操作性 |
