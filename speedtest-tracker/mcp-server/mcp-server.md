---
description: >-
  Connect AI assistants and coding agents to Speedtest Tracker's read-only MCP
  server so they can answer questions about your internet connection.
---

# MCP Server

Speedtest Tracker includes a read-only [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. Once it's connected, an AI assistant or coding agent can answer questions like "How has my download speed been this week?" or "When did my connection last fail its thresholds?" from your own results.

{% hint style="info" %}
The MCP server is **read-only**. None of its tools change data or start a speed test.
{% endhint %}

### Requirements

* Speedtest Tracker **v1.18.0** or later.
* An API token with the **MCP: Read results** ability.
* An MCP client that supports the **Streamable HTTP** transport and custom request headers. Most current clients do; for clients that only support local (stdio) servers, see Clients without remote server support.

### Endpoint

The server is available at `/mcp` on the same URL you use to open Speedtest Tracker:

```
https://speedtest.example.com/mcp
```

Replace `speedtest.example.com` with your own host name, and include the port if you don't use the default, for example `http://192.168.1.10:8080/mcp`.

Every request must send your API token as a bearer token:

```
Authorization: Bearer <your-api-token>
```

### Create an API token

1. Sign in to Speedtest Tracker and open **Settings → API Tokens**.
2. Select **Create API token**.
3. Enter a name, for example `Claude Code`.
4. Under **Abilities**, select **MCP: Read results**.
5. Optional: also select **API & MCP: List servers** to give the token access to the `list-ookla-servers` tool.
6. Optional: set an expiry date.
7. Select **Create** and copy the token. It is only shown once.

{% hint style="warning" %}
Treat the token like a password. Prefer storing it in an environment variable or your client's secret store over pasting it into a configuration file that might be committed to a repository.
{% endhint %}

The examples below read the token from an environment variable named `SPEEDTEST_TRACKER_TOKEN` where the client supports it:

```bash
export SPEEDTEST_TRACKER_TOKEN="your-api-token"
```

### Available tools

| Tool                 | Description                                                                                                     | Required abilities                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `get-latest-result`  | The most recent result, optionally filtered. Use `status: "completed"` for the last successful speed test.      | `mcp:read`                          |
| `get-result`         | A single result by its ID.                                                                                      | `mcp:read`                          |
| `list-results`       | Results with filters, sorting and pagination. Newest first by default.                                          | `mcp:read`                          |
| `get-stats`          | Average, minimum and maximum ping, download and upload, and the number of results, over an optional date range. | `mcp:read`                          |
| `list-ookla-servers` | Ookla speed test servers near your Speedtest Tracker instance. This calls the Ookla API.                        | `mcp:read` and `ookla:list-servers` |

Tools that the token doesn't have every ability for are hidden from the client.

#### Filters

`get-latest-result` and `list-results` accept these optional filters. `get-stats` accepts `start_at` and `end_at`.

| Filter                                    | Description                                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `start_at`                                | Results created at or after this date or date-time, for example `2026-01-01` or `2026-01-01 08:00:00`. |
| `end_at`                                  | Results created at or before this date or date-time. A date without a time includes the whole day.     |
| `status`                                  | Only results with this status. Use `completed` for successful speed tests.                             |
| `healthy`                                 | `true` for results that passed your configured thresholds, `false` for results that failed them.       |
| `scheduled`                               | `true` for results started by the schedule, `false` for manual tests.                                  |
| `min_ping` / `max_ping`                   | Ping range in milliseconds.                                                                            |
| `min_download_mbps` / `max_download_mbps` | Download range in megabits per second.                                                                 |
| `min_upload_mbps` / `max_upload_mbps`     | Upload range in megabits per second.                                                                   |
| `include_raw_data`                        | Include the raw speed test output. Off by default.                                                     |

`list-results` also accepts:

| Option  | Description                                                                                                                  |
| ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `sort`  | `ping`, `download`, `upload`, `created_at` or `updated_at`. Prefix with `-` for descending order. Defaults to `-created_at`. |
| `limit` | Results per page. Defaults to 25.                                                                                            |
| `page`  | The page to return. Defaults to 1.                                                                                           |

#### Units

* `ping` is in milliseconds.
* `download` and `upload` are in bytes per second. The `*_bits` fields are in bits per second, and the `*_bits_human` fields are formatted for display, for example `925.12 Mbps`.
* Timestamps use the application's timezone.

{% hint style="info" %}
Raw speed test output is left out unless `include_raw_data` is `true`. It's large, and it contains network details such as your ISP, the test server and your IP addresses. Keep this in mind if your MCP client sends tool results to a hosted model.
{% endhint %}

### Connect a client

Each example below adds a server named `speedtest-tracker`. Replace `https://speedtest.example.com/mcp` with your own endpoint.

{% hint style="info" %}
MCP clients change their configuration formats often. If an example doesn't work, check the client's own MCP documentation, linked in each section.
{% endhint %}

#### Claude Code

Add the server with the CLI:

```bash
claude mcp add --transport http speedtest-tracker https://speedtest.example.com/mcp \
  --header "Authorization: Bearer $SPEEDTEST_TRACKER_TOKEN"
```

Add `--scope user` to make it available in every project, or `--scope project` to save it to the project's `.mcp.json`.

To share the configuration with a team without sharing the token, add it to `.mcp.json` in the project root. Claude Code expands environment variables in this file:

```json
{
  "mcpServers": {
    "speedtest-tracker": {
      "type": "http",
      "url": "https://speedtest.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${SPEEDTEST_TRACKER_TOKEN}"
      }
    }
  }
}
```

Run `/mcp` inside Claude Code to check the connection.

Docs: [Claude Code MCP](https://docs.claude.com/en/docs/claude-code/mcp)

#### Claude Desktop

Claude Desktop's configuration file only runs local servers, so use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) to bridge to the remote server. This requires Node.js.

Open **Settings → Developer → Edit Config** and add:

```json
{
  "mcpServers": {
    "speedtest-tracker": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://speedtest.example.com/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer your-api-token"
      }
    }
  }
}
```

Restart Claude Desktop after saving.

{% hint style="info" %}
There's no space after `Authorization:` on purpose. Some clients split arguments on spaces, so the space is kept inside the `AUTH_HEADER` variable instead.
{% endhint %}

{% hint style="warning" %}
**Custom connectors** in Claude Desktop and Claude.ai (**Settings → Connectors**) aren't supported. They only authenticate with OAuth, and Speedtest Tracker uses API tokens. They also connect from Anthropic's servers, so your instance would need to be reachable from the internet.
{% endhint %}

Docs: [Connect to local MCP servers](https://modelcontextprotocol.io/docs/develop/connect-local-servers)

#### OpenCode

Add the server to `opencode.json` in your project, or to `~/.config/opencode/opencode.json` for every project:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "speedtest-tracker": {
      "type": "remote",
      "url": "https://speedtest.example.com/mcp",
      "enabled": true,
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:SPEEDTEST_TRACKER_TOKEN}"
      }
    }
  }
}
```

`"oauth": false` stops OpenCode from trying to start an OAuth sign-in, which Speedtest Tracker doesn't support.

Docs: [OpenCode MCP servers](https://opencode.ai/docs/mcp-servers/)

#### OpenAI Codex CLI

Add the server with the CLI:

```bash
codex mcp add speedtest-tracker \
  --url https://speedtest.example.com/mcp \
  --bearer-token-env-var SPEEDTEST_TRACKER_TOKEN
```

Or add it to `~/.codex/config.toml`:

```toml
[mcp_servers.speedtest-tracker]
url = "https://speedtest.example.com/mcp"
bearer_token_env_var = "SPEEDTEST_TRACKER_TOKEN"
```

Codex reads the token from the `SPEEDTEST_TRACKER_TOKEN` environment variable when it starts. Run `/mcp` inside Codex to check the connection.

Docs: [Codex MCP](https://developers.openai.com/codex/mcp)

#### Gemini CLI

Add the server with the CLI:

```bash
gemini mcp add --transport http speedtest-tracker https://speedtest.example.com/mcp \
  --header "Authorization: Bearer $SPEEDTEST_TRACKER_TOKEN"
```

Or add it to `~/.gemini/settings.json`, or `.gemini/settings.json` in your project. Gemini CLI expands environment variables in this file:

```json
{
  "mcpServers": {
    "speedtest-tracker": {
      "httpUrl": "https://speedtest.example.com/mcp",
      "headers": {
        "Authorization": "Bearer $SPEEDTEST_TRACKER_TOKEN"
      }
    }
  }
}
```

Run `/mcp` inside Gemini CLI to check the connection.

Docs: [Gemini CLI MCP servers](https://geminicli.com/docs/tools/mcp-server/)

#### Visual Studio Code (GitHub Copilot)

Add the server to `.vscode/mcp.json` in your workspace, or run **MCP: Open User Configuration** from the Command Palette to add it for every workspace. VS Code asks for the token the first time the server starts and stores it securely:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "speedtest-tracker-token",
      "description": "Speedtest Tracker API token",
      "password": true
    }
  ],
  "servers": {
    "speedtest-tracker": {
      "type": "http",
      "url": "https://speedtest.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:speedtest-tracker-token}"
      }
    }
  }
}
```

Select **Start** above the server in `mcp.json`, then use the tools from Copilot Chat in **Agent** mode.

Docs: [Use MCP servers in VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)

#### Cursor

Add the server to `~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "speedtest-tracker": {
      "url": "https://speedtest.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SPEEDTEST_TRACKER_TOKEN}"
      }
    }
  }
}
```

Check the connection in **Cursor Settings → MCP**.

Docs: [Cursor MCP](https://cursor.com/docs/context/mcp)

#### Windsurf

Open **Windsurf Settings → Cascade → MCP Servers → View raw config**, or edit `~/.codeium/windsurf/mcp_config.json`, and add:

```json
{
  "mcpServers": {
    "speedtest-tracker": {
      "serverUrl": "https://speedtest.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SPEEDTEST_TRACKER_TOKEN}"
      }
    }
  }
}
```

Docs: [Windsurf MCP](https://docs.windsurf.com/windsurf/cascade/mcp)

#### Zed

Open your Zed settings (`zed: open settings`) and add:

```json
{
  "context_servers": {
    "speedtest-tracker": {
      "url": "https://speedtest.example.com/mcp",
      "headers": {
        "Authorization": "Bearer your-api-token"
      }
    }
  }
}
```

Docs: [Zed MCP](https://zed.dev/docs/ai/mcp)

#### LM Studio

Open the **Program** tab in the right sidebar, select **Install → Edit mcp.json**, and add:

```json
{
  "mcpServers": {
    "speedtest-tracker": {
      "url": "https://speedtest.example.com/mcp",
      "headers": {
        "Authorization": "Bearer your-api-token"
      }
    }
  }
}
```

Docs: [LM Studio MCP](https://lmstudio.ai/docs/app/mcp)

#### Clients without remote server support

For any client that only runs local (stdio) MCP servers, use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) as a bridge. Configure the client to run:

```bash
npx -y mcp-remote https://speedtest.example.com/mcp --header "Authorization:${AUTH_HEADER}"
```

with the `AUTH_HEADER` environment variable set to `Bearer your-api-token`. See Claude Desktop for a full example.

If your instance is served over plain `http://` on a host other than `localhost`, also add `--allow-http`.

### Test the connection

You can check the endpoint and your token without an MCP client:

```bash
curl -X POST https://speedtest.example.com/mcp \
  -H "Authorization: Bearer $SPEEDTEST_TRACKER_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

A working setup returns a JSON-RPC response that lists the tools your token can use.

### Example prompts

* "What was my last successful speed test?"
* "What's my average download and upload speed for the past 30 days?"
* "List the speed tests from last week that failed my thresholds."
* "Were there any tests in December with a ping above 50 ms?"
* "Compare my scheduled test results this month with last month."

### Security and access

* **Abilities:** the token needs the **MCP: Read results** (`mcp:read`) ability. Tokens with only API abilities can't use the MCP server, and MCP tokens can't use the REST API unless they also have API abilities.
* **Allowed IP addresses:** if you've set `ALLOWED_IPS`, the MCP server only accepts requests from those addresses, the same as the rest of the app. Make sure the machine running your MCP client is included.
* **Rate limiting:** MCP requests count towards the same limit as the API, set with `API_RATE_LIMIT` (60 requests per minute by default). An agent that calls several tools in a row can use this up quickly.
* **Hosted models:** tool results are sent to whichever model your client uses. Leave `include_raw_data` off unless you need it, because the raw output contains IP addresses and other network details.
* **Revoking access:** delete the token in **Settings → API Tokens** to cut off a client immediately.

### Troubleshooting

| Response                                  | Cause                                                                                                                                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `401 Unauthorized`                        | The `Authorization` header is missing, or the token is wrong or has expired. Check there's a space between `Bearer` and the token.                                                               |
| `403 Forbidden`                           | The token doesn't have the **MCP: Read results** ability, or the client's IP address isn't in `ALLOWED_IPS`.                                                                                     |
| `429 Too Many Requests`                   | The API rate limit was reached. Wait a minute, or raise `API_RATE_LIMIT`.                                                                                                                        |
| `list-ookla-servers` is missing           | The token also needs the **API & MCP: List servers** ability.                                                                                                                                    |
| The client asks you to sign in with OAuth | Speedtest Tracker only supports API tokens. Turn off OAuth in the client if it has an option for it (for example `"oauth": false` in OpenCode), and make sure the `Authorization` header is set. |
| The client can't connect at all           | Check that the URL ends in `/mcp`, that the client can reach your instance (for example over your local network or VPN), and that a reverse proxy isn't stripping the `Authorization` header.    |
