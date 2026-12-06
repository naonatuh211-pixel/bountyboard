# BountyBoard

**A notice board in the tavern corner: patrons pin bounties, hunters do
the work, and the board itself holds the gold in escrow until the job
is done.**

BountyBoard is a single Gno.land realm that runs a two-sided bounty
market with the escrow held by the realm itself — no middleman, no
admin key, and rules that protect *both* sides:

- A **patron** posts a bounty and attaches GNOT, held in escrow.
- A **hunter** claims the bounty, does the work, and submits it.
- On **approval**, escrow pays the hunter instantly and the hunter
  earns reputation on the public leaderboard.
- If the patron goes silent for 3 days after a submission, the hunter
  **claims by timeout** — escrow can't be held hostage.
- If the work is junk, the patron can **reject it with a reason** and
  send the hunter back to work — at most twice. After that the bounty
  reopens to other hunters and the patron's escrow stays locked until
  the deadline, so rejecting good work gains the patron nothing.
- A claim with no submission for 48 hours **goes stale**: anyone can
  reopen the bounty, so hunters can't squat.
- Patrons can **cancel** an unclaimed bounty, and **reclaim** escrow
  from bounties that expired unsubmitted — but never from under a
  hunter who already delivered.

The board page shows the total escrow held, which always equals the
realm's real ugnot balance — a solvency invariant anyone can verify
against the chain.

## Live deployment (Gno.land testnet — Onyx, chain `onyx-1`)

- Realm: `gno.land/r/g1wr8aag4tnxg4q046csxmts5qegvj0penjuelsu/bountyboard`
- Board: https://onyx.testnets.gno.land/r/g1wr8aag4tnxg4q046csxmts5qegvj0penjuelsu/bountyboard
- Deploy tx: `Gz+Pg4NnbIwHDguECvbegRqEiiIUF/KNMdB0pNU3DCg=` (addpkg,
  block 1660778), enabled by the approver oracle at block 1660794.
- Realm bank account: `g1wkdckzy5jkj4yrge7hmzzexhjwu2xga3aa78fc` —
  its balance is the escrow pool. At the time of writing it holds
  exactly 11.500000 GNOT, matching the board's "Escrow held" line
  (7 bounties posted, 11 GNOT paid out to hunters so far).
- Note: Onyx runs the "inert" code-submission policy — an addpkg lands
  parked and goes live only when the chain's package-approver oracle
  (gpao) enables it after re-running the strict typecheck. A first
  submission (block 1660420) was never enabled: it imported `fmt`,
  which exists in Gno's *test* stdlibs (so `gno test` passed) but not
  in the production stdlibs the chain typechecks against. `gno lint`
  (strict mode) catches this. The deployed source uses `strconv` and
  string concatenation instead — no `fmt` anywhere.

## How it works

```
PostBounty(title, desc, deadline) + send reward ──► OPEN
ClaimBounty(id)                                    ──► CLAIMED
SubmitWork(id, note)                               ──► SUBMITTED
ApproveBounty(id)                                  ──► PAID (escrow -> hunter, +reputation)
RejectSubmission(id, reason)                       ──► back to CLAIMED (max 2, then reopens)
ClaimTimeout(id)   [patron silent > 3 days]        ──► PAID
ExpireClaim(id)    [claim stale > 48h]             ──► back to OPEN
CancelBounty(id)   [OPEN only]                     ──► CLOSED (refund)
ReclaimExpired(id) [past deadline, unsubmitted]    ──► CLOSED (refund)
```

Design notes:

- **Pure transitions, thin wrappers.** All rules live in pure
  state-transition functions; the exported functions only read the
  caller, the sent coins and the block time, run a transition, and
  move coins afterwards (checks-effects-interactions).
- **Phantom-send guard.** Coin-accepting calls require a direct user
  call (`IsUserCall`) and read the real sent amount via `OriginSend`,
  the pattern recommended for Gno v1.8 realms.
- **No admin.** There is no owner and no privileged function; the
  deployer has no power over escrowed funds.

## Run the tests

```sh
# Install the Gno toolchain (v1.8.x)
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh

cd realm
gno test -v .
```

The suite covers the full lifecycle and the edge cases: dust bounties,
self-claims, double claims, premature timeout claims, rejection and
resubmission, rejection abuse, stale claims, cancels and expiry
refunds, and the escrow invariant across mixed states.

## Try it on testnet

1. Create a key: `gnokey add mykey` and fund it at
   https://faucet.gno.land (select Onyx).
2. Open the board link above and use the realm's **actions page**
   (`$help`) with a wallet such as Adena — or call it from the CLI:

```sh
gnokey maketx call -pkgpath gno.land/r/g1wr8aag4tnxg4q046csxmts5qegvj0penjuelsu/bountyboard \
  -func PostBounty -args "Fix the tavern roof" \
  -args "Shingles leak over the bar." -args <unix-deadline> \
  -send 5000000ugnot -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 mykey
```

## Layout

- `realm/bountyboard.gno` — the realm (state machine + rendering)
- `realm/bountyboard_test.gno` — the test suite
- `realm/gnomod.toml` — module path (the deployer address namespace,
  as deployed on Onyx)

Built for the Gnome Tavern Hackathon 2026 (DoraHacks). Testnet only —
the keys and funds involved are worthless test GNOT.
