# `--anti-strike`: keep a rig left alone from being suspended

**English** · [Português (Brasil)](../pt-BR/anti-strike.md) · [Back to Keryx](../../README.md)

For **solo** rigs that run for days with nobody watching. Off by default.

## The problem

The node checks every miner of a tier: each one has to answer every AI request of that tier in
time. A request left unanswered is a **strike** against your payout address:

- Strike 1 burns part of your pending escrow claims, strike 2 burns all of them.
- **Strike 3 suspends your miner's cut for 24 hours.**
- The count only goes back to zero when your rig answers a request the node audits. It does not
  fade with time.
- A new strike can land at most once an hour.

So a card that crashes on a Friday night can leave a rig suspended by Saturday morning.

## What the option does

- **Nothing while all is well.** A strike alone is cheap, and the next answer the node audits clears
  it. Stopping mining at every hiccup would cost more than the strikes do.
- **After a strike, the rig tests itself.** It sends itself a test request for the tier that was
  struck and answers it, which is what clears the count.
- **The first 30 minutes after a strike are free:** the rig stays in the tier, because a miss costs
  nothing yet and an answered audit is the only thing that clears the count.
- **After that, a tier that cannot answer stops mining.** Once a strike is old enough that a miss
  could count again (and with two strikes, could suspend you), a tier stops mining while one of
  these is true:
  - every card of the tier is resting after a crash;
  - the checks of your AI answers cannot be followed;
  - the node is away for a minute;
  - the latest test request failed.

  A tier that stops mining is no longer asked for answers, so it cannot take the strike that would
  suspend you.
- **It mines again by itself** as soon as the cause is gone: the card is back, the checks are
  followed, the node answers, a test passes. A failed test is tried again after 1, 2, 4... up to 30
  minutes, so a card that cannot answer is not loaded again all night. With two strikes, every tier
  is tested every ten minutes.
- A stopped tier still answers what it already owes. Only its mining stops.

## What it costs

The hashrate of a tier while it is stopped. A card that crashed rests for 24 hours after the first
crash, three days after the second and seven after the third, so a tier whose cards are all
resting can stay stopped that long. That is the point: a stopped tier costs hashrate, a suspended
miner costs the whole cut for a day.

## Using it

Add `--anti-strike` after `--` in your solo line. It needs `--node` and is refused with `--pool`
(a pool rig has no tier group of its own) and with `--greedy` (the cards move between a pool and the
node). With several rigs on one payout address, give it to each of them.

See [solo mining](solo.md) for the rest of the setup and
[troubleshooting](troubleshooting.md) for `MISSED` lines.
