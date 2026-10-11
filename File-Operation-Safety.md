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

## Remaining limitations

Saving still normalizes line endings and adds a final newline. Protecting the on-disk original against partial writes also remains unresolved; a replacement policy needs to account for permissions, symlinks and hard links.
