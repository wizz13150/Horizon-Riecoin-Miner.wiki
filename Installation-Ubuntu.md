# Installation on Ubuntu

**System:** Ubuntu 24.04, 64-bit. The package holds the desktop interface **and** the two command-line miners.

## 1. Download and check

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## 2. Unpack

Unpack **on Linux** so the executable bits are kept:

```bash
tar -xzf Horizon-Riecoin-RC9-Ubuntu.tar.gz
cd Horizon-Riecoin-RC9-Ubuntu
```

## 3. Runtime libraries

Check what is missing, then install it (`--install` asks for your `sudo` password):

```bash
bash tools/install-runtime.sh --check
bash tools/install-runtime.sh --install
```

`--repair` reinstalls the same packages if one is damaged.

The script installs the Qt 6, GMP, OpenSSL, Python and Rich packages the miner needs. It never installs or changes
a graphics driver.

## 4. Start the interface

```bash
./Horizon
```

The interface is the same as on Windows: see [01 Mining](Tab-01-Mining) and the other tab pages.

## 5. Or mine from the terminal

```bash
cli/riecoin-gpu/riecoin-gpu --list-devices   # every GPU, with 1-based IDs
cli/riecoin-gpu/riecoin-gpu --check          # package and configuration, no mining
cli/riecoin-gpu/riecoin-gpu --mine           # dashboard; Q or Ctrl+C stops safely
```

Edit `cli/riecoin-gpu/config.json` first: pool account and `"network_mining_enabled": true`. Solo mining against your
wallet needs the Debian package ([what depends on the package](Command-line-GPU#what-depends-on-the-package)).
See [riecoin-gpu](Command-line-GPU), [riecoin-cpu](Command-line-CPU) and the [Configuration file](Configuration-file).

## GPU drivers

- **NVIDIA RTX 30xx or newer**: the proprietary NVIDIA driver (CUDA 12.8 or newer). Under WSL, update the Windows driver
  instead; never install a Linux display driver inside WSL.
