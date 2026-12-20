# GPU engine: CUDA

Horizon Riecoin mines on NVIDIA graphics cards with its own CUDA engine.

| Engine | Cards | Origin |
|---|---|---|
| **CUDA RC9** | NVIDIA with compute capability 8.6 or newer: RTX 30xx, RTX 40xx and later | Horizon's own engine |

Other graphics cards are not supported; the processor can still mine with the native CPU engine.

## Seeing your cards

- Interface: **02 Config → GPU device** lists every NVIDIA card. **Refresh GPU inventory** reads them again.
- Command line: `riecoin-gpu --list-devices` prints every NVIDIA GPU with a 1-based ID and its UUID.

## Driver

An NVIDIA driver that supports CUDA 12.8.

## One card, one miner

Never run two miners on the same card at the same time, and never share a card with another program that
loads it fully: the work of both slows down or stops.
