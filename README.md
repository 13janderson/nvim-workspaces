# Neovim Workspaces

A workspace is a project directory with its own group of tabs, its own
terminals, and its own scratch pad.

This repository is standalone for now. To use it, add the repository to
Neovim's runtimepath (or copy `lua/custom/` into your config), put `bin/` on
your `PATH`, and launch Neovim with `nvim-ws`.

## Neovim workspaces

The implementation lives in `lua/custom/my/workspaces/`.

### Concepts

- **Slot**: a numbered place (1 to 10) for one workspace. Slot numbers are
  what the prefix keys jump to.
- **Root**: the directory a workspace is for. New tabs in the workspace start
  there (`tcd`), and per-workspace things such as terminals and LSP servers are
  keyed by it.
- **Ownership**: Neovim's native tabpages are global. The workspace registry
  (`registry.lua`) decides which tabs belong to which workspace. A workspace is
  removed when its last tab closes.

### One server, many UIs

All workspaces live in one headless Neovim server listening on a socket
(`/tmp/nvim.sock` by default, overridable with `NVIM_WS_SOCK`). `bin/nvim-ws` is
the entry point; put `bin/` on your `PATH` (in the dotfiles setup it was aliased
to `vi`).

- `nvim-ws` starts the server if it isn't running, then attaches a UI.
- `nvim-ws FILE...` opens each file in the workspace that contains it. Files
  outside every workspace go to the workspace for the current directory, which
  is created if needed.
- Inside a Neovim terminal, `nvim-ws FILE...` sends the files to that server.
- If no UI is attached, files are queued and opened when one attaches.

Quitting detaches the UI rather than killing the server, so shells and toggled
terminals keep running. `:q`, `:qa`, `:wqa`, `ZZ` and friends detach. `:q!` and
`:qa!` still quit for real.

### Projects

Projects are offered by the picker and can be pinned to a key.

- `projects_defaults.lua` is tracked in git and holds the shared list.
- `projects_local.lua` is gitignored and holds per-machine projects.
- Each entry has a `path` (globs are allowed and expand to directories), and
  optionally a `name` and a `key`.
- Where both files define the same path, the local entry's fields win.

Keys that conflict with navigation are reserved and produce a warning at
startup. The reserved set is defined in `keys.lua`.

### Switching

All workspace navigation uses a prefix, `<C-Space>`, in normal and terminal
mode. Roughly:

- Prefix plus a digit jumps to that slot. If the slot is empty, the picker opens
  to fill it.
- Prefix plus a letter moves to the previous or next workspace, or back to the
  last one used.
- `<C-f>` opens the project picker directly. Open workspaces are listed first,
  most recently used first.

Within the active workspace, tab keys cycle through its tabs only, and falling
outside a workspace falls back to native tab behaviour. The tabline shows open
slots on the left, the active workspace's name, and its tabs on the right.

### Per-workspace terminals and scratch pads

- **Toggled terminals** (shell, opencode, lazydocker) keep one terminal per
  workspace. Toggling shows the terminal in a split, toggling again hides it,
  and only one toggled terminal is visible at a time. A "bring here" variant
  moves the terminal into the current window.
- **Send to opencode**: a visual selection can be sent to the opencode terminal
  of the current workspace, with file and line context.
- **Scratch pad**: one `scratch.md` per workspace, toggled above the current
  window. It is saved when the workspace closes or Neovim exits.

### Lifecycle

When a workspace closes, the module stops LSP servers rooted in it (unless a
still-open workspace covers them), and discards its scratch buffer after saving
it. Terminals are wiped when Neovim exits.

### Where to change things

Keep these in mind when editing:

- Projects: `projects_defaults.lua`, `projects_local.lua`
- Keys: `keys.lua`
- Socket and queue path: `config.lua`, which must match `bin/nvim-ws`
- Toggled terminals and their keys: `terminals.lua` and `toggle.lua`
- Tabline look: `tabline.lua`, which reads colours from the active theme

## Status

This is an active area and details change often. When a section here disagrees
with the code, the code wins. Update this file when the overall shape changes
(new layer, new concept, moved entry point), not for every key or tweak.
