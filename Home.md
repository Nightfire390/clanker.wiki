# Clanker

*See [Releases](https://github.com/Nightfire390/clanker/releases) for the latest version and release notes.*

**Clanker** is a bring-your-own-key terminal chat app and agent harness, written in **pure safe Rust**. It streams from OpenAI-compatible, OpenAI Responses, Anthropic and Gemini providers (with API keys or Rust-managed subscription OAuth), can ask Responses API providers to run hosted tools such as `x_search` on their own servers, runs a sandboxed **Luau** config that you can change while it runs, speaks MCP as a client and a server, and gives you a keyboard-first, **Neovim-style TUI**.

## Why Clanker

- **Pure safe Rust.** The binary is built with `#![forbid(unsafe_code)]`.
- **No code execution.** No shell, no `io`, no `os.execute`, no `load`/`loadstring`. The model can only call the tools your Lua config defines. The only processes Clanker starts are the MCP servers you list in your config.
- **Isolated credentials.** API keys come from environment variables or `secrets.toml`. Subscription OAuth tokens live only in the Rust core under `<data dir>/auth/` (`0700`/`0600` on Unix), are never visible to Lua or the model, and are hard-blocked from `h.api.fs`.
- **Hot-reloading Luau.** The chat loop, prompts, tools, commands, keys, themes and layout are ordinary Lua. Save a file and the running TUI reloads it; a broken config keeps the previous one running.
- **Neovim-style TUI.** Vim editing of the input, a Vim-style transcript cursor with yanking, splits, custom Lua panes and floats, themes, and durable scheduled reminders.

## Install

### Pre-built binaries

Download the archive for your platform from [GitHub Releases](https://github.com/Nightfire390/clanker/releases), compare its SHA-256 hash with `SHA256SUMS`, extract it, and put `clanker` (or `clanker.exe` on Windows) on your `PATH`.

| Platform | Archive |
|---|---|
| Linux x86-64 (GNU) | `clanker-x86_64-unknown-linux-gnu.tar.gz` |
| macOS Apple silicon | `clanker-aarch64-apple-darwin.tar.gz` |
| macOS Intel | `clanker-x86_64-apple-darwin.tar.gz` |
| Windows x86-64 (MSVC) | `clanker-x86_64-pc-windows-msvc.zip` |

### Build from source (or `cargo install`)

You need a stable Rust toolchain plus a C++ toolchain for the vendored Luau VM: GCC or Clang on Linux, Xcode Command Line Tools on macOS, or Visual Studio C++ Build Tools on Windows. No separate Lua or Luau install is needed.

```bash
git clone https://github.com/Nightfire390/clanker
cd clanker
cargo build --locked --release --bin clanker     # binary in target/release/
# or install straight into ~/.cargo/bin:
cargo install --path . --locked --bin clanker
```

### First chat

```bash
export OPENAI_API_KEY=your-key      # or ANTHROPIC_API_KEY / GEMINI_API_KEY
clanker
```

In PowerShell: `$env:OPENAI_API_KEY = "your-key"`, then `clanker`. Or sign in with a ChatGPT subscription: `clanker auth login chatgpt`, then `clanker -p chatgpt`. Type a message and press **Enter**. **F1** shows help, **Ctrl+P** opens the command palette, **Esc** interrupts a reply.

## Choose your path

| I want to… | Start here |
|---|---|
| **Just chat**: set up a key or subscription and talk | [Quickstart and Providers](Quickstart-and-Providers) |
| **Use the Vim and TUI power features**: modes, `:` commands, transcript cursor, splits, themes | [Vim and TUI Cheat Sheet](Vim-and-TUI-Cheat-Sheet) |
| **Write configs and agents**: Lua recipes for look and feel, lean web tools, MCP guards, schedules, notes, multi-provider setups | [Config Cookbook](Config-Cookbook) |
| **Understand the safety boundaries** | [Security Model](Security-Model) |
| **Fix a problem** | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

## Full reference in the repository

- [User manual](https://github.com/Nightfire390/clanker/blob/master/docs/MANUAL.md) (20 chapters)
- [Lua API reference](https://github.com/Nightfire390/clanker/blob/master/docs/API.md)
- [Luau type definitions](https://github.com/Nightfire390/clanker/blob/master/docs/clanker.d.luau)
- [MCP guide](https://github.com/Nightfire390/clanker/blob/master/docs/MCP.md)
- [Configuration guide](https://github.com/Nightfire390/clanker/blob/master/docs/CONFIG.md)
