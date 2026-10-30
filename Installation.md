# Installation

CupidFM is a terminal file manager written in C. Use a terminal with Unicode support and a UTF-8 locale. A font with the displayed symbols improves icon rendering.

## Dependencies

On Ubuntu or Debian:

```sh
sudo apt update
sudo apt install build-essential libncurses-dev libmagic-dev libssl-dev openssl \
    zlib1g-dev libbz2-dev liblzma-dev xclip python3
```

On Arch Linux:

```sh
sudo pacman -Syu
sudo pacman -S base-devel ncurses file openssl zlib bzip2 xz xclip python
```

On Fedora:

```sh
sudo dnf install gcc make ncurses-devel file-devel openssl-devel \
    zlib-devel bzip2-devel xz-devel xclip python3
```

`xclip` provides clipboard integration when an X display is available. Python is used by the regression suites. The bundled library tests also use GNU tar.

## Build and run

```sh
git clone https://github.com/cupidthecat/cupidfm.git
cd cupidfm
make -j
./cupidfm
```

The default build uses `-O2 -g`. Each bundled library builds from its source folder under `lib/`; prebuilt static archives are unnecessary. Compiler and linker flags select separate build directories, so switching configurations does not reuse incompatible objects.

Choose a starting directory or read help without opening the terminal interface:

```sh
./cupidfm ~/Documents
./cupidfm "/path/with spaces"
./cupidfm -- ./-directory
./cupidfm --help
```

Invalid arguments return status 2. An inaccessible directory returns status 1 before curses starts. Inside the interface, F1 exits with the default bindings.

## Tests and sanitizer builds

```sh
make test
make -j2 test-libs
python3 tests/test_terminal_smoke.py
```

The terminal test uses an isolated home directory and exercises startup paths, plugin aliases, reloads, and shutdown.

```sh
make -j CFLAGS='-Wall -Wextra -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer'
python3 tests/test_terminal_smoke.py
```

`./dev.sh` builds with sanitizers and prompts before launching. Return to the default optimized build with `make -j`.

## Configuration

On first run CupidFM creates its configuration under `~/.cupidfmrc` and `~/.cupidfm/`. Back up an existing configuration before replacing it. See the [configuration guide](Configuration-Guide), [keyboard shortcuts](Keyboard-Shortcuts), and [plugin reference](Plugin-System).

The [library integration page](Libraries-and-Builds) records supported behavior and links to each original library.
