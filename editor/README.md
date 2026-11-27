# Gift Balance

![Golden pheasant male](https://github.com/Rahulchaube1/blyx-gift-balance/raw/v0.1.2/editor/icon.png)

Redeem a prepaid balance multiple times, decline overdrafts, and close an exhausted card.

Commerce and fulfillment · framework · 0.1.2

Framework bird: Golden pheasant male.

## Drive the workflow

Start with `gift_balance_start()`. For each event call `gift_balance_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `gift_balance_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `gift_balance_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | issue | x>0 | active | load_credit | x |
| active | redeem | x>0 and x<r | active | debit | r-x |
| active | redeem | x=r | spent | drain | 0 |
| active | topup | x>0 | active | load_credit | r+x |
| active | freeze | always | frozen | suspend | r |
| frozen | resume | always | active | enable | r |

Phase IDs in order from zero: idle, active, spent, frozen.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- issue 30 redeem 11 freeze 0 resume 0 redeem 19
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo gift_balance@0.1.2
blyxc native-run gift_balance-demo/main.blyx
```

Install with `nest add gift_balance@0.1.2` and import `vendor::gift_balance::gift_balance`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)


## Editor snippets

Use this extension with the Blyx Language extension. In a .blyx file, type one of the following prefixes and invoke editor completion.

- `gift_balance_start`
- `gift_balance_step`
- `gift_balance_command`
- `gift_balance_replay`
- `use_gift_balance`
