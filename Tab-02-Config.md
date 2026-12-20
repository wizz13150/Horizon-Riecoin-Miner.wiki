# 02 Config · Profiles and workers

A profile says how a device mines: its pool account and its CPU threads. Give each card and the
processor a profile; a change applies the next time that device starts.

![02 Config](images/02-config.png)

## 1 · Workers

One row per device found on this computer (every graphics card, and the processor), with its profile, the engine it
will use, the pool account of its profile and its state. Pick a profile in the row to change it.

- **Refresh hardware** reads the cards again (after adding a card or updating a driver).
- **Use "…" for every device** gives the selected profile to every device.

Two cards can mine to two different pool accounts at the same time: each card starts with the account of its own
profile.

## 2 · Profile

**+ New** and **Duplicate** add a profile; the chips above the form select one.

| Field | Meaning |
|---|---|
| Name | Any name, shown in the worker rows |
| Pool account | One of the accounts of [03 Pool](Tab-03-Pool); its login and payout address are shown below |
| CPU threads | Processor only. **Auto** uses the value shown; **Custom** sets the number of threads |

**Make default** makes the selected profile the default one: it is used by every device without a profile of its
own, and by the launcher and the command line. **Delete profile** removes it; devices that used it go back to the
default profile (the default profile itself cannot be deleted).

Click **Save profiles** to keep your changes, or **Discard changes**.

## 3 · The same for every device

Sieve geometry, primorial and the engine switches belong to the release and are not settings. On a CUDA card the
deep-sieve depth follows the free memory of that card each time it starts. When connected to a pool or a wallet,
the live network target is always used.
