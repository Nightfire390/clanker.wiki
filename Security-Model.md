# Security Model

Clanker is built so that **a model can only do what your config lets it do**, and a config can only do what `h.api` offers. This page explains those boundaries in plain English.

## Pure safe Rust

The binary is compiled with `#![forbid(unsafe_code)]`. There is no hand-written unsafe Rust anywhere in Clanker's own code.

## No shell, no code execution

- Lua (Luau) runs sandboxed. There is **no `io` library, no `os.execute`, no `load` / `loadstring`**, no native modules, and no way to load new Lua code at runtime.
- Clanker never runs a shell. The **only** processes it starts are the MCP servers **you** list in your config, started with exactly the command you wrote.
- The model cannot define tools, attach MCP servers, change settings, or read secrets. It can only call tools in the registry, with validated arguments, through `pre_tool_call` hooks.
- `clanker auth login` prints the sign-in URL or device code; it never spawns a browser.
- Clipboard copies use the terminal's OSC 52 escape, never a clipboard program.

What the model *can* reach is exactly: the tools you define, the `harness_*` system tools you leave on (scoped to its own conversation), and the MCP tools you expose.

## Rust-only OAuth and secrets isolation

| Secret | Where it lives | Who can read it |
|---|---|---|
| API keys | environment variables, or `<config dir>/secrets.toml` | the Rust provider client; Lua via `h.api.secret.get` for tools you write |
| Subscription OAuth tokens | `<data dir>/auth/<provider>.json` | **Rust only** |

OAuth credentials get stricter treatment than API keys:

- **Storage:** `<data dir>/auth/` is a `0700` directory with `0600` files on Unix (on Windows, your user profile's `%APPDATA%` permissions apply). Files are written atomically (temporary file created `0600`, `fsync`, `rename`).
- **Memory:** token buffers are zeroized on drop.
- **No Lua or model exposure:** `h.api.secret.get` and `h.api.config.get` cannot read OAuth tokens. Lua only sees non-secret metadata through `h.api.auth.status(provider)` and `h.api.auth.list()`: `signed_in`, `account_email`, `expires_at`, `has_refresh_token`, `scopes`, `unofficial`.
- **Hard-blocked from `h.api.fs`:** `<data dir>/auth/` and `<config dir>/secrets.toml` are always refused, even if a config allows `~`, the config dir or the data dir as a root, and even through `..` or symlinks. They are also hidden from `fs.list`, `fs.glob` and `fs.search`.
- **Redaction:** access, refresh and ID tokens are scrubbed (`***`) from provider errors, run JSONL logs and `--json` output. Inline `api_key` and `headers` values show as `***` in `h.api.config.get`.
- Secrets are never written to run files or state, and `harness_state_get` hides secret-looking names (`token`, `password`, `api_key`, `auth`, ...).

## Host-pinned OAuth over HTTPS

- OAuth bearer tokens are only sent over HTTPS to their pinned hosts: `api.openai.com` / `auth.openai.com` for ChatGPT, and `cli-chat-proxy.grok.com` / `auth.x.ai` for Grok.
- The OAuth HTTP client does **not** follow redirects.
- A Lua `base_url` override on a provider with `auth = "chatgpt"` or `auth = "grok-oauth"` is rejected, so a config cannot redirect a subscription token to another server.
- Grok additionally requires the explicit opt-in `unofficial = true`.

## The SSRF-blocking HTTP guard

`h.api.http` is the only network client Lua has (the built-in `fetch_url` and `web_search` use it). Every request goes through:

- **http and https only**; URLs with credentials (`user:pass@`) are refused.
- **Public addresses only:** loopback, private (`10/8`, `172.16/12`, `192.168/16`), link-local (including the `169.254.169.254` cloud metadata address), CGNAT, multicast, reserved ranges and their IPv6 equivalents are refused.
- **Local names refused:** `localhost`, `*.localhost`, `*.local`, `*.internal`, `*.home.arpa` and single-label names are always refused, even with `allow_cidrs`.
- **DNS checked and pinned:** every address a name resolves to must be allowed, and the connection goes to those vetted addresses (no DNS rebinding). Proxies are disabled.
- **Redirects** (at most 5) are followed by Clanker, and each hop is checked again.
- **Caps:** `http.timeout_secs` (15), `http.max_bytes` (2,000,000 bytes read), `http.max_chars` (20,000 characters of page text).

To reach a local service such as SearXNG, opt in by **IP address**:

```lua
h.api.config.set{ http = { allow_cidrs = { "127.0.0.1/32" } } }
-- then use http://127.0.0.1:8080, not http://localhost:8080
```

MCP HTTP servers are reached at the URL the config author wrote, because only the config can attach them.

## Hosted server-side tools

`server_tools` on a Responses API provider (for example `{ "x_search", "web_search" }`) asks the **provider** to run those tools on **its own servers**. Clanker never executes anything locally for them: there is no local tool, no shell and no file access behind a hosted call. The transcript line (`◆ server · ...`) is display only, recorded as a `server_tool.call` event. These calls never appear in `tool_calls` and are never sent back to the model as local function calls on later turns. The `server_tool_call` hook can only change how a call is displayed; it cannot cancel one, because the provider already ran it.

Hosted searches happen under your provider account, so the provider sees the queries and results. Turn them off by removing them from `server_tools`; `/tools off` and `--no-tools` only disable local tools.

## Files are opt-in

`h.api.fs` raises until the config calls `h.api.fs.allow{ roots = {...} }`. Access is read-only unless `write = true`. Every path is canonicalised and must be inside a root. No shipped tool reads or writes files; the model gets file access only through tools you write (see [Config Cookbook](Config-Cookbook), recipe 5).

## Runaway Lua

A memory cap (`lua.memory_mb`, default 64) and a time slice (`lua.timeout_ms`, default 10,000 ms without yielding) stop runaway configs.

## Telemetry

Clanker has **no telemetry, analytics or update checks**. It makes outbound requests only to:

- the model provider endpoints you configured (or signed in to), sending your messages, system prompt, tool definitions and tool results;
- web pages and search backends that a tool call requests (`fetch_url`, `web_fetch`, `web_search`), sending the URL or query;
- MCP servers your config attaches;
- the OAuth endpoints during `clanker auth login`, token refresh and `clanker auth logout`.

Provider requests carry the usual protocol headers (for example `Authorization` or `x-api-key`, `anthropic-version` for Anthropic) plus any `headers` you set in the provider table.

## See also

- [Security chapter of the manual](https://github.com/Nightfire390/clanker/blob/master/docs/manual/16-files-http-security.md)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
