<div align="center">

# `os-shell` — Mini Linux Shell

**A zero-dependency POSIX C command-line interpreter engineered for Operating System internals, job control, multi-stage pipelines, and real-time kernel syscall diagnostics.**

[![Language](https://img.shields.io/badge/Language-C11-00599C?style=for-the-badge&logo=c&logoColor=white)](#)
[![Standard](https://img.shields.io/badge/Standard-POSIX.1--2008-2ea44f?style=for-the-badge)](#)
[![Course](https://img.shields.io/badge/Course-ENCS%20351%20OS%20Lab-6f42c1?style=for-the-badge)](#)
[![Tests](https://img.shields.io/badge/Tests-23%2F23%20Passing-brightgreen?style=for-the-badge)](#testing--verification)
[![Platform](https://img.shields.io/badge/Platform-Kali%20Linux%20%7C%20macOS-informational?style=for-the-badge&logo=linux&logoColor=white)](#quick-start)

[Overview](#what-does-this-project-do) • [Live Demo](#live-demo-on-kali-linux) • [Features](#key-features) • [Architecture](#architecture) • [Quick Start](#quick-start) • [Report PDF](docs/Mini_Linux_Shell_Report.pdf)

</div>

---

## Project & Team Details

| Field | Details |
| :--- | :--- |
| **Project Title** | **Mini Linux Shell** (`os-shell` v1.0.0) |
| **Subject** | **Operating System Lab** |
| **Course Code** | **ENCS 351** |
| **Core Stack** | C11, POSIX.1-2008 System Calls, `termios`, GNU Make |
| **Project Report** | [`docs/Mini_Linux_Shell_Report.pdf`](docs/Mini_Linux_Shell_Report.pdf) |

### Team Members

| Name | Roll Number |
| :--- | :--- |
| **Rohan Rathee** | `2401010144` |
| **Shikha Rawat** | `2401010212` |
| **Priyansh Rao** | `2401010194` |

---

## Live Demo on Kali Linux

<div align="center">
  <img src="assets/linux-mini-shell.png" alt="os-shell running interactively on Kali Linux" width="760" />
  <br />
  <sub><b>Figure:</b> <code>os-shell v1.0.0</code> running interactively on Kali Linux, displaying the status-aware prompt, live cyan built-in highlighting, and categorized command reference via <code>help</code>.</sub>
</div>

---

## What Does This Project Do?

When you open a terminal window on Linux, the terminal emulator merely draws characters and captures keystrokes—the **shell** (normally `/bin/bash`) is the user-space program sitting between you and the **Linux Kernel**. **`os-shell`** replaces `bash` in that role.

Written completely from scratch in standard **C11** with **zero external libraries**, `os-shell` implements a complete Read–Eval–Print Loop (REPL) that tokenizes user input, resolves quotes and environment variables, wires file descriptors and pipes, spawns isolated process groups via `fork()` + `execvp()`, and reaps background tasks cleanly without creating zombie processes.

### How a Command Flows Through `os-shell`

```mermaid
flowchart LR
    U["User Input (TTY / Pipe)"] --> LE["Line Editor (termios raw mode)"]
    LE --> LX["Lexer (Quotes, Operators, Escapes)"]
    LX --> PR["Parser (Pipelines, Redirs, Chains)"]
    PR --> EX{"Built-in or External?"}
    EX -- "Single Built-in (cd, export, fg...)" --> BI["Run in Parent Process (chdir, setenv)"]
    EX -- "External / Multi-Stage Pipeline" --> FK["fork() + setpgid() + pipe() + dup2()"]
    FK --> K["Linux Kernel (execvp / waitpid / SIGCHLD)"]
```

### Core OS Concepts Demonstrated

| Kernel Mechanism | How `os-shell` Uses It |
| :--- | :--- |
| **`fork()` & `execvp()`** | Clones the shell into child processes and loads Linux binaries (`ls`, `mkdir`, `cat`, `grep`, etc.) from `$PATH` while preserving configured file descriptors. |
| **`waitpid()` & `SIGCHLD`** | Blocks on foreground process groups (`WUNTRACED`), tracks exit codes (`$?`), and asynchronously reaps finished background jobs (`WNOHANG`) via async-signal-safe flags to prevent `<defunct>` zombies. |
| **`pipe()` & `dup2()`** | Connects arbitrary $N$-stage pipelines (`cmd1 \| cmd2 \| cmd3`) and redirections (`<`, `>`, `>>`, `2>`, `2>&1`, `&>`), closing all unused descriptors in parent and children. |
| **Built-ins vs Externals** | Executes `cd`, `exit`, `export`, `unset`, `fg`, and `bg` inside the parent shell process so state changes (`chdir()`, environment, terminal ownership) persist across prompts. |
| **Process Groups & TTY Control** | Assigns each pipeline its own process group (`setpgid()`) and transfers terminal foreground ownership (`tcsetpgrp()`) for true `Ctrl+C` / `Ctrl+Z` job control. |

---

## Key Features

### 1. Core & Advanced POSIX Capabilities
- **Full Built-in Suite:** `cd` (supports `~`, `-`, `$PWD`/`$OLDPWD`), `pwd`, `echo` (`-n`), `export`, `unset`, `env`, `history`, `jobs`, `fg`, `bg`, `kill`, `clear`, `help`, `exit`.
- **Arbitrary Multi-Stage Pipelines:** Chain any number of commands (`printf ... | sort | uniq | wc -l`), including piping built-ins directly into external programs.
- **Complete File Descriptor Redirection:** Input (`<`), truncate (`>`), append (`>>`), stderr (`2>`, `2>>`), merge stderr into stdout (`2>&1`), and combined redirect (`&>`), even on parent built-ins.
- **Background Execution & Job Control:** Launch commands with `&`, suspend foreground tasks with `Ctrl+Z`, inspect with `jobs`, resume with `bg %id` / `fg %id`, or signal with `kill -SIG %id`.
- **Quoting, Expansion & Conditional Chaining:** Supports `'single'` and `"double"` quotes, `\` escapes, `~` expansion, `$VAR` / `${VAR}` / `$?` / `$$`, and left-to-right `;`, `&&`, `||` operators.

### 2. "Beyond Bash" Ergonomics & OS Diagnostics
- **Live Syntax Highlighting (`termios`):** Built-ins glow **cyan**, valid `$PATH` binaries glow **green**, and unknown commands glow **red** *while you type*—with automatic fallback to `getline()` for non-interactive pipes.
- **Fish-Style Ghost Autosuggestions:** Displays matching commands from persistent history (`~/.os_shell_history`) in dim gray; accept instantly with `Right Arrow` or `Ctrl+E`.
- **Smart Tab Autocompletion:** Completes built-ins, `$PATH` executables, local directories, and file paths with longest-common-prefix expansion and multi-column previews.
- **Live Kernel Syscall Tracer (`trace on` / `-t`):** Prints real-time `[OS-TRACE]` diagnostics for `pipe()`, `fork()`, `dup2()`, `open()`, `execvp()`, `kill()`, and `waitpid()`.
- **Execution Benchmarking (`bench on` / `-b`):** Measures exact wall-clock, user CPU, and kernel sys CPU time per pipeline via `clock_gettime` and `getrusage`.
- **Built-in OS Telemetry (`sysinfo`):** Reports kernel version, CPU cores, system RAM (`/proc/meminfo` on Linux, `sysctl` on macOS), Shell PID/PGID, active jobs, and live open file descriptors (`/proc/self/fd` or `/dev/fd`) to verify zero FD leaks.
- **Typo Suggestions & `auto-cd`:** Uses bounded Levenshtein distance to suggest corrections (`mkdri` → `did you mean 'mkdir'?`) and lets you navigate directly by typing a folder path.

---

## Command & Operator Reference

| Built-in | Purpose |
| :--- | :--- |
| `cd [dir \| - \| ~]` | Change working directory and update `PWD` / `OLDPWD` |
| `pwd` | Print current working directory via `getcwd()` |
| `echo [-n] [args...]` | Print arguments with quote & variable expansion |
| `export [KEY=VAL]` / `unset VAR` / `env` | Manage and inspect environment variables |
| `history [filter \| -c]` | View, search, or clear persistent command history (`!!`, `!n`, `!prefix` supported) |
| `jobs` / `fg [%id]` / `bg [%id]` | List and control background or `Ctrl+Z` stopped jobs |
| `kill [-SIG] <pid \| %id>` | Send signals (`-TERM`, `-KILL`, `-9`, etc.) to a PID or job group |
| `trace on \| off` | Toggle live kernel syscall diagnostics (`[OS-TRACE]`) |
| `bench on \| off` | Toggle wall, user, and system CPU execution timings (`[bench]`) |
| `sysinfo` | Display host hardware, process group, and live open FD telemetry |
| `clear` / `help` / `exit [code]` | Clear terminal, print manual, or exit with optional status |

**Keyboard Shortcuts (Interactive Mode):** `↑`/`↓` History • `→` / `Ctrl+E` Accept Ghost Suggestion • `Tab` Autocomplete • `Ctrl+A` / `Ctrl+E` Line Start/End • `Ctrl+W` Delete Word • `Ctrl+U` / `Ctrl+K` Clear Line/Suffix • `Ctrl+L` Clear Screen • `Ctrl+C` Cancel Line / Interrupt Foreground Job • `Ctrl+Z` Suspend Foreground Job • `Ctrl+D` Exit on Empty Line.

---

## Architecture & Module Breakdown

```text
mini-linux-shell/
├── Makefile                  # Cross-platform C11 build (Linux & macOS), ASan, Valgrind & Test targets
├── README.md                 # Project documentation
├── assets/
│   └── linux-mini-shell.png  # Live Kali Linux demo screenshot
├── docs/
│   └── Mini_Linux_Shell_Report.pdf  # Formal Capstone Project Report
├── include/                  # Modular public interfaces (269 lines total)
│   ├── builtins.h
│   ├── executor.h
│   ├── jobs.h
│   ├── lexer.h
│   ├── lineedit.h
│   ├── parser.h
│   └── shell.h
├── src/                      # Core C11 implementation (3,486 lines total)
│   ├── main.c                # CLI options (-t, -b, -c, --plain), prompt builder, history, REPL (365 lines)
│   ├── lexer.c               # Quote-aware tokenizer & operator scanner (216 lines)
│   ├── parser.c              # Pipeline/command AST builder & quote/var expander (452 lines)
│   ├── executor.c            # Process spawning, multi-pipe/FD wiring, $PATH cache, timing (739 lines)
│   ├── jobs.c                # Process groups, SIGINT/SIGTSTP/SIGCHLD handlers & reaper (390 lines)
│   ├── builtins.c            # Built-in commands & sysinfo FD/hardware telemetry (534 lines)
│   └── lineedit.c            # Raw termios editor, live highlighting, ghost suggestions, Tab (790 lines)
└── tests/
    └── test_shell.sh         # Automated integration test suite (23 assertions, 112 lines)
```

---

## Quick Start

### Prerequisites
- **Kali Linux / Ubuntu / Debian:** `sudo apt update && sudo apt install -y build-essential valgrind`
- **macOS:** Xcode Command Line Tools (`xcode-select --install`)

### Build & Run

```bash
git clone https://github.com/therohanrathee/mini-linux-shell.git
cd mini-linux-shell
make
./os-shell
```

### CLI Flags

```bash
./os-shell --trace          # Start with live kernel syscall tracing enabled
./os-shell --bench          # Start with execution benchmarking enabled
./os-shell --plain          # Use classic plain 'os-shell$ ' prompt
./os-shell -c "ls | wc -l"  # Non-interactive single-command mode
```

---

## Testing & Verification

Run the automated integration suite (`tests/test_shell.sh`) and memory/FD diagnostics:

```bash
# Run all 23 automated functional & edge-case tests
make test

# Build & test with AddressSanitizer + UndefinedBehaviorSanitizer
make asan && make test

# Verify 0 memory leaks & 0 leaked file descriptors on Linux
make valgrind

# Observe kernel syscalls directly via Linux strace
strace -f ./os-shell -c "ls | wc -l"
```

Verified behaviors include:
- **23/23 integration checks passing** across quoting, deferred `$VAR`/`$?` expansion, `cd`/`mkdir`/`pwd`, `<`/`>`/`>>`/`2>`/`2>&1`/`&>`, 4-stage pipelines, `&&`/`||` short-circuiting, background `&` zombie-free reaping, typo hints, `auto-cd`, `trace`, and `sysinfo`.
- **Sanitizer & PTY verified:** Clean runs under `-fsanitize=address,undefined` and interactive PTY verification of `Ctrl+Z` → `jobs` → `bg` → `kill %1`, ghost autosuggestions, Tab completion, and `Open Shell FDs: 3 [0, 1, 2]`.
