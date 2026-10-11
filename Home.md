# CupidFM Wiki

Welcome to the **CupidFM** documentation! CupidFM is a powerful, terminal-based file manager written in C, featuring syntax highlighting, plugin support, and advanced file operations.

## Quick Links

### Getting Started
- [Installation](Installation.md) - Build and install CupidFM on your system
- [Quick Start](Quick-Start-Guide.md) - Get up and running in just a few minutes
- [Keyboard Shortcuts](Keyboard-Shortcuts.md) - Complete reference of all keybindings

### Configuration & Customization
- [Configuration](Configuration-Guide.md) - Customize CupidFM through `~/.cupidfmrc`
- [Syntax Highlighting](Syntax-Highlighting.md) - Set up and create custom syntax highlighting
- [File Operations](File-Operations.md) - Comprehensive guide to file and directory operations

- [File operation safety](File-Operation-Safety.md) - Known risks, development safeguards, and regression tests

### Advanced Features
- [Plugin System](Plugin-System.md) - Extend CupidFM with CupidScript plugins

## Features

**Modern File Management**
- Fast directory navigation with arrow keys
- File preview with syntax highlighting
- Archive support (tar, zip, 7z, etc.)
- MIME type detection

**Syntax Highlighting**
- Built-in support for C/C++, Bash, Markdown
- Extensible with `.cupidconf` files
- Monokai color scheme
- Advanced features: escape sequences, function calls, typedef detection

**Plugin System**
- CupidScript scripting language
- Hooks for key events, directory changes, selection changes
- Rich API for file operations, editor control, HTTP requests
- Auto-loading from `~/.cupidfm/plugins/`

**File Operations**
- Copy/cut/paste with Ctrl+C/X/V
- Rename with Ctrl+R
- Delete with confirmation (Ctrl+D)
- Create files (Ctrl+N) and directories (Shift+N)
- Edit files in built-in editor (Ctrl+E)

## System Requirements

- **OS:** Linux or POSIX-compliant system (macOS, *BSD, WSL)
- **Terminal:** Any modern terminal with Unicode support
- **Font:** Nerd Font recommended for best icon display

## Quick Installation

```bash
# Install dependencies (Ubuntu/Debian)
sudo apt install build-essential libncurses-dev libmagic-dev libssl-dev \
                 zlib1g-dev libbz2-dev liblzma-dev xclip

# Build
make

# Run
./cupidfm
```

See [Installation](Installation.md) for detailed instructions.

## Community & Support

- **Issues:** [GitHub Issues](https://github.com/cupidthecat/cupidfm/issues)
- **Discussions:** [GitHub Discussions](https://github.com/cupidthecat/cupidfm/discussions)
- **License:** GNU General Public License v3.0

## Quick Tips

Press **F1** to exit  
Use **Tab** to switch between directory and preview panes  
Press **Ctrl+E** to edit files  
Press **Ctrl+N** to create a new file  
Press **Shift+N** to create a new directory

---

**Navigate:** [Next: Installation →](Installation.md)
