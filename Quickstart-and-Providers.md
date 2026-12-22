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

## 5. Choosing the starting model: `default_model`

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
