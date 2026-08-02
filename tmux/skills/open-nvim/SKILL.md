---
name: open-nvim
description: Use when the user asks to open a file in neovim in a new horizontal or vertical pane in tmux (e.g. "open that file in neovim in a new horizontal pane in tmux"). Splits the current tmux pane and launches nvim on the given file.
---

# Open a file in neovim in a new tmux pane

Split the current tmux pane and launch `nvim` on the given file in the new pane.

## Steps

1. Confirm you are inside tmux: check `$TMUX_PANE` is set. If it is not, tell the user this only
   works from inside a tmux session and stop.
2. Work out which orientation the user asked for and map it to the tmux flag. tmux's `-h`/`-v`
   flags name the axis being *divided*, not the shape of the resulting pane, so they are the
   inverse of how most people describe pane shape:
   - "horizontal pane" / "horizontal split" → a wide, short pane stacked above or below → tmux
     `-v` (splits the vertical space).
   - "vertical pane" / "vertical split" → a tall, narrow pane side by side → tmux `-h` (splits
     the horizontal space).
   If the user doesn't specify, default to horizontal (`-v`).
3. Run, from the invoking pane:
   ```
   tmux split-window <flag> -t "$TMUX_PANE" "nvim <file>"
   ```
   Quote `<file>` for the shell. Resolve relative paths against the current working directory
   before passing them along.
4. Tell the user which pane arrangement was created (e.g. "split below" or "split to the side").

## Notes

- Do not use `tmux select-layout` or resize afterward unless the user asks; a plain split is the
  expected result.
- This only opens the new pane and launches `nvim`; it does not touch any other panes.
