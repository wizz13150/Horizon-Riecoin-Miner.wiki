# CPU command line: `riecoin-cpu`

Ubuntu and Debian packages: `cli/riecoin-cpu/riecoin-cpu`.

Windows package: the same engine through its controller, with the Python bundled in the package
(from the package folder, in PowerShell):

```powershell
app\python\python.exe app\riecoin-native-control.py --version
app\python\python.exe app\riecoin-native-control.py --self-test
app\python\python.exe app\riecoin-native-control.py --mine --config <your config file>
```

On Windows the controller takes `--mine` (also `--live`), `--self-test`, `--version`, `--config`, `--state-dir`,
`--threads`, `--attachment` and `--control-token`; the dashboard options below are Linux only.
The interface's CPU card (01 Mining) starts the same engine.

## Actions

| Option | What it does |
|---|---|
| `--version` | Checks the payload's integrity, prints its package manifest |
| `--self-test` | Local CPU check with a 3-second benchmark limit; no pool, no wallet |
| `--mine` | Mines in the foreground until **Q** or **Ctrl+C** asks for a safe stop |

## Options

| Option | Default | Meaning |
|---|---|---|
| `--mode pool\|solo` | `pool` | Stratum pool, or solo against your wallet's RPC |
| `--config FILE` | `config.json` next to the CLI | See [Configuration file](Configuration-file) |
| `--threads COUNT` | from `config.json` | Total worker threads across the selected CPUs |
| `--ifma auto\|off` | from `config.json`, then `auto` | IFMA (AVX-512 multiply-add) path: `auto` uses it only when the CPU and the OS allow it |
| `--state-dir DIR` | `~/.horizon-riecoin/cpu` | Private logs and control files; one directory per instance |
| `--console auto\|table\|lines` | `auto` | Dashboard on a terminal, plain lines otherwise |
| `--no-color` | off | Dashboard without colours |
| `--attachment FILE` | `attachment.json` in the state directory | Lets the desktop interface observe this miner |
| `--control-token TOKEN` | new each run | Ownership token for the control files; keep it private |

## Examples

```bash
riecoin-cpu --self-test
riecoin-cpu --mine
riecoin-cpu --mine --threads 8 --console lines
```
