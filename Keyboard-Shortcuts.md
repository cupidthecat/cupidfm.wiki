# Keyboard Shortcuts

On [feature/browser-improvements](https://github.com/cupidthecat/cupidfm/tree/feature/browser-improvements), new configurations use the Vim browser profile. See the [browser guide](Browser-Guide) for its
keys, three-pane layout, persistent selections, and background tasks. The bindings below describe
the original profile, selected with keymap=cupidfm or --keymap=cupidfm. Existing configurations
keep that profile unless changed.


These tables cover the original browser profile and the editor. Original-profile and editor bindings are configurable via `~/.cupidfmrc`.

## Navigation

### Directory Navigation

| Key | Action | Description |
|-----|--------|-------------|
| `↑` / `KEY_UP` | Move up | Navigate to previous file/folder |
| `↓` / `KEY_DOWN` | Move down | Navigate to next file/folder |
| `←` / `KEY_LEFT` | Parent directory | Go up one directory level |
| `→` / `KEY_RIGHT` | Enter/Open | Enter directory or open file |
| `Page Up` | Scroll up | Scroll preview pane up |
| `Page Down` | Scroll down | Scroll preview pane down |
| `Home` | First item | Jump to first file/folder |
| `End` | Last item | Jump to last file/folder |

### Window Management

| Key | Action | Description |
|-----|--------|-------------|
| `Tab` | Switch pane | Toggle between directory and preview panes |
| `F1` | Exit | Quit CupidFM |

## File Operations

### Clipboard Operations

| Key | Action | Description |
|-----|--------|-------------|
| `Ctrl+C` | Copy | Copy selected file to clipboard |
| `Ctrl+X` | Cut | Cut selected file (for moving) |
| `Ctrl+V` | Paste | Paste clipboard contents |

### File Management

| Key | Action | Description |
|-----|--------|-------------|
| `Ctrl+N` | New file | Create a new file |
| `Shift+N` | New directory | Create a new directory |
| `Ctrl+R` | Rename | Rename selected file/directory |
| `Ctrl+D` | Delete | Delete selected file/directory (with confirmation) |
| `Ctrl+E` | Edit | Open file in text editor |

### History & Undo

| Key | Action | Description |
|-----|--------|-------------|
| `Ctrl+Z` | Undo | Undo last file operation |
| `Ctrl+Y` | Redo | Redo previously undone operation |

## Search & Selection

| Key | Action | Description |
|-----|--------|-------------|
| `Ctrl+F` | Fuzzy search | Open fuzzy file search |
| `Ctrl+A` | Select all | Select all files in current view |
| `/` | Search (alt) | Alternative search key |

### Search Prompt Keys

When fuzzy search (`Ctrl+F`) is active:

| Key | Action |
|-----|--------|
| `↑` / `↓` | Navigate results |
| `Page Up` / `Page Down` | Page through results |
| `Enter` | Accept selection |
| `Esc` | Cancel search |

## Editor Mode

When editing a file (`Ctrl+E`):

### Cursor Movement

| Key | Action |
|-----|--------|
| `↑` / `KEY_UP` | Move cursor up |
| `↓` / `KEY_DOWN` | Move cursor down |
| `←` / `KEY_LEFT` | Move cursor left |
| `→` / `KEY_RIGHT` | Move cursor right |
| `Home` | Start of line |
| `End` | End of line |
| `Page Up` | Page up |
| `Page Down` | Page down |

### Editing Actions

| Key | Action | Description |
|-----|--------|-------------|
| `Ctrl+S` | Save | Save current file |
| `Ctrl+Q` | Quit | Exit editor mode |
| `Backspace` | Delete char | Delete character before cursor |
| `Delete` | Delete char | Delete character at cursor |
| `Enter` | New line | Insert new line |

### Editor Clipboard

| Key | Action |
|-----|--------|
| `Ctrl+C` | Copy | Copy selected text |
| `Ctrl+X` | Cut | Cut selected text |
| `Ctrl+V` | Paste | Paste text |
| `Ctrl+A` | Select all | Select all text |

### Editor Undo/Redo

| Key | Action |
|-----|--------|
| `Ctrl+Z` | Undo | Undo last edit |
| `Ctrl+Y` | Redo | Redo last undo |

## Advanced Features

### File Information

| Key | Action | Description |
|-----|--------|-------------|
| `Ctrl+T` | Quick info | Show file details |
| `Ctrl+P` | Permissions | Edit file permissions |

### Console & Commands

| Key | Action | Description |
|-----|--------|-------------|
| `Ctrl+O` | Console | Open command console |

## Special Keys

### Function Keys

| Key | Action |
|-----|--------|
| `F1` | Exit application |
| `F2` | (Reserved for future use) |
| `F3` | (Reserved for future use) |

### Control Combinations

| Combo | Action |
|-------|--------|
| `Ctrl+L` | (Reserved - symbolic links) |
| `Ctrl+Shift+B` | (Reserved - batch operations) |
| `Ctrl+Shift+F` | (Reserved - file filtering) |

## Customizing Keybindings

All keybindings can be customized by editing `~/.cupidfmrc`.

### Key Format

Keys can be specified in several formats:

1. **Special Keys:** `KEY_UP`, `KEY_DOWN`, `KEY_LEFT`, `KEY_RIGHT`, `KEY_BACKSPACE`, `KEY_ENTER`
2. **Function Keys:** `F1`, `F2`, `F3`, etc.
3. **Control Keys:** `^C` (Ctrl+C), `^S` (Ctrl+S), etc.
4. **Shift Keys:** `Shift+N`, `Shift+A`, etc.
5. **ASCII Codes:** `27` (Esc), `9` (Tab), etc.
6. **Characters:** `a`, `b`, `/`, etc.

### Example Customizations

```ini
# Change exit key from F1 to Esc
key_exit=27

# Use Vim-like navigation
key_up=k
key_down=j
key_left=h
key_right=l

# Change search to /
key_search=/

# Use Ctrl+W to save instead of Ctrl+S
edit_save=^W
```

### Configuration Sections

The config file has three main sections:

1. **Browser Keys** (`key_*`) - Keys for directory navigation and file operations
2. **Editor Keys** (`edit_*`) - Keys for text editing mode
3. **Custom Keys** - Additional custom mappings

### Full Configuration Template

```ini
# Browser Mode
key_up=KEY_UP
key_down=KEY_DOWN
key_left=KEY_LEFT
key_right=KEY_RIGHT
key_tab=Tab
key_exit=F1

# File Operations
key_edit=^E
key_copy=^C
key_paste=^V
key_cut=^X
key_delete=^D
key_rename=^R
key_new=^N
key_new_dir=Shift+N

# Search & Selection
key_search=^F
key_select_all=^A

# History
key_undo=^Z
key_redo=^Y

# Advanced
key_permissions=^P
key_console=^O

# Editor Mode
edit_up=KEY_UP
edit_down=KEY_DOWN
edit_left=KEY_LEFT
edit_right=KEY_RIGHT
edit_save=^S
edit_quit=^Q
edit_backspace=KEY_BACKSPACE

# Editor Operations
edit_copy=^C
edit_cut=^X
edit_paste=^V
edit_select_all=^A
edit_undo=^Z
edit_redo=^Y
```

## Tips for Efficient Navigation

1. **Use Tab liberally** - Switch between directory and preview to quickly scan files
2. **Fuzzy search (Ctrl+F)** - Fastest way to find files by name
3. **Arrow keys for browsing** - Up/down to scan, right to enter
4. **Home/End** - Jump to start/end of file lists
5. **Ctrl+O console** - Quick access to shell commands

## Common Workflows

### Quick File Edit
```
1. Navigate to file (arrows)
2. Press Ctrl+E (edit)
3. Make changes
4. Press Ctrl+S (save)
5. Press Ctrl+Q (quit editor)
```

### Copy File to Another Directory
```
1. Navigate to source file
2. Press Ctrl+C (copy)
3. Navigate to destination (arrows, left/right)
4. Press Ctrl+V (paste)
```

### Search and Edit
```
1. Press Ctrl+F (search)
2. Type filename
3. Press Enter (select)
4. Press Ctrl+E (edit)
```

---

**Navigate:** [← Quick Start](Quick-Start-Guide) | [Next: Configuration →](Configuration-Guide)
