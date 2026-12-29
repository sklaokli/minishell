# minishell

42 Bangkok Rank 03 team project — a POSIX-style Unix command-line shell implemented in C from scratch.

## Features

- **Interactive prompt & history** powered by GNU Readline
- **Lexing & parsing** with single/double quote handling, syntax validation, and environment variable expansion (`$VAR`, `$?`)
- **Pipelines** (`cmd1 | cmd2 | ...`) across multiple child processes
- **Redirections** (`<`, `>`, `>>`) and **heredocs** (`<<`)
- **Signal handling** (`SIGINT`, `SIGQUIT`, `EOF` / `Ctrl-D`) matching interactive bash behavior
- **7 Built-ins:** `echo` (`-n`), `cd`, `pwd`, `export`, `unset`, `env`, `exit`

## Architecture

```text
input -> lexer (tokenize, syntax check, expand) -> command builder -> io/heredoc -> executor / builtins
```

| Directory | Responsibility |
| :--- | :--- |
| `src/shell/` | Main REPL loop and prompt handling |
| `src/lexer/` | Tokenizer, quote/subtoken splitting, syntax validation, and `$VAR` expansion |
| `src/init/` | Command table construction and shell state initialization |
| `src/io_file/` | Input/output file descriptor setup and redirections |
| `src/executor/` | Pipeline execution, process management, and heredoc processing |
| `src/builtins/` | Native shell built-ins (`echo`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`) |
| `src/env/` | Environment list management |
| `src/signal/` | Interactive and child-process signal handlers |

## Prerequisites (Linux)

```bash
sudo apt install libreadline-dev
```

## Build & Usage

```bash
make        # build ./minishell
./minishell # launch interactive shell
make clean  # remove build/ and libft objects
make fclean # remove build/, libft.a, and minishell
```
