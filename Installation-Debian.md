# Installation on Debian (command line)

**System:** Debian 12, 64-bit. This package has **no desktop interface**: it is made for servers and headless rigs.
It holds the GPU miner `cli/riecoin-gpu` and the CPU miner `cli/riecoin-cpu`.

## 1. Download, check, unpack

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xzf Horizon-Riecoin-RC9-Debian.tar.gz
cd Horizon-Riecoin-RC9-Debian
```

## 2. Prepare the system

```bash
bash setup-debian.sh check      # read-only: reports what is missing, prints no account
bash setup-debian.sh runtime     # asks for sudo
```

`runtime` installs Python, Rich, GMP and OpenSSL from Debian. `repair-runtime` reinstalls them.
`build` adds the compilers needed to [build from source](Building-from-source).
The script never installs a graphics driver and never starts mining.

## 3. First run

```bash
cli/riecoin-gpu/riecoin-gpu --version        # riecoin-gpu RC9
cli/riecoin-gpu/riecoin-gpu --list-devices   # every NVIDIA GPU, with 1-based IDs
cli/riecoin-gpu/riecoin-gpu --check          # package and configuration, no mining
```

Edit `cli/riecoin-gpu/config.json` (pool account or wallet), set `"network_mining_enabled": true` in the section you use,
then:

```bash
cli/riecoin-gpu/riecoin-gpu --mine
```

![GPU command line, start-up dashboard](images/cli-gpu-dashboard.svg)

**Q** or **Ctrl+C** asks for a safe stop: the miner finishes the work in progress and waits for the pool's answers before it exits.

## Running it as a service

Each instance needs its own `--state-dir`. From another shell, `--status` and `--stop` with the same `--state-dir`
control it. Use `--console lines` when no terminal is attached (logs, systemd).

See [riecoin-gpu](Command-line-GPU), [riecoin-cpu](Command-line-CPU), [Configuration file](Configuration-file).
