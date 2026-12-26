# Tenrai

**English** · [Português (Brasil)](README.pt-BR.md) · [All coins](../../README.md)

Mining Tenrai (TRAI) with FCKHash. Algorithm: `tenrai` (TenQ). Pool mining on **Suprnova**, or
solo mining on your own Tenrai node.

The miner shows its speed in **MH/s**.

## Cards

- NVIDIA Turing or newer (RTX 20xx, 30xx, 40xx, 50xx) with **4 GB of memory or more**: the work
  keeps a 2 GiB table in the card's memory and needs about 2.6 GiB of it free.
- NVIDIA H100, H200 and B200, from 1.5.1. Measured on a test bench: about 13.4 MH/s on an H100 NVL at its 400 W limit.
  H200 and B200 are not tested yet.
- Pascal (GTX 10xx) and older are not supported.
- A new table is built at the start and again about every 29 hours; each card takes a few
  seconds, and mining goes on right after.
- Keep the NVIDIA driver up to date. On a driver that cannot take the miner's newest code the
  card still mines, slower, and the log says so.
- **Overclock:** `-auto-oc` and `-offset-tuning` tune the cards that mine Tenrai: the core lock,
  the undervolt and the memory clock, for the best MH/s per watt. The memory clock sets the speed here, so it is one of
  the things they move. They start from the profiles of RTX 20, 30, 40 and 50 cards; the first
  tuning of each card takes a while.

## Settings

Install the package with your platform's guide, then configure from the [Web Panel](../../docs/en/panel.md)
(`http://RIG-IP:4455`) or use the values below.

### Pool

| Pool | `-pool` on Linux and Windows | Pool URL on HiveOS | Login (`-wallet` / `-user`) | Password (`-password`) |
| --- | --- | --- | --- | --- |
| **Suprnova (GPU)** | `stratum+tcp://trai.suprnova.cc:8684` | `stratum+tcp://trai.suprnova.cc:8684` | Your TRAI address (`.WORKER`) | `x` |
| **Suprnova (SSL)** | `stratum+ssl://trai.suprnova.cc:8686` | `stratum+ssl://trai.suprnova.cc:8686` | Your TRAI address (`.WORKER`) | `x` |

### HiveOS flight sheet

| Field | Value |
| --- | --- |
| Miner name | `fckhash` |
| Installation URL | `https://github.com/fearke85/fckhash-miner/releases/download/v1.6.1/fckhash-1.6.1.tar.gz` |
| Hash algorithm | `tenrai` (or put `-coin tenrai` in Extra config arguments) |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `stratum+tcp://trai.suprnova.cc:8684` |
| Password | `x` |
| Extra config arguments | `-coin tenrai` |

Install guide: [HiveOS](../../docs/en/hiveos.md).

### start-tenrai.sh (Linux) and start-tenrai.bat (Windows)

The Suprnova line is ready out of the box. Put your TRAI address in `-wallet`:

| What | Value |
| --- | --- |
| `-wallet` | Your TRAI address |
| `-worker` | A name for this rig on the pool |
| `-pool` | `stratum+tcp://trai.suprnova.cc:8684` |

Install guides: [Linux](../../docs/en/linux.md) · [Windows](../../docs/en/windows.md).

### Solo with your own Tenrai node

Run your node with its mining endpoint on (`127.0.0.1:28702` on the main network) and point
FCKHash at it. Blocks pay the address in `-wallet`:

```
./fckhash -coin tenrai -node 127.0.0.1:28702 -wallet YOUR_TRAI_ADDRESS
```

## Tenrai options

Coin options take two hyphens:

| Option | What it does |
| --- | --- |
| `--tag TEXT` | A name the explorer shows beside the blocks this miner finds: up to 20 letters, digits, spaces and `. _ - / : + @ # ( ) !` |

## Dev fee

1% of the mining time goes to the developer's address, on Suprnova, whichever way you mine.

## Help

- [Discord](https://discord.gg/uK93NPAhbd)
- [Open an issue](https://github.com/fearke85/fckhash-miner/issues/new/choose) and attach the panel's log export or `log.txt`
