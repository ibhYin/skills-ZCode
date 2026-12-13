# ZCode 的会话记录

ZCode 把会话存在两处，都在用户目录下。诊断时一律**只读**打开。

## 在哪里

| 内容 | 位置 |
|---|---|
| 权威存储：消息、工具调用、用量 | `~/.zcode/cli/db/db.sqlite` |
| 每次模型请求的完整输入与输出 | `~/.zcode/cli/rollout/model-io-<会话 id>.jsonl` |
| 子智能体的模型请求 | `~/.zcode/cli/rollout/model-io-sess_subagent_<子智能体 id>.jsonl` |
| 被截断保存的大体积工具结果 | `~/.zcode/cli/artifacts/<会话 id>/` |

会话 id 形如 `sess_<uuid>`。子智能体的会话 id 形如 `sess_subagent_agent_<uuid>`，在 `session` 表里以 `parent_id` 指向它的父会话。

## 怎么找

1. 用 `ListSessions`（按标题子串）或查 `session` 表定位候选。`session` 一行一个会话：`id`、`title`、`directory`（工作目录）、`parent_id`、`time_created`（毫秒时间戳）。仅凭"最近"不算确认。
2. 用 `ReadSession`（`view=summary` 或 `view=messages`，分页）通读，或查 `message` 表。
3. 需要逐条引用、工具计时或 token 用量时，再查下面的表或 rollout 文件。

## 数据库里有什么

只读打开：`sqlite3 "file:$HOME/.zcode/cli/db/db.sqlite?mode=ro"`，或 Python 的 `sqlite3.connect("file:…?mode=ro", uri=True)`。`data` 一列是 JSON，用 `json_extract` 取字段。

- **`message`** —— 一行一条消息，按 `session_id` 和 `sequence` 排序。`data.role` 是 `user` 或 `assistant`；另有 `time`、`tokens`、`cost`、`modelId`、`planEnabled`。
  **带 `synthetic: 1` 的 user 行不是用户打的字**——是注入的提醒、工具回传或父智能体的派发。只有 `synthetic` 为空的 user 行才是用户原话。
- **`part`** —— 一行一个消息片段，靠 `message_id` 归属。`data.type` 取 `text`、`reasoning`、`tool`、`step-start`、`step-finish`。`tool` 片段的 `tool` 是工具名，`callID` 对应 `tool_usage.tool_call_id`，`state` 里有 `input`、`output`、`status`、`time`。
- **`tool_usage`** —— 一行一次工具调用：`tool_name`、`status`、`started_at`、`duration_ms`、`exit_code`、`error_type`、`truncated`。
- **`model_usage`** —— 一行一次模型请求：`model_id`、`query_source`、`duration_ms`、`input_tokens`、`output_tokens`、`reasoning_tokens`、`cache_read_input_tokens`、`context_exceeded`。`query_source` 区分 `main_turn`（主回合）、`subagent`（子智能体）、`compact`（**一次上下文压缩**）、`session_title`。
- **`turn_usage`** —— 一行一个回合：`duration_ms`、`model_request_count`、`tool_call_count`、`tool_error_count`。
- **`session_entry`** —— 运行时事件，`type` 如 `runtime/prompt_snapshot`、`runtime/model_selection`、`runtime/file_change_summary`、`runtime/workspace_checkpoint`。
- **`todo`** —— 待办。

## rollout 文件

一行一条 `model_io` 记录：`request.messages` 是发给模型的完整消息列表，`response` 含 `text`、`toolCalls`、`usage`，另有 `model`、`turnId`、`querySource`、`startedAt`、`durationMs`。文件可能很大（见过 29 MB 的），读取前先度量，遵守 `context-safety.md`。

## 引用格式

rollout 文件用 `路径:行号`。数据库里的记录没有行号，写成 `db.sqlite message/<id>`、`part/<id>`、`tool_usage/<tool_call_id>`、`model_usage/<id>`——每一个都指向唯一一条记录。

## 没有核实的

- `session.time_compacting` 在已查的 232 个会话里全部为空；定位压缩请用 `model_usage.query_source = 'compact'`。
- `~/.zcode/v2/tasks-index.sqlite` 是会话索引，其结构没有查过。
