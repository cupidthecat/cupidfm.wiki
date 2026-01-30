# CupidFM Wiki

Welcome to the **CupidFM** documentation! CupidFM is a powerful, terminal-based file manager written in C, featuring syntax highlighting, plugin support, and advanced file operations.

![CupidFM Preview](../img/preview2.png)

## Quick Links

### Getting Started
- [Installation](Installation.md) - Build and install CupidFM
- [Quick Start Guide](Quick-Start.md) - Get up and running in minutes
- [Keyboard Shortcuts](Keyboard-Shortcuts.md) - Complete keybinding reference

### Configuration
- [Configuration Guide](Configuration.md) - Customize CupidFM to your needs
- [Syntax Highlighting](Syntax-Highlighting.md) - Set up and customize code highlighting
- [Custom Keybindings](Custom-Keybindings.md) - Remap keys to your preference

### Advanced Features
- [Plugin System](Plugin-System.md) - Extend CupidFM with CupidScript
- [CupidScript API](CupidScript-API.md) - Complete plugin API reference
- [File Operations](File-Operations.md) - Copy, move, delete, and more

### Development
- [Contributing](Contributing.md) - How to contribute to CupidFM
- [Testing & Performance](Testing-and-Performance.md) - Test suite and benchmarks
- [Architecture](Architecture.md) - Project structure and design

## Features at a Glance

**Modern File Management**
- Fast directory navigation with arrow keys
- File preview with syntax highlighting
- Archive support (tar, zip, 7z, etc.)
- MIME type detection

**Syntax Highlighting**
- Built-in support for C/C++, Bash, Markdown
- Extensible with `.cupidconf` files
- Monokai color scheme
- Escape sequence highlighting

**Plugin System**
- CupidScript scripting language
- Hooks for key events, directory changes
- Rich API for file operations
- Auto-loading from `~/.cupidfm/plugins/`

**High Performance**
- Optimized data structures
- Lazy loading for large directories
- Memory-safe (zero leaks)
- Cold cache handling

**File Operations**
- Copy/cut/paste (Ctrl+C/X/V)
- Rename (Ctrl+R)
- Delete with confirmation (Ctrl+D)
- Batch operations
- Undo/redo support

## System Requirements

- **OS:** Linux (POSIX-compliant systems)
- **Terminal:** Unicode and emoji support recommended
- **Font:** Nerd Font for best icon display

## Quick Installation

```bash
# Install dependencies (Ubuntu/Debian)
sudo apt install build-essential libncurses-dev libmagic-dev libssl-dev \
                 zlib1g-dev libbz2-dev liblzma-dev xclip

# Build
./dev.sh

# Run
./cupidfm
```

See [Installation](Installation.md) for detailed instructions.

## Community & Support

- **Issues:** [GitHub Issues](https://github.com/cupidthecat/cupidfm/issues)
- **Discussions:** [GitHub Discussions](https://github.com/cupidthecat/cupidfm/discussions)
- **License:** GNU General Public License v3.0

## Quick Tips

💡 Press **F1** to exit  
💡 Use **Tab** to switch between directory and preview panes  
💡 Press **Ctrl+E** to edit files  
💡 Press **Ctrl+F** for fuzzy search  
💡 Use **Ctrl+O** to open the command console

---

**Navigate:** [Next: Installation →](Installation.md)
