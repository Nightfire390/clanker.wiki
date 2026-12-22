# Troubleshooting and FAQ

## First checks

```bash
clanker --check-config                    # load the default config, print errors with file:line
clanker --check-config --config my.lua    # check another config; exit code 2 on errors
clanker auth status                       # OAuth sign-in state and expiry, never tokens
```

`/status` (`:status` in Vim mode) shows the config file, data directory, model, whether a key is set, tools and search. The log is `<data dir>/logs/harness.log`. `--check-config` uses a throwaway data directory, so it never touches your conversations.

## ChatGPT sign-in fails with `400 invalid_grant`

Sign in with ChatGPT requires an eligible **paid** plan (Go, Plus, Pro or Business). A **Free** ChatGPT account cannot use it and the token exchange fails with `400 invalid_grant`. Use an API key, or a paid plan, instead. Then check `clanker auth status`.

## Grok returns HTTP 426: "Grok CLI version is outdated"

The unofficial Grok sign-in talks to `cli-chat-proxy.grok.com` using the public Grok CLI OAuth client. xAI can raise a minimum client-version gate, and requests without an accepted `x-grok-client-version` header are then rejected with HTTP 426. Clanker does not send that header by default (checked in 1.1.0). Provider `headers` are added to requests, so you can supply a currently accepted version yourself:

```lua
require("clanker.defaults").setup()

h.api.config.set{
  providers = {
    grok = {
      kind = "openai-responses",
      auth = "grok-oauth",
      unofficial = true,
      default_model = "grok-4.7",
      models = { "grok-4.7" },
      headers = { ["x-grok-client-version"] = "1.0.13" },  -- use the version xAI currently accepts
    },
  },
}
```

The error message names the minimum version. Because this integration is unofficial, xAI may change the requirement again.

## Why do I need `--unofficial` for Grok?

Grok subscription OAuth is unofficial and experimental: xAI has no public third-party OAuth program, and Clanker reuses the Grok CLI client. The flag makes that an explicit choice. You need **both**:

- `clanker auth login grok --unofficial` to sign in;
- `unofficial = true` in the Lua provider table, or requests fail with a message telling you to set it.

Without the flag, login stops and prints the command to re-run.

## Signing in over SSH or on a remote machine

ChatGPT sign-in listens on a loopback port and expects the browser redirect to reach it. On a remote host, fix the port and forward it from your laptop:

```bash
# on the remote host
clanker auth login chatgpt --port 1455

# on your laptop, in another terminal
ssh -L 1455:127.0.0.1:1455 user@remote-host
```

Then open the printed URL in the laptop's browser. Grok uses a device code, so you only open the printed URL and enter the code on any device.

## My config edits don't hot-reload

The file watcher only starts when Clanker loaded a config **file** at startup. If `init.lua` did not exist when you started Clanker, it runs the built-in defaults and does not watch the directory. Create the file with `clanker --init` (or point `--config` at it) and **restart** Clanker.

If hot-reload is active but an edit seems ignored, the new config probably has an error: Clanker shows it with file and line and keeps the previous config running. `/reload` (or `:reload`) reloads by hand. A reload builds a fresh Lua VM, so values kept in Lua variables are lost; keep state in `h.api.state`.

## `default_model` vs `default_provider`

There is no `default_provider` setting. Use `default_model` with a spec:

```lua
h.api.config.set{ default_model = "grok/grok-4.7" }   -- provider and model
-- or "chatgpt" for that provider's default model
```

If Clanker keeps starting with another model, a saved `/model` choice is winning: the last choice is stored in `<data dir>/state/clanker.model.json`. Pick the model again with `/model`, start once with `-m provider/model`, or delete that file.

## What happens to a schedule if I close Clanker and start a new chat?

- **While Clanker is closed** nothing fires; there is no background daemon.
- Schedules are saved in `<data dir>/schedules.json` and belong to the **conversation that created them**.
- **On the next start**, a one-shot schedule whose time passed fires right away as late (`late_ms` is recorded). A recurring schedule moves to its next time; **missed repetitions are skipped, not replayed**.
- The built-in `remind` handler **wakes the original conversation in the background**, not your new chat. It opens that run, sends `[scheduled reminder] ...`, lets the model reply there, and shows a `⏰ ...` notification in the TUI without switching your active pane.
- Open the original conversation with `/resume` or `/sessions` to read the reply. `/schedules` lists pending schedules; Del cancels one.
- A schedule whose handler is no longer registered is an *orphan*: kept, logged once, and fired when a config registers the handler again.
- One process should own a data directory: two Clanker processes on the same data directory may both fire a schedule.

## Grok or ChatGPT never shows a `◆ server · ...` line

- `server_tools` only **offers** the hosted tools; the line appears only on turns where the model actually runs one. Ask something that needs fresh information.
- The provider must use the Responses API (`openai-responses`, ChatGPT or Grok sign-in). `server_tools` on other provider kinds is a config error.
- Check that the lines are not hidden: `text.server_tool = false`, or a `server_tool_call` hook returning `{ hidden = true }`.
- `/tools off` does not affect hosted tools; it only turns off local tools. To stop hosted tools, remove them from `server_tools`.
- If a local tool with the same name seems unused on that provider (for example your SearXNG `web_search`), that is expected: the hosted tool takes precedence and the local one is left out of requests to that provider.

See [Quickstart and Providers](Quickstart-and-Providers).

## Windows: where is my config?

| What | Windows path |
|---|---|
| Config | `%APPDATA%\clanker\config\init.lua` (Lua modules in `%APPDATA%\clanker\config\lua\`) |
| Secrets | `%APPDATA%\clanker\config\secrets.toml` |
| Data | `%APPDATA%\clanker\data\` |
| OAuth tokens | `%APPDATA%\clanker\data\auth\` |

In PowerShell, `echo $env:APPDATA` shows the folder. `clanker --init` creates the starter `init.lua` in the right place. Check it with:

```powershell
clanker --check-config
clanker --check-config --config C:\path\to\my.lua
```

The Lua config is the same on Windows, macOS and Linux.

## Other common problems

- **`fetch_url` says "blocked".** The address is private, loopback or a local name. Allow a network with `http.allow_cidrs` and use the IP address. See [Security Model](Security-Model).
- **`web_search` is missing.** No backend is set (`BRAVE_API_KEY`, `TAVILY_API_KEY` or `SEARXNG_URL`), or `setup{ search = false }`.
- **"no API key".** The provider's `api_key_env` variable is not set in the environment or in `secrets.toml`.
- **`clanker init` fails.** Use `clanker --init`; there is no `init` subcommand.
- **The screen looks broken.** Use `border = "ascii"` and `glyphs = "ascii"`, `NO_COLOR=1` for monochrome, `--no-mouse` for native selection.

More: [manual chapter 19](https://github.com/Nightfire390/clanker/blob/master/docs/manual/19-troubleshooting.md).
