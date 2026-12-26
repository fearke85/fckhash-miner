# Keryx

**English** · [Português (Brasil)](README.pt-BR.md) · [All coins](../../README.md)

Mining Keryx with FCKHash. Algorithm: `keryxhash`.

> [!WARNING]
> **The First Contact hard fork (H19)** activates at DAA 189,350,000 (2026-12-26, around 14:10 UTC).
> From then on you need FCKHash 1.6.0 or newer: the network rejects the shares of earlier versions.
> 1.6.0 mines Keryx **on pools only**; solo comes back in a later version.

## Cards

- NVIDIA Turing or newer (RTX 20xx, 30xx, 40xx, 50xx) with 8 GB or more.
- NVIDIA CMP 170HX, including cards unlocked to 64 GB, which mine tier 5. Measured: ~3.2 MH/s per
  card at a 200 W power limit.
- NVIDIA H100, H200 and B200. Measured on a test bench: about 5.5 MH/s on an H100 NVL at tier 0 and its 400 W
  limit. H200 and B200 are not tested yet.
- Cards with 6 GB or less are not supported.
- Pascal (GTX 10xx, P104/P106) and older are not supported.

## Which tier does my card mine?

Each card mines the highest tier whose model fits in its memory with room left to answer that
tier's AI requests. You do not need `--tier`.

| Card memory | Tier | Free disk for the model |
| --- | --- | --- |
| 8-11 GB | 0 | ~4.5 GB |
| 12 GB | 1 | ~10 GB |
| 16-20 GB | 2 | ~12.5 GB |
| 24 GB | 3 | ~17 GB |
| 32 GB | 4 | ~24 GB |
| 48 GB | 5 | ~60 GB |
| 80 GB | 6 | ~71 GB |
| 96 GB | 7 | ~97 GB |
| 141 GB or more | 8 | ~249 GB |

Tier 5 also needs about 24 GB of free system memory to answer AI requests, and tier 8 about 120 GB.
The models of versions before 1.6.0 that no tier uses any more stay on the disk; delete their
folders to free the space.

Each AI answer is also kept on disk for 12 hours, tens of MB per answer, so leave a few GB free
beyond the model on a rig that answers many requests.

With a monitor attached, what the desktop takes does not count, and a card near the edge may
mine one tier lower.

## Settings

Install the package with your platform's guide, then use these values.

### HiveOS flight sheet

| Field | Value |
| --- | --- |
| Miner name | `fckhash` |
| Installation URL | `https://github.com/fearke85/fckhash-miner/releases/download/v1.6.0/fckhash-1.6.0.tar.gz` |
| Hash algorithm | `keryxhash` |
| Wallet and worker template | Pool: `%WAL%.%WORKER_NAME%`. Solo: `%WAL%` |
| Pool URL | Pool: `stratum+tcp://krx.suprnova.cc:4404`, or `stratum+ssl://krx.cryo-pool.com:5555`. Solo: `grpc://IP:PORT` of your node |
| Password | `x`, or the pool password |

The wallet is your Keryx address, `keryx:...`. Install guide: [HiveOS](../../docs/en/hiveos.md).

### start-keryx.sh (Linux) and start-keryx.bat (Windows)

The pool line is already filled in. Put your address in `-wallet`. For solo, comment the pool
line and uncomment the solo line.

| What | Value |
| --- | --- |
| `-wallet` | Your Keryx address, `keryx:...` |
| `-worker` | A name for this rig on the pool |
| `-pool` | `krx.suprnova.cc:4404` |
| `-node` | Solo only: `grpc://IP:PORT` of your node |
| `--escrow-cert` | Solo only, first start: see [solo mining](docs/en/solo.md) |

### Pools

| Pool | Address | Transport |
| --- | --- | --- |
| Suprnova | `krx.suprnova.cc:4404` (EU), `stratum-us.suprnova.cc:4404` (US) | plain; `stratum+ssl://krx.suprnova.cc:4405` also works |
| Cryo Pool | `krx.cryo-pool.com:5555` | encrypted only: `stratum+ssl://krx.cryo-pool.com:5555` |

`-pool` takes a bare `host:port` or a stratum URL; `stratum+ssl://` (or `stratum+tls://`) wraps
the connection in TLS. The miner checks the pool's certificate, so an address without a valid
certificate does not connect. The same wallet and worker work on both pools; each one has its own
dashboard. On HiveOS, put the full URL in the Pool URL field.

Install guides: [Linux](../../docs/en/linux.md) · [Windows](../../docs/en/windows.md).

## Proxima on the same cards

A card can mine Proxima beside Keryx at once: Keryx keeps nearly all of its hashrate (98% by
default) and Proxima mines the room it leaves. Add four flags to the Keryx settings; nothing else
changes. Linux, HiveOS and Windows (not WSL). The miner measures each card at the first start
and shares it only when the two coins do more work together than one alone; a card where no split
keeps 98% of Keryx takes the split that adds the most work (`-dual-keep 100` leaves it to Keryx).
In a rig with other cards, those mine Keryx alone.

| Flag | Value |
| --- | --- |
| `-dual` | `proxima` |
| `-dual-pool` | `stratum+tcp://us3.innovlab.cc:19701` (`eu3.innovlab.cc:19701` in Europe), `http://prox.ariabrain.com:3359` (AriaPool) or `stratum+ssl://proxi.suprnova.cc:3356` (Suprnova) |
| `-dual-user` | InnovLab: your Proxima address. AriaPool: a name for this rig. Suprnova: `ACCOUNT.WORKER` |
| `-dual-password` | InnovLab / Suprnova: `x`. AriaPool: your account token |

On HiveOS keep the flight sheet as above and put the flags in **Extra config arguments** (or enable
**Dual mining** in the [Web Panel's Control tab](../../docs/en/panel.md)):

```
-dual proxima -dual-pool stratum+tcp://us3.innovlab.cc:19701 -dual-user YOUR_PROXIMA_ADDRESS.%WORKER_NAME%
```

With `start-keryx.sh`, add them to the pool line. There `-worker` names the
rig on both pools: give only your Proxima address on InnovLab, leave `-dual-user` out on AriaPool,
give only `ACCOUNT` on Suprnova. Standalone Proxima guide: [coins/proxima](../proxima/README.md).

- **First start:** each card measures how the two coins share it, about 4 to 8 minutes, mining
  both the whole time. The result is kept and measured again only after an update or a new
  overclock.
- **AI requests:** Proxima stops for the length of each answer, and Keryx answers on the whole
  card as before.
- **Screen and stats:** Proxima's hashrate and shares on the miner's screen, beside Keryx's and
  per card; `"dual"` in `/stats`; Hive's second algorithm.
- **Overclock:** `-auto-oc` keeps tuning the cards that mine Keryx alone. A card that mines two
  coins keeps the clocks you give it with `-lock-cclock` and `-cclock`, or the driver's. Two
  coins draw more power and heat than Keryx alone.
- **How much Keryx keeps:** `-dual-keep 95` gives Proxima more of the card for up to 5% of
  Keryx's hashrate. Options: [miner options](../../docs/en/options.md#two-coins-on-the-same-cards).

## Pearl on the same cards (Fl4shMiner)

On Linux and HiveOS, a rig can mine Pearl (PRL) beside Keryx on every card at once: FCKHash runs
[Fl4shMiner](https://github.com/Fl4sh9174/Fl4shMiner/releases) (1.6.4 or newer) for the Pearl
side, starts and stops it with the miner, and shows its hashrate and shares as the second coin.
Download and unpack Fl4shMiner, then add these flags to the Keryx settings:

| Flag | Value |
| --- | --- |
| `-dual-miner` | The full path to the `fl4shminer` program, e.g. `/home/user/fl4shminer/fl4shminer` |
| `-dual` | `pearl` (the default with `-dual-miner`) |
| `-dual-pool` | Your Pearl pool, e.g. `stratum+tcp://pool.peryn.ai:3333` (Peryn) |
| `-dual-user` | Your Pearl address, plus `.WORKER` if the pool takes one |
| `-dual-password` | The pool's password, e.g. `x` (Peryn also takes options such as `x,minpay=5`) |

On HiveOS, install Fl4shMiner on the rig once (a flight sheet with its Installation URL puts it
in `/hive/miners/custom/fl4shminer`), then go back to the FCKHash flight sheet and put the flags in
**Extra config arguments**:

```
-dual-miner /hive/miners/custom/fl4shminer/fl4shminer -dual-pool stratum+tcp://pool.peryn.ai:3333 -dual-user YOUR_PEARL_ADDRESS.%WORKER_NAME% -dual-password x
```

The [Web Panel's Control tab](../../docs/en/panel.md) has the same settings: pick `pearl` as the
second coin and give the program's path.

- **Core clock offset 0 on every card.** Fl4shMiner changes memory clocks by itself; a memory
  clock change on a card with a core clock offset can halt the card until a reboot. Use a
  locked core clock (`-lock-cclock`) with no `-cclock` offset on every card of the rig. Tested
  with the miner started as root, as for overclock.
- **What it gives:** on an RTX 5070 Ti, Keryx keeps about 95-96% of its hashrate and Pearl
  adds about 36 TH/s, for about 18 W more per card. Whether it pays depends on the two coins'
  prices; Fl4shMiner takes its own fee on Pearl.
- **AI requests:** Pearl pauses on the whole rig while any card answers one and resumes right after.
- **Linux and HiveOS only:** Windows does not let two programs run on one card at the same
  time. On Windows, `-dual proxima` mines a second coin beside Keryx.
- **Auto OC:** `-auto-oc` leaves the cards alone while Pearl mines beside Keryx.
- **Its log:** `data/pearl/partner.log`.

## AI requests

Keryx sends AI requests to the miners of each tier, and every miner of that tier has to answer
them in time. The miner answers them by itself while it mines. A request your rig does not answer
counts as a strike against your payout address: keep the miner running and the cards stable, and
check `log.txt`. More in [troubleshooting](docs/en/troubleshooting.md).

Since H15 the network gives far less time to answer. A request that arrives while the model is
not loaded may be answered late.

The miner's screen shows **AI processed**, the answers your pool or node accepted, and in solo
**AI paid**, the AI rewards the network paid to your wallet and their KRX. A reward arrives about
12 hours after its answer; one that arrives while the miner is stopped is paid but not counted.
Both counts are kept per wallet across restarts. Rigs that mine to the same wallet each count all
of that wallet's rewards.

## More

- [Solo mining](docs/en/solo.md)
- [Keryx options](docs/en/options.md) (after `--`)
- [Keryx troubleshooting](docs/en/troubleshooting.md)
- [Miner options and general troubleshooting](../../docs/en/options.md)
