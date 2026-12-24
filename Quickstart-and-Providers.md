# Quickstart and Providers

Get a model answering in about two minutes, then pick where your credentials come from: an API key, a ChatGPT subscription, an opt-in Grok subscription, or a local server.

## 1. Where your config and data live

| Platform | Config (`init.lua`) | Data (runs, state, schedules, OAuth) |
|---|---|---|
| Linux | `~/.config/clanker/init.lua` (or `$XDG_CONFIG_HOME/clanker/init.lua`) | `~/.local/share/clanker/` (or `$XDG_DATA_HOME/clanker/`) |
| macOS | `~/Library/Application Support/clanker/init.lua` | `~/Library/Application Support/clanker/` |
| Windows | `%APPDATA%\clanker\config\init.lua` | `%APPDATA%\clanker\data\` |

- **Your Lua modules**: `require("name")` loads `<config dir>/lua/name.lua` or `<config dir>/name.lua` (`.luau` works too).
- **API keys**: environment variables first, then `<config dir>/secrets.toml` with flat `NAME = "value"` lines.
- **OAuth tokens**: `<data dir>/auth/<provider>.json` (Rust-only; see [Security Model](Security-Model)).
- **Log**: `<data dir>/logs/harness.log`.

Overrides:

```bash
clanker --init                          # write the starter init.lua into the config dir (never overwrites)
clanker --config ./my-config.lua        # use another config file (-c)
clanker --data-dir ./my-data            # use another data directory
clanker --check-config                  # load the config, report errors with file:line, exit
```

Note: the command is `clanker --init` (a flag). There is no `clanker init` subcommand.

Create the config **before** starting Clanker if you want edits to hot-reload: the file watcher only starts when `init.lua` exists at startup (see [Troubleshooting](Troubleshooting-and-FAQ)).

## 2. API-key providers

The built-in config defines `openai`, `anthropic`, `gemini` and `chatgpt`. With no config, Clanker starts with the first of `openai`, `anthropic`, `gemini` whose key is set, else `chatgpt` if you are signed in, else `openai`.

| Provider | Key variable | Built-in models |
|---|---|---|
| `openai` | `OPENAI_API_KEY` | `gpt-4o-mini`, `gpt-4o`, `gpt-4.1`, `gpt-4.1-mini` |
| `anthropic` | `ANTHROPIC_API_KEY` | `claude-sonnet-4-5`, `claude-opus-4-1`, `claude-3-5-haiku-latest` |
| `gemini` | `GEMINI_API_KEY` | `gemini-2.5-flash`, `gemini-2.5-pro` |

```bash
export OPENAI_API_KEY=your-key
clanker
clanker -m openai/gpt-4o          # start with a specific provider/model
```

Put keys in `secrets.toml` instead of the environment if you prefer:

```toml
OPENAI_API_KEY = "your-key"
GEMINI_API_KEY = "your-key"
```

### Local and third-party OpenAI-compatible servers

Ollama, vLLM, llama.cpp, LM Studio, OpenRouter, Groq and the xAI API all speak the OpenAI chat-completions protocol. The quickest way, for the built-in `openai` provider:

```bash
export OPENAI_BASE_URL=http://localhost:11434/v1 OPENAI_API_KEY=unused MODEL=llama3.1
clanker
```

To keep several side by side, define them in `init.lua`:

```lua
require("clanker.defaults").setup()

h.api.config.set{
  providers = {
    ollama = { kind = "openai", base_url = "http://localhost:11434/v1",
               api_key_env = "OLLAMA_KEY", models = { "llama3.1", "qwen2.5" },
               stream_usage = false },          -- some local servers reject stream_options
    lmstudio = { kind = "openai", base_url = "http://localhost:1234/v1",
                 models = { "local-model" } },
    vllm   = { kind = "openai", base_url = "http://localhost:8000/v1",
               models = { "Qwen/Qwen2.5-7B-Instruct" } },
    openrouter = { kind = "openai", base_url = "https://openrouter.ai/api/v1",
                   api_key_env = "OPENROUTER_API_KEY",
                   models = { "anthropic/claude-sonnet-4.5" } },
  },
  default_model = "ollama/llama3.1",
}
```

Local servers usually ignore the key, but the built-in `openai` provider still looks for `OPENAI_API_KEY`; set it to any non-empty value. Model endpoints on your own machine are reached by the Rust provider client directly, not by Lua's HTTP guard.

Provider kinds: `openai` (aliases `openai-compatible`, ...), `openai-responses` (aliases `responses`, `openai_responses`), `anthropic` (`claude`), `gemini` (`google`).

## 3. ChatGPT subscription (official OAuth)

OpenAI's *Sign in with ChatGPT* program lets local apps use your **ChatGPT Go, Plus, Pro or Business** plan. A **paid plan is required**: signing in with a Free account fails with `400 invalid_grant`.

```bash
clanker auth login chatgpt      # prints a URL to open in your browser; never spawns a browser
clanker auth status             # shows sign-in state, never tokens
clanker -p chatgpt              # start with the built-in chatgpt provider
clanker auth logout chatgpt     # revoke and delete the local credentials
```

The built-in `chatgpt` provider uses `kind = "openai-responses"`, `auth = "chatgpt"`, and offers `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.3-codex`. Inside the TUI, `/provider chatgpt` (or `:provider chatgpt` in Vim mode) switches to it. If you define it yourself:

```lua
require("clanker.defaults").setup()

h.api.config.set{
  providers = {
    chatgpt = {
      kind = "openai-responses",
      auth = "chatgpt",
      default_model = "gpt-5.4",
      models = { "gpt-5.4", "gpt-5.4-mini", "gpt-5.3-codex" },
    },
  },
}
```

- Requests are host-pinned to `https://api.openai.com/v1/responses`; a `base_url` override is rejected.
- Access tokens refresh automatically before they expire.
- On a remote machine over SSH, see [Troubleshooting](Troubleshooting-and-FAQ) for port forwarding.

## 4. Grok subscription (unofficial, opt-in OAuth)

xAI has no public third-party OAuth program, so Clanker's Grok sign-in is **unofficial and experimental**: it reuses the public Grok CLI OAuth client and can break if xAI changes its rules. Because of that, it needs an explicit opt-in in **two** places.

1. Sign in with the flag:

   ```bash
   clanker auth login grok --unofficial
   ```

2. Add a provider in `init.lua` with `unofficial = true` (Grok is **not** in the built-in defaults):

   ```lua
   require("clanker.defaults").setup()

   h.api.config.set{
     providers = {
       grok = {
         kind = "openai-responses",
         auth = "grok-oauth",
         unofficial = true,
         default_model = "grok-4.7",
         models = { "grok-4.7", "grok-4" },
       },
     },
     default_model = "grok/grok-4.7",
   }
   ```

   Then run `clanker -p grok`, or switch with `/model grok/grok-4.7`. Model names are passed through to xAI, so list whatever models your account can use.

- Requests are host-pinned to `https://cli-chat-proxy.grok.com/v1/responses`; a `base_url` override is rejected.
- If xAI answers **HTTP 426** ("Grok CLI version is outdated"), see [Troubleshooting](Troubleshooting-and-FAQ).
- Free Grok accounts have had a limited allowance (on the order of 500K tokens per 24 hours); xAI sets and changes these limits, and Clanker does not control them.

## 5. Hosted server tools (`server_tools`, added in v1.1)

Providers that use the Responses API (`kind = "openai-responses"`, including ChatGPT and Grok sign-in) can ask the provider to run **hosted tools on its own servers**. List them in `server_tools`:

```lua
require("clanker.defaults").setup()

h.api.config.set{
  providers = {
    grok = {
      kind = "openai-responses",
      auth = "grok-oauth",
      unofficial = true,
      default_model = "grok-4.7",
      models = { "grok-4.7", "grok-4" },
      server_tools = { "x_search", "web_search" },
    },
    -- The built-in ChatGPT provider can use web_search too:
    chatgpt = { server_tools = { "web_search" } },
  },
}
```

- **What gets sent.** Every request to that provider includes one hosted descriptor per entry (for example `{ "type": "x_search" }`), after your local tools. `x_search` (real-time X/Twitter search) is xAI/Grok only; `web_search` works on Grok and on OpenAI / ChatGPT Responses. Whether a hosted tool is available depends on the provider, model and plan.
- **Nothing runs locally.** The provider tells the model the tools exist, runs them on its servers when the model asks, and streams back the final answer. You do not write a Lua tool for them. Listing a tool only offers it; it runs only when the model decides to use it.
- **Name collisions.** If a local Lua/MCP tool has the same name as a hosted tool (for example the built-in `web_search`), the hosted tool wins for that provider: the local one is left out of the request, because xAI rejects duplicate tool definitions. Other local tools are sent as usual. `/tools list` shows your local tools.
- **Tools off.** `/tools off`, `--no-tools` and `model.request{ tools = false }` only turn off **local** tools; hosted tools are still sent. To stop using them, remove them from `server_tools`. Lists replace on merge, so `server_tools = { "x_search" }` keeps only `x_search`.
- **Config errors.** Entries are trimmed and duplicates dropped. A blank entry, or `server_tools` on a provider that does not use the Responses API (`openai`, `anthropic`, `gemini`), is a config error.

### Seeing and customising server-side tool calls

When the provider actually runs a hosted tool, the transcript shows it live, separate from local tool calls (`⚙ name(...)`):

```text
  ◆ server · web_search (rust news) · completed
  ◆ server · x_keyword_search ({"query":"rust"}) · in_progress
```

A running call is italic with `in_progress` and updates in place when it finishes; `failed` or `interrupted` calls use the `error` colour. The lines use the `server_tool` theme role, and `glyphs = "ascii"` turns ◆ into `*`. These calls are display only: they never run a local tool and are never sent back to the model as local tool calls.

| Knob | Default | Does |
|---|---|---|
| `theme.server_tool` | light blue (orange in the built-in dark themes) | colour of these lines; themes that omit it keep the default |
| `text.server_tool` | `"◆ {label} · {name}{args} · {status}"` | line template, or `false` to hide these lines |
| `text.server_tool_label` | `"server"` | the `{label}` text |
| `server_tool_call` hook | — | rewrite or hide individual calls |

Template placeholders: `{icon}` (◆), `{label}`, `{name}`, `{args}` (` (summary)` when the stream reported a query or input, otherwise empty), `{summary}`, `{status}` and `{kind}` (the raw item type, e.g. `custom_tool_call`).

The `server_tool_call` hook receives `{id, name, kind, summary, status, phase, run?}` when a hosted tool starts, reports its input or finishes (`phase` is `start`, `update` or `done`). Return a string or `{ display = "..." }` to replace the line, or `{ hidden = true }` to hide that call. It cannot cancel anything, because the provider already ran the tool.

```lua
h.api.ui.theme("mine", { extends = "tokyonight", server_tool = "#7dcfff" })
h.api.ui.set_theme("mine")
h.api.ui.set_option("text.server_tool_label", "hosted")
h.api.ui.set_option("text.server_tool", "[{label}] {name}{args} · {status}")

h.api.hook.on("server_tool_call", function(ev)
  if ev.name == "x_keyword_search" then
    return { display = "searched X" .. (ev.summary ~= "" and (": " .. ev.summary) or "") }
  end
end)
```

A full recipe is in the [Config Cookbook](Config-Cookbook) (recipe 7). `h.api.model.request` also returns the hosted calls of a response in `server_tool_calls`.

## 6. Choosing the starting model: `default_model`

`default_model` is a **model spec**:

| Spec | Means |
|---|---|
| `"provider/model"` | that provider and model, e.g. `"grok/grok-4.7"` |
| `"provider"` | that provider's `default_model` |
| `"model"` | the first provider that lists this model |

The starting model is chosen in this order: `-p`/`-m` on the command line, your last `/model` choice, the resumed conversation's model, then the default provider (first of `openai`, `anthropic`, `gemini` with a key, else signed-in `chatgpt`, else `openai`). There is no `default_provider` setting; write `"provider"` or `"provider/model"` in `default_model`.

A saved `/model` choice wins over `default_model` on later starts. Use `-m provider/model` once, or delete `<data dir>/state/clanker.model.json`, to go back to the configured default.

## Next

- [Vim and TUI Cheat Sheet](Vim-and-TUI-Cheat-Sheet)
- [Config Cookbook](Config-Cookbook)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
