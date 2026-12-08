## AihubMax Remote MCP Server (`https://api.aihubmax.com/mcp`)

Connect **Claude Code**, **OpenAI Codex CLI**, **Cursor**, **Cline**, **Cherry Studio**, and other Model Context Protocol (MCP) clients directly to AihubMax's hosted stateless **Streamable HTTP MCP** endpoint.

No local daemon or server deployment is required—this repository provides official client configuration templates, MCP Registry descriptors (`server.json` / `glama.json`), and usage patterns for connecting to `https://api.aihubmax.com/mcp`.

- **Endpoint**: `https://api.aihubmax.com/mcp` (Stateless Streamable HTTP / JSON-RPC 2.0)
- **Official MCP Registry ID**: `io.github.aihubmax/aihubmax-mcp`
- **Authentication**: HTTP header `Authorization: Bearer <YOUR_AIHUBMAX_API_KEY>` *(never pass API keys in URL query parameters; query-string keys are rejected with HTTP 400)*
- **Get an API Key**: [AihubMax API Keys](https://api.aihubmax.com/keys)
- **Full Documentation**: [MCP Guide (EN)](https://aihubmax.com/en/docs/mcp) · [中文文档](https://aihubmax.com/docs/mcp) · [Model Plaza](https://aihubmax.com/en/models/)

### Quick Setup

#### 1. Claude Code CLI

```bash
claude mcp add --transport http --scope user aihub https://api.aihubmax.com/mcp \
  --header "Authorization: Bearer <YOUR_AIHUBMAX_API_KEY>"
```

#### 2. Cursor / Cherry Studio / `.mcp.json`

See [`examples/mcp.json`](examples/mcp.json):

```json
{
  "mcpServers": {
    "aihub": {
      "type": "streamable-http",
      "url": "https://api.aihubmax.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_AIHUBMAX_API_KEY>"
      }
    }
  }
}
```

#### 3. OpenAI Codex CLI (`~/.codex/config.toml`)

Export `AIHUBMAX_API_KEY` in your environment and add [`examples/codex-config.toml`](examples/codex-config.toml):

```toml
[mcp_servers.aihub]
url = "https://api.aihubmax.com/mcp"
bearer_token_env_var = "AIHUBMAX_API_KEY"
```

#### 4. Stdio-Only Desktop Clients (`mcp-remote` Bridge)

For desktop hosts that only support local stdio transports (Node.js 18+ required):

```json
{
  "mcpServers": {
    "aihub": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.aihubmax.com/mcp",
        "--header",
        "Authorization: Bearer <YOUR_AIHUBMAX_API_KEY>"
      ]
    }
  }
}
```

### Built-in MCP Tools (6 Tools)

| Tool | Purpose |
| --- | --- |
| `aihub_list_models` | Browse live multimodal async models filtered by `category` (`image`, `video`, `audio`, `tool`), `vendor`, `family`, or `keyword`, showing token eligibility |
| `aihub_get_model_schema` | Fetch exact parameter schemas, discrete `enum` options, defaults, example payloads, multi-step `workflow` chains, and pricing rules |
| `aihub_upload_file` | Upload a reference file via public `file_url` (up to 50 MiB) or `base64_data` (up to 10 MiB) to receive a 24-hour public URL |
| `aihub_submit_task` | Submit a task to `POST /v3/task/submit` with optional bounded polling (`wait_seconds` up to 25s); returns `task_id` and status |
| `aihub_get_task` | Poll `GET /v3/task/{task_id}` for progress and output URLs (supports `wait_seconds` up to 25s) |
| `aihub_fetch_tasks` | Batch-query 1 to 50 tasks via `POST /v3/task/fetch` |

### Recommended Agent Workflow (Idempotent & Cost-Safe)

1. Call `aihub_list_models` and `aihub_get_model_schema` to verify live model IDs and parameter enums before submitting.
2. Upload local reference media with `aihub_upload_file` when an endpoint expects a public URL.
3. Submit once via `aihub_submit_task` (e.g., `wait_seconds: 20`).
4. If the task is still `QUEUED` or `IN_PROGRESS`, continue polling with `aihub_get_task` or `aihub_fetch_tasks` using the returned `task_id`—**never re-submit** the same job. Download outputs within 24 hours.

### Modality Guides & Model Catalog

| Modality | Guide (EN) | 中文指南 | Model Catalog |
| --- | --- | --- | --- |
| Image Generation & Editing | [Image Guide](https://aihubmax.com/en/docs/guides/image) | [图像生成指南](https://aihubmax.com/docs/guides/image) | [Browse Image Models](https://aihubmax.com/en/models/?output=image) |
| Video & Digital Humans | [Video Guide](https://aihubmax.com/en/docs/guides/video) | [视频与数字人指南](https://aihubmax.com/docs/guides/video) | [Browse Video Models](https://aihubmax.com/en/models/?output=video) |
| Speech, SFX & Music | [Audio & Music Guide](https://aihubmax.com/en/docs/guides/audio-music) | [语音与音乐指南](https://aihubmax.com/docs/guides/audio-music) | [Browse Audio Models](https://aihubmax.com/en/models/?output=audio) |
| Complex PDF Parsing | [Document Guide](https://aihubmax.com/en/docs/guides/document) | [PDF 解析指南](https://aihubmax.com/docs/guides/document) | [`doc2x-v3`](https://aihubmax.com/en/models/doc2x-v3) |

---

### 中文快速说明

本仓库为 AihubMax 远程 Streamable HTTP MCP 服务（`https://api.aihubmax.com/mcp`）的公开客户端接入配置、工具文档与目录申报仓库。支持 Claude Code、Codex CLI、Cursor、Cline 与 Cherry Studio 零安装直连，通过 `Authorization: Bearer <API_KEY>` 请求头鉴权即可调度图像、视频、音频、音乐与复杂 PDF 解析任务。详见 [官方 MCP 中文文档](https://aihubmax.com/docs/mcp)。
