# Agent System 架构设计

## 1. 定位与目标

**做什么**：一个可扩展的本地 Agent 运行时。第一版（v0.x）聚焦 **CLI 编程 agent**：

- 用户在本机终端里与 agent 对话，让它读写文件、执行命令、搜索代码。
- 模型可插拔（OpenAI 兼容接口 / 多 provider）。
- 会话可持久化、可恢复、可审计。
- 工具可扩展（插件式注册）。

**非目标（第一版不做）**：
- 不做多 agent 编排 / 工作流引擎。
- 不做 Web 前端 / 服务端部署。
- 不做 RAG 知识库。
- 不做跨平台沙箱（先做本地权限确认）。

## 2. 设计原则

1. **单循环优先**：先跑通「LLM ↔ 工具」的最小闭环，再谈抽象。
2. **接口隔离**：模型 provider、工具、存储各自有清晰边界，换实现不影响核心循环。
3. **上下文是预算**：上下文窗口不是垃圾桶，工具输出必须截断，历史必须压缩。
4. **一切可回放**：会话日志 append-only 落盘，崩溃可恢复、问题可复盘。
5. **安全默认**：写操作 / 命令执行默认需要确认或走白名单。
6. **可观测**：每一步都有事件记录（模型调用、工具耗时、token 消耗）。

## 3. 总体架构

```
┌──────────────────────────────────────────────────────────────┐
│  CLI / 交互层 (cli)                                          │
│  交互式 REPL · 单次执行 · 会话恢复 · 配置加载                 │
└───────────────┬──────────────────────────────────────────────┘
                │ 用户输入 / 事件输出
┌───────────────▼──────────────────────────────────────────────┐
│  Agent 循环 (core)                                           │
│  messages 状态机 · 步数/预算控制 · 停止条件 · 工具调度        │
└──────┬──────────────────┬──────────────────┬─────────────────┘
       │                  │                  │
┌──────▼──────┐  ┌────────▼────────┐  ┌──────▼──────────────┐
│ 模型层 llm  │  │ 工具层 tools    │  │ 上下文层 context    │
│ provider    │  │ registry        │  │ token 估算          │
│ 流式/重试   │  │ 校验/执行/截断  │  │ 压缩/摘要/裁剪      │
│ reasoning   │  │ 权限/沙箱       │  │ 检索(后续)          │
└─────────────┘  └────────┬────────┘  └─────────────────────┘
                          │
                 ┌────────▼────────┐
                 │ 持久化 session  │  append-only 事件日志
                 │ 可恢复/分支/回放│
                 └─────────────────┘
                 ┌─────────────────┐
                 │ 可观测 telemetry│  trace / token / 耗时
                 └─────────────────┘
```

## 4. 模块划分

### 4.1 LLM 层 (`llm/`)
- `LLMClient` 统一接口：`chat(messages, tools) -> stream of events`。
- `OpenAICompatAdapter`：对接所有 OpenAI 兼容端点（含 qwen / deepseek / glm）。
- 负责：请求构造、SSE 流式解析、重试与退避、错误归一化、reasoning 字段兼容。
- 模型配置（baseUrl / apiKey / contextWindow / thinkingFormat）从配置读取，不硬编码。
- **关键**：把 provider 差异（如 `reasoning_content`、`thinkingFormat`）收敛在适配层，core 不感知。

### 4.2 工具层 (`tools/`)
- `Tool` 协议：`name` / `description` / `parameters(JSON Schema)` / `execute(args, ctx)`。
- `ToolRegistry`：注册、按名查找、生成给模型的工具定义列表。
- `ToolExecutor`：参数校验（JSON Schema）、超时、并发执行、**输出截断**、异常转成工具结果文本回给模型。
- 内置工具（v0）：`read_file`、`write_file`、`list_dir`、`run_command`、`search`。
- `PermissionManager`：按工具/路径/命令做允许/确认/拒绝策略。
- 后续：MCP client、工具插件热加载。

### 4.3 Agent 循环 (`core/`)
- `AgentLoop.run(user_input)`：
  1. 组装上下文（system prompt + 历史 + 本轮输入）。
  2. 调模型，流式产出文本 / tool_calls。
  3. 有 tool_calls → 执行工具，把结果作为 tool 消息追加，回到 2。
  4. 无 tool_calls → 结束本轮，返回最终回复。
- `Budget`：最大步数、最大 token、最大墙钟时间。
- `StopCondition`：预算耗尽 / 无工具调用 / 检测到重复调用死循环。
- 每步写事件到 session 与 telemetry。

### 4.4 上下文层 (`context/`)
- `TokenCounter`：估算 token（优先用模型自带/近似算法）。
- `ContextManager`：
  - 系统提示 + 规则（工作目录、工具清单、行为约定）。
  - 历史分层：近期原样保留 → 中期摘要 → 早期裁剪/丢弃。
  - 工具结果入历史前截断（如 50KB / 2000 行）。
  - 触发阈值时对旧消息做摘要（单独一次模型调用，低成本）。
- 后续：语义检索（RAG / 向量库）作为「长期记忆」可选层。

### 4.5 会话与持久化 (`session/`)
- 数据模型：`Message`、`Event`、`Session`。
- 存储：JSONL append-only 日志，每条 `Event` 一行。
- 能力：加载恢复、回放、分支（fork 会话）。
- 会话文件另存标题、创建时间、模型配置快照。

### 4.6 可观测 (`telemetry/`)
- 记录每次模型调用（模型、token、耗时、reasoning 摘要）。
- 记录每次工具调用（工具名、参数摘要、耗时、结果大小）。
- 可选导出 trace 文件，便于调试。

### 4.7 CLI (`cli/`)
- 交互式 REPL（输入 → 流式输出 → 工具调用提示）。
- 单次命令模式（`agent run "..."`）。
- `agent resume <session>`、`agent sessions` 列表。
- 配置加载（`config.yaml` / 环境变量）。

## 5. 核心数据结构（草图）

```python
@dataclass
class Message:
    role: str                      # system | user | assistant | tool
    content: str | None
    tool_calls: list[ToolCall] | None
    tool_call_id: str | None
    reasoning: str | None

@dataclass
class ToolCall:
    id: str
    name: str
    arguments: dict

@dataclass
class ToolResult:
    tool_call_id: str
    content: str
    is_error: bool
    truncated: bool

class Tool(Protocol):
    name: str
    description: str
    parameters: dict               # JSON Schema
    async def execute(self, args: dict, ctx: ToolContext) -> ToolResult: ...
```

## 6. 一次完整请求的数据流

```
用户输入
  → CLI 收集输入，追加 user Message
  → AgentLoop: 取 messages + tools
  → LLM 层: 构造请求 → (流式) 返回文本 + tool_calls
  → 若 tool_calls:
        → ToolExecutor: 校验 → 权限检查 → 并发执行 → 截断结果
        → 追加 tool 消息 → 写 session/telemetry → 回到 LLM
  → 若最终文本:
        → 输出到 CLI → 写 session → 结束
```

## 7. 目录结构（Python 方案示例）

```
agent_system/
├── docs/
│   └── architecture.md
├── pyproject.toml
├── README.md
├── .gitignore
├── src/agent_system/
│   ├── __init__.py
│   ├── cli.py
│   ├── config.py
│   ├── core/
│   │   ├── loop.py
│   │   ├── budget.py
│   │   └── events.py
│   ├── llm/
│   │   ├── base.py
│   │   ├── openai_compat.py
│   │   └── types.py
│   ├── tools/
│   │   ├── base.py
│   │   ├── registry.py
│   │   ├── executor.py
│   │   └── builtin/{read_file,write_file,run_command,search}.py
│   ├── context/
│   │   ├── manager.py
│   │   └── tokens.py
│   ├── session/
│   │   ├── store.py
│   │   └── models.py
│   └── telemetry/
│       ├── trace.py
│       └── stats.py
├── tests/
└── examples/
```

## 8. 迭代路线

| 版本 | 内容 | 验收标准 |
|---|---|---|
| v0 | 单循环 + 3 工具 + 终端交互 | 能让模型读文件、改文件、跑命令 |
| v1 | 输出截断 + 错误回传 + 步数预算 | 长命令输出不撑爆上下文 |
| v2 | 会话 JSONL 持久化 + 恢复 + 流式 | `resume` 能接着聊 |
| v3 | 上下文压缩/摘要 | 长对话不丢关键信息 |
| v4 | 权限确认 + 安全策略 | 高风险操作需确认 |
| v5 | 多 provider 适配 + 可观测 | 换模型/统计 token |

## 9. 待决策项

- 语言：**Python**（默认，推荐）还是 TypeScript？
- 模型入口：先用哪个 provider 做默认？
- 交互形态：纯终端 REPL 够不够，还是要 TUI（如 textual / rich）？
