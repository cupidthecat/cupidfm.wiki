# Libraries and builds

CupidFM keeps each project library in its own `lib/<name>/` folder. [`lib/sources.json`](https://github.com/cupidthecat/cupidfm/blob/feature/browser-improvements/lib/sources.json) records the upstream commit for each snapshot. Update the original library first, test it there, then refresh the snapshot and run CupidFM's integration tests.

| Library | Purpose | Reference |
| --- | --- | --- |
| CupidArchive | Archive listing and compressed previews | [Wiki](https://github.com/cupidthecat/cupidarchive/wiki) |
| CupidMIME | Bounded byte detection, with libmagic refinement | [Wiki](https://github.com/cupidthecat/cupidMIME/wiki) |
| CupidConf | Configuration parsing | [Wiki](https://github.com/cupidthecat/cupidconf/wiki) |
| CupidGit | Working tree status against the index | [Wiki](https://github.com/cupidthecat/cupidgit/wiki) |
| CupidImage | Image decoding and terminal rendering | [Repository](https://github.com/cupidthecat/cupidimage) |
| CupidScript | Plugins and host APIs | [Wiki](https://github.com/cupidthecat/cupidscript/wiki) |

## MIME routing

CupidFM uses CupidMIME for recognized binary formats and supported XML subtypes. SVG stays an
image; XHTML, Atom, and RSS keep text previews. Generic XML and dynamic ELF allow libmagic to
refine the result. ELF relocatable objects, executables, and core dumps have specific types.
The ELF header cannot by itself distinguish shared libraries from position-independent
executables. libmagic also supplies source-language types, descriptions, and encodings.

The native detector skips directories, FIFOs, and device nodes. The preview dispatcher also
rejects special files, regardless of their extension. CupidMIME's wiki records the format
checks and limits; a detected type does not validate the whole file.

## Archive previews

CupidArchive detects the decoded container instead of relying on a filename extension alone. A ZIP inside gzip is displayed as an archive; a standalone gzip stream is displayed as a compressed file. Read errors are shown in the preview. Empty archives and the end of a scrolled listing have separate messages.

Supported readers include TAR with GNU/PAX sparse variants, Store/Deflate ZIP with ZIP64 and local-header recovery, multi-file and solid 7z using one Copy/LZMA1/LZMA2 coder per folder, and gzip/bzip2/xz wrappers. 7z encryption, multiple volumes, coder/filter chains, anti-items, and Unix special-file records remain unsupported. The preview displays at most 1,000 entries. Standalone compressed files show `?` while their decoded length is unknown.

CupidFM now uses the archive library in cancellable extraction jobs. The [extraction guide](Archive-Extraction) covers destination choice, private staging, collision suffixes, metadata, and cleanup. The original archive library provides extraction and resource limits. See its wiki for destination traversal, staged writes, partial extraction behavior, and unsupported formats.

## Git indicators

CupidGit reads SHA-1 Git indexes in versions 2, 3, and 4, including linked worktrees and repositories without an index yet. It refreshes the index when it changes and compares tracked content and executable modes. Symlinks retain their own path identity.

These indicators compare the working tree against the index. They do not report staged changes against HEAD. Ignore rules, clean filters, and submodule aggregation are not implemented. Unsupported split/sparse-directory or SHA-256 indexes fail instead of producing invented status.

## Build outputs and checks

The application Makefile builds each static library from source. Output directories include a hash of the compiler and flags. Normal and sanitizer builds can coexist; `make clean` removes generated outputs.

`make test` checks application behavior. `make test-libs` runs all bundled library suites. The terminal smoke test checks the CLI, plugin compatibility calls, and F1 shutdown. Hosted checks also build the full application with AddressSanitizer and UndefinedBehaviorSanitizer.

## Source verification and formatting

Each pin records the upstream commit and root Git tree hash. CI checks the committed library directories against those tree hashes without fetching dependencies. The comparison covers file names, contents, modes, and symlinks, including extra tracked files. Generated binaries and Python caches belong in local build outputs.

```sh
python3 tools/verify_library_sources.py
```

To also check the pinned commits against local upstream clones, pass `--upstream-root /path/to/library-clones`. The clone folder names must match the library names in `lib/sources.json`.

All six libraries and CupidFM share the requested LLVM-based `.clang-format` settings. CupidFM and five libraries use clang-format 18; CupidImage pins its formatter version in `.clang-format-version` (23.1.3 for this snapshot). Library formatting is applied upstream, then copied here with the matching source pin. CupidImage now includes its merged decoder/conformance update and the output-equivalent Sixel optimization. CupidFM keeps the complete upstream tree, including the reorganized codec folders and tests. See [Development](Development) for the formatter command.

## Image preview integration

CupidFM fits images to the pixel viewport, retains bounded thumbnails/encoded output, and invalidates file/geometry/repaint changes. Kitty uploads use a dedicated image ID and no longer send full-resolution pixels for a small pane. ANSI preserves the character-cell aspect ratio. Sixel output keeps its colors and dithering while avoiding a duplicate nearest-palette pass upstream.

The build watches nested library C files and headers. `python3 tests/test_library_dependencies.py` verifies that those edits invalidate the built archive. See [Performance](Performance) for the paired PTY workload and [Development](Development) for memory budgets and invalidation behavior.
