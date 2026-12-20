# Troubleshooting

## Interface

| Symptom | What to do |
|---|---|
| Horizon closes at once, or says another instance runs | Horizon Riecoin and the full Horizon share one lock: close the other one |
| A processor card shows **OFF · CONFIG** | Fill [03 Pool](Tab-03-Pool) and check [02 Config](Tab-02-Config), then switch it on |
| My GPU is not in the list | 02 Config → **Refresh GPU inventory**; check the driver (see [GPU engines](GPU-engines)) |
| GPU Silver shows **LOCKED** | No supported card or no driver: an NVIDIA RTX 30xx or newer with a CUDA 12.8 driver is needed |
| Pool A/R/S/E stays 0/0/0/0 | Check host, port, payout address and worker in 03 Pool; the pool may need a few minutes for the first share |
| Vanity: *Secure memory allocation failed* | Close other searches and retry; Windows limits how much memory a program may lock |
| Ubuntu: the interface does not start | `bash tools/install-runtime.sh --check` lists the missing libraries |

## Command line

Start with `bash setup-debian.sh check` (Debian) or `bash tools/install-runtime.sh --check` (Ubuntu): both are
read-only and print no account.

| Symptom | What to do |
|---|---|
| Missing Python, Rich, GMP or OpenSSL | Debian: `bash setup-debian.sh runtime`. Ubuntu: `bash tools/install-runtime.sh --install` |
| Missing `libcuda.so.1` / no NVIDIA device | Install or repair the NVIDIA driver. Under WSL, update the Windows driver; never install a Linux display driver in WSL |
| CUDA PTX or driver mismatch | Update to a driver that supports CUDA 12.8 |
| Card not supported by CUDA | The CUDA engine needs an NVIDIA RTX 30xx or newer (compute capability 8.6); other cards are not supported |
| Permission denied on the launcher | Unpack the archive on Linux to keep the executable bits, or `chmod +x cli/riecoin-gpu/riecoin-gpu cli/riecoin-gpu/bin/*` |
| Several GPUs | `--list-devices`, then pick them in the `gpu` section of [config.json](Configuration-file) |
| Out of GPU memory | Close other GPU programs; one miner per card |
| Missing or damaged tables | `--prepare-data DIR` rebuilds and checks them; valid files are reused |
| Connected but not mining | Look at the dashboard state and the logs in `--state-dir/runs`; table preparation counts as work |
| Stop asked but still running | It is finishing work and waiting for the pool's answers; `--status` with the same `--state-dir` |
| State directory already in use | Stop that instance, or give a separate `--state-dir` to a second one |
| Dashboard unreadable | `--console lines`, or a UTF-8 terminal of at least 66 × 37 |

## Reporting a problem

Give the release (RC9), your system, your card and driver, the command (with accounts and private paths removed),
what you expected and what happened. Logs are in `--state-dir/runs`: remove addresses, passwords and host names
before sharing them.
