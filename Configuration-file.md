# Configuration file

Each command-line miner reads one `config.json` next to it (or the file given with `--config`), in every package.
On Windows and Ubuntu, `minimum_prime_count` accepts 5 only and the `solo` section is refused: see
[what depends on the package](Command-line-GPU#what-depends-on-the-package).
Comments after `//` are allowed. Nothing mines until you set `"network_mining_enabled": true` in the section you use.

## `cli/riecoin-gpu/config.json`

```jsonc
{ // GPU mining configuration
  "schema": "horizon-riecoin-config-v1",
  "gpu": {
    "count": "auto",               // GPUs: auto or a count
    "devices": [{"id": "all"}]     // 1-based IDs from --list-devices, or all
  },
  "pool": {                        // --mode pool
    "network_mining_enabled": false,
    "network": "mainnet",
    "host": "Stelo.xyz",
    "port": 2005,
    "minimum_prime_count": 5,      // shares from 5 to 7 primes
    "payout_address": "",          // your ric1… address
    "username": "",                // address and worker, as the pool asks
    "password": ""
  },
  "solo": {                        // --mode solo
    "network_mining_enabled": false,
    "rpc_host": "127.0.0.1",
    "rpc_port": 28332,
    "rpc_username": "",
    "rpc_password": "",
    "payout_address": "",
    "rpc_scheme": "http",          // http or https
    "rpc_path": "/"
  }
}
```

### Choosing cards

- All cards: `"devices": [{"id": "all"}]`.
- Cards 1 and 3: `"devices": [{"id": 1}, {"id": 3}]` (IDs from `riecoin-gpu --list-devices`).

### Pool or solo

- **Pool**: fill `pool`, set its `network_mining_enabled` to `true`, run `--mine`.
- **Solo**: run your own Riecoin wallet with RPC enabled, fill `solo`, set its `network_mining_enabled` to `true`,
  run `--mine --mode solo`.

`cli/riecoin-cpu/config.json` has the same `pool` and `solo` sections, plus:

```jsonc
  "cpu_ifma": "auto",              // auto or off
  "cpu": {
    "count": "auto",
    "devices": [{"id": "all", "threads": "auto"}]
  }
```

## Desktop interface

The interface keeps its settings in your data folder (`settings.json`, `riecoin-pool.json`); you change them in
[02 Config](Tab-02-Config) and [03 Pool](Tab-03-Pool).

## Privacy

Passwords are stored in clear text in these files. Never share a configuration file or a log without removing them.
