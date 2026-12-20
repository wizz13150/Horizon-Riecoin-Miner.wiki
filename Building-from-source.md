# Building from source

Every package carries its complete sources in `source/`:

| Folder | Component |
|---|---|
| `horizon-ui` | Desktop interface (Qt 6) |
| `riecoin-gpu-a21bk` | CUDA engine RC9 |
| `riecoin-cpu-native-ifma` | Native CPU engine (rieMiner-derived, with IFMA52 paths) |
| `riecoin-network-backend-silver` | Stratum and wallet backend of the GPU engine |
| `data-tools` | Generator of the deterministic tables |
| `third_party` | Bundled dependencies |

Running Horizon needs no compiler, no Python install and no CUDA Toolkit. Building does. No build command starts mining.

## Windows

1. Install **MSYS2** and, in its **UCRT64** terminal:

   ```sh
   pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-clang mingw-w64-ucrt-x86_64-cmake \
     mingw-w64-ucrt-x86_64-ninja mingw-w64-ucrt-x86_64-qt6-base mingw-w64-ucrt-x86_64-sqlite3 \
     mingw-w64-ucrt-x86_64-gmp mingw-w64-ucrt-x86_64-curl m4 sed
   ```

2. From PowerShell, in the package root:

   ```powershell
   .\BUILD-WINDOWS.ps1 -Component launcher       -MsysRoot C:\msys64
   .\BUILD-WINDOWS.ps1 -Component ui             -MsysRoot C:\msys64
   .\BUILD-WINDOWS.ps1 -Component riecoin-cpu    -MsysRoot C:\msys64
   .\BUILD-WINDOWS.ps1 -Component riecoin-network -MsysRoot C:\msys64
   ```

3. CUDA engine RC9: Visual Studio 2022 Build Tools (x64 C++), CMake, Ninja and **CUDA Toolkit 12.8**. From PowerShell
   opened in the **x64 Native Tools Command Prompt for VS 2022**:

   ```powershell
   .\BUILD-WINDOWS.ps1 -Component riecoin-gpu -CudaCompiler "$env:CUDA_PATH\bin\nvcc.exe"
   ```

   It builds primesieve 12.16 from `source/third_party`, then `source/riecoin-gpu-a21bk` with the options of the
   shipped engine (GMP from `source/third_party/gmp`, compute capability 8.6). The result is
   `build\riecoin-gpu\riecoin-r346.exe`. `-Component riecoin-gpu-rc7` builds the earlier RC7 engine.

Outputs go to `build\<component>\`. Details: `docs/COMPILATION-WINDOWS.md` in the package.

## Ubuntu 24.04

```sh
sudo apt-get update
sudo apt-get install build-essential clang cmake ninja-build python3 python3-zmq python3-protobuf qt6-base-dev \
  libsqlite3-dev libboost-json1.83-dev libgmp-dev libmpfr-dev libssl-dev libcurl4-openssl-dev libjansson-dev
BUILD_JOBS=2 bash build.sh
export CUDACXX=/usr/local/cuda-12.8/bin/nvcc
bash build-gpu.sh
```

Details: `docs/BUILD-UBUNTU.md` and `docs/PREREQUISITES-UBUNTU.md`.

## Debian 12

```sh
bash setup-debian.sh build
bash build-gpu.sh
```

## After building

A rebuilt engine has a new SHA-256. The launchers check the hashes of the engines they start, so a rebuilt engine
must be registered in the package manifests (`tools/write-package-manifest.py`, `tools/write-linux-manifests.py`)
before it is used.
