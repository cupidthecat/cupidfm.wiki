# File Operations

Warning: the current main branch can delete unpasted cut files when CupidFM exits. See [File operation safety](File-Operation-Safety.md) for the proposed fix and version-specific behavior.

Comprehensive guide to file and directory operations in CupidFM.

## Basic Operations

### Copying Files

**Copy a single file:**

1. Navigate to the file
2. Press `Ctrl+C` to copy
3. Navigate to destination directory
4. Press `Ctrl+V` to paste

**Status:**
- "File copied to clipboard" appears when you copy
- "Pasted: filename" appears after paste

### Moving Files (Cut & Paste)

**Move a file:**

1. Navigate to the file
2. Press `Ctrl+X` to cut
3. Navigate to destination directory
4. Press `Ctrl+V` to paste

**Difference from Copy:**
- Cut removes the original file after pasting
- Copy keeps the original file

### Creating Files

**Create a new file:**

1. Press `Ctrl+N`
2. Enter the filename in the prompt
3. Press Enter

The file is created empty in the current directory.

### Creating Directories

**Create a new directory:**

1. Press `Shift+N`
2. Enter the directory name
3. Press Enter

### Renaming

**Rename a file or directory:**

1. Navigate to the item
2. Press `Ctrl+R`
3. Enter the new name
4. Press Enter

**Tips:**
- Include file extension in new name
- Use absolute path to move and rename simultaneously

### Deleting

**Delete a file or directory:**

1. Navigate to the item
2. Press `Ctrl+D`
3. Confirm with `y` (or cancel with `n`)

**Warning:** Deletion is permanent and cannot be undone with `Ctrl+Z`!

## Advanced Operations

### Undo and Redo

**Undo the last operation:**

Press `Ctrl+Z`

**Redo a previously undone operation:**

Press `Ctrl+Y`

**Supported operations:**
- File creation
- File rename
- File move (cut/paste)
- Directory creation

**Not supported:**
- File deletion (permanent)
- File copy (doesn't modify original)

### Batch Operations

**Select multiple files:**

1. Press `Ctrl+A` to select all in current directory
2. Perform operations on the selection

**Note:** Full batch operations (multiple file copy/move) may require plugins.

### File Permissions

**Change file permissions:**

1. Navigate to the file
2. Press `Ctrl+P`
3. Enter new permissions (e.g., `755`, `644`)
4. Press Enter

**Common Permission Values:**
- `644` - Read/write for owner, read-only for others (files)
- `755` - Read/write/execute for owner, read/execute for others (directories)
- `600` - Read/write for owner only (private files)
- `777` - Full permissions for everyone (not recommended)

## Working with Archives

### Viewing Archive Contents

CupidFM can preview archives without extraction:

**Supported formats:**
- `.tar`, `.tar.gz`, `.tgz`
- `.tar.bz2`, `.tbz2`
- `.tar.xz`, `.txz`
- `.zip`
- `.7z`

**How to preview:**
1. Navigate to an archive file
2. View contents in the preview pane
3. Files and directories are listed with sizes

### Extracting Archives

Use the command console (`Ctrl+O`):

```bash
cupidfm> !tar -xzf archive.tar.gz
cupidfm> !unzip archive.zip
cupidfm> !7z x archive.7z
```

The `!` prefix runs external commands.

## Working with Symlinks

### Creating Symlinks

Use the command console:

```bash
cupidfm> !ln -s /path/to/target linkname
```

### Following Symlinks

- Navigate to a symlink and press Right Arrow
- CupidFM automatically follows symlinks to their target
- The preview pane shows the symlink target

### Symlink Information

Select a symlink to see:
- Symlink path
- Target path
- Whether target exists
- Target permissions (if exists)

## File Information

### Quick Info

**View file details:**

Press `Ctrl+T` while a file is selected

**Information shown:**
- File size
- Permissions (rwxrwxrwx)
- Owner and group
- Modification time
- MIME type
- For symlinks: target path

### MIME Type Detection

CupidFM uses `libmagic` to detect file types:

- True file type detection (not just extension)
- Works for files without extensions
- Identifies binary vs. text files
- Detects specific formats (PDF, JPEG, etc.)

## Clipboard Integration

### System Clipboard

CupidFM integrates with system clipboard via `xclip`:

**Copy file path to clipboard:**
```bash
# Install xclip first
sudo apt install xclip

# Use Ctrl+C to copy file
# File path is available in system clipboard
```

**Paste from system clipboard:**

If you've copied a file path externally, you can paste it in CupidFM's command console.

### Clipboard Limitations

- Requires `xclip` installed
- X11 display required (won't work in pure TTY)
- Clipboard is file-path based, not content-based

## Directory Operations

### Directory Size Calculation

**View directory size:**

Select a directory - CupidFM calculates size in background:

```
📁 large_directory/  [Calculating... 15.3 MB so far]
```

**Features:**
- Non-blocking background calculation
- Shows progress in real-time
- Handles very large directories
- Skips pseudo-filesystems (`/proc`, `/sys`)

### Directory Tree

**View directory structure:**

Use the command console:

```bash
cupidfm> tree
```

Shows hierarchical directory structure with permissions.

### Lazy Loading

For directories with thousands of files:
- Initial load shows first batch
- Scroll to load more files
- Smooth performance even with 10,000+ files

## Search Operations

### Fuzzy Search

**Search for files:**

1. Press `Ctrl+F`
2. Type part of the filename
3. Use Up/Down to navigate results
4. Press Enter to select

**Fuzzy matching:**
- "rdme" matches "README.md"
- "tst" matches "test.txt"
- Not case-sensitive

### Filter by Extension

Use search with extension:

```
Ctrl+F → ".py" → Shows all Python files
```

## Special File Types

### Executable Files

Files with execute permission show differently in the listing.

**Run executable:**
```bash
cupidfm> !./script.sh
cupidfm> !./program
```

### Hidden Files

Hidden files (starting with `.`) are shown by default.

### Device Files

Device files in `/dev/` are detected and displayed safely (no size calculation).

## Command Console Operations

Press `Ctrl+O` to open the console:

### Built-in Commands

```bash
cd [path]        # Change directory
ls               # List files
tree             # Show directory tree
info [file]      # File information
preview [file]   # Preview file
```

### Shell Commands

Prefix with `!` to run shell commands:

```bash
!grep -r "pattern" .
!find . -name "*.txt"
!chmod +x script.sh
!touch newfile.txt
!mkdir -p path/to/dir
```

### Pipe Support

```bash
!ls -la | grep "txt"
!cat file.txt | wc -l
```

## Best Practices

### File Operations

1. **Always confirm** before deleting
2. **Use undo** for reversible operations
3. **Check destination** before paste
4. **Verify permissions** after changing them

### Performance

1. **Avoid huge directories** - Use search instead of scrolling
2. **Let background tasks finish** - Wait for size calculations
3. **Use archives** for backup before bulk operations

### Safety

1. **Test operations** on non-critical files first
2. **Keep backups** before mass renaming
3. **Check symlink targets** before following
4. **Verify MIME types** for unknown files

## Troubleshooting

### Copy/Paste Not Working

**Problem:** Ctrl+V doesn't paste

**Solutions:**
1. Ensure you copied with Ctrl+C first
2. Navigate to a different directory
3. Check clipboard is not empty

### Delete Confirmation Not Showing

**Problem:** File deletes immediately

**Solution:** This is expected behavior. Deletion is immediate with confirmation prompt.

### Permission Denied

**Problem:** Can't perform operation

**Solutions:**
1. Check file permissions: `Ctrl+T`
2. Try with sudo: `Ctrl+O` → `!sudo operation`
3. Verify you own the file

### Archive Preview Not Working

**Problem:** Archive shows as binary

**Solutions:**
1. Check file extension is recognized
2. Verify archive is not corrupted
3. Check supported formats list

---

**Navigate:** [← Plugin System](Plugin-System.md) | [Next: Testing & Performance →](Testing-and-Performance.md)
