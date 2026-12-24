# Vim and TUI Cheat Sheet

A one-page reference for Clanker's terminal UI. Commands are written `/name` in the standard editor and `:name` in Vim mode; `{cmd}` in UI text means whichever applies.

## The screen

| Part | Pane id | Shows |
|---|---|---|
| Status line | `header` | "clanker", the model, tools on/off, the conversation |
| Conversations | `chats` | one or more chat panes side by side (`/split`) |
| Input | `input` | the draft and attachment chips |
| Footer | `footer` | mode badge, key hints, notifications, spinner |

## Keys everywhere

| Key | Action |
|---|---|
| **F1** | help: every key and command |
| **Ctrl+P** | command palette |
| **F2** / **F3** / **F4** | model picker / saved conversations / theme picker |
| **Alt+Right** / **Alt+Left** | next / previous conversation pane |
| **F6** / **Shift+F6** | cycle keyboard focus forward / backward |
| **Ctrl+K** | transcript cursor |
| **Alt+Y** / **Alt+C** | copy the last reply / code block |
| **Ctrl+C** | close popup, clear draft, or interrupt; twice within 1.5 s quits |

## Standard editor (default)

| Key | Action |
|---|---|
| **Enter** | send (or run the `/command`) |
| **Alt+Enter**, **Shift+Enter**, **Ctrl+J** | new line |
| **/** | command menu with completion |
| `//text` | send a message that starts with `/` |
| **Esc** | interrupt the reply |
| **Ctrl+O** / **Ctrl+R** / **Ctrl+T** / **Ctrl+N** | model picker / conversations / tools on-off / new conversation |
| **Ctrl+Y** | paste the last yank |
| **Ctrl+D** | quit when the draft is empty |

## Vim mode

Turn it on with `/vim` (saved), `setup{ editor = "vim" }`, or `h.api.ui.set_option("editor.mode", "vim")`.

### Modes

| Mode | Keymap mode | Enter with | Badge |
|---|---|---|---|
| normal | `n` | start, **Esc** | `NORMAL` |
| insert | `i` | `i a I A o O s S c…` | `INSERT` |
| visual (char / line / block) | `v` | `v`, `V`, `<C-v>` | `VISUAL` / `V-LINE` / `V-BLOCK` |
| command line | `c` | `:` | `COMMAND` |
| search | — | `/`, `?` | `SEARCH` |
| transcript | `t` / `T` | **Ctrl+K** | `TRANSCRIPT` |

### The one thing to remember about Enter

- **Enter in insert mode** adds a new line.
- **Enter in normal mode** sends the draft (default mapping `n <CR>` → `submit`).
- **`:w`** (or `:write`) also sends the draft from the command line.

So the usual flow is: `i`, type, **Esc**, **Enter**.

### Motions and edits

| Keys | Do |
|---|---|
| `h j k l`, `w b e`, `W B E` | move; words and WORDs |
| `0 ^ $`, `gg G` | line start / first non-blank / end; first / last line |
| `f t F T` + char, `; ,` | find in line |
| `d c y` + motion, `dd cc yy` | delete, change, yank |
| `iw aw`, `i" a"`, `i( a(`, `ip ap` | text objects |
| `x X D C s S`, `p P`, `J ~ r` | small edits, put, join, case, replace |
| `u`, `<C-r>`, `.` | undo, redo, repeat |
| `"a`–`"z` | registers |
| `qa` … `q`, `@a`, `@@` | macros |
| `ma`, `` `a ``, `'a` | marks |
| `/`, `?`, `n`, `N` | search the draft |
| `k`/`j` on first/last line | input history |

### Leader (default `<Space>`) and scrolling

| Keys | Action |
|---|---|
| `<leader>m` / `<leader>r` / `<leader>t` | model / conversations / theme picker |
| `<leader>n` | new conversation |
| `<leader>T` | tools on/off |
| `<leader>a` / `<leader>x` | attachments picker / drop newest attachment |
| `<leader>?` | mappings of the current mode |
| `<leader>q` | quit |
| `gt` / `gT` | next / previous conversation pane |
| `<C-d>` / `<C-u>`, `<C-f>` / `<C-b>` | half page, page |
| `[[` / `]]` | top / bottom |
| `<C-w>w` / `<C-w>W` | focus next / previous pane |

A which-key popup lists pending sequences (disable with `which_key = false`).

### The `:` command line

- `:q`, `:q!`, `:qa`, `:quit`, `:qall` quit; `:w` sends the draft; anything else runs `/anything`.
- The `:` menu opens **on Tab only**, like Neovim: Tab completes, Tab / Shift+Tab cycle, Esc twice leaves the line, Enter runs it. `vim.cmdline_completion = "auto"` shows it while you type.
- In insert mode `/` is just a character.

## Built-in commands

| Command | Does |
|---|---|
| `/help` (`/?`, `/keys`) | keys and commands |
| `/palette` | command palette |
| `/new`, `/clear` | new conversation in this pane |
| `/split`, `/close` | open / close a conversation pane |
| `/resume [name\|id]` (`/load`, `/open`) | open a saved conversation |
| `/sessions` (`/history`) | saved conversations (Del deletes) |
| `/delete`, `/rename <name>`, `/retry` | manage conversations, resend last message |
| `/model [provider/model]` | switch model (picker without argument) |
| `/provider <name>` | switch to a provider's default model |
| `/prompt <name>`, `/system [text]` | named prompt / system prompt for this conversation |
| `/tools [on\|off\|list]` | model tools |
| `/theme [name]` | switch theme (live-preview picker) |
| `/layout [name]` | `default`, `zen`, or your own |
| `/focus <pane>`, `/toggle <pane>` | focus / show-hide a pane |
| `/attachments [clear]` | pending attachments |
| `/schedules` | pending schedules (Del cancels) |
| `/status` | config, data dir, model, key, tools, search, theme |
| `/vim [on\|off]` | toggle Vim editing |
| `/reload` | reload the config |
| `/quit` (`/exit`, `/q`) | quit |

## Transcript cursor and yanking

Works in **both** editors. Enter with **Ctrl+K**; leave with `i`, `a`, `q`, Enter, `<C-j>`, `<C-k>` or Esc.

| Keys | Do |
|---|---|
| `h j k l`, `w b e`, `0 ^ $`, `gg G`, `H M L` | move (by display row) |
| `{ }`, `]m [m`, `]c [c` | paragraphs; next/previous message; next/previous code block |
| `/` `?` `n` `N`, `*` `#` | search |
| `v V <C-v>`, `o` | visual selection, swap ends |
| `im am`, `ic ac`, `ip ap` | whole message, code block, paragraph |
| `y`, `yy`, `Y`, `yim`, `yic` | yank |
| `<leader>y` / `<leader>c` | copy the message / code block under the cursor (`yank_message`, `yank_code_block`) |
| `go` | view the attachment of the message under the cursor |

Yanks go to the Vim registers (`p` puts them into the draft) and, by default, to the system clipboard through OSC 52 (`clipboard = "none"` disables that). In tmux enable `set -g set-clipboard on`.

## Splits and layouts

- `/split` opens a second conversation beside the current one; `/close` closes the focused one; `gt`/`gT` or Alt+arrows move between them.
- `/layout zen` hides the header and footer; `/layout default` restores them.
- `/focus <pane>` and `/toggle <pane>` work with custom Lua panes (see [Config Cookbook](Config-Cookbook), recipe 4).

## Keymap modes

`h.api.keymap.set(modes, lhs, rhs, opts)` uses these modes:

| Mode | Long name | Applies to |
|---|---|---|
| `e` | `standard` | standard editor |
| `n` | `normal` | Vim normal |
| `i` | `insert` | Vim insert |
| `v` (`x`) | `visual` | Vim visual modes |
| `c` | `cmdline` | the `:` line |
| `t` | `transcript` | transcript cursor |
| `T` | `transcript_visual` | transcript visual |
| `p` | `pane` | every focused custom pane |
| `"pane:<mode>"` | | one custom pane (its `mode`, default its id) |
| `*` | | every mode except `pane:<mode>` |

```lua
local map = h.api.keymap.set
map("n", "<Tab>", "toggle_focus")
map("t", "<Tab>", "toggle_focus")
map("i", "jk", "<Esc>", { desc = "normal mode" })
map("pane:tracker", "x", function() end)
map("p", "<C-w>q", "close_float")
```

## Themes

Built-in themes: `default`, `tokyonight`, `catppuccin-mocha`, `gruvbox`, `nord`, `light`. Switch with `/theme`, `setup{ theme = "nord" }`, or `h.api.ui.set_theme`.

Roles for Vim and transcript feedback:

| Role | Used for |
|---|---|
| `mode_normal` | the NORMAL badge |
| `mode_insert` | the INSERT badge |
| `mode_visual` | the VISUAL badges |
| `mode_command` | the COMMAND badge |
| `mode_transcript` | the TRANSCRIPT badge and transcript-focus border |
| `selection_fg`, `selection_bg` | visual selections and selected picker items |
| `cursor_line` | the transcript cursor's row |
| `search_match` | search matches |
| `popup_bg` | menus, pickers, the which-key popup, the `:` completion menu, floats |
| `server_tool` | hosted server-side tool calls (`◆ server · web_search … · completed`), separate from local tool calls (`tool` role) |

```lua
h.api.ui.theme("my-vim", {
  extends = "tokyonight",
  mode_normal = "#7aa2f7", mode_insert = "#9ece6a",
  mode_visual = "#bb9af7", mode_command = "#e0af68",
  mode_transcript = "#7dcfff",
  cursor_line = "#292e42", search_match = "#3d59a1",
})
h.api.ui.set_theme("my-vim")
```

## Welcome screen and UI text

The empty screen has a **paragraph** (`ui.welcome`, a harness setting) and a **help line** under it (`text.welcome`), plus key hints (`text.hints`).

```lua
h.api.config.set{ ui = { welcome = "My own description." } }   -- "" hides the paragraph
h.api.ui.set_option("text.welcome", "Type {cmd}help for commands.")  -- or false to hide
h.api.ui.set_option("text.hints", false)                              -- hide key hints
h.api.ui.set_option("text.placeholder", { normal = "i to type", insert = "Message" })
h.api.ui.set_option("text.badges", { normal = "NORM", insert = "INS", recording = "REC @{reg}" })
```

`text.badges` keys: `normal`, `insert`, `visual`, `v_line`, `v_block`, `command`, `search`, `transcript`, `t_visual`, `t_v_line`, `t_v_block`, `recording`, `pane`. With the defaults you can pass them as `setup{ text = { welcome = "...", badges = {...} } }`.

Hosted server-side tool calls (added in v1.1) are drawn with `text.server_tool` (default `"◆ {label} · {name}{args} · {status}"`, or `false` to hide) and `text.server_tool_label` (default `"server"`); see [Quickstart and Providers](Quickstart-and-Providers).

Other look options: `border` (`rounded`, `plain`, `double`, `thick`, `ascii`, `none`), `glyphs` (`unicode`/`ascii`), `leader`, `timeoutlen`, `vim.start_mode`.
