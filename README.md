# zellij-usage

A [CodeBuddy](https://cnb.cool/codebuddy/codebuddy-code) skill definition for [Zellij](https://zellij.dev) — a modern terminal workspace written in Rust.

## What It Does

This skill equips an AI assistant with comprehensive knowledge about Zellij, enabling it to:

- Manage sessions (create, attach, kill, list, delete)
- Run commands in panes programmatically
- Send remote-control actions to running sessions
- Configure keybindings, layouts, themes, and plugins
- Share terminal sessions via the built-in web server
- Compare Zellij with tmux

## Requirements

- **Zellij** must be installed (`zellij` in `$PATH`)
- **OS**: macOS or Linux

## Usage

This is a **skill definition**, not an executable project. It is consumed by the CodeBuddy skill framework. When a user mentions Zellij, terminal multiplexers, or pane management, the skill system loads `SKILL.md` to provide the AI with detailed Zellij knowledge.

## Contents

| File | Description |
|------|-------------|
| `SKILL.md` | Skill definition with Zellij reference documentation |

## License

See repository for license information.
