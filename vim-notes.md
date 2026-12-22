# Vim Notes

## Modes at a Glance

| Mode       | What it's for           | Enter with               | Status line shows |
| ---------- | ----------------------- | ------------------------ | ----------------- |
| **NORMAL** | Moving and running keys | `Esc`                    | (nothing) or `NORMAL` |
| **INSERT** | Typing text             | `i`, `a`, `o`            | `-- INSERT --`    |
| **VISUAL** | Selecting text          | `v`, `Shift+v`, `Ctrl+v` | `-- VISUAL --`    |

**Lost? Press `Esc` to get back to NORMAL mode.**

## INSERT Mode (typing text)

| Key         | Action                            |
| ----------- | --------------------------------- |
| `i`         | Insert before cursor              |
| `a`         | Insert after cursor               |
| `Shift+i`   | Insert at start of line           |
| `Shift+a`   | Insert at end of line             |
| `o`         | Insert new line below             |
| `Capital O` | Insert new line above             |
| `Esc`       | **Exit** back to NORMAL mode      |

## VISUAL Mode (selecting text)

**Enter:**

| Key       | Action                                       |
| --------- | -------------------------------------------- |
| `v`       | Enter visual mode (select by character)      |
| `Shift+v` | Enter visual line mode (select whole lines)  |
| `Ctrl+v`  | Enter visual block mode (select a column)    |

**Then, with text selected:**

| Key       | Action                       |
| --------- | ---------------------------- |
| `y`       | Copy selection               |
| `d`       | Delete selection             |
| `c`       | Replace selection (goes to INSERT mode) |
| `Shift+<` | De-indent selection          |
| `Shift+>` | Indent selection             |
| `Esc`     | **Exit** back to NORMAL mode |

## Navigation

| Key                 | Action                                 |
| ------------------- | -------------------------------------- |
| `j` / `k`           | Move down / up a line                  |
| `h` / `l`           | Move left / right a character          |
| `{`                 | Move up a block                        |
| `}`                 | Move down a block                      |
| `^`                 | Beginning of line                      |
| `$`                 | End of line                            |
| `f<char>`           | Find character on line                 |
| `H` / `L`           | Switch tabs                            |
| `zz`                | Bring current line to middle of screen |
| `gg`                | Go to top of file                      |
| `G`                 | Go to bottom of file                   |
| `<number>G`         | Jump to line number                    |
| `<number>k` / `<number>j` | Jump up / down to line (relative line nums) |
| `Ctrl+d`            | Scroll half page down                  |
| `Ctrl+u`            | Scroll half page up                    |
| `%`                 | Jump to matching bracket               |
| `Ctrl+o` / `Ctrl+i` | Navigate jump history (back / forward) |

## Editing

| Key              | Action                            |
| ---------------- | --------------------------------- |
| `x`              | Delete character under cursor     |
| `r<char>`        | Replace character under cursor    |
| `S`              | Replace whole line                |
| `D`              | Delete from cursor to end of line |
| `cw`             | Change word                       |
| `Y`              | Copy whole line                   |
| `<number>p`      | Paste multiple times (e.g. `3p`)  |
| `Ctrl+v + $ + y` | Copy from cursor to end of line   |
| `u`              | Undo                              |
| `Ctrl+r`         | Redo                              |
| `.`              | Repeat last action                |

## Text Objects

Text objects work with `d` (delete), `c` (change), and `y` (yank).

| Key           | Action                                           |
| ------------- | ------------------------------------------------ |
| `di(`         | Delete inside `()`                               |
| `p`           | Paste inside `()` after `di(`                    |
| `diw` / `daw` | Delete inner word / around word (includes space) |
| `ci"` / `di"` | Change / delete inside quotes                    |
| `cit` / `dit` | Change / delete inside HTML tag                  |
| `ci(` / `ci{` | Change inside parens / curly braces              |

## Marks

| Key         | Action                   |
| ----------- | ------------------------ |
| `m<letter>` | Set mark at current line |
| `'<letter>` | Jump back to mark        |

## Commenting Out Code

| Key       | Action                                      |
| --------- | ------------------------------------------- |
| `Space+/` | Toggle comment on current line or selection |

For multiple lines: select with `Shift+v`, then `Space+/`.

## Folding

| Key  | Action                                     |
| ---- | ------------------------------------------ |
| `zf` | Fold selection (use with visual line mode) |

## Macros

1. Press `q` then a letter (e.g. `qa`) to start recording
2. Perform your actions
3. Press `q` to stop
4. Press `@<letter>` to replay

## Incrementing Numbers

To increment all numbers on a line by 1:

1. `V` — select line in visual line mode
2. `g Ctrl+a` — increment all numbers on the line

## Files & Tabs

| Key             | Action                     |
| --------------- | -------------------------- |
| `Space+e`       | Open / close file explorer |
| `:e <filename>` | Open file                  |
| `Space+c`       | Close a tab                |

## File Explorer (Neo-tree)

These keys work while the cursor is inside the explorer. Press `?` there to see every shortcut.

### Move Around

| Key         | Action                              |
| ----------- | ----------------------------------- |
| `Space+o`   | Jump between explorer and file      |
| `j` / `k`   | Move down / up                      |
| `l`         | Expand folder or open file          |
| `h`         | Collapse folder or go to its parent |
| `z`         | Collapse all folders                |
| `Backspace` | Go up one directory                 |
| `.`         | Make current folder the root        |
| `q`         | Close the explorer                  |

### Open Files

| Key     | Action                   |
| ------- | ------------------------ |
| `Enter` | Open                     |
| `s`     | Open in vertical split   |
| `S`     | Open in horizontal split |
| `t`     | Open in new tab          |
| `P`     | Toggle preview           |
| `O`     | Open in default Mac app  |

### Change Files

| Key             | Action                                         |
| --------------- | ---------------------------------------------- |
| `a`             | Create a file (end name with `/` for a folder) |
| `A`             | Create a folder                                |
| `r`             | Rename                                         |
| `d`             | Delete                                         |
| `y` / `x` / `p` | Copy / cut / paste file                        |
| `c` / `m`       | Copy / move to a path you type                 |
| `Y`             | Copy file name or path to clipboard            |

### Find & View

| Key         | Action                                      |
| ----------- | ------------------------------------------- |
| `/`         | Search for a file                           |
| `Ctrl+x`    | Clear filter                                |
| `H`         | Show / hide hidden files                    |
| `[g` / `]g` | Previous / next git-changed file            |
| `<` / `>`   | Switch between Files, Buffers and Git views |
| `R`         | Refresh                                     |

## Search & Replace

| Key              | Action                          |
| ---------------- | ------------------------------- |
| `/pattern`       | Search forward                  |
| `n` / `N`        | Next / previous match           |
| `*`              | Search for word under cursor    |
| `:noh`           | Clear search highlight          |
| `:%s/old/new/g`  | Replace all occurrences in file |
| `:%s/old/new/gc` | Replace with confirmation       |

### Replace Within a Visual Selection

1. Select lines with `Shift+v`
2. Press `:` — Vim will show `'<,'>`
3. Type `s/old/new/g` and hit Enter

## Vim Splits

| Key              | Action                               |
| ---------------- | ------------------------------------ |
| `:vsplit`        | Split vertically                     |
| `:split`         | Split horizontally                   |
| `Ctrl+w+w`       | Cycle between splits                 |
| `Ctrl+w+h/j/k/l` | Navigate splits (left/down/up/right) |

## Running Files from Vim

```
:!node %       " Run JS/TS file
:!python %     " Run Python file
```

---

# iTerm2 Notes

## Splits & Tabs

| Key           | Action             |
| ------------- | ------------------ |
| `Cmd+Shift+D` | Split horizontally |
| Arrow keys    | Resize tabs        |

## Useful Commands

```bash
clear && python <file_name>   # Clear and run Python file
ls -lh                        # List files with details
```
