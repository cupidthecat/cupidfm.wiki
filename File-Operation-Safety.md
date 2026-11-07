# File operation safety

## Current safeguards

The current `main` source includes the safeguards below. Older builds may still move cut files into temporary storage immediately and delete unpasted files when quitting. Update before using Cut on valuable files.

- File commands receive filenames as separate process arguments and check exit status before recording success.
- Cut records source paths and moves files only during a successful paste. Closing the application or replacing the clipboard before pasting leaves those sources in place.
- Clipboard validation rejects malformed paths and inconsistent names before starting file operations.
- Destination collision checks recognize dangling symlinks as occupied names. Paste skips occupied numbered names, and trash naming avoids overwriting earlier deleted entries.
- Session trash paths must be real directories owned by the effective user, without group or other access. This does not prevent concurrent replacement by a process running as the same user.
- Paste and undo history remain valid when allocation fails.
- Invalid editor ranges leave content, cursor and dirty state unchanged. Failed insertion, replacement and reload operations preserve the existing buffer.
- The editor loader preserves long lines and tabs and rejects embedded NUL bytes.
- Keyboard saving checks write failures before clearing the dirty state or sending a success notification.
- Relative Save As paths use the current file's directory, including the filesystem root. Oversized destinations are rejected before opening.

## Clipboard format

The current build writes `CUPIDFM_CLIP_V3` records with explicit path lengths. This preserves tabs and newlines in filenames. It accepts validated legacy V2 records, derives destination names from source paths, and rejects inconsistent names, parent-directory names, embedded NUL bytes and truncated payloads.

Clipboard access requires `xclip` and a working X11 clipboard.

## Regression tests

Run the default test suite from the repository:

```sh
make test
```

For file-command checks alone:

```sh
make -C tests test-file-commands
```

For history allocation failures:

```sh
make -C tests test_history_allocations
./tests/test_history_allocations
```

The editor tests cover range validation, allocation failures, loading and save errors. CI runs the focused regressions with AddressSanitizer and UndefinedBehaviorSanitizer.

These checks cover the tested paths. They do not establish that the whole application is free of memory errors or filesystem races.

## Editor format and saving

The current `main` source preserves file formatting and stages saves before replacing the destination:

- The editor keeps each line's LF or CRLF separator, including mixed files, and preserves whether the last line has a newline. Empty files and lone carriage returns also round-trip without byte changes. New lines use the file's first separator style, unless pasted text explicitly supplies CRLF.
- Saving writes to a private temporary file in the destination directory. Writing, flushing, metadata copying, file synchronization and close must succeed before the original is replaced. Failed Save As operations keep the previous editor path.
- Existing regular files retain owner, group and mode. Linux saves also preserve extended attributes and remove inherited attributes absent from the original. Saving fails if those attributes cannot be preserved.
- A symlink stays in place and its resolved target is replaced. Hard-linked files, dangling symlinks and special files are refused. New files have private permissions, 0600 further restricted by the process umask.

The destination directory must allow temporary-file creation. Saving checks for changes made while staging but does not lock out other writers or eliminate the final check/replace race. Power-loss durability of the directory entry is not guaranteed.

The tests cover byte preservation, editing and undo metadata, injected allocation and save failures, permissions, symlinks, hard links, competing destinations and temporary-file cleanup.

## Browser rename

On [feature/browser-improvements](https://github.com/cupidthecat/cupidfm/tree/feature/browser-improvements),
renaming refuses an existing destination, including a dangling symbolic link or an empty directory.
Linux uses an atomic rename with replacement disabled. An unchanged name succeeds only if the source
still exists. A selected item keeps its selection under the new path after a successful rename.
