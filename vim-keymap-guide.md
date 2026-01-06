# Vim Keymap Guide

A comprehensive cheat sheet for Vim commands and key mappings.

## 1. Basics & Modes

| Key | Description |
| :--- | :--- |
| `Esc` | Enter **Normal Mode** (exit other modes) |
| `i` | Enter **Insert Mode** before cursor |
| `v` | Enter **Visual Mode** (character wise) |
| `:` | Enter **Command Line Mode** |

---

## 2. Navigation

### Character & Line
| Key | Description |
| :--- | :--- |
| `h` | Move left |
| `j` | Move down |
| `k` | Move up |
| `l` | Move right |
| `0` | Jump to start of line |
| `^` | Jump to first non-blank character of line |
| `$` | Jump to end of line |

### Word Movement
| Key | Description |
| :--- | :--- |
| `w` | Jump forward to start of next word |
| `W` | Jump forward to start of next word (space separated) |
| `e` | Jump forward to end of word |
| `E` | Jump forward to end of word (space separated) |
| `b` | Jump backward to start of word |
| `B` | Jump backward to start of word (space separated) |

### Page & File Movement
| Key | Description |
| :--- | :--- |
| `Ctrl` + `u` | Move up half page |
| `Ctrl` + `d` | Move down half page |
| `gg` | Go to first line of file |
| `G` | Go to last line of file |
| `:n` | Go to line number `n` (e.g., `:10`) |
| `nG` | Go to line number `n` (e.g., `10G`) |

---

## 3. Editing

### Inserting Text
| Key | Description |
| :--- | :--- |
| `i` | Insert before cursor |
| `I` | Insert at start of line |
| `a` | Append after cursor |
| `A` | Append at end of line |
| `o` | Open new line below and enter Insert mode |
| `O` | Open new line above and enter Insert mode |

### Deleting & Changing
| Key | Description |
| :--- | :--- |
| `x` | Delete character under cursor |
| `X` | Delete character before cursor |
| `dd` | Delete (cut) current line |
| `D` | Delete from cursor to end of line |
| `dw` | Delete current word |
| `cc` | Change (delete & insert) current line |
| `cw` | Change current word |
| `C` | Change from cursor to end of line |
| `r` | Replace single character under cursor |
| `R` | Enter Replace mode |

### Undo & Redo
| Key | Description |
| :--- | :--- |
| `u` | Undo last change |
| `Ctrl` + `r` | Redo last undo |
| `.` | Repeat last command |

---

## 4. Copy & Paste (Yank & Put)

| Key | Description |
| :--- | :--- |
| `yy` | Yank (copy) current line |
| `y$` | Yank to end of line |
| `yw` | Yank current word |
| `p` | Put (paste) after cursor/line |
| `P` | Put (paste) before cursor/line |

---

## 5. Visual Mode

| Key | Description |
| :--- | :--- |
| `v` | Start Visual Mode (character selection) |
| `V` | Start Visual Line Mode (line selection) |
| `Ctrl` + `v` | Start Visual Block Mode (block selection) |
| `d` | Delete selection |
| `y` | Yank selection |
| `>` / `<` | Indent / Outdent selection |
| `=` | Auto-indent selection |

---

## 6. Search & Replace

| Key | Description |
| :--- | :--- |
| `/pattern` | Search forward for `pattern` |
| `?pattern` | Search backward for `pattern` |
| `n` | Repeat search in same direction |
| `N` | Repeat search in opposite direction |
| `:%s/old/new/g` | Replace all `old` with `new` in file |
| `:%s/old/new/gc` | Replace all `old` with `new` with confirmation |

---

## 7. File Management & Exiting

| Key | Description |
| :--- | :--- |
| `:w` | Write (save) file |
| `:q` | Quit |
| `:q!` | Quit without saving (force) |
| `:wq` | Write and Quit |
| `:x` | Write and Quit (only writes if modified) |

## 8. Windows & Tabs

| Key | Description |
| :--- | :--- |
| `:sp` | Split window horizontally |
| `:vsp` | Split window vertically |
| `Ctrl` + `w`, `w` | Switch between windows |
| `Ctrl` + `w`, `h/j/k/l`| Move cursor to left/down/up/right window |
| `:tabnew` | Open new tab |
| `gt` | Next tab |
| `gT` | Previous tab |
