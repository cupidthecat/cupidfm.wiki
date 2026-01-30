# Installation Guide

This guide will help you install and set up CupidFM on your system.

## Prerequisites

### System Requirements

- **Operating System:** Linux (tested on Ubuntu, Debian, Arch)
- **Terminal Emulator:** Any modern terminal with Unicode support
- **Font:** Nerd Font recommended for icons (optional but recommended)

### Required Dependencies

CupidFM requires the following libraries:

- **Build Tools:** `gcc`, `make`
- **ncurses:** Terminal UI library
- **libmagic:** MIME type detection
- **OpenSSL:** HTTPS support for CupidScript
- **zlib, bzip2, xz:** Compression support for archive preview
- **xclip:** Clipboard integration

## Installing Dependencies

### Ubuntu/Debian

```bash
sudo apt update
sudo apt install build-essential libncurses-dev libmagic-dev libssl-dev \
                 zlib1g-dev libbz2-dev liblzma-dev xclip
```

### Arch Linux

```bash
sudo pacman -Syu
sudo pacman -S base-devel ncurses file openssl zlib bzip2 xz xclip
```

**Note:** On Arch Linux, the `file` package provides libmagic.

### Fedora/RHEL

```bash
sudo dnf install gcc make ncurses-devel file-devel openssl-devel \
                 zlib-devel bzip2-devel xz-devel xclip
```

## Installing Nerd Fonts (Recommended)

For the best experience with icons and emojis:

```bash
# Create fonts directory
mkdir -p ~/.local/share/fonts
cd ~/.local/share/fonts

# Download JetBrains Mono Nerd Font
curl -fLO https://github.com/ryanoasis/nerd-fonts/releases/download/v3.1.1/JetBrainsMono.zip
unzip JetBrainsMono.zip
rm JetBrainsMono.zip

# Refresh font cache
fc-cache -fv
```

**Configure your terminal:**
1. Open your terminal settings
2. Set the font to "JetBrainsMono Nerd Font" or "JetBrainsMono Nerd Font Mono"
3. Ensure UTF-8 locale: `export LANG=en_US.UTF-8`

**Alternative Fonts:**
- Noto Color Emoji: `sudo apt install fonts-noto-color-emoji`
- Fira Code Nerd Font
- Hack Nerd Font

## Building CupidFM

### Clone the Repository

```bash
git clone https://github.com/cupidthecat/cupidfm.git
cd cupidfm
```

### Build from Source

```bash
# Using the build script (recommended)
./dev.sh

# Or using make directly
make
```

The build script (`dev.sh`) compiles with additional safety checks:
- Address Sanitizer (detects memory errors)
- Undefined Behavior Sanitizer
- Extra compiler warnings

### Build Without Sanitizers (Release Build)

For production use without debugging overhead:

```bash
make clean
make CFLAGS="-O2 -Wall -Wextra"
```

## Running CupidFM

After building:

```bash
./cupidfm                    # Start in current directory
./cupidfm ~/Documents       # Start in specific directory
./cupidfm /path/to/folder   # Absolute path
```

## Post-Installation Setup

### Create Configuration Directory

CupidFM will auto-create these on first run, but you can set them up manually:

```bash
# Configuration directory
mkdir -p ~/.cupidfm/syntax
mkdir -p ~/.cupidfm/plugins
```

### Install Syntax Highlighting Files

Copy the included syntax files:

```bash
cp c.cupidconf ~/.cupidfm/syntax/
cp bash.cupidconf ~/.cupidfm/syntax/
cp md.cupidconf ~/.cupidfm/syntax/
```

### Generate Default Configuration

On first run, CupidFM will create `~/.cupidfmrc` with default keybindings. To regenerate:

```bash
rm ~/.cupidfmrc
./cupidfm  # Will create new config
```

## Troubleshooting

### Emojis Not Displaying

1. Verify Unicode support:
   ```bash
   echo -e "\xf0\x9f\x93\x81"  # Should show folder emoji
   ```

2. Check locale:
   ```bash
   locale  # Should show UTF-8 encoding
   export LANG=en_US.UTF-8
   ```

3. Try a different terminal emulator:
   - **Good Unicode support:** Alacritty, Kitty, iTerm2, Konsole
   - **Limited support:** xterm, older GNOME Terminal

### Build Errors

**Missing library errors:**
```
fatal error: ncurses.h: No such file or directory
```
**Solution:** Install missing development package (e.g., `libncurses-dev`)

**Link errors:**
```
undefined reference to `magic_open'
```
**Solution:** Install libmagic development package (e.g., `libmagic-dev` or `file-devel`)

### Permission Denied on xclip

If clipboard operations fail:

```bash
sudo apt install xclip  # Ensure xclip is installed
xclip -version          # Verify installation
```

### Performance Issues

If CupidFM is slow:

1. Build without sanitizers (release build)
2. Check for very large directories (>10,000 files)
3. Ensure no disk I/O errors in logs (`log.txt`)

## Uninstallation

```bash
# Remove binary
rm ./cupidfm

# Remove configuration (optional)
rm -rf ~/.cupidfm
rm ~/.cupidfmrc
```

## Next Steps

- [Quick Start Guide](Quick-Start.md) - Learn the basics
- [Configuration](Configuration.md) - Customize CupidFM
- [Keyboard Shortcuts](Keyboard-Shortcuts.md) - Learn the keybindings

---

**Navigate:** [← Home](Home.md) | [Next: Quick Start →](Quick-Start.md)
