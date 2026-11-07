# Configuration Guide

On [feature/browser-improvements](https://github.com/cupidthecat/cupidfm/tree/feature/browser-improvements), new configurations use the Vim browser profile. See the [browser guide](Browser-Guide) for its
keys, three-pane layout, persistent selections, and background tasks. The bindings below describe
the original profile, selected with keymap=cupidfm or --keymap=cupidfm. Existing configurations
keep that profile unless changed.


Configure CupidFM through `~/.cupidfmrc` and configuration directories.

## Configuration File Location

CupidFM uses a single configuration file:

```
~/.cupidfmrc
```

## Auto-Generated Configuration

On first run, CupidFM automatically creates `~/.cupidfmrc` with default settings. A popup will inform you:

```
Configuration file created at:
/home/username/.cupidfmrc

You can edit this file to customize keybindings.
Restart CupidFM after making changes.
```

## Configuration File Format

The config file uses a simple `key=value` format:

```ini
# This is a comment
key_name=value

# Blank lines are ignored

# Multiple assignments
key_up=KEY_UP
key_down=KEY_DOWN
```

### Rules

1. Lines starting with `#` are comments
2. Blank lines are ignored
3. Format: `key=value` (no spaces around `=`)
4. Changes require restart

## Default Configuration

```ini
# Browser Mode - Directory Navigation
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

# Search and Selection
key_search=^F
key_select_all=^A

# History
key_undo=^Z
key_redo=^Y

# Advanced Features
key_permissions=^P
key_console=^O

# Editor Mode - Text Editing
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

## Key Format Reference

### Special Keys

```ini
KEY_UP          # Up arrow
KEY_DOWN        # Down arrow
KEY_LEFT        # Left arrow
KEY_RIGHT       # Right arrow
KEY_BACKSPACE   # Backspace
KEY_ENTER       # Enter/Return
KEY_DELETE      # Delete
KEY_HOME        # Home
KEY_END         # End
KEY_PPAGE       # Page Up
KEY_NPAGE       # Page Down
```

### Function Keys

```ini
F1, F2, ... F63
KEY_F(1), KEY_F(2), ... KEY_F(63)
```

Function numbers must be 1 through 63, with no trailing characters. Names such as `KEY_SLEFT`, `KEY_SRIGHT`, `KEY_SHOME`, and `KEY_SEND` retain their named Shift-key bindings when saved.

### Control Keys

Use `^` prefix for Ctrl combinations:

```ini
^A    # Ctrl+A
^C    # Ctrl+C
^S    # Ctrl+S
^Z    # Ctrl+Z
```

### Shift Combinations

```ini
Shift+N    # Shift+N
Shift+A    # Shift+A
```

### ASCII Values

Use decimal ASCII codes:

```ini
27    # Escape
9     # Tab
32    # Space
```

### Regular Characters

```ini
a, b, c, ...   # Single characters
/, ?, ., ...   # Special characters
```

## Common Customizations

### Vim-like Navigation

```ini
key_up=k
key_down=j
key_left=h
key_right=l
```

### Emacs-like Keys

```ini
key_up=^P
key_down=^N
key_left=^B
key_right=^F
key_exit=^X^C
```

### Change Exit Key to Esc

```ini
key_exit=27  # 27 is ASCII for Esc
```

### Alternative Search Key

```ini
key_search=/  # Use / like Vim
```

### Custom Save Key

```ini
edit_save=^W  # Ctrl+W to save
```

## Configuration Sections

### Browser Keys (`key_*`)

Controls for directory navigation and file operations:

- `key_up`, `key_down`, `key_left`, `key_right` - Navigation
- `key_tab` - Switch panes
- `key_exit` - Exit application
- `key_edit` - Open editor
- `key_copy`, `key_cut`, `key_paste` - Clipboard
- `key_delete`, `key_rename` - File management
- `key_new`, `key_new_dir` - Create files/folders
- `key_search` - Fuzzy search
- `key_select_all` - Select all
- `key_undo`, `key_redo` - History
- `key_permissions` - Edit permissions
- `key_console` - Command console

### Editor Keys (`edit_*`)

Controls for text editing mode:

- `edit_up`, `edit_down`, `edit_left`, `edit_right` - Cursor movement
- `edit_save` - Save file
- `edit_quit` - Exit editor
- `edit_backspace` - Delete character
- `edit_copy`, `edit_cut`, `edit_paste` - Text clipboard
- `edit_select_all` - Select all text
- `edit_undo`, `edit_redo` - Edit history

## Configuration Directories

### Syntax Highlighting

```
~/.cupidfm/syntax/
```

Place `.cupidconf` files here for custom syntax highlighting.

### Plugins

```
~/.cupidfm/plugins/
~/.cupidfm/plugin/
```

CupidScript plugin files (`.cs`) are auto-loaded from these directories.

### Directory Structure

```
~/.cupidfm/
├── syntax/
│   ├── c.cupidconf
│   ├── bash.cupidconf
│   └── python.cupidconf
├── plugins/
│   ├── git-status.cs
│   └── quick-notes.cs
└── plugin/  (alternative location)
```

## Advanced Configuration

### Conditional Keybindings

CupidFM doesn't support conditional keybindings in the config file, but you can achieve this with plugins:

```cs
// ~/.cupidfm/plugins/conditional-keys.cs
fn on_key(key) {
    let cwd = fm.cwd();
    
    // Custom behavior in /tmp
    if (contains(cwd, "/tmp") && key == "d") {
        fm.notify("Quick delete in /tmp");
        // Custom delete logic
        return true;
    }
    
    return false;
}
```

### Multiple Configurations

Use shell aliases for different configs:

```bash
# In ~/.bashrc or ~/.zshrc
alias cfm='./cupidfm'
alias cfm-vim='CUPIDFM_CONFIG=~/.cupidfmrc-vim ./cupidfm'
```

Then modify CupidFM to check `CUPIDFM_CONFIG` environment variable.

## Troubleshooting

### Configuration Not Loading

**Problem:** Changes don't take effect

**Solutions:**
1. Restart CupidFM completely
2. Check syntax (no spaces around `=`)
3. Verify file location: `~/.cupidfmrc`
4. Check permissions: `chmod 644 ~/.cupidfmrc`

### Invalid Key Values

**Problem:** Key doesn't work or causes error

**Solutions:**
1. Use exact key names (`KEY_UP`, not `UP`)
2. Check log.txt for errors
3. Test with simple keys first (`a`, `b`)
4. Verify Ctrl keys use `^` prefix

### Keybinding Conflicts

**Problem:** Multiple functions bound to same key

**Solution:** CupidFM uses the first match. Order in file matters for plugins.

### Reset to Defaults

```bash
# Backup current config
mv ~/.cupidfmrc ~/.cupidfmrc.backup

# Restart CupidFM to generate new defaults
./cupidfm
```

## Configuration Examples

### Minimal Configuration

Just the essentials:

```ini
key_up=KEY_UP
key_down=KEY_DOWN
key_left=KEY_LEFT
key_right=KEY_RIGHT
key_exit=F1
edit_save=^S
edit_quit=^Q
```

### Power User Configuration

Optimized for speed:

```ini
# Fast navigation with Vim keys
key_up=k
key_down=j
key_left=h
key_right=l

# Quick access
key_exit=27          # Esc to exit
key_search=/         # / for search
key_new=^N
key_delete=^D
key_copy=^C
key_paste=^V

# Editor with Vim-like save
edit_save=:w         # Not actually supported, use ^S
edit_quit=:q         # Not actually supported, use ^Q

# Standard editor keys
edit_save=^S
edit_quit=^Q
edit_copy=^C
edit_paste=^V
```

### Gaming-Style WASD

```ini
# WASD navigation
key_up=w
key_down=s
key_left=a
key_right=d

# Space to enter
key_right=Space

# Other bindings remain default
key_exit=F1
key_edit=^E
```

## Best Practices

1. **Comment your changes** - Future you will thank you
2. **Keep backups** - Copy config before major changes
3. **Test incrementally** - Change one binding at a time
4. **Use mnemonics** - Choose memorable keys
5. **Document custom bindings** - Add comments explaining non-obvious choices

## Validation

To verify your configuration is valid:

```bash
# Check for syntax errors
grep -v '^#' ~/.cupidfmrc | grep -v '^$' | grep -v '='
# Should return nothing if all lines are valid

# View active configuration
grep -v '^#' ~/.cupidfmrc | grep -v '^$'
```

---

**Navigate:** [← Keyboard Shortcuts](Keyboard-Shortcuts) | [Next: File Operations →](File-Operations)
