# Licences

Each package has a `licenses/` folder with the texts of the components it ships:

| File | Covers |
|---|---|
| `GapMiner-LICENSE` | The original GapMiner code the interface descends from |
| `CGBN-LICENSE` | NVIDIA CGBN (big-number arithmetic on the GPU) |
| `NVIDIA-CUDA-EULA.txt` | The CUDA runtime redistributed with the CUDA engine |
| `gmp/` | GNU MP |
| `msys2/` | Qt 6, GCC runtime, MPFR, ICU, OpenSSL, curl, Jansson and the other shared libraries (one subfolder each) |
| `rich-LICENSE.txt` | rich (MIT), the terminal dashboard library carried in `cli/riecoin-gpu/vendor` |

`licenses/README.md` maps every component to its notice, including CPython, pyzmq and Protocol Buffers in the Windows package.
The shared libraries are shipped as replaceable files, not folded into the Horizon executable.

The CPU engine is derived from rieMiner; its
licence is in `source/riecoin-cpu-native-ifma`.
