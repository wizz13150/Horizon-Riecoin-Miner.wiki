# 03 Pool · Pool accounts

Where your devices mine and who is paid. You can keep several accounts; each profile of
[02 Config](Tab-02-Config) points to one of them.

![03 Pool](images/03-pool.png)

## Accounts

The list on the left shows every account with its pool, its login and the profiles that use it.
**+ New** adds an account, **Duplicate** copies the selected one. The **default** account is the one the launcher,
the command line and earlier versions read.

## Account

| Field | What to enter |
|---|---|
| Name | Any name, to recognise the account in tab 02 |
| Pool host | The pool's address, for example `Stelo.xyz` |
| Pool port | The pool's Stratum port, for example `2005` |
| Payout address | Your Riecoin address (`ric1…`); see [06 Vanity](Tab-06-Vanity) to make one |
| Pool login / worker | As the pool asks; usually your address or `address.worker` |
| Pool password | As the pool asks; often `x`. **Show** reveals it |

Click **Save accounts** (or **Discard changes**). **Delete account** removes the selected one; an account still used
by a profile must first be replaced in that profile, and at least one account is kept.

- Accounts are saved in your private profile. Credentials are **not encrypted**: do not reuse an important
  password.
- Changes apply at the next start of a device; no miner starts automatically.
- Connection state and pool results (accepted, rejected, stale, errors) appear on [01 Mining](Tab-01-Mining)
  once a device is ON. Horizon never counts a share as accepted unless the pool said so.

## Solo mining with a wallet

The command-line miners can mine solo against your own Riecoin wallet (`--mode solo`); see
[Configuration file](Configuration-file).
