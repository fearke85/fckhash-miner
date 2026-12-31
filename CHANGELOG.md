# Changelog

What changed in each version of FCKHash, newest first. One version covers every coin; a change
for one coin names it.

FCKHash 1.0.0 follows fear-miner 1.6.8: the same miner under a new name, with its own version
numbers. What changed up to fear-miner 1.6.8 is in the
[fear-miner changelog](https://github.com/fearke85/fear-miner/blob/main/CHANGELOG.md).

## 1.6.6 (2026-12-31)

- **Keryx: RTX 30 cards mine the same or a little more.** On a pool against 1.6.5, at the same clocks: an RTX 3060 on
  Windows read 0 to 4% more over two runs; on a HiveOS rig with clocks already tuned, two RTX 3060, an RTX 3070 and two
  RTX 3080 stayed within 0.4%.
- **Windows, Keryx: much less CPU.** Mining used to keep one CPU core busy per card. Now it takes about 4 to 8% of a
  core on an RTX 3060 and an RTX 5070 Ti. The RTX 5070 Ti may lose up to 0.3% hashrate for it: start with
  `FCKHASH_SYNC=cushion` to get the old behaviour back.
- **Keryx: a found share is prepared 2 to 3 times faster**, so it reaches the pool a few milliseconds sooner. Hashrate
  does not change.
- **Auto-OC keeps the clocks it found with the version before.** Start once with `-retune` to search again.

## 1.6.5 (2026-12-30)

- **Keryx: more hashrate or less power on RTX 30 and RTX 50.** Measured on nine cards on a pool against 1.6.4,
  which mines Keryx like 1.6.3, with the clocks held fixed:
  - RTX 5070 Ti: same hashrate with 3 to 4% less power.
  - RTX 3080 at 900 MHz core: 5.6% more hashrate for 1.5% more power.
  - RTX 3060: 1 to 3% more hashrate at the same power or a little less.
  - RTX 3070 at 900 MHz core: 5.6% more hashrate at the same power. At higher clocks most of the gain is power.
  - Other RTX 30 and RTX 50 cards were not measured. RTX 20 and RTX 40 mine as before.
- **Auto-OC keeps the clocks it found with the version before.** Start once with `-retune` to search again.
- **New since 1.6.3, first seen in the 1.6.4 test version:**
  - **A different coin on each card**, each with its own pool, wallet and clocks: `-also` on the start line, or
    **Control → Coins on other cards** in the panel.
  - **The panel shows the miner's own screen**, live, in the Overview.
  - **The panel no longer loses settings:** an old browser tab cannot overwrite newer ones, and settings that fail
    to start give way to the last ones that mined.
  - **Clocks you set stay on** when a coin starts mining right away.
  - **Keryx:** a card that does not answer AI requests no longer wakes up for them, so it uses less power.

## 1.6.4 (2026-12-28)

- **A different coin on each card.** One rig mines several coins at once, each on the cards you pick, with its
  own pool, wallet and clocks: `-also` on the start line, or **Control → Coins on other cards** in the panel.
- **The panel shows the miner's own screen**, live, in the Overview. Hide it with a button; the browser remembers.
- **The panel no longer loses settings.** An old browser tab cannot overwrite newer settings, unsaved edits stay
  until you apply or discard them, each coin keeps its pool and wallet, and settings that fail to start give way
  to the last ones that mined.
- **Clocks you set stay on** when a coin starts mining right away. Before, the core lock could come off at once.
- **Keryx:** a card that does not answer AI requests no longer wakes up for them, so it stays cooler and uses less
  power.

## 1.6.3 (2026-12-26)

- **Keryx on your own FCKHASH STRATUM works after First Contact.** 1.6.2 connects to the new stratum but never
  starts mining. Update the stratum to its beta.4 and every rig to 1.6.3 together.
- **After a pool refuses a share because an AI answer is missing (error 26)**, the rig keeps its
  normal network use. Before, it used more until it was restarted.
- **Windows: pressing Install a second time without closing the miner** puts the new version in place. This
  counts from 1.6.3 on. Updating from 1.6.2, if the same version comes back: close FCKHash, open it again and
  press Install once more.
- **Mining on another pool with no problems?** You can stay on 1.6.2: hashrate and tiers are the same.

## 1.6.2 (2026-12-26)

- **Keryx starts by itself at the First Contact hard fork (H19).** Installed before the fork, 1.6.0 and 1.6.1
  mine at once and the pool rejects their shares. 1.6.2 downloads its models, waits for DAA 189,350,000, about
  14:10 UTC on 2026-12-26, and starts mining on its own. The log and the panel show the time left.
- **Mining on 1.6.0 or 1.6.1 now, with rejected shares?** Install 1.6.2.
- **Still on 1.5.1?** It mines until the fork. To lose no time, install 1.6.2 close to the fork: while it waits,
  the cards make 0 H/s on Keryx. On HiveOS, turn off a watchdog that restarts the rig on low hashrate until then.
- **Solo rigs:** switch at the fork, not earlier. 1.6.2 does not answer the AI requests of before the fork, and a
  request left without an answer can cost a strike.
- **An update installed before the fork stays installed.** After ten rejected shares and none accepted, 1.6.0
  and 1.6.1 put the previous version back and were not offered again.
- **Windows, if you press Install and the same version comes back:** close FCKHash, open it again and press
  Install once more.

## 1.6.1 (2026-12-26)

- **Keryx solo is back.** 1.6.0 mined Keryx on pools only. Solo needs **keryx-node 1.7.0** or newer; your
  settings and your escrow folder stay as they were.
- **Strikes are shown per tier**, as the network counts them since First Contact.
- **Keryx, as with 1.6.0:** this version is for the First Contact hard fork (H19), at DAA 189,350,000, about
  14:10 UTC on 2026-12-26. Switch when the fork activates: before it the network rejects its shares and blocks.

## 1.6.0 (2026-12-26)

- **Keryx: required for the First Contact hard fork (H19)**, at DAA 189,350,000, about 14:10 UTC on
  2026-12-26. From then on earlier versions no longer mine Keryx. Before it, 1.6.0 cannot: the network
  rejects its shares. Switch when the fork activates.
- **Keryx pools only for now.** 1.6.0 does not mine Keryx solo and stops at the start with `-node`. Move solo
  rigs to a pool; solo comes back in a later version.
- **Nine tiers, five of them with a new model.** The miner downloads what your cards need at the first
  start: 12.3 GB for a 16 GB card, 16.5 GB for 24 GB, 23.7 GB for 32 GB. The models of the 8 to 12 GB cards
  do not change. Sizes for every card are in the [Keryx guide](coins/keryx/README.md#which-tier-does-my-card-mine).
- **If you force a tier with `--tier 5`, `6` or `7`**, raise it by one: 48 GB cards have a tier of their own now,
  the new tier 5.
- **AI requests with prompts of up to 64k tokens**, twice as long as before. Tested on RTX 3060, 3070, 3080 and
  5070 Ti: the slowest full-length answer took 99 seconds, on an RTX 3060, of the 336 the network allows.
- **Keryx dev fee: 1%**, down from 2%.
- **Keryx on RTX 30 cards: up to 6% more hashrate** where the core clock is low, measured on an RTX 3080 at
  900 MHz; about 2% over a rig of five RTX 30 cards. At 1500 MHz it does not change.
- **Not tested yet:** AI answers on RTX 20 and RTX 40 cards and on tiers 3 to 8. A card that does not pass the
  start-up check keeps mining without AI requests, and a pool may refuse it. Tell us on Discord how yours does.

## 1.5.1 (2026-12-23)

- **Tenrai: support for NVIDIA H100, H200 and B200 cards.** 1.5.0 could not start it there. On a test bench,
  an H100 NVL at its 400 W limit makes about 13.4 MH/s.
- **Keryx on an H100: about 12% more hashrate** than 1.5.0 at the same 400 W, from 4.9 to 5.5 MH/s on an
  H100 NVL at tier 0, on a test bench. H200 and B200 cards get the same change.
- **Keryx on RTX 50 cards: about 0.4% more hashrate** at the same energy per hash, measured on an
  RTX 5070 Ti.
- **Not tested yet:** 1.5.1 has not run on an H200 or a B200, and on an H100 it has not mined on a pool or above
  Keryx tier 0. Tell us on Discord how yours does.
- On RTX 20, 30 and 40 cards and the CMP 170HX the hashrate does not change.

## 1.5.0 (2026-12-22)

- **New coin: Tenrai (TRAI), algorithm `tenrai`.** Pool mining on Suprnova, or solo on your own Tenrai
  node, on NVIDIA Turing or newer cards with 4 GB of memory or more. Start it with `-coin tenrai`,
  with `start-tenrai.sh` or `start-tenrai.bat`, or from the panel; the settings are in
  [coins/tenrai](coins/tenrai/README.md). The dev fee is 1%.
- **Tenrai, measured on the pool:** an RTX 5070 Ti at a 2400 MHz core lock and core +600 ran 30 minutes at
  6.16 MH/s and 184 W, with 141 shares accepted and none rejected. A rig with two RTX 3060, one RTX 3070,
  two RTX 3080 and two RTX 5070 Ti runs at 30.0 MH/s and 1154 W with `-offset-tuning`: about 2.5 MH/s on
  each RTX 3060, 3.2 on the RTX 3070, 5.0 on each RTX 3080 and 5.9 on each RTX 5070 Ti.
- **Tenrai, not measured yet:** RTX 20 and RTX 40 cards, and solo on the main network (solo was
  checked on a development network). Tell us on Discord how yours does.
- **Tenrai and the core offset:** on an RTX 3060 locked at 1350 MHz, core +300 cost 14% of the hashrate against
  offset 0. The RTX 3070 and 3080 did not change. `-offset-tuning` finds this by itself.
- **Encrypted pool ports (`stratum+ssl://`) now also work on pools that accept only post-quantum key
  exchange**, for every coin. Nothing to change in your settings.

## 1.4.5 (2026-12-15)

- **New `-offset-tuning`: the miner tunes the core and memory offsets from the clocks you set.**
  Without `-auto-oc`, add `-offset-tuning` and each card starts from its `-cclock` and `-mclock`;
  the miner then looks for the offsets with the best hashrate per watt, cards at 70 °C at most.
  Your `-lock-cclock`, `-lock-mclock`, `-pl` and `-fan` stay as you set them, and a card with no
  `-lock-cclock` is held at a safe start clock. The result is saved per card, so the next start
  uses it at once; `-retune` and `-max-fan` work with it. On an RTX 5070 Ti mining Keryx with the
  core locked at 2200 MHz, core +900 and memory +500 gave 5% more hashrate per watt than offset 0,
  at the same hashrate. With `-auto-oc` the flag is ignored. While it runs, the panel's manual
  overclock cannot change these cards.
- **Keryx, on our pool:** the changes of 1.4.3 and 1.4.4 reach every rig with this version: the rig
  passes the pool server's check, a large share no longer delays the next share or job, and a
  connection that closes early is retried with a growing pause.

## 1.4.4 (2026-12-10)

- **Keryx: on our pool, a large share no longer delays the next share or the next job.** When the pool offers a second link, the rig moves the session onto it. If that link does not come up, the rig stays on the connection it already opened and keeps mining. Other pools are unchanged. The dev-fee window stays on the original connection.

## 1.4.3 (2026-12-09)

- **Keryx: rigs connect to the new pool server and start mining.** The server checks a rig before
  sending it work; the miner passes that check and starts mining. Other pools keep working as
  before.
- **Keryx: a pool that closes the connection just after the rig connects is retried with a growing
  pause.** The first retries wait 2 s, 4 s, 8 s and so on, up to 60 s; a connection that mined for
  10 s or more resets the wait to 2 s.
- **The pool panel now shows the miner's own name and version.**

## 1.4.2 (2026-12-08)

- **Pools on an encrypted port work again.** FCKHash 1.4.0 and 1.4.1 stopped within seconds of
  connecting to a pool through `stratum+ssl://` (for example Cryo Pool or Suprnova's SSL port),
  restarted, and stopped again. Plain ports were not affected. Update every rig that mines on an
  encrypted port.
- **Keryx: a failed audit answer now leaves its reason on disk.** When the rig cannot answer part
  of an audit, the log still says only that it failed; the reason is saved in
  `diagnostics/ai-failures.jsonl` inside the Keryx data folder (256 KiB at most). Send that file to
  support when audits fail.

## 1.4.1 (2026-12-07)

- **Keryx, solo: tier 0 and tier 1 requests are answered again.** On a rig serving the small
  tiers, every request was answered by the card but never published, so each one ended as a miss
  and counted toward a strike. The answers now go out. Update every solo rig that serves tier 0
  or 1.

## 1.4.0 (2026-12-07)

- **Keryx: the AI model stays loaded and the card keeps mining.** The card that answers a tier's
  AI requests no longer stops mining while it waits for one: it pauses for the request, a fraction
  of a second to a few seconds for the setup, and mines again. Measured on an RTX 3090: 2.0 MH/s
  at every tier, within 1% with the model loaded.
- **Keryx: every AI request gets the full 32k-token window**, on every tier. Long prompts are
  answered on the same pass, with no reload.
- **Keryx: one card per tier answers AI.** The start checks the tier's cards in order with the
  real checks. A card that fails keeps mining and the next one takes over; the other cards of the
  tier are never interrupted by a request.
- **Keryx: smaller cards reach higher tiers.** A 16 GB card (RTX 5070 Ti) mines tier 2 and answers
  its requests, and a 24 GB card (RTX 3090, 4090) mines tier 3, with a monitor attached too. Tiers 4
  and up keep their model loaded the same way; their memory needs rose by about 0.5 GB and have not
  been validated on a card yet.
- **Keryx, solo: new `--anti-strike` option for a rig left running alone.** The node suspends a
  miner's cut for 24 hours after three strikes, and a strike counts when the rig misses a request
  of its tier. With the option, a strike makes the rig test its AI answers, and when the free hour
  after a strike is ending a tier stops mining while it cannot answer: every card of it resting
  after a crash, your answers' checks cannot be followed, the node is away, or a test failed. It
  mines again as soon as the cause is gone. Off by default, only with `--node`; it costs that
  tier's hashrate while stopped. Details in the Keryx options page.
- Updated libraries.

## 1.3.5 (2026-12-05)

Everything since 1.3.1 (1.3.2 to 1.3.4 were tests):

- **Keryx: the 96 GB and 141 GB tiers start** on datacenter cards (H200 class). 1.3.1 stopped
  right after the download, saying the model was incomplete, though the download was whole. The
  model already on disk is used as it is.
- **Keryx, 141 GB tier: the model's second file is checked before mining starts.** The first
  start reads it once (a few minutes); later starts take seconds. A damaged copy is downloaded
  again by itself.
- **Faster starts on servers with plenty of RAM:** the model loads into the cards at the speed
  the disk allows. Rigs with little RAM load as before.
- **Keryx: pool connection improvements.** Better compatibility with the pools' requests.

## 1.3.4 (2026-12-05)

- **Keryx: pool connection improvements.** Better compatibility with the pools' requests.

## 1.3.3 (2026-12-05)

- **Keryx, 141 GB tier: the model's second file is checked before mining starts.** The first
  start reads it once (a few minutes); later starts take seconds. A damaged copy is removed and
  downloaded again by itself, and a missing one is downloaded at start. Without this check the
  audits of that tier's AI answers could not be answered.
- **Faster starts on servers with plenty of RAM:** the model loads into the cards and is checked
  at the speed the disk allows, and the miner no longer reads that second file at every start.
  Rigs with little RAM load as before.

## 1.3.2 (2026-12-05)

- **Keryx: the 96 GB and 141 GB tiers start** on datacenter cards (H200 class). 1.3.0
  and 1.3.1 stopped right after the download, saying the model was incomplete, though the
  download was whole. The model already on disk is used as it is: it is checked
  once more at the first start, and not downloaded again.

## 1.3.1 (2026-12-05)

- **Keryx H18 is live (5 December, 14:07 UTC): update now.** Versions before 1.3.1 do not mine
  Keryx any more: the pools refuse them, 1.3.0 included. 1.3.1 mines on every Keryx pool again.
- **AI answers for the eight new models**, on pool and solo rigs, and the audits of those
  answers (from 1.3.0, which was a test version).
- **The card keeps mining while it answers:** measured on PCIe x1 risers, an AI answer takes
  1-1.5 s on the 8 GB and 12 GB tiers and 2.5-3.5 s on the 16 GB tier.
- **16 GB cards without a monitor serve the 16 GB tier** (measured on an RTX 5070 Ti). A pool rig
  whose AI cannot run keeps mining without AI answers, and says so in its log.
- **Solo rigs:** keep the rig's data folder; the answers kept there are what its audits are
  opened from.

## 1.3.0 (2026-12-05)

- **Keryx H18 with AI answers:** this is the version for the H18 switch (block DAA 171,205,000,
  5 December, afternoon UTC). It mines the eight new models and answers their AI requests, for
  pool and solo rigs, and the audits of those answers. **Install it when the switch happens, not
  before:** it cannot mine the old network. 1.2.0 was a test version that only mined.
- **The card keeps mining while it answers:** an AI request pauses the card's mining for the
  answer only, and does not load the model again. Measured on PCIe x1 risers: 1-1.5 s on the 8 GB
  and 12 GB tiers, 2.5-3.5 s on the 16 GB tier (it was 6-19 s in the builds before).
- **16 GB cards without a monitor serve the 16 GB tier** (measured on an RTX 5070 Ti).
- **A pool rig whose AI cannot run keeps mining** without AI answers, and says so in its log,
  instead of stopping.
- **Smaller pool messages** on pools that offer compressed jobs and shares (Suprnova, Communist).
- **Solo rigs:** keep the rig's data folder; the answers kept there are what its audits are
  opened from.

## 1.2.0 (2026-12-04)

- **Keryx H18:** the network switches to eight new models at block DAA 171,205,000 (about
  5 December, afternoon UTC). This version mines the new lineup only, so **install it when the
  switch happens, not before**: until then it cannot mine the old network. Cards pick their tier
  by memory: 8 GB, 12 GB, 16 GB, 24 GB, 32 GB, and 80, 96 and 141 GB datacenter cards. The new
  models download at the first start, which takes a while: leave disk room (4.5 GB to 249 GB
  per tier).
- **No AI answers in this version:** it declares no model, so the pool sends it no AI request,
  and it only mines. AI answers for the new models come in a later version. A rig on solo mining
  should stay on the previous version until then.
- **Datacenter cards:** H100, H200 and B200 are supported for mining; they have not been tested
  on real hardware yet.
- **Memory floors:** an RTX 3080 10 GB mines the 8 GB tier, and a 16 GB card with a monitor
  attached mines the 12 GB tier.

## 1.1.1 (2026-11-30)

- **Pearl on every card of a mixed rig:** on a rig with RTX 50 and RTX 30 cards, 1.1.0 mined
  Pearl on one kind of card only. Now every card mines it. On a 7-card rig (RTX 30 and two
  RTX 5070 Ti) Pearl went from 79 to 148 TH/s while Keryx went from 10.96 to 10.80 MH/s.
- **Keryx first, then Pearl:** Keryx starts with its overclock first, and Pearl starts once Keryx
  mines. Pearl starts at the cards' stock clocks and gets your overclock back seconds later, once
  it mines: an RTX 5070 Ti could halt when Pearl started under an overclock.
- **Your clocks stay:** Fl4shMiner no longer changes the cards' clocks while it runs beside
  FCKHash, its own restarts included.
- **AI requests:** Pearl now stops on every card while a card answers an AI request. In 1.1.0 the
  cards kept mining Pearl during the answer.
- **HiveOS:** Pearl's hashrate shows per card.
- **Windows:** Pearl beside Keryx runs on Linux and HiveOS only, because Windows does not let two
  programs run on one card at the same time. The Windows panel no longer offers Pearl, and the
  miner says so at start. `-dual proxima` still mines a second coin beside Keryx on Windows.

## 1.1.0 (2026-11-30)

- **NEB several times faster:** against 1.0.2, an RTX 5070 Ti mines about 2.5x more on Kepler
  blocks and more than 10x more on TESS blocks; RTX 30 cards about 5x on Kepler and 20x on TESS,
  with gains on Turing and RTX 40 too. TESS blocks use the card's free memory to go faster, so a
  card with more memory gains more. The miner picks the fastest way for each block by itself.
- **NEB on AriaPool:** the miner reaches full speed on a new pool connection within seconds.
- **Pearl beside Keryx (Linux and HiveOS):** with `-dual-miner PATH` the miner runs Fl4shMiner (1.6.4 or
  newer) on every card beside Keryx, starts and stops it with the rig, pauses it while a card
  answers an AI request, and shows Pearl's hashrate and shares as the second coin on the screen,
  in `/stats` and in the web panel, whose Control tab takes the program's path. Measured on two
  RTX 5070 Ti: Keryx kept about 95-96% of its hashrate and Pearl added about 36 TH/s per card for
  about 18 W more. Keep the core clock offset at 0 on every card while it runs (a memory clock
  change under a core offset can halt a card until a reboot). On HiveOS, with Fl4shMiner installed
  on the rig, put `-dual-miner /hive/miners/custom/fl4shminer/fl4shminer -dual-pool POOL
  -dual-user YOUR_PEARL_ADDRESS.%WORKER_NAME%` in Extra config arguments. Linux and HiveOS only:
  Windows does not let two programs run on one card at the same time.
- **Proxima dual:** a card whose split fails keeps mining Keryx alone instead of restarting the
  miner, and `log.txt` says why each card mines one or two coins.

## 1.0.2 (2026-11-21)

- **Dual mining on every supported card:** with `-dual`, every card whose driver can share it is
  now measured and mines Proxima beside Keryx, not only RTX 50 cards: Ampere and Blackwell, on
  Linux, HiveOS and Windows. A card where no split keeps 98% of Keryx takes the split that adds
  the most work in total, and `-dual-keep 100` keeps it mining Keryx alone. In WSL the miner
  mines one coin (the GPU does not start in WSL on our rig).
- **NEB card telemetry, overclock and pool shares:** cards mining NEB now report their temperatures,
  fan speed, power draw, clocks and checked results in the web panel and on the screen, apply manual
  overclock settings (`-cclock`, `-lock-cclock`, `-mclock`, `-lock-mclock`, `-pl`, `-fan` and the
  panel's overclock controls), and count shares sent to AriaPool in the accepted share counter.
- **Coin tab for every coin in the web panel:** the sidebar's coin tab now updates to the running
  coin's name (`NEB`, `Proxima`, `Vela`, `Numen`, `Vearl`, `Keryx`, or both in dual mode) and opens
  that coin's live counters and per-card status table, and the overview's last-hour chart header
  follows the live hashrate every second.

## 1.0.1 (2026-11-21)

- **Automatic NEB dataset download:** the first start on NEB now downloads `neb-datasets.bin`
  (16 MB) automatically from the official NEB node release into `data/neb/` (`/var/lib/fckhash/neb/`
  on HiveOS) with progress shown on the screen and in the web panel, and checks the file before
  mining.
- **First-time setup with Auto OC on Linux and Windows:** asking for root or Administrator
  permission after the setup wizard no longer counts against the panel's startup attempts, and
  closing the terminal or stopping the launcher while elevated stops the miner cleanly.

## 1.0.0 (2026-11-21)

First release under the **FCKHash** name, following fear-miner 1.6.8. New flags: `-panel`, `-open`,
`-shortcut`, `-update`, `-pl`, `-dual`, `-dual-pool`, `-dual-user`, `-dual-password`, `-dual-keep`,
`-dual-sms`. New coins: `proxima`, `neb`.

- **fear-miner is now FCKHash:** mining and settings stay the same.
  - **HiveOS:** set the flight sheet's new Installation URL (`fckhash-1.0.0.tar.gz`) and the miner
    name `fckhash`; `/var/lib/fear-miner` moves to `/var/lib/fckhash` by itself.
  - **Linux and Windows:** rename your `fear-miner` folder to `fckhash`, then unpack the new
    archive over it.
  - **Environment variables:** `FEAR_DATA_DIR` and `FEAR_SYNC` still work; rename them to
    `FCKHASH_DATA_DIR` and `FCKHASH_SYNC`.
  - **One clean data folder:** the first start reorganises the data folder by itself (on Linux and
    Windows everything moves into `data/` beside the miner; models are not downloaded again) and
    keeps what it no longer uses in `old/`, which is safe to delete once the rig mines as before.
    The Keryx escrow backup path is now `data/keryx/escrow` on Linux and Windows, and
    `/var/lib/fckhash/keryx/escrow` on HiveOS.
- **Built-in Web Panel & Multi-Rig Hub ([panel guide](https://github.com/fearke85/fckhash-miner/blob/main/docs/en/panel.md)):** every rig serves a web
  panel on port `4455` (`-panel ADDRESS:PORT`, or `-panel off`), in English and Portuguese, with no
  extra program to install.
  - **5-step Setup Wizard & Control tab:** pick the coin, pool or node, wallet, worker, mining GPUs,
    coin options and dual mining from the browser. Settings saved in the panel survive miner updates
    and run over the start line until you edit the flight sheet or start file.
  - **Multi-Rig Hub & LAN auto-discovery:** scan your local network and Tailscale with one click to
    add your other rigs. The hub reads them every 5 seconds, keeps up to 400 days of their history
    (charts from 1 hour to 30 days), and lets you inspect and configure every rig from one page.
  - **Live manual overclock & Auto OC in the panel:** set core and memory offsets and locks, power
    limit (`-pl`, in watts) and fan speed for all cards or card by card, saved per coin. Changing
    the running coin's manual overclock applies to the cards at once without restarting the miner.
    On Linux and Windows desktops, turning overclock on asks for root or Administrator permission
    automatically.
  - **Keryx live AI view:** dedicated tab showing AI requests answered and paid, cards in
    quarantine, escrow status, each card's mining tier and loaded AI model, and the last 30 AI
    requests with tokens and time taken.
  - **Phone app (Tailscale HTTPS) & desktop app menu:** connect Tailscale and create an HTTPS
    address from the panel to install FCKHash Panel as a full-screen app on your phone. The first
    desktop start also adds **FCKHash Panel** to the Linux app menu and Windows Start Menu
    (`-open`, `-shortcut`).
  - **Start / Stop mining, muted alerts & 1-click log export:** stop and start mining from the top
    bar while keeping the panel online, mute known alerts across all devices, filter 30 days of logs
    by rig, level and coin, and export a single diagnostic `.zip` (with passwords and tokens
    removed) for support.
- **One-click & automatic updates (`-update manual|auto|off`):** every 3 hours the miner checks for
  a new signed release. On Linux and Windows, press **Install** in the panel, press **Install on
  every rig** from the hub to update the whole farm at once, or turn on **Auto-update** (`-update
  auto`): the miner verifies the signed package, waits until no AI request is running, keeps your
  start file and `data/` untouched, and rolls back to the previous version automatically if the new
  one does not mine. Before every start, the miner also checks its program files against the
  release's signed list and restarts itself automatically after an unexpected crash on Linux,
  Windows and HiveOS.
- **New coin — Proxima (`-coin proxima` and `-dual proxima`, [guide](https://github.com/fearke85/fckhash-miner/blob/main/coins/proxima/README.md)):**
  - **Dual mining with Keryx on RTX 50 cards (Linux and HiveOS):** mine Proxima on the same cards at
    the same time while Keryx keeps 98% of its hashrate by default (`-dual-keep 98`). Proxima
    pauses automatically while a card answers a Keryx AI request.
  - **Standalone pool and solo mining (RTX 20 and newer):** mine on **InnovLab** (no token needed,
    login with your Proxima address), **AriaPool**, **Suprnova SSL**, or solo against your own
    `proxi node mine` listener.
  - **Auto overclock for Proxima (`-auto-oc`):** supported on RTX 30 and RTX 50 cards, locking
    memory at its lowest power state (`405 MHz`, saving 14 to 47 W per card on RTX 30) and tuning
    the core lock and undervolt.
- **New coin — NEB (`-coin neb`, [guide](https://github.com/fearke85/fckhash-miner/blob/main/coins/neb/README.md)):** pool mining on **AriaPool**
  (Europe, Asia and solo port) and **Suprnova** (Europe, US, Asia and SSL), plus solo mining on your
  own NEB node, across RTX 20, 30, 40 and 50 cards.
- **Memory temperature protection in Auto OC:** on cards that report memory temperature (RTX 30 with
  GDDR6X, RTX 50 with GDDR7, CMP 170HX and HBM cards, on Linux and Windows), `-auto-oc` caps memory
  5 °C below its slowdown limit (105 °C on GDDR6X, 100 °C on GDDR7) and steps the memory clock down
  when needed.
