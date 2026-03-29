# sshcst

SSH host manager with TUI, written entirely in [Caustic](https://github.com/Caua726/Caustic).

![Static Badge](https://img.shields.io/badge/language-Caustic-blue)
![Static Badge](https://img.shields.io/badge/binary-~140KB-green)
![Static Badge](https://img.shields.io/badge/linking-static-orange)

## What it does

- Reads `~/.ssh/config` and lists your hosts
- Interactive TUI with arrow key navigation and live preview panel
- Tracks usage per host — most used hosts float to the top
- Caches remote host info (home directory listing, running services)
- Connects via `ssh` replacing the current process (`exec`)

## Usage

```
sshcst                    # Interactive TUI
sshcst connect <host>     # Connect directly
sshcst refresh <host>     # Probe remote host and cache info
sshcst show-cache <host>  # Show cached info
sshcst --dump-hosts       # List parsed hosts
sshcst --dump-usage       # Show usage stats
```

### TUI controls

| Key | Action |
|-----|--------|
| `↑` `↓` / `j` `k` | Navigate hosts |
| `Enter` | Connect (replaces process) |
| `r` | Refresh cache for selected host |
| `q` / `Esc` | Quit |

## Layout

```
SSHCST v0.1.0
----------------------------------------------
 > vps-lfrn          [14] | Host: vps-lfrn
   vps-torccia       [3]  | User: root
   debian            [0]  | Addr: 31.97.165.243:22
                          | Usos: 14
                          |
                          | [LS]
                          | amer
                          | bakgpt
                          | Simplix
                          |
                          | [SERVICES]
                          | nginx.service
                          | postgresql.service
----------------------------------------------
 ↑/↓ navegar  enter conectar  r refresh  q sair
```

## Data

| Path | Content |
|------|---------|
| `~/.local/share/sshcst/usage.tsv` | Usage tracking (alias, count, unix timestamp) |
| `~/.local/share/sshcst/cache/<host>.txt` | Cached remote info per host |

## Building

Requires the [Caustic](https://github.com/Caua726/Caustic) toolchain (`caustic`, `caustic-as`, `caustic-ld`, `caustic-mk`).

```sh
# Symlink the Caustic stdlib
ln -s /path/to/Caustic/std std

# Build
caustic-mk build sshcst
```

Output: `sshcst` — a single statically linked ~140KB ELF binary with zero runtime dependencies.

## Install

```sh
cp sshcst ~/.local/bin/
```

## Project structure

```
sshcst/
├── Causticfile           # Build config
├── main.cst              # CLI dispatch + TUI (animations, layout, input loop)
├── config_parser.cst     # ~/.ssh/config parser
├── usage_store.cst       # TSV usage tracking
├── connect.cst           # fork+execve SSH connection
├── probe.cst             # Remote probe via SSH pipe capture
├── cache_store.cst       # Per-host cache read/write
└── term.cst              # Raw terminal mode, ANSI escapes, input, animations
```
