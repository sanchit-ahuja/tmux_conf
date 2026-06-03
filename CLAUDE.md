# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A personal tmux configuration using [TPM](https://github.com/tmux-plugins/tpm) (Tmux Plugin Manager) for plugin management. The entire config lives in `.tmux.conf`.

## Applying Changes

Reload the config without restarting tmux:
```
tmux source-file ~/.tmux.conf
```
Or use the bound key inside a tmux session: `prefix + r`

Install/update plugins (inside tmux):
- Install new plugins: `prefix + I`
- Update plugins: `prefix + U`
- Remove unlisted plugins: `prefix + alt + u`

## Key Bindings

| Key | Action |
|-----|--------|
| `prefix + \|` | Split pane horizontally |
| `prefix + -` | Split pane vertically |
| `prefix + r` | Reload config |

Default prefix remains `C-b` (the `C-a` remap is commented out).

## Plugins

- `tmux-plugins/tpm` — plugin manager
- `tmux-plugins/tmux-sensible` — sensible defaults
- `christoomey/vim-tmux-navigator` — seamless vim/tmux pane navigation
- `tmux-plugins/tmux-open` — open files/URLs from tmux
- `catppuccin/tmux` — catppuccin theme (nordtheme is commented out as an alternative)
- `tmux-plugins/tmux-yank` — system clipboard yank (configured with `copy-pipe-no-clear`)
- `tmux-plugins/tmux-resurrect` — save/restore sessions across restarts

## Notable Settings

- Windows and panes are 1-indexed (`base-index 1`, `pane-base-index 1`)
- Windows are auto-renumbered on close (`renumber-windows`)
- Mouse support enabled
- True color support via `terminal-overrides` for xterm
- `focus-events on` (needed for vim autoread inside tmux)
