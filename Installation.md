# Installation

Use a Unicode terminal and a UTF-8 locale. These instructions cover
[feature/browser-improvements](https://github.com/cupidthecat/cupidfm/tree/feature/browser-improvements).
The [browser guide](Browser-Guide) describes its controls and remaining work.

## Dependencies

On Debian or Ubuntu:

~~~sh
sudo apt update
sudo apt install build-essential clang pkg-config libglib2.0-dev libncurses-dev \
    libmagic-dev libssl-dev openssl zlib1g-dev libbz2-dev liblzma-dev \
    xclip wl-clipboard fd-find ripgrep fzf zoxide python3 curl unzip
~~~

On Arch Linux:

~~~sh
sudo pacman -Syu
sudo pacman -S base-devel clang pkgconf glib2 ncurses file openssl zlib bzip2 xz \
    xclip wl-clipboard fd ripgrep fzf zoxide python curl unzip
~~~

On Fedora:

~~~sh
sudo dnf install clang make pkgconf-pkg-config glib2-devel ncurses-devel \
    libmagic-devel openssl-devel openssl zlib-devel bzip2-devel xz-devel \
    xclip wl-clipboard fd-find ripgrep fzf zoxide python3 curl unzip
~~~

Clang builds the C sources. GLib/GIO supplies file tasks and cancellation. fd or fdfind supports
recursive filename search, and ripgrep supplies content search. fzf and zoxide provide interactive
navigation; configure zoxide in your shell to populate its directory history.

Wayland text copying uses wl-copy, and X11 uses xclip. With neither available, text copying can
use OSC 52 in a supporting terminal. File yanks also remain in the process for copying between
tabs. Python and GNU tar are used by tests.

## Build and run

~~~sh
git clone https://github.com/cupidthecat/cupidfm.git
cd cupidfm
git checkout feature/browser-improvements
make -j CC=clang
./cupidfm
~~~

The default build uses -O2 -g. Libraries build from their pinned source folders under lib/.
Compiler and linker flags select separate output directories.

~~~sh
./cupidfm ~/Documents
./cupidfm src/app/main.c ~/Documents
./cupidfm -- ./-directory
./cupidfm --help
~~~

Up to nine files or directories open in separate tabs. Files reveal their names in parent
directories, with the first tab active. Relative arguments use the launch directory.
Invalid arguments return status 2. Missing, inaccessible, or oversized entries return status 1
before curses starts.

New configurations use Vim browser keys: q exits, t then t creates a tab, and F1 opens help.
Existing configurations keep their bindings; the original profile uses F1 to exit.
Use --keymap=vim or --keymap=cupidfm to choose explicitly.

## Install

Running bash install.sh installs the dependencies, builds with Clang, copies the binary to
/usr/bin/cupidfm, and installs the syntax definitions under /usr/share/cupidfm/syntax.
The script also downloads JetBrainsMono Nerd Font. It needs sudo for system packages and files.

For a local build, syntax definitions load beside the checkout binary. See
[Syntax highlighting](Syntax-Highlighting) for overrides and installation paths.

## Tests and sanitizer builds

~~~sh
make test CC=clang
make -j2 test-libs CC=clang
python3 tests/test_terminal_smoke.py
python3 tests/test_browser_smoke.py
python3 tests/test_cli_output.py
python3 tests/test_open_bulk_smoke.py
python3 tests/test_recursive_search.py
python3 tests/test_jump_smoke.py
~~~

The terminal tests isolate their home directories and use fixtures for file operations, tabs,
search, opening, and navigation. Search and jump tests need the runtime tools listed above.

~~~sh
make -j CC=clang CFLAGS='-Wall -Wextra -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer'
python3 tests/test_cli_output.py
~~~

Return to the optimized build with make -j CC=clang.

## Configuration

CupidFM creates ~/.cupidfmrc and ~/.cupidfm/ on first run. See the
[configuration guide](Configuration-Guide), [keyboard shortcuts](Keyboard-Shortcuts),
[openers and batch operations](Openers-and-Renaming), and [plugin reference](Plugin-System).
The [library integration page](Libraries-and-Builds) links to each upstream library.
