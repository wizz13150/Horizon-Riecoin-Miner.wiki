# GPU command line: `riecoin-gpu`

Every package has the same program: Windows `cli\riecoin-gpu\riecoin-gpu.cmd`, Ubuntu and Debian
`cli/riecoin-gpu/riecoin-gpu`. It mines on NVIDIA GPUs (CUDA), every selected card in one instance,
with a dashboard in the terminal and no desktop interface. Its settings are in `config.json` next to it
(see [Configuration file](Configuration-file)).

![riecoin-gpu dashboard at start-up](images/cli-gpu-dashboard.svg)

## Actions (one per command)

| Option | What it does |
|---|---|
| `--version` | Prints the build label (`riecoin-gpu RC9`) |
| `--list-devices` | Lists every NVIDIA GPU with 1-based IDs and UUIDs; no mining |
| `--check` | Checks the package, the configuration and the selected cards; no mining, no pool connection |
| `--self-test` | Runs the backend's protocol and proof tests; no pool, no GPU work |
| `--prepare-data DIR` | Generates the deterministic tables and checks their SHA-256; no GPU or pool needed |
| `--mine` | Mines in the foreground; **Q** or **Ctrl+C** asks for a safe stop |
| `--status` | Shows the miners started from this state directory |
| `--stop` | Asks the miners of this state directory, and only those, to stop safely |

## Options

| Option | Default | Meaning |
|---|---|---|
| `--mode pool\|solo` | `pool` | Pool (Stratum) or solo against your wallet (getblocktemplate/submitblock) |
| `--config FILE` | `config.json` next to the CLI | The one editable configuration; see [Configuration file](Configuration-file) |
| `--state-dir DIR` | `~/.horizon-riecoin/gpu` | Private logs and control files; one directory per instance |
| `--data-dir DIR` | `prepared/data/riecoin` next to the CLI | Deterministic tables |
| `--basis FILE` | the bundled basis | Prime/inverse `.rcpi` table |
| `--duration SECONDS` | `0` = continuous | Stop after this time, start-up included |
| `--session-seconds SECONDS` | `3600` | Longest GPU work unit (≥ 30); new network work can end it sooner |
| `--console auto\|table\|lines` | `auto` | Dashboard on a terminal, plain lines otherwise |
| `--json` | off | Filtered JSON events instead of the readable console |
| `--no-color` | off | Dashboard without colours |

## The dashboard

| Panel | Meaning |
|---|---|
| Header | Engine, state (STARTING, CONNECTED, PREPARING, MINING, DRAINING, STOPPED, ERROR) and running time |
| Speed / Average · 60 s | Candidates per second, now and over the last minute |
| PRP/s | Probable-prime tests per second |
| r · First member | The engine's live r value (lower is better), shown for 10 s after each report; `—` when stale |
| Network & device | Pool or wallet, connection, block height, target bits, card name, CUDA capability |
| All r | r for each card |
| Shares | Accepted, sent, rejected, stale, errors: this run, last 5 min, last hour, last 24 h; estimated RIC/day |
| Cumulative counts | V0 … V9 (processed) and Q0 … Q9 (validated) |

The terminal must be at least 66 columns wide, and tall enough for the cards it shows; a smaller one shows
*Enlarge the terminal* with the size it needs, while mining goes on.

## Examples

```bash
riecoin-gpu --list-devices
riecoin-gpu --check
riecoin-gpu --mine                                   # pool, all cards
riecoin-gpu --mine --console lines                   # plain log lines
riecoin-gpu --mine --mode solo                       # against your own wallet
riecoin-gpu --status --state-dir ~/.horizon-riecoin/gpu
riecoin-gpu --stop   --state-dir ~/.horizon-riecoin/gpu
```

## On Windows

The Windows package runs the same program with the Python bundled in `app\python` and carries the dashboard library
(`rich`) in `cli\riecoin-gpu\vendor`: nothing to install. From the package folder, in PowerShell or the Command Prompt:

```powershell
cli\riecoin-gpu\riecoin-gpu.cmd --list-devices
cli\riecoin-gpu\riecoin-gpu.cmd --check
cli\riecoin-gpu\riecoin-gpu.cmd --mine
```

![riecoin-gpu on Windows, RTX 3090 on the Stelo pool](images/cli-gpu-dashboard-windows.svg)

*The dashboard in a Windows console, drawn from the events of a real 3-minute run of an RTX 3090 on the Stelo pool (20 December).*

Edit `cli\riecoin-gpu\config.json` first (pool account, `"network_mining_enabled": true`). The default state directory is
`%USERPROFILE%\.horizon-riecoin\gpu`. In the dashboard, **Q** or **Ctrl+C** asks for a safe stop; after Ctrl+C the
Command Prompt may ask *Terminate batch job (Y/N)?* once the miner has stopped: either answer is fine.
On Linux the dashboard uses the system's `python3-rich` when it is installed, else the copy in `vendor/`.

## What depends on the package

The program is the same everywhere; two things depend on the network backend of each package:

| | Windows | Ubuntu | Debian |
|---|---|---|---|
| Pool mining, every card, dashboard | yes | yes | yes |
| `minimum_prime_count` | 5 only | 5 only | 5 to 7 |
| Solo mining against your wallet (`--mode solo`) | no | no | yes |

On Windows and Ubuntu, `minimum_prime_count` 6 or 7 and `--mode solo` are refused with a message, never ignored.
There the program hands the pool account to the backend in a private file of the run folder (`pool.account.conf`),
which only your account can read; on Debian it stays inside the run's `pool.json`.
