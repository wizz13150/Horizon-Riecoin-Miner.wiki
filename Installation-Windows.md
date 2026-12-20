# Installation on Windows

**System:** Windows 10 or 11, 64-bit. A GPU is optional: the CPU engine runs on any x64 processor.

## 1. Download and check

1. Download `Horizon-Riecoin-RC9-Windows.zip` and `SHA256SUMS.txt` from the release.
2. Check the archive (PowerShell):

   ```powershell
   Get-FileHash .\Horizon-Riecoin-RC9-Windows.zip -Algorithm SHA256
   ```

   The hash must equal the line for this file in `SHA256SUMS.txt`.

## 2. Unpack

Unpack the zip into a folder you own, for example `Documents\Horizon-Riecoin-RC9`.
Do not run it from inside the zip, and avoid `Program Files` (the miner writes its tables next to itself).

## 3. Start

Double-click **`Horizon.exe`**. It opens on the **01 Mining** tab.

![Mining tab, an RTX 3090 mining on a pool](images/01-mining.png)

At first start nothing mines: every processor shows **OFF**. You start each one yourself.

## 4. Set up your account

1. **03 Pool**: enter the pool host and port, your payout address, worker name and password, then **Save account**.
   See [03 Pool](Tab-03-Pool).
2. **02 Config**: check the GPU shown in *GPU device* and refresh the inventory if you added a card.
   See [02 Config](Tab-02-Config).
3. Back on **01 Mining**, switch the processor you want on.

No wallet, account or password is shipped in the package.

## 5. Or mine from the command line

The package also holds the GPU command line `cli\riecoin-gpu\riecoin-gpu.cmd` (PowerShell, from the package folder):

```powershell
cli\riecoin-gpu\riecoin-gpu.cmd --list-devices   # every GPU, with 1-based IDs
cli\riecoin-gpu\riecoin-gpu.cmd --check          # package and configuration, no mining
cli\riecoin-gpu\riecoin-gpu.cmd --mine           # dashboard; Q or Ctrl+C stops safely
```

Edit `cli\riecoin-gpu\config.json` first: pool account and `"network_mining_enabled": true`.
Options, dashboard and Windows details: [GPU command line](Command-line-GPU#on-windows).
The CPU command line is described in [CPU command line](Command-line-CPU).

## GPU drivers

- **NVIDIA RTX 30xx or newer**: a current NVIDIA driver is enough; the CUDA engine is inside the package.

See [GPU engines](GPU-engines).

## Data and settings

Settings and history are kept in `%LOCALAPPDATA%\GapMiner Horizon RC3` (the folder keeps the name of the first
Horizon release), the same folder as earlier Horizon releases. It holds `settings.json` (interface settings),
`riecoin-pool.json` (pool account and engine choice) and your history. Updating to a new package keeps them.
Horizon Riecoin and the full Horizon cannot run at the same time (they share a lock).

## Uninstall

Close Horizon, then delete the folder. Your settings and history stay in your profile until you remove them.
