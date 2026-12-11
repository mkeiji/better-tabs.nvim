# Support Neovim v0.13.0 and close the window with its last buffer

## Overview

Fixes better-tabs.nvim #9. The plugin failed to load on Neovim v0.13.0, and deleting the last buffer of a window left an `[Empty]` buffer.
Worktree `local/better-tabs.nvim-local`, branch `fix/9-neovim-013-window-close`, baseline `origin/master` (7895492).
Scope: the full diff of one commit. Tests are not part of this change. This document is not listed below.

## Per-file changes

| Path | Status | What changed and why |
| --- | --- | --- |
| `lua/better-tabs/winbar.lua` | Modified | Neovim v0.13.0 removed the `BufModifiedSet` event, so `setup()` failed. The winbar now listens to `OptionSet` for `modified`, plus `BufWritePost`, and ignores other options. |
| `lua/better-tabs/commands.lua` | Modified | `close_buffer()` closes the window when it removed the last buffer of that window and another non-floating window exists. The only remaining window keeps the `[Empty]` buffer. |
| `README.md` | Modified | The badge and requirements name Neovim v0.13.0. The `:BetterTabsCloseBuffer` row describes the window close. |

## Request/data flow

The modified-marker refresh keeps the same flow: a buffer change triggers a winbar refresh. Only the event changed. The close flow changed as follows.

### Before

```mermaid
flowchart LR
    Close["BetterTabsCloseBuffer"] --> Remove["Remove buffer from window state"]
    Remove --> Left{"Buffers left?"}
    Left -->|"Yes"| Show["Show neighbour buffer"]
    Left -->|"No"| Empty["Create [Empty] buffer in window"]
```

### After (implemented)

```mermaid
flowchart LR
    Close["BetterTabsCloseBuffer"] --> Remove["Remove buffer from window state"]
    Remove --> Left{"Buffers left?"}
    Left -->|"Yes"| Show["Show neighbour buffer"]
    Left -->|"No"| Others{"NEW: Another normal window?"}
    Others -->|"NEW: Yes"| CloseWin["NEW: Close the window"]
    Others -->|"No: last window"| Empty["Create [Empty] buffer in window"]
```

## Verification

- Headless Neovim v0.13.0, plugin loaded from this worktree: `setup()` succeeds; before the fix it failed with `Invalid 'event': 'BufModifiedSet'`.
- Editing a buffer adds the `[+]` marker to its tab.
- With two windows, closing the only buffer of the second window leaves one window. With one window, closing the last buffer leaves it with `[Empty]`.
- The owner's Neovim config starts without errors with this checkout.
- Not run: `luacheck` (not installed) and a manual live session.

## Current limits / follow-up

- Both changes are implemented. The README now states one supported version, v0.13.0; older versions are not tested.
