# Quick Start Guide

On [feature/browser-improvements](https://github.com/cupidthecat/cupidfm/tree/feature/browser-improvements), new configurations use the Vim browser profile. See the [browser guide](Browser-Guide) for its
keys, three-pane layout, persistent selections, and background tasks. The bindings below describe
the original profile, selected with keymap=cupidfm or --keymap=cupidfm. Existing configurations
keep that profile unless changed.


Start in the current directory or pass a directory path.

## Starting CupidFM

```bash
./cupidfm              # Start in current directory
./cupidfm ~/Documents  # Start in specific directory
```

On first run, CupidFM will:
1. Create `~/.cupidfm/` directory structure
2. Generate default configuration at `~/.cupidfmrc`
3. Display a welcome popup

## Interface Overview

```
┌─────────────────────────────────────────────────────────────┐
│ CupidFM - /home/user/projects                              │
├──────────────────────┬──────────────────────────────────────┤
│ 📁 Documents        │ Preview Pane                          │
│ 📁 Downloads        │                                       │
│ 📝 README.md  ◄─────┼─ File contents shown here            │
│ 📁 src              │                                       │
│ 🐍 script.py        │                                       │
│                     │                                       │
│ Directory Pane      │                                       │
│ (Active: Tab)       │ (Inactive: Tab to switch)            │
└──────────────────────┴──────────────────────────────────────┘
│ Status Bar: Notifications and path information             │
└─────────────────────────────────────────────────────────────┘
```

## Basic Navigation

### Moving Around

- **Up/Down Arrows** - Navigate files and folders
- **Right Arrow** - Enter directory or open file
- **Left Arrow** - Go to parent directory
- **Tab** - Switch between directory and preview panes
- **Page Up/Down** - Scroll preview pane

### Essential Keys

| Key | Action |
|-----|--------|
| **F1** | Exit CupidFM |
| **Ctrl+E** | Edit file (when in preview) |
| **Ctrl+F** | Fuzzy search |
| **Ctrl+O** | Open command console |

## File Operations

### Copy, Cut, and Paste

1. **Select a file** (navigate to it)
2. **Copy:** Press `Ctrl+C`
3. **Navigate** to destination directory
4. **Paste:** Press `Ctrl+V`

For **moving** files:
- Use `Ctrl+X` (cut) instead of `Ctrl+C`

### Create New Files/Folders

- **New File:** `Ctrl+N` → Enter filename
- **New Folder:** `Shift+N` → Enter folder name

### Rename and Delete

- **Rename:** `Ctrl+R` → Enter new name
- **Delete:** `Ctrl+D` → Confirm with 'y'

### Undo and Redo

- **Undo:** `Ctrl+Z`
- **Redo:** `Ctrl+Y`

## Viewing Files

### Automatic Preview

When you select a file, the preview pane shows:

- **Text files** - With syntax highlighting
- **Code files** - C, Python, Bash, Markdown, etc.
- **Archives** - Contents of .zip, .tar, .tar.gz, .7z
- **Binary files** - Hex preview

### Editing Files

1. Select a text file
2. Press `Ctrl+E` to open editor
3. Make changes
4. **Save:** `Ctrl+S`
5. **Quit:** `Ctrl+Q`

### Editor Shortcuts

| Key | Action |
|-----|--------|
| Arrow Keys | Move cursor |
| `Ctrl+S` | Save file |
| `Ctrl+Q` | Quit editor |
| `Ctrl+C` | Copy selection |
| `Ctrl+X` | Cut selection |
| `Ctrl+V` | Paste |
| `Ctrl+A` | Select all |

## Searching Files

### Fuzzy Search (Ctrl+F)

1. Press `Ctrl+F`
2. Start typing filename
3. Use **Up/Down** to navigate results
4. Press **Enter** to select
5. Press **Esc** to cancel

The search is **fuzzy** - you don't need exact matches:
- Typing "rdme" finds "README.md"
- Typing "myfle" finds "my_file.txt"

## Working with Archives

CupidFM can preview archive contents without extracting:

**Supported formats:**
- `.tar`, `.tar.gz`, `.tgz`
- `.tar.bz2`, `.tbz2`
- `.tar.xz`, `.txz`
- `.zip`
- `.7z`

Simply navigate to an archive file and view its contents in the preview pane!

## Command Console

Press `Ctrl+O` to open the command console:

```
cupidfm> ls
cupidfm> cd /tmp
cupidfm> info file.txt
```

**Built-in commands:**
- `cd [path]` - Change directory
- `ls` - List files
- `info [file]` - Show file information
- `preview [file]` - Preview file
- `tree` - Show directory tree

**Shell commands:** You can also run system commands like `grep`, `find`, etc.

## Customization Quick Tips

### Change Exit Key

Edit `~/.cupidfmrc`:

```bash
key_exit=27  # Use Esc instead of F1 (27 is ASCII for Esc)
```

### Add Custom Keybindings

```bash
key_search=^G  # Change search to Ctrl+G
```

Restart CupidFM to apply changes.

## Common Tasks

### Task 1: Copy Multiple Files

1. Navigate to first file, press `Ctrl+C`
2. Navigate to second file, press `Ctrl+C`
3. Navigate to destination
4. Press `Ctrl+V` for each file

### Task 2: Quick File Info

Select a file and press `Ctrl+T` to see:
- File size
- Permissions
- Modification time
- MIME type

### Task 3: Open File in External Editor

Use the command console:
```
cupidfm> !vim file.txt
cupidfm> !code file.py
```

The `!` prefix runs external commands.

## Tips & Tricks

💡 **Tip 1:** Use `Tab` frequently to switch panes - preview shows file contents instantly

💡 **Tip 2:** The status bar at the bottom shows notifications and current path

💡 **Tip 3:** For long directory paths, scroll horizontally using the editor when needed

💡 **Tip 4:** Archives preview works on huge files without extraction - very fast!

💡 **Tip 5:** Symlinks show their target in the preview pane

## Troubleshooting

**Q: How do I exit?**  
A: Press `F1` (or change `key_exit` in `~/.cupidfmrc`)

**Q: Files aren't highlighted**  
A: Ensure syntax files are in `~/.cupidfm/syntax/` (see [Syntax Highlighting](Syntax-Highlighting))

**Q: Clipboard doesn't work**  
A: Install `xclip`: `sudo apt install xclip`

**Q: Can't see emoji icons**  
A: Install a Nerd Font and configure your terminal (see [Installation](Installation))

## Next Steps

Now that you know the basics:

- [Keyboard Shortcuts](Keyboard-Shortcuts) - Complete reference
- [Configuration](Configuration-Guide) - Customize everything
- [Syntax Highlighting](Syntax-Highlighting) - Set up code highlighting
- [Plugin System](Plugin-System) - Extend with CupidScript

---

**Navigate:** [← Installation](Installation) | [Next: Keyboard Shortcuts →](Keyboard-Shortcuts)
