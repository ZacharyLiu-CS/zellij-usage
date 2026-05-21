---
name: zellij-usage
description: "Control and manage zellij terminal workspace sessions — create/attach/kill sessions, manage panes and tabs, send actions, run commands in panes, configure keybindings and layouts, and share sessions via web. Use whenever the user mentions zellij, terminal multiplexer workspace, pane management, floating panes, or needs to programmatically control a zellij session from outside (e.g. scripting, CI, automation). Also use when comparing with tmux or looking for a modern tmux alternative."
metadata:
  { "openclaw": { "emoji": "🪟", "os": ["darwin", "linux"], "requires": { "bins": ["zellij"] } } }
---

# Zellij Terminal Workspace

Zellij is a modern terminal workspace (multiplexer) written in Rust. It provides panes, tabs, sessions, floating windows, a built-in layout system, plugin support (WASM), and a web-sharing feature — all with a discoverable modal UI.

## When to Use

✅ **USE this skill when:**

- Managing zellij sessions (create, attach, kill, list, delete)
- Opening panes/tabs or running commands in zellij panes programmatically
- Sending actions to a running zellij session from the CLI
- Scripting or automating terminal workflows with zellij
- Configuring keybindings, layouts, themes, or plugins
- Sharing terminal sessions via the built-in web server
- Comparing zellij with tmux for a user's use case

❌ **DON'T use this skill when:**

- The user is working with tmux → use the `tmux` skill
- Running one-off shell commands that don't need multiplexing → use `exec` / terminal directly

## Concepts

| Concept | Description |
|---------|-------------|
| **Session** | A persistent workspace with tabs and panes. Survives detach. |
| **Tab** | A window within a session (like a browser tab). Contains panes. |
| **Pane** | A terminal split within a tab. Can be tiled, floating, stacked, or fullscreen. |
| **Mode** | Zellij is modal: Normal, Locked, Pane, Tab, Resize, Move, Scroll, Search, Session, Tmux. Press the mode prefix key to enter, Esc/Enter to exit. |
| **Layout** | KDL-format file defining pane/tab arrangement on startup. |
| **Plugin** | WASM module loaded into a pane (tab-bar, status-bar, session-manager, etc.). |

## Session Management

### Start a New Session

```bash
# Anonymous session (random name)
zellij

# Named session
zellij -s my-project

# With a specific layout
zellij -l compact
zellij --layout /path/to/layout.kdl

# Start with specific config
zellij -c /path/to/config.kdl
```

### List / Attach / Detach

```bash
# List active sessions
zellij list-sessions    # alias: zellij ls

# Attach to a session by name
zellij attach my-project    # alias: zellij a my-project

# Attach or create if not exists
zellij attach -c my-project

# Create a detached background session
zellij attach -b my-project

# Attach by index (ordered by creation time)
zellij attach --index 0
```

### Kill / Delete Sessions

```bash
# Kill a running session (sends SIGTERM)
zellij kill-session my-project    # alias: zellij k my-project

# Kill all sessions
zellij kill-all-sessions          # alias: zellij ka

# Delete a dead session (removes serialized state)
zellij delete-session my-project  # alias: zellij d my-project

# Force-delete (kill + delete)
zellij delete-session -f my-project

# Delete all dead sessions
zellij delete-all-sessions        # alias: zellij da
```

## Running Commands in Panes (CLI)

The `zellij run` subcommand opens a new pane with a command — works from outside or inside a session:

```bash
# Run a command in a new pane
zellij run -- htop

# In a floating pane
zellij run -f -- tail -f /var/log/syslog

# Close pane when command exits
zellij run -c -- make build

# Specify direction
zellij run -d down -- npm test

# In place of current pane (suspends current)
zellij run -i -- vim file.txt

# With a custom name and working directory
zellij run -n "logs" --cwd /var/log -- tail -f syslog

# Start suspended (run only after pressing Enter)
zellij run -s -- dangerous-command

# Floating with specific size/position
zellij run -f --width 80 --height 24 --x 10% --y 10% -- python3
```

## Editing Files

```bash
# Open file in $EDITOR in a new pane
zellij edit file.txt              # alias: zellij e file.txt

# Float the editor
zellij edit -f file.txt

# Open at specific line number
zellij edit -l 42 file.txt

# In-place (replaces current pane temporarily)
zellij edit -i file.txt
```

## Actions (Remote Control)

Send commands to a running session from outside (or to the current session from within):

### Pane Actions

```bash
# Open a new pane
zellij action new-pane
zellij action new-pane -d down
zellij action new-pane -d right
zellij action new-pane -f                    # floating
zellij action new-pane -- bash -c "echo hi"  # with command

# Close focused pane
zellij action close-pane

# Move focus
zellij action move-focus left
zellij action move-focus right
zellij action move-focus up
zellij action move-focus down
zellij action focus-next-pane
zellij action focus-previous-pane

# Move pane position
zellij action move-pane left
zellij action move-pane down

# Resize
zellij action resize increase left
zellij action resize decrease right
zellij action resize increase         # grow uniformly

# Toggle states
zellij action toggle-fullscreen
zellij action toggle-floating-panes
zellij action toggle-pane-embed-or-floating
zellij action toggle-pane-frames

# Rename pane
zellij action rename-pane "my-pane"
zellij action undo-rename-pane
```

### Tab Actions

```bash
# Create new tab
zellij action new-tab
zellij action new-tab -n "tests" -l compact
zellij action new-tab --cwd /projects

# Navigate tabs
zellij action go-to-tab 1
zellij action go-to-tab-name "tests"
zellij action go-to-next-tab
zellij action go-to-previous-tab

# Close / rename
zellij action close-tab
zellij action rename-tab "new-name"
zellij action undo-rename-tab

# Sync mode (send input to all panes in tab)
zellij action toggle-active-sync-tab

# Query tab names
zellij action query-tab-names
```

### Scroll / Search Actions

```bash
zellij action scroll-up
zellij action scroll-down
zellij action scroll-to-top
zellij action scroll-to-bottom
zellij action page-scroll-up
zellij action page-scroll-down
zellij action half-page-scroll-up
zellij action half-page-scroll-down
```

### Writing to Terminal / Dumping Output

```bash
# Write characters to the focused pane (simulates typing)
zellij action write-chars "ls -la"

# Dump focused pane content to a file
zellij action dump-screen /tmp/pane-output.txt

# Dump with full scrollback
zellij action dump-screen -f /tmp/full-output.txt

# Edit the scrollback buffer in $EDITOR
zellij action edit-scrollback

# Dump current layout (useful for saving)
zellij action dump-layout
```

### Session / Mode Actions

```bash
# Switch mode
zellij action switch-mode locked
zellij action switch-mode normal
zellij action switch-mode pane

# Rename session
zellij action rename-session "new-name"

# List connected clients
zellij action list-clients
```

## Default Keybindings (Modal)

Zellij is **modal** — you press a prefix to enter a mode, then use single keys for actions.

### Mode Entry Keys (from Normal mode)

| Key | Mode | Purpose |
|-----|------|---------|
| `Ctrl g` | Locked | Disable all keybindings (pass-through) |
| `Ctrl p` | Pane | Pane management |
| `Ctrl t` | Tab | Tab management |
| `Ctrl n` | Resize | Resize panes |
| `Ctrl h` | Move | Move panes |
| `Ctrl s` | Scroll | Scroll / search |
| `Ctrl o` | Session | Session manager, detach |
| `Ctrl b` | Tmux | Tmux-compatible mode |
| `Ctrl q` | — | Quit zellij |

### Quick Keys (work in Normal mode, any unlocked mode)

| Key | Action |
|-----|--------|
| `Alt n` | New pane |
| `Alt f` | Toggle floating panes |
| `Alt h` / `Alt ←` | Move focus or tab left |
| `Alt l` / `Alt →` | Move focus or tab right |
| `Alt j` / `Alt ↓` | Move focus down |
| `Alt k` / `Alt ↑` | Move focus up |
| `Alt =` / `Alt +` | Increase pane size |
| `Alt -` | Decrease pane size |
| `Alt [` | Previous swap layout |
| `Alt ]` | Next swap layout |
| `Alt i` | Move tab left |
| `Alt o` | Move tab right |

### Pane Mode (`Ctrl p`)

| Key | Action |
|-----|--------|
| `n` | New pane (best direction) |
| `d` | New pane down |
| `r` | New pane right |
| `s` | New stacked pane |
| `x` | Close focused pane |
| `f` | Toggle fullscreen |
| `w` | Toggle floating panes |
| `e` | Toggle embed/floating |
| `z` | Toggle pane frames |
| `c` | Rename pane |
| `h/j/k/l` | Move focus |
| `p` | Switch focus |
| `i` | Toggle pane pinned |

### Tab Mode (`Ctrl t`)

| Key | Action |
|-----|--------|
| `n` | New tab |
| `x` | Close tab |
| `r` | Rename tab |
| `h/l` | Previous/Next tab |
| `1-9` | Go to tab N |
| `Tab` | Toggle last tab |
| `s` | Sync (send input to all panes) |
| `b` | Break pane to new tab |
| `]` / `[` | Break pane right/left |

### Scroll Mode (`Ctrl s`)

| Key | Action |
|-----|--------|
| `j/k` | Scroll down/up |
| `d/u` | Half-page down/up |
| `Ctrl f` / `Ctrl b` | Page down/up |
| `s` | Enter search mode |
| `e` | Edit scrollback in editor |

### Session Mode (`Ctrl o`)

| Key | Action |
|-----|--------|
| `d` | Detach |
| `w` | Session manager plugin |
| `c` | Configuration plugin |
| `p` | Plugin manager |

### Tmux Mode (`Ctrl b`)

Familiar tmux bindings: `"` split horizontal, `%` split vertical, `c` new tab, `z` fullscreen, `x` close, `[` scroll mode, `d` detach.

## Configuration

Config file: `~/.config/zellij/config.kdl` (KDL format)

### Dump Default Config

```bash
zellij setup --dump-config > ~/.config/zellij/config.kdl
```

### Key Config Options

```kdl
// Change default shell
default_shell "fish"

// Disable mouse
mouse_mode false

// Disable pane frames
pane_frames false

// Auto-layout (smartly arrange new panes)
auto_layout true

// Theme
theme "dracula"

// Default mode
default_mode "locked"

// Default layout
default_layout "compact"

// Scroll buffer size
scroll_buffer_size 10000

// Copy command (for terminals without OSC52)
copy_command "xclip -selection clipboard"

// Session serialization (for resurrection)
session_serialization true

// Force-close behavior
on_force_close "detach"
```

### Custom Keybindings

```kdl
keybinds {
    // Clear all defaults and start fresh
    // keybinds clear-defaults=true

    normal {
        bind "Alt c" { Copy; }
    }
    shared_except "locked" {
        bind "Ctrl q" { Quit; }
        bind "Alt n" { NewPane; }
    }
}
```

## Layouts (KDL Format)

Layout files define the initial arrangement. Place in `~/.config/zellij/layouts/`.

### Default Layout

```kdl
layout {
    pane size=1 borderless=true {
        plugin location="tab-bar"
    }
    pane
    pane size=1 borderless=true {
        plugin location="status-bar"
    }
}
```

### Custom Layout Examples

```kdl
// Development layout: editor + terminal + logs
layout {
    pane size=1 borderless=true {
        plugin location="tab-bar"
    }
    pane split_direction="vertical" {
        pane size="60%" command="vim"
        pane split_direction="horizontal" {
            pane command="bash"
            pane command="tail" {
                args "-f" "/var/log/syslog"
            }
        }
    }
    pane size=1 borderless=true {
        plugin location="status-bar"
    }
}
```

### Use a Layout

```bash
zellij -l my-layout          # from layouts dir
zellij -l /path/to/layout.kdl  # absolute path

# Add layout as new tab in existing session
zellij action new-tab -l my-layout
```

## Plugins

Zellij supports WASM plugins for extending functionality.

```bash
# Load a plugin in a new pane
zellij plugin -- zellij:strider
zellij plugin -f -- zellij:session-manager  # floating

# Load from file
zellij plugin -- file:/path/to/plugin.wasm

# Load from URL
zellij plugin -- https://example.com/plugin.wasm

# List configured plugin aliases
zellij list-aliases    # alias: zellij la
```

### Built-in Plugin Aliases

| Alias | Description |
|-------|-------------|
| `tab-bar` | Tab bar at top |
| `status-bar` | Status bar at bottom |
| `strider` | File explorer sidebar |
| `compact-bar` | Minimal single-line bar |
| `session-manager` | Session browser/switcher |
| `configuration` | Configuration UI |
| `plugin-manager` | Plugin manager UI |

## Pipe (Plugin Communication)

Send data to plugins from the CLI:

```bash
# Send payload to a specific plugin
zellij pipe --plugin file:/path/to/plugin.wasm --name my_pipe -- "data"

# Send to all listening plugins
zellij pipe --name my_pipe -- "hello"

# Pipe stdin to plugin and get stdout
tail -f /tmp/logfile | zellij pipe --name logs --plugin file:plugin.wasm | wc -l
```

## Web Sharing (v0.41+)

Share terminal sessions via a built-in web server:

```bash
# Start web server
zellij web --start
zellij web --start -d               # daemonized
zellij web --start --port 9000      # custom port

# Check status
zellij web --status

# Token management
zellij web --create-token
zellij web --list-tokens
zellij web --revoke-token token-name
zellij web --revoke-all-tokens

# Stop server
zellij web --stop
```

Access shared sessions at `http://127.0.0.1:8082` (default).

## Setup & Diagnostics

```bash
# Check configuration and directories
zellij setup --check

# Dump default config to stdout
zellij setup --dump-config

# Dump a layout
zellij setup --dump-layout default
zellij setup --dump-layout compact

# Generate shell completions
zellij setup --generate-completion bash
zellij setup --generate-completion zsh
zellij setup --generate-completion fish

# Generate auto-start script (add zellij to shell startup)
zellij setup --generate-auto-start bash
zellij setup --generate-auto-start zsh

# Dump built-in plugins to a directory
zellij setup --dump-plugins /tmp/zellij-plugins
```

## Scripting Patterns

### Monitor All Panes (dump output)

```bash
# Start a named session with a command
zellij -s worker
# From another terminal, dump its screen
zellij action dump-screen /tmp/worker-output.txt
```

### Run Tests in Floating Pane

```bash
zellij run -f -c --name "tests" -- pytest -v
```

### Create a Dev Environment

```bash
#!/bin/bash
SESSION="dev"
zellij -s "$SESSION" -l /path/to/dev-layout.kdl &
sleep 1
# Session is ready, can send actions if needed
zellij action --session "$SESSION" new-tab -n "logs"
```

### Quick Capture Scrollback

```bash
zellij action dump-screen -f /tmp/scrollback.txt
cat /tmp/scrollback.txt | grep ERROR
```

## Key Differences from tmux

| Feature | tmux | zellij |
|---------|------|--------|
| Config format | custom | KDL |
| Prefix key | `Ctrl-b` (single) | Modal (multiple modes) |
| UI | Minimal | Status bar + discoverable |
| Plugins | None | WASM plugins |
| Layouts | Custom scripting | First-class KDL layouts |
| Floating panes | ❌ | ✅ |
| Stacked panes | ❌ | ✅ |
| Web sharing | ❌ | ✅ built-in |
| Session resurrection | tmux-resurrect plugin | Built-in |
| Learning curve | Steep | Lower (discoverable UI) |

## Notes

- Config directory: `~/.config/zellij/`
- Data directory: `~/.local/share/zellij/`
- Cache directory: `~/.cache/zellij/`
- Layouts directory: `~/.config/zellij/layouts/`
- Use `Ctrl g` (Locked mode) when zellij keybindings conflict with other apps
- Sessions auto-serialize to disk for resurrection (configurable)
- Use `zellij options --simplified-ui true` if fonts don't render correctly

