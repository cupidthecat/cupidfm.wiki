# CupidFM

CupidFM is a terminal file manager with directory navigation, text and image previews, an editor, Git status indicators, and CupidScript plugins.

## Start here

- [Installation](Installation): dependencies, source builds, startup directories, and tests.
- [Quick start](Quick-Start-Guide): navigating and using the interface.
- [Browser guide](Browser-Guide): panes, selection, tabs, tasks, shortcuts, and current limits.
- [Keyboard shortcuts](Keyboard-Shortcuts): default bindings.
- [Configuration](Configuration-Guide): settings and key names.

## Reference

- [File operations](File-Operations) and [file operation safety](File-Operation-Safety).
- [Openers and batch operations](Openers-and-Renaming): MIME rules, open-with, reviewed rename and creation lists.
- [Archive extraction](Archive-Extraction): background jobs, output folders, cancellation, and limits.
- [File information](File-Information): metadata fields, file navigation, and copying values.
- [Plugins](Plugin-System): hooks, file manager APIs, and editor access.
- [Syntax highlighting](Syntax-Highlighting): language definitions.
- [Development](Development): tests, vector ownership, and preview caches.
- [Performance](Performance): text preview read budgets and benchmark commands.
- [Libraries and builds](Libraries-and-Builds): source pins, archive formats, Git status, and validation.

Build with `make -j`, then run `./cupidfm` or `./cupidfm /path/to/directory`. The browser guide covers [feature/browser-improvements](https://github.com/cupidthecat/cupidfm/tree/feature/browser-improvements), where new configurations use Vim keys and q exits. The original profile uses F1; existing configurations keep their bindings.

The [reference and roadmap](Reference) contains the detailed material moved out of the README.
