# Privacy And Security

WhereMyTokens is local-first. There is no cloud sync and no telemetry.

## Data Sources

| Source | Purpose | Network |
|--------|---------|---------|
| `~/.claude/sessions/*.json` | Claude session metadata such as pid, cwd, and model. | No |
| `~/.claude/projects/**/*.jsonl` | Claude token counts, costs, context, and activity summaries. | No |
| Claude Code `statusLine` stdin | Official 5h/7d quota fields and optional locally reported model-scoped limits. | No |
| `~/.claude/.credentials.json` | Existing Claude Code access token, rate-limit tier, and subscription type when a fresh statusLine quota is unavailable. The refresh-token property is ignored. | The access token is sent only to the fixed HTTPS host `api.anthropic.com`; one check may occur on launch, then at most once per 15 minutes during that run |
| `~/.codex/sessions/**/*.jsonl` | Recent Codex tokens, cached input, models, rate-limit events, and tool activity. | No |
| `~/.codex/archived_sessions/**/*.jsonl` | Archived Codex logs included in all-time totals. | No |
| `~/.codex/session-cleanup-archive/**/*.jsonl` | Codex cleanup archives included in all-time totals. | No |
| `~/.codex/auth.json` | ChatGPT/Codex OAuth material for live usage snapshots and reset-credit availability checks. | Direct to OpenAI/ChatGPT when Codex is enabled |
| `~/.codex/config.toml` | Codex ChatGPT base URL setting. Custom/non-OpenAI hosts are detected locally and not used for token-bearing requests. | No |
| `~/.codex/.codex-global-state.json` | Codex account metadata such as service tier for header labels. Read only when Codex is enabled. | No |
| Signed-in Antigravity `agy` CLI on Windows | Shared quota groups and reset times from `agy -p "/usage" --output-format json`. | The CLI manages its own authentication and network activity; WhereMyTokens makes no direct cloud request for Antigravity. |
| Antigravity language server on `127.0.0.1` | Local cascade sessions, shared quota groups or legacy model quotas, reset times, and token metadata. | Loopback only |
| `%APPDATA%\WhereMyTokens` | App settings, local caches, ledgers, notification history, bridge state, and auth-bound Codex reset-credit cache. | No |
| Taskbar mini helper stdin | Optional summarized quota snapshot containing two physical Display Lines derived from normalized `5h` and `7d` Quota Period Groups, hidden-target counts, per-block source/status tone for target-prefix coloring, plus current light/dark display theme fallback. | No |
| `%LOCALAPPDATA%\WhereMyTokens\TaskbarHelper\layout.json` | Optional taskbar-relative helper position. | No |

## Credential Handling

WhereMyTokens does not ask you to paste API keys and does not keep a separate credential backup. The Claude Desktop compatibility fallback loads the existing Claude Code credential file and extracts the access token, rate-limit tier, and subscription type. It ignores the refresh-token property, never refreshes credentials, and never writes the Claude credential file. Codex live usage features also read the official local Codex credential file.

## Provider Controls

Disabled providers are not scanned locally and do not make live usage requests.

Claude quota monitoring prefers the local statusLine snapshot and makes no network request while that snapshot is fresh. Otherwise, its Desktop compatibility request sends only the current access token to the fixed HTTPS host `api.anthropic.com`, with an 8-second timeout, 128 KiB response cap, and bounded 429/schema backoff. One request may occur on app launch; during the same run, successful requests are separated by at least 15 minutes and a rejected access token is not retried unless it changes. The path never refreshes or writes credentials, follows no redirects, and sends no session logs, transcript paths, or raw statusLine payload. Cached compatibility quota carries only a one-way token marker so it is discarded after login changes, and expires at the earlier of its reported reset and a 30-minute cap. On upgrade, a readable legacy bridge file is minimized atomically and an invalid legacy file is removed. Codex live usage and reset-credit checks use HTTPS-only requests with timeout, response-size cap, cache, and separate backoff. Codex custom `chatgpt_base_url` proxies are not monitored, and WhereMyTokens does not send Codex auth tokens to non-OpenAI hosts. Codex reset-credit cache stores only availability counts, expiry timestamps, fetch status, source labels, a hashed auth marker, and the auth file modified time so it is discarded after login changes. Antigravity quota prefers the signed-in official `agy -p "/usage" --output-format json` command on Windows; loopback local RPC remains the fallback and the source for sessions and token metadata. The CLI manages its own authentication and network activity. WhereMyTokens invokes fixed arguments without a shell and uses absolute executable paths, checking the known install directories before `PATH`. Each CLI run has a 25-second timeout and a 512 KiB output cap, but a refresh waits for it only within the regular scan budget of at most 8 seconds; a slower run finishes in the background for the next refresh. Only normalized quota fields are retained, in a 60-second in-process cache. Failed attempts back off from 15 seconds up to 5 minutes. Manual refresh bypasses the cache TTL and that backoff but respects the 15-second minimum interval between attempts. Raw CLI output and errors are not logged. WhereMyTokens does not directly read Google OAuth credentials, refresh tokens, cloud usage endpoints, credits, or offline `state.vscdb` data.

The optional Windows taskbar mini helper receives only summarized quota display data, hidden-target counts, per-block source/status tone for target-prefix coloring, and the current light/dark display theme fallback from the Electron main process. It samples the visible taskbar background under itself to choose readable text contrast. It does not read provider credentials, provider logs, local provider files, or call provider APIs. It may save its taskbar-relative position locally so the display can be dragged away from other taskbar content. In this version it supports only normalized `5h` and `7d` quota periods, but either period may occupy both physical lines when it is the only represented period.

To disable the Claude Code bridge, open **Settings -> Claude Code Integration -> Disable**. The app removes only the WhereMyTokens-owned `statusLine` entry and leaves other custom `statusLine` settings intact.
