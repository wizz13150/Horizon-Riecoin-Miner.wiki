# Release notes: Horizon Riecoin RC9

The first Riecoin-only edition of Horizon: everything for Gapcoin and Primecoin has been removed from the interface,
the code and the packages.

## Packages

| File | System | Contents |
|---|---|---|
| `Horizon-Riecoin-RC9-Windows.zip` | Windows 10/11 x64 | Desktop interface (`Horizon.exe`), CPU and GPU command lines, full sources |
| `Horizon-Riecoin-RC9-Ubuntu.tar.gz` | Ubuntu 24.04 x64 | Desktop interface (`./Horizon`), CPU and GPU command lines, full sources |
| `Horizon-Riecoin-RC9-Debian.tar.gz` | Debian 12 x64 | CPU and GPU command lines (no desktop interface), full sources |

## GPU engine

- **CUDA RC9** on NVIDIA cards with compute capability 8.6 or newer (RTX 30xx and later). See [GPU engine](GPU-engines).

## Interface

- **01 Mining**: a live mining animation (8 scenes, chosen by
  name) shares one frame with the survival and validated-results graphs, side by side at every window size.
  Session and total clocks are in the header.
- **02 Config**: profiles. Each card and the processor get a profile (pool account, GPU engine, CPU threads);
  two cards can mine to two pool accounts at once.
- **03 Pool**: several pool accounts, each usable by any profile.
- **04 Riecoin Science**: the Tuple Lens, with eight views and their null models, plus the previous journal view.
  **My data + network** adds every block of the Riecoin chain, read from public block headers over peer-to-peer.
- **06 Vanity**: rebuilt on PGN Horizon's vanity page: prefix/suffix pattern, odds and expected time, CPU or CUDA
  search, several addresses per search, results table, owner-only backup export and backup verification.
  Keys stay in locked memory until you export them.
- Dark Windows title bar; the hover bubble on the mining surface is gone.

## Command lines

`riecoin-gpu` (Windows, Ubuntu, Debian) and `riecoin-cpu` (Ubuntu, Debian) report `RC9`. `riecoin-gpu` is the same program in
every package, with its dashboard and every card in one instance; on Windows it is `cli\riecoin-gpu\riecoin-gpu.cmd`, run
by the Python bundled in the package. Solo mining needs the Debian package. See [GPU command line](Command-line-GPU).
The dashboard's PRP/s is now measured from the PRP tests actually run; it showed an engine counter that grows during
each work unit.

## Upgrading

Your Horizon Riecoin settings and history are kept (same data folders). Horizon Riecoin and the full Horizon cannot
run at the same time.
