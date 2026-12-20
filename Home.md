# Horizon Riecoin: wiki

Horizon Riecoin is a miner for **Riecoin** only. It searches for prime constellations with a GPU engine
(CUDA, NVIDIA cards) and a native CPU engine. It has a desktop interface for Windows and Ubuntu, and command-line
miners for Windows, Ubuntu and Debian.

![Mining tab](images/01-mining.png)

## Start here

| I want to… | Page |
|---|---|
| Install on Windows 10/11 | [Installation on Windows](Installation-Windows) |
| Install on Ubuntu 24.04 (interface + command line) | [Installation on Ubuntu](Installation-Ubuntu) |
| Mine on a Debian 12 server (command line only) | [Installation on Debian](Installation-Debian) |
| Know which GPU engine my card uses | [GPU engine: CUDA](GPU-engines) |
| Set up my pool account or wallet | [03 Pool](Tab-03-Pool) and [Configuration file](Configuration-file) |
| Make a RIC address that starts with my word | [06 Vanity](Tab-06-Vanity) |
| Build from source | [Building from source](Building-from-source) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## The desktop interface, tab by tab

| Tab | What it is for |
|---|---|
| [01 Mining](Tab-01-Mining) | Start and stop each processor; live speed, constellations, pool results; survival graphs and the mining animation |
| [02 Config](Tab-02-Config) | Profiles: the pool account, GPU engine and CPU threads of each device |
| [03 Pool](Tab-03-Pool) | Pool accounts: host, port, payout address, worker and password |
| [04 Riecoin Science](Tab-04-Riecoin-Science) | Tuple Lens: your tuples and, optionally, every block of the Riecoin chain, against null models |
| [05 Archive](Tab-05-Archive) | Proofs, jobs and pool outcomes, searchable across the whole history |
| [06 Vanity](Tab-06-Vanity) | Find RIC addresses with a chosen prefix or suffix; keys stay in locked memory until exported |

## Command line

- [GPU command line (`riecoin-gpu`)](Command-line-GPU): Windows, Ubuntu and Debian.
- [CPU command line (`riecoin-cpu`)](Command-line-CPU): Windows, Ubuntu and Debian.
- [Configuration file](Configuration-file): the one `config.json` each command line reads.

## Downloads and checks

Packages are attached to each release: `Horizon-Riecoin-RC9-Windows.zip`, `Horizon-Riecoin-RC9-Ubuntu.tar.gz`,
`Horizon-Riecoin-RC9-Debian.tar.gz`, with `SHA256SUMS.txt`. See [Integrity](Integrity) to check them.

Other pages: [Release notes RC9](Release-notes) · [Licences](Licences)
