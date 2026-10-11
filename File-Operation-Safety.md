# File operation safety

## Audit fixes awaiting merge

These fixes are proposed in pull requests. They are not yet on `main`.

- [PR #16](https://github.com/cupidthecat/cupidfm/pull/16) passes filenames as process arguments instead of shell text, checks command exit status, and fixes linking against the bundled libraries.
- [PR #19](https://github.com/cupidthecat/cupidfm/pull/19) leaves cut files in their original location until Paste succeeds. It also validates clipboard payloads and adds a length-delimited format for filenames containing tabs or newlines.
- [PR #21](https://github.com/cupidthecat/cupidfm/pull/21) keeps paste and undo history valid when memory allocation fails. It checks filename copies and constructs replacement records before releasing existing records.

- [PR #23](https://github.com/cupidthecat/cupidfm/pull/23) preserves existing dangling symlinks during move, copy and paste. Paste skips occupied numbered names and rejects truncated paths or unexpected lookup errors.

- [PR #25](https://github.com/cupidthecat/cupidfm/pull/25) prevents trash-name collisions from overwriting earlier deleted entries and handles broken symlinks during delete and undo.
- [PR #27](https://github.com/cupidthecat/cupidfm/pull/27) rejects pre-existing session trash paths that are symlinks, belong to another user, or allow group or other access. This does not prevent concurrent replacement by a process running as the same user.
- [PR #29](https://github.com/cupidthecat/cupidfm/pull/29) validates editor range endpoints before accessing line buffers or subtracting from integer coordinates. Invalid delete and replace ranges leave content, cursor and dirty state unchanged.

- [PR #31](https://github.com/cupidthecat/cupidfm/pull/31) prepares editor insert and replacement text before changing the live buffer. Allocation failures preserve content, capacity, cursor and dirty state.

- [PR #34](https://github.com/cupidthecat/cupidfm/pull/34) shares an allocation-safe loader between initial open and reload. It preserves long lines and tabs, rejects embedded NUL bytes and leaves the previous buffer intact on read or allocation failure.

- [PR #35](https://github.com/cupidthecat/cupidfm/pull/35) routes keyboard Save through checked write handling and keyboard Enter through allocation-safe insertion. Failed saves no longer clear the dirty state or send a success notification, and optional stream cleanup is guarded.

The pull requests are stacked in this order: #16, #19, #21, #23, #25, #27, #29, #31, #34, #35. Check each pull request for its latest CI result and merge status.

## Cut warning for the current main branch

Before the #19 fix, Cut moves files into temporary storage immediately. Quitting cleans that storage up, which can permanently delete files that have not been pasted. Avoid cutting valuable files on this version. Copy them, verify the destination, and then remove the original when you are ready.

The fixed behavior records the source paths on the clipboard and moves files only during a successful paste. Closing CupidFM or replacing the clipboard before pasting leaves those source files in place.

## Clipboard format

The #19 branch writes `CUPIDFM_CLIP_V3` records with explicit path lengths. This preserves tabs and newlines in filenames. It accepts validated legacy V2 records, derives destination names from source paths, and rejects inconsistent names, parent-directory names, embedded NUL bytes and truncated payloads before starting file operations.

Clipboard access still requires `xclip` and a working X11 clipboard.

## Regression tests

On the corresponding fix branch, run the default tests:

```sh
make test
```

For file-command checks alone:

```sh
make -C tests test-file-commands
```

The history-allocation regression is included in #21:

```sh
make -C tests test_history_allocations
./tests/test_history_allocations
```

It injects failures into allocation and filename-copy calls, checks that existing history remains valid, and covers empty paste logs, single-item and multi-item undo replacements, direct cloning and self-cloning. CI builds and runs this test with AddressSanitizer and UndefinedBehaviorSanitizer.

These checks cover the tested file-operation and history paths. They do not establish that the whole application is free of memory errors or filesystem races.

## Remaining editor findings

[Issue #32](https://github.com/cupidthecat/cupidfm/issues/32) includes line-ending and final-newline preservation, which remain unresolved. PR #34 fixes the reproduced 1000-byte line splitting, tab conversion and reload buffer replacement failures.

[Issue #33](https://github.com/cupidthecat/cupidfm/issues/33) tracks keyboard save error handling and protection of the on-disk original against partial writes. PR #35 addresses error reporting; protecting the original needs a replacement policy that accounts for permissions, symlinks and hard links.
