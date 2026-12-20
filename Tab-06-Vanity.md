# 06 Vanity

Make Riecoin addresses that start or end with the letters you choose, for example `ric1p777…`.

![06 Vanity, three addresses found](images/06-vanity.png)

## 1 · Pattern

1. Choose **Prefix**, **Suffix** or **Both**.
2. Type your letters after `ric1p`. Riecoin addresses are Bech32m: lowercase letters and digits **except b, i, o and 1**.
   Capitals are turned into lowercase. A suffix includes the checksum.
3. Under the field, Horizon shows your address shape and the odds, for example
   *about 1 address in 32,768 matches · about under a second per address at 44,825 key/s*.
   Each extra letter makes the search about 32 times longer.

## 2 · Search

| Setting | Choices |
|---|---|
| Devices | This PC's CPU (all threads) and/or your NVIDIA CUDA cards |
| Key type | **Fast · rawtr** (default, needed for the GPU) or **Standard · tr** |
| Addresses | 1, 5, 10, Continuous, or any number up to 1000 |

**Find addresses** starts; **Stop** ends the search. The counter shows *found / asked*.

## Your addresses

Found addresses are listed with their pattern, network and time. The private key column says
**In memory · not exported**: the key exists only in locked memory on this PC.

| Button | What it does |
|---|---|
| Export selected… | Writes one owner-only backup file per selected address into a folder you choose; never overwrites a file |
| Copy selected address | Copies the address (never the key) |
| Remove selected… | Forgets the selected addresses; their keys are lost if not exported |
| Import key file… | Opens an existing backup file, verifies it and adds its address to the table |

Closing Horizon **discards every key that was not exported**; Horizon warns you first.

## Safety

- Every found key is checked twice before it is shown: the address is derived again from the key, and a signature is
  made and verified.
- Export the backup, then open it with **Import key file…** to check it, **before** sending coins to the address.
- Keep backup files private: anyone with the file can spend the coins.
