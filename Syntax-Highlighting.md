# Syntax Highlighting

CupidFM features a powerful and extensible syntax highlighting system for the built-in text editor and preview pane.

## Overview

Syntax highlighting enhances code readability by applying different colors to:
- Keywords (control flow, loops)
- Types and type declarations
- Strings and character literals
- Comments (line and block)
- Numbers (decimal, hex, binary, octal)
- Operators (+, -, *, /, etc.)
- Function calls
- Escape sequences in strings
- Labels and constants
- Preprocessor directives

## Built-in Language Support

CupidFM includes syntax definitions for:

| Language | Extensions | Features |
|----------|------------|----------|
| **C/C++** | `.c`, `.h`, `.cpp`, `.hpp`, `.cc`, `.cxx` | Full C89-C23, C++98-C++23 support |
| **Bash** | `.sh`, `.bash` | Shell scripts and builtins |
| **Markdown** | `.md`, `.markdown` | Headings, lists, code blocks |

## Quick Setup

### 1. Create Syntax Directory

```bash
mkdir -p ~/.cupidfm/syntax
```

### 2. Install Syntax Files

Copy the provided syntax files:

```bash
cp c.cupidconf ~/.cupidfm/syntax/
cp bash.cupidconf ~/.cupidfm/syntax/
cp md.cupidconf ~/.cupidfm/syntax/
```

### 3. Restart CupidFM

```bash
./cupidfm
```

Syntax highlighting will now be active for supported file types!

## Syntax Features

### Advanced Highlighting

The syntax highlighter automatically detects:

1. **Keywords** - Control flow (`if`, `for`, `while`) highlighted in bold orange
2. **Types** - Type declarations (`int`, `char`, `struct`) in green
3. **Strings** - String literals in yellow
   - **Escape sequences** - `\n`, `\t`, `\xHH` highlighted in bold purple
4. **Comments** - Single and block comments in gray
5. **Numbers** - Integer, hex, binary, octal in purple
6. **Operators** - `+`, `-`, `*`, `/`, `=` in orange
7. **Function calls** - Functions followed by `(` in blue
8. **Labels** - Goto labels (line-start identifier + `:`) in bold pink
9. **Constants** - `ALL_CAPS` identifiers in purple
10. **Type suffixes** - `_t` or `_T` endings in green
11. **Preprocessor** - `#define`, `#include` in pink

### Block Comment Scrolling

CupidFM maintains comment state across scrolling:
- If you scroll into the middle of a block comment, it's still highlighted correctly
- The highlighter scans backwards to determine initial state

## Creating Custom Syntax Files

### File Naming

Name your syntax file: `<language>.cupidconf`

Examples:
- `python.cupidconf` for Python
- `javascript.cupidconf` for JavaScript
- `rust.cupidconf` for Rust

### Basic Template

```ini
# Language name
language = python

# File extensions (comma-separated)
extensions = .py, .pyw, .pyi

# Keywords - control flow and main language keywords
keywords = if, else, elif, for, while, def, class, return, break, continue

# Statements - modifiers and declarations
statements = import, from, as, with, pass, yield, async, await, lambda

# Types - built-in types
types = int, str, float, bool, list, dict, tuple, set, None

# Constants - built-in constants
constants = True, False, None, __name__, __main__

# Preprocessor directives (if applicable)
preprocessor = 

# Comment delimiters
line_comment = #
block_comment_start = """
block_comment_end = """

# String delimiters
string_delim = "
char_delim = '

# Preprocessor character (e.g., # for C)
preprocessor_char = 

# Colors (optional - defaults to Monokai theme)
color_keyword = #e87d3e
color_type = #b4d273
color_string = #e5b567
color_comment = #797979
color_number = #9e86c8
color_preprocessor = #b05279
color_operator = #e87d3e
color_function = #6c99bb
```

## Configuration Options

### Required Fields

| Field | Description | Example |
|-------|-------------|---------|
| `language` | Language name (informational) | `python` |
| `extensions` | Comma-separated file extensions | `.py, .pyw` |

### Keyword Categories

| Field | Usage | Example |
|-------|-------|---------|
| `keywords` | Control flow (bold highlight) | `if, for, while` |
| `statements` | Modifiers/declarations | `import, const, let` |
| `types` | Type keywords | `int, string, void` |
| `constants` | Built-in constants | `true, false, NULL` |
| `preprocessor` | Preprocessor directive names | `define, include` |

### Comment Configuration

| Field | Description | Example |
|-------|-------------|---------|
| `line_comment` | Single-line comment start | `//` or `#` |
| `block_comment_start` | Block comment start | `/*` or `"""` |
| `block_comment_end` | Block comment end | `*/` or `"""` |

### String Configuration

| Field | Description | Example |
|-------|-------------|---------|
| `string_delim` | String quote character | `"` |
| `char_delim` | Character quote | `'` |
| `preprocessor_char` | Preprocessor trigger | `#` |

### Color Customization

Colors can be specified in hex (`#RRGGBB`) or RGB (`R,G,B`) format:

```ini
# Hex format
color_keyword = #e87d3e
color_type = #b4d273

# RGB format
color_keyword = 232,125,62
color_type = 180,210,115
```

Available color fields:
- `color_keyword` - Keywords (orange)
- `color_type` - Types (green)
- `color_string` - Strings (yellow)
- `color_comment` - Comments (gray)
- `color_number` - Numbers/constants (purple)
- `color_preprocessor` - Preprocessor (pink)
- `color_operator` - Operators (orange)
- `color_function` - Functions (blue)

## Example: Python Syntax

```ini
# Python Syntax Highlighting
language = python
extensions = .py, .pyw, .pyi

# Control flow
keywords = if, elif, else, for, while, def, class, return, break, continue, pass

# Declarations and modifiers
statements = import, from, as, with, yield, async, await, lambda, global, nonlocal

# Types
types = int, str, float, bool, list, dict, tuple, set, frozenset, bytes, bytearray

# Constants
constants = True, False, None, NotImplemented, Ellipsis

# Comments
line_comment = #
block_comment_start = """
block_comment_end = """

# Strings
string_delim = "
char_delim = '

# Monokai colors
color_keyword = #e87d3e
color_type = #b4d273
color_string = #e5b567
color_comment = #797979
color_number = #9e86c8
color_function = #6c99bb
```

## Example: JavaScript Syntax

```ini
# JavaScript Syntax Highlighting
language = javascript
extensions = .js, .jsx, .mjs, .cjs

keywords = if, else, switch, case, default, for, while, do, break, continue, return, function, async, await, yield, try, catch, finally, throw

statements = const, let, var, class, extends, import, export, from, as, new, typeof, instanceof, delete, void, in, of

types = Array, Object, String, Number, Boolean, Symbol, Map, Set, Promise, Function, RegExp, Date, Error

constants = true, false, null, undefined, NaN, Infinity

line_comment = //
block_comment_start = /*
block_comment_end = */

string_delim = "
char_delim = '

color_keyword = #e87d3e
color_type = #b4d273
color_string = #e5b567
color_comment = #797979
color_number = #9e86c8
color_function = #6c99bb
```

## Tips for Writing Syntax Files

### Performance

1. **Keep lists short** - Limit each category to ~50 items max
2. **Test with real files** - Use actual code samples
3. **Avoid very long lines** - Excessive keywords cause slowdown

### Accuracy

1. **Order matters** - More specific patterns first
2. **Use comments** - Document your choices with `# comments`
3. **Test edge cases** - Nested comments, strings with escapes

### File Extensions

Include all common variations:

```ini
# C/C++
extensions = .c, .h, .cpp, .hpp, .cc, .cxx, .hxx, .C, .H

# Python
extensions = .py, .pyw, .pyi

# Shell
extensions = .sh, .bash, .zsh
```

## Monokai Color Scheme

The default Monokai theme uses:

| Element | Hex | RGB | Example |
|---------|-----|-----|---------|
| Keywords | `#e87d3e` | 232,125,62 | `if`, `for` |
| Types | `#b4d273` | 180,210,115 | `int`, `char` |
| Strings | `#e5b567` | 229,181,103 | `"hello"` |
| Comments | `#797979` | 121,121,121 | `// comment` |
| Numbers | `#9e86c8` | 158,134,200 | `42`, `0xFF` |
| Preprocessor | `#b05279` | 176,82,121 | `#include` |
| Functions | `#6c99bb` | 108,153,187 | `printf()` |

## Troubleshooting

### Syntax File Not Loading

**Problem:** New language not highlighting

**Solutions:**
1. Check file is in `~/.cupidfm/syntax/`
2. Ensure it has `.cupidconf` extension
3. Verify `extensions` field matches your file
4. Restart CupidFM

### Colors Not Showing

**Problem:** Text is all one color

**Solutions:**
1. Check terminal supports 256 colors:
   ```bash
   echo $TERM  # Should show xterm-256color
   ```
2. Try a different terminal emulator
3. Verify color fields are set correctly

### Performance Issues

**Problem:** Slow when opening files

**Solutions:**
1. Reduce number of keywords/types
2. Remove very long keyword lists
3. Test with smaller files first

### Highlighting Incomplete

**Problem:** Some syntax not highlighted

**Checklist:**
- [ ] All required fields present (`language`, `extensions`)
- [ ] At least one keyword/type/statement category filled
- [ ] Delimiters correct for language
- [ ] Test file extension matches

## Advanced Features

### Typedef Detection

C/C++ syntax automatically highlights type names after `typedef struct { ... }`:

```c
typedef struct {
    int x;
    int y;
} Point;  // "Point" highlighted as type
```

### Escape Sequences

String escapes are highlighted distinctly:

```c
printf("Hello\nWorld\t");  // \n and \t highlighted
printf("\x41\x42");        // \x41 and \x42 highlighted
```

### Uppercase Constants

Identifiers in `ALL_CAPS` are highlighted as constants:

```c
#define MAX_SIZE 1024     // MAX_SIZE highlighted
const int BUFFER_LEN = 256;  // BUFFER_LEN highlighted
```

---

**Navigate:** [← Configuration](Configuration-Guide) | [Next: Plugin System →](Plugin-System)
