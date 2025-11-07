# 🔍 LetterLens - Fast Anagram & Letter-Set Matcher

<div align="center">

![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Performance](https://img.shields.io/badge/Performance-Optimized-orange.svg)

**A high-performance password finder that searches wordlists for passwords containing target letter sets using anagram and multiset matching algorithms.**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Examples](#-examples) • [Architecture](#-architecture)

</div>

---

## 📋 Overview

**LetterLens** efficiently searches through large wordlists (like `rockyou.txt`) to find passwords that match a given set of jumbled letters. It supports multiple matching modes:

> **💡 Project Name**: LetterLens - A play on "lens" suggesting precision, focus, and clarity in analyzing letter patterns. Alternative names considered: AnagramForge, PassSift, WordStream, LetterCore.

- **Subset Matching**: Finds passwords containing at least the target letters (default)
- **Exact Anagram**: Finds passwords with exactly the same letter counts
- **Flexible Matching**: Allows limiting extra characters beyond the target set

The tool leverages **multiprocessing** and **byte-level optimizations** to achieve maximum performance, making it capable of processing millions of passwords in seconds.

---

## ✨ Features

### 🚀 Performance
- **Multiprocessing Engine**: Utilizes multiple CPU cores for parallel processing
- **Byte-Level Operations**: Fast byte-based character counting (no string conversion overhead)
- **Chunked Processing**: Efficient memory usage with configurable chunk sizes
- **Threading Engine**: Alternative implementation for compatibility

### 🎯 Matching Modes
- **Letters-Only Mode**: Ignores digits and symbols, matches only alphabetic characters
- **Exact-Length Matching**: Requires perfect anagram matches
- **Max Extra Characters**: Limits the number of additional characters allowed
- **Case-Insensitive**: Automatically handles case variations

### 💻 User Experience
- **Interactive Mode**: Run without arguments for guided setup
- **Command-Line Interface**: Full control via command-line arguments
- **Output Flexibility**: Write to file or stdout
- **Early Termination**: Stop after finding N matches
- **Graceful Interruption**: Handles Ctrl+C cleanly

---

## 🔧 Installation

### Prerequisites
- Python 3.7 or higher
- A wordlist file (e.g., `rockyou.txt`)

### Setup
No additional dependencies required! The script uses only Python standard library.

```bash
# Clone or download the repository
git clone <repository-url>
cd letterlens

# Ensure Python 3.7+ is installed
python --version

# That's it! LetterLens is ready to use.
```

---

## 📖 Usage

### Interactive Mode

Run LetterLens without any arguments to launch interactive mode:

```bash
python find_password.py
```

The interactive mode will prompt you for:
- Wordlist path (defaults to `rockyou.txt`)
- Target letters to search for
- Matching options (letters-only, exact-length, max-extra)
- Performance settings (processes, chunk size)
- Output preferences (file or stdout)

### Command-Line Mode

#### Basic Usage

```bash
# Find passwords containing letters "LOHE" (matches "HELLO", "HOLE", etc.)
python find_password.py LOHE

# Specify a custom wordlist
python find_password.py LOHE --file /path/to/wordlist.txt

# Exact anagram match only
python find_password.py LOHE --exact-length

# Letters-only mode (ignore digits/symbols)
python find_password.py LOHE --letters-only
```

#### Advanced Options

```bash
# Limit extra characters beyond target (e.g., allow max 2 extra chars)
python find_password.py LOHE --max-extra 2

# Output to file
python find_password.py LOHE --output matches.txt

# Stop after finding 10 matches
python find_password.py LOHE --limit 10

# Use threading engine instead of multiprocessing
python find_password.py LOHE --engine thread --threads 8

# Customize process engine settings
python find_password.py LOHE --procs 16 --chunk-size 8192

# Combine multiple options
python find_password.py LOHE --letters-only --max-extra 3 --output results.txt --limit 100
```

### Command-Line Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `letters` | Jumbled letters to search for (required) | - |
| `--file` | Path to wordlist file | `rockyou.txt` |
| `--engine` | Execution engine: `thread` or `process` | `process` |
| `--letters-only` | Count only alphabetic letters | `False` |
| `--exact-length` | Require exact anagram matches | `False` |
| `--max-extra` | Max extra characters allowed | `None` (unlimited) |
| `--output` | Output file path | `stdout` |
| `--limit` | Stop after N matches | `None` (unlimited) |
| `--procs` | Number of worker processes | CPU count |
| `--threads` | Number of worker threads | CPU count |
| `--chunk-size` | Lines per chunk (process engine) | `4096` |
| `--queue-size` | Queue size (thread engine) | `10000` |

---

## 💡 Examples

### Example 1: Find Passwords with Letters "HELLO"

```bash
python find_password.py HELLO
```

**Matches**: `hello`, `hole`, `hell`, `hello123`, `HelloWorld`, etc.

**Explanation**: Finds all passwords containing at least one H, one E, and two L's, and one O (case-insensitive).

### Example 2: Exact Anagram Match

```bash
python find_password.py HELLO --exact-length
```

**Matches**: `hello`, `Hello`, `HELLO`, `hElLo` (exact letter counts only)

**Explanation**: Only matches passwords with exactly 1 H, 1 E, 2 L's, and 1 O, with no other characters.

### Example 3: Letters-Only with Max Extra Characters

```bash
python find_password.py HELLO --letters-only --max-extra 3 --limit 50
```

**Matches**: Passwords with HELLO letters plus up to 3 additional letters

**Explanation**: 
- Ignores digits and symbols
- Allows up to 3 extra letters
- Stops after finding 50 matches

### Example 4: Save Results to File

```bash
python find_password.py PASSWORD --output password_matches.txt --limit 1000
```

**Output**: Saves first 1000 matches to `password_matches.txt`

---

## 🏗️ Architecture

### Two Execution Engines

#### 1. Process Engine (Default, Recommended)
- **Technology**: Python `multiprocessing` with `spawn` context
- **Performance**: Faster due to true parallelism (bypasses GIL)
- **Optimization**: Byte-level operations for maximum speed
- **Memory**: Efficient chunked processing
- **Use Case**: Large wordlists, maximum performance

**How it works:**
1. Main process reads file in chunks
2. Chunks are distributed to worker processes
3. Each worker processes lines using byte-level counting
4. Matches are collected and written to output
5. Process pool handles parallelization automatically

#### 2. Thread Engine (Alternative)
- **Technology**: Python `threading` with queue-based producer/consumer
- **Performance**: Good for I/O-bound tasks
- **Use Case**: Smaller wordlists, compatibility testing

**How it works:**
1. Producer thread reads file and enqueues lines
2. Worker threads dequeue lines and check matches
3. Thread-safe output with locks
4. Queue-based coordination

### Core Algorithms

#### Character Counting
```python
# Uses Counter for multiset comparison
def build_letter_counter(s: str, letters_only: bool) -> Counter:
    if letters_only:
        filtered = [ch.lower() for ch in s if ch.isalpha()]
    else:
        filtered = [ch.lower() for ch in s]
    return Counter(filtered)
```

#### Subset Matching
```python
# Checks if haystack contains all characters from needle
def contains_multiset(haystack: Counter, needle: Counter) -> bool:
    for ch, need in needle.items():
        if haystack.get(ch, 0) < need:
            return False
    return True
```

#### Exact Anagram Matching
```python
# Checks if character counts match exactly
def exact_anagram(haystack: Counter, needle: Counter) -> bool:
    return haystack == needle
```

### Performance Optimizations

1. **Byte-Level Processing**:
   - Direct byte operations avoid string encoding overhead
   - 256-element array for O(1) character counting
   - Lowercase conversion via simple arithmetic

2. **Global State Initialization**:
   - Target counts pre-computed and shared via process initializer
   - Avoids redundant calculations in worker processes

3. **Chunked I/O**:
   - Processes lines in batches to reduce I/O overhead
   - Configurable chunk size for memory/performance trade-off

4. **Early Termination**:
   - Stops processing when match limit reached
   - Graceful cleanup on interruption

---

## 🔬 Technical Details

### Matching Logic

The tool uses **multiset (bag) matching** to find passwords:

1. **Target Preparation**: Converts input letters to character frequency counts
2. **Password Analysis**: Counts characters in each password
3. **Comparison**:
   - **Subset Mode**: Checks if password contains ≥ target counts
   - **Exact Mode**: Checks if counts match exactly
4. **Filtering**: Applies additional constraints (max-extra, letters-only)

### Process Engine Internals

```python
# Key functions:
_build_target_bytes()      # Pre-compute target character counts
_count_line_bytes()        # Fast byte-level character counting
_match_counts()            # Efficient matching using pre-computed targets
_process_chunk()           # Process batch of lines in parallel
run_process_engine()       # Main orchestration with multiprocessing pool
```

### Thread Engine Internals

```python
# Key components:
producer()                 # File reader thread
worker()                   # Password checker thread
run_thread_engine()        # Thread pool management
```

---

## 🎯 Use Cases

- **Password Recovery**: Find potential passwords from partial letter sets
- **Word Games**: Solve anagram puzzles or word jumbles
- **Security Research**: Analyze password patterns in wordlists
- **Data Mining**: Extract passwords matching specific criteria
- **CTF Challenges**: Quick password candidate generation

---

## ⚡ Performance Tips

1. **Use Process Engine**: Default multiprocessing engine is faster
2. **Adjust Chunk Size**: 
   - Smaller chunks (1024-4096): Better for large files, lower memory
   - Larger chunks (8192+): Better for smaller files, higher throughput
3. **Optimize Process Count**: Usually CPU count is optimal, but experiment
4. **Use Limits**: Stop early if you only need first N matches
5. **Output to File**: Faster than stdout for large result sets

---

## 🐛 Troubleshooting

### Wordlist Not Found
```
Error: Wordlist not found: rockyou.txt
```
**Solution**: Specify correct path with `--file` argument or ensure `rockyou.txt` exists in current directory.

### No Matches Found
**Possible reasons**:
- Letters don't match any passwords in wordlist
- `--exact-length` is too restrictive
- `--max-extra` limit is too low

**Solution**: Try without `--exact-length` or increase `--max-extra` limit.

### Performance Issues
**For large wordlists**:
- Use process engine (default)
- Increase chunk size
- Use `--limit` to stop early
- Output to file instead of stdout

---

## 📝 Code Structure

```
LetterLens/
├── find_password.py
│   ├── Core Functions
│   │   ├── build_letter_counter()      # Character frequency counting
│   │   ├── contains_multiset()         # Subset matching
│   │   └── exact_anagram()             # Exact matching
│   │
│   ├── Thread Engine
│   │   ├── producer()                  # File reader thread
│   │   ├── worker()                    # Password checker thread
│   │   └── run_thread_engine()         # Thread orchestration
│   │
│   ├── Process Engine (Optimized)
│   │   ├── _mp_init()                  # Process initializer
│   │   ├── _count_line_bytes()         # Byte-level counting
│   │   ├── _match_counts()             # Fast matching
│   │   ├── _process_chunk()            # Chunk processor
│   │   └── run_process_engine()        # Process orchestration
│   │
│   ├── Utilities
│   │   ├── parse_args()                # CLI argument parsing
│   │   ├── interactive_run()           # Interactive mode
│   │   └── main()                      # Entry point
│   │
│   └── Helper Functions
│       ├── _prompt_bool()              # Interactive prompts
│       └── _prompt_int()               # Integer prompts
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Additional matching algorithms
- Support for regex patterns
- Performance benchmarking
- GUI interface
- Docker containerization

---

## 📄 License

This project is open source and available under the MIT License.

---

## 🙏 Acknowledgments

- Inspired by password recovery and wordlist analysis tools
- Optimized for high-performance processing of large datasets
- Designed with both usability and performance in mind

---

<div align="center">

**LetterLens** - *Focusing on what matters, one letter at a time*

Made with ❤️ for efficient password searching

⭐ Star this repo if you find it useful!

</div>

