# countd

A high-precision, drift-corrected CLI timer using `pv` for the progress bar.

## Requirements

- **Bash** (`bash`)
- **`pv`** (`Pipe Viewer`) — required at runtime when starting a timer

### Installing `pv`

- **Debian / Ubuntu:**
  ```bash
  sudo apt update && sudo apt install pv
  ```
- **macOS (Homebrew):**
  ```bash
  brew install pv
  ```

## Installation

Save the script as `countd` (for example in `~/.local/bin/countd` or `/usr/local/bin/countd`) and make it executable:

```bash
chmod +x countd
```

Ensure the directory containing `countd` is in your `PATH`.

## Usage

```text
Usage: countd [OPTION]...
A high-precision, drift-corrected CLI timer using pv for the progress bar.

Mandatory arguments to long options are mandatory for short options too.
  -s, --seconds=NUM        countdown in raw NUM seconds
  -m, --minutes=MM:SS      countdown in minutes and seconds
  -h, --hours=H:MM:SS      countdown in hours, minutes, and seconds
      --help               display this help and exit
  -v, --version            output version information and exit

Examples:
  countd -m 05:00
  countd -s 30

Report bugs to: [https://github.com/galaxy-cli/countd/issues](https://github.com/galaxy-cli/countd/issues)
```

## Examples

Countdown for 30 seconds:

```bash
countd -s 30
```

Countdown for 5 minutes:

```bash
countd -m 05:00
```

Countdown for 1 hour, 15 minutes, and 30 seconds:

```bash
countd -h 1:15:30
```

## Behavior & Signals

- Specify **one** duration flag (`-s`, `-m`, or `-h`) per run.
- Pressing `Ctrl+C` (`SIGINT`) or sending `SIGTERM` cleans up child timer processes and exits with status `130`.

## Project

- Repository & issue tracker: <https://github.com/galaxy-cli/countd>