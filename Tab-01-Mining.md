# 01 Mining

The main tab: start and stop each processor, follow what it finds, and watch the search.

![01 Mining: an RTX 3090 mining on a pool, 714 k candidates/s, 522 shares accepted](images/01-mining.png)

## Header

| Box | Meaning |
|---|---|
| **Session active time / Total active time** | Mining time of this session, and since you first used Horizon Riecoin |
| **Riecoin engine** | Which engines run: *Silver* (GPU) and *Bronze* (CPU) |
| **Live c/s · prp/s** | Candidates tested per second, and probable-prime tests per second |
| **Constellations** | MIN5: tuples with at least 5 primes out of 7; Q7: complete 7-prime constellations |
| **Pool A/R/S/E** | Shares Accepted / Rejected / Stale / Errors, as reported by the pool |
| **Network target** | Size in bits of the numbers the network asks for right now |

## Processor cards

One card per processor: the CPU, and each NVIDIA GPU (CUDA engine).
The button at the top right of a card starts and stops it (**OFF** → **ON**). A card that needs setting up shows
**OFF · CONFIG**: open [02 Config](Tab-02-Config) and [03 Pool](Tab-03-Pool) first.
Nothing starts by itself when Horizon opens.

## Mining animation

The band in the middle shows the search as it happens. Pick a scene by its name:

| Scene | What it shows |
|---|---|
| ≡ Lehmer's chains | The sieve drawn as Lehmer's 1926 bicycle-chain machine: the pins are the residues the Riecoin pattern forbids for each small prime (mod 3 … mod 23) |
| ☂ The forecast and the rain | One lane per level over two minutes; the corridor is this session's own measured average, not a model |
| ⚑ Han Xin counts his soldiers | Rows of 3, 5 and 7: one column survives each time, ending on the one spoke in 210 the pattern allows (n ≡ 11 mod 210) |
| ✒ Gauss's ledger | One column per card, one line per second of its measured work, each result written on the line of the second it arrived |
| ∿ Riemann's music | The sum of the waves of the first zeros of the zeta function; each result is a step on the string |
| ◎ The seven-anchor lens | Each result seen through the 7 positions of the constellation (taken from PGN Horizon's animation) |
| ⋔ The comb on the number line | Each result placed on the number line, under the comb of the pattern |
| ⌬ Prime molecules | One atom per prime member, bonded by the real gaps 2, 4, 2, 4, 6, 2 |

Every scene is fed by the miner's real results.

Before a worker runs, the animation shows **WAITING FOR A RUNNING RIECOIN WORKER**.

## Graphs

Below the animation, in the same frame, two graphs side by side:

- **Left: constellation survival.** How many candidates reach V0, V1 … V7 (0 to 7 primes found), on a log scale.
  Buttons: **Survival**, **Constellations**, **Yield**, **Difficulty**.
- **Right: validated results.** Q5 … Q9 results confirmed by the validator, per hour.
- **Current run / Full history** switches between this session and everything recorded.

The left graph counts what the engine *processed*; the right one counts what was *validated*. They are kept apart on
purpose: a V7 in the left graph is not yet a validated Q7.
