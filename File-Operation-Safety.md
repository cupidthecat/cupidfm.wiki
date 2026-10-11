# File operation safety

## Current main-branch warnings

Cut moves files into temporary storage immediately. Quitting cleans that storage up, which can permanently delete files that have not been pasted. Until your build includes deferred cutting, copy valuable files, verify the destination, and then remove the original when you are ready.

The editor can change long lines, tabs, line endings and the final newline during loading and saving. Keep a backup of files whose exact formatting matters. A failed save can also leave the on-disk file partly written or truncated.

## Development-build safeguards

The audit development build includes the safeguards below. They are not yet part of the default `main` build.

- File commands receive filenames as separate process arguments and check exit status before recording success.
- Cut records source paths and moves files only during a successful paste. Closing the application or replacing the clipboard before pasting leaves those sources in place.
- Clipboard validation rejects malformed paths and inconsistent names before starting file operations.
- Move, copy and paste preserve occupied destination names, including dangling symlinks. Trash naming avoids overwriting earlier deleted entries.
- Session trash paths must be real directories owned by the effective user, without group or other access. This does not prevent concurrent replacement by a process running as the same user.
- Paste and undo history remain valid when allocation fails.
- Invalid editor ranges leave content, cursor and dirty state unchanged. Failed insertion, replacement and reload operations preserve the existing buffer.
- The editor loader preserves long lines and tabs and rejects embedded NUL bytes.
- Keyboard saving checks write failures before clearing the dirty state or sending a success notification.
- Relative Save As paths use the current file's directory, including the filesystem root. Oversized destinations are rejected before opening.

## Clipboard format

The development build writes `CUPIDFM_CLIP_V3` records with explicit path lengths. This preserves tabs and newlines in filenames. It accepts validated legacy V2 records, derives destination names from source paths, and rejects inconsistent names, parent-directory names, embedded NUL bytes and truncated payloads.

Clipboard access requires `xclip` and a working X11 clipboard.

## Regression tests

The audit development build includes these checks in the default suite:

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
