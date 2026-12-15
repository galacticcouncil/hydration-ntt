# Emergency pause — fast path per leg

Goal: any single TC member can halt a leg within minutes of an alert, without
gathering a full multisig round. Pausing is grief-limited by design — on EVM
`pause()` is `onlyOwnerOrPauser` but `unpause()` is `onlyOwner`
(`evm/src/NttManager/ManagerBase.sol:338-343`), so the fast path can stop the
bridge but never resume it. **Unpause is always a full-threshold owner action,
after root cause.**

Pause order in an incident: **hub leg first** — custody unlocks happen there
(pause gates inbound releases too, incl. queued completions,
`evm/src/NttManager/NttManager.sol:192-359`) — then the Hydration side.

## Ethereum / Base — pauser role, NOT pre-approved Safe txs

A pre-signed Safe tx sits at one nonce; any other executed tx invalidates it,
and re-collecting 4/7 across manager+transceiver per token will rot. Instead:

1. Deploy a **Pauser Safe, threshold 1/N**, all TC members as owners, on
   Ethereum and Base.
2. Owner Safe (4/7) calls `transferPauserCapability(pauserSafe)` on **every
   manager and transceiver** (currently pauser = owner Safe, see
   `deployment.json`s). Tx JSONs via demo-ntt-evm-multisig-tools.
3. Any member then pauses any leg in one Safe action, any time. Nothing to
   keep fresh.

Compromised single key worst case: grief-pause + move the pauser role
(`transferPauserCapability` is `onlyOwnerOrPauser`) — owner reclaims both.

## Solana (sol, jitosol, prime) — pre-approved Squads proposals

No pauser role: `set_paused` is config-owner-only
(`solana/…/instructions/admin/mod.rs:245-257`). Squads suits pre-approval:
pending vault txs survive other vault executions and only go stale on a
**config transaction** (member/threshold change).

1. Create 3 vault txs — `set_paused(true)` per program — approve to
   threshold, leave un-executed.
2. Verify **every TC member has Executor permission**.
3. **Re-create all 3 after any Squads config change** (mandatory step of any
   member/threshold runbook).

## Hydration — NttPauser, any single TC seat

Every Hydration manager's `pauser` is **NttPauser**
`0xa49C12F22383bA1B5b17C3e55e65e71aa485aD40` (UUPS proxy, source
`contracts/src/ntt/NttPauser.sol` in galacticcouncil/whm). Managers and
NttPauser are owned by the keyless EmergencyAdmin
`0xAA7e0000000000000000000000000000000AA7E1`, which acts only through a TC
majority motion (`dispatcher.dispatch_as_emergency_admin`). Transceiver
pausers stay `0xAA7E1`: transceiver functions have no pause gate, so pausing
the manager is the whole stop.

**Fire — one tx, any member.** `pause(address[] managers)` with every
`.chains.Hydration.manager` from `ops/tokens/*/deployment.json`:

```sh
RPC=https://hydration-rpc.n.dwellir.com
P=0xa49C12F22383bA1B5b17C3e55e65e71aa485aD40
M=$(for f in ops/tokens/*/deployment.json; do jq -r .chains.Hydration.manager "$f"; done | paste -sd, -)
cast send $P 'pause(address[])' "[$M]" --rpc-url $RPC <seat signer, e.g. --ledger>
for m in ${M//,/ }; do echo "$m $(cast call $m 'isPaused()(bool)' --rpc-url $RPC)"; done
```

- Best effort: an already-paused manager emits `AlreadyPaused`, one that
  rejects the call emits `PauseFailed`, the rest still pause. The summary is
  `Paused(caller, paused, skipped, failed)`; confirm with `isPaused()`.
- A seat's EVM address: bytes `4..24` of an `ETH\0`-prefixed account,
  otherwise the first 20 bytes of the AccountId32.
- A **substrate seat** fires through `evm.call(source=<its EVM address>,
  target=NttPauser, input=pause(…))`. Gas is WETH, charged to the account the
  address is bound to; an unbound address maps to an `ETH\0…` account the
  seat never funded, and the call fails. So either run
  `EVMAccounts.bind_evm_address` once in advance, or wrap the call in
  `dispatcher.dispatch_with_fee_payer(evm.call(…))` so the signer pays.
  Prove the path before an incident.

**What it blocks:** `transfer`, `transferWithPayload`, `attestationReceived`
/ `executeMsg` and the queued complete/cancel calls. An inbound delivery
reverts as a whole, so the VAA is not consumed and is redeemable after
unpause. This covers burning legs and the locking legs Hydration hubs
(`hdx`, `hollar`).

**Grief-limited:** NttPauser can only call `pause()`. It has no passthrough
for `unpause`, `transferPauserCapability` or any other call, so a
compromised seat can stop the bridge but never resume it or move a role.

**Unpause — TC majority motion:**

```
technicalCommittee.propose(threshold,
  dispatcher.dispatch_as_emergency_admin(utility.batch_all([
    dispatcher.dispatch_evm_call(evm.call(source=0xAA7E1, target=manager_i,
      input=unpause(), value=0, gasLimit=100000, maxFee, None, None, [], [])),
    … one per paused manager …
  ])), lengthBound)
```

- List **only paused managers**: `unpause()` reverts on a live one, and
  `batch_all` then aborts every leg.
- After an illegitimate pause, add `NttPauser.setMember(seat, false)` to the
  same motion, or the seat pauses again right after.
- Wrap each `evm.call` in `dispatcher.dispatch_evm_call`: a bare `evm.call`
  returns `Ok` when the EVM reverts, and `batch_all` would carry on.
- `dispatch_as_emergency_admin` returns `Ok` even when the inner batch
  fails. Confirm from the `EmergencyAdminCallDispatched` result and from
  `isPaused()` / `pauser()` afterwards.
- Gas: a manager `pause`/`unpause`/`transferPauserCapability` uses ~37k
  on-chain, so 100000 per call is enough. Don't size motions from
  `eth_estimateGas` / `eth_call`: over the Hydration RPC they add PoV gas the
  `evm.call` extrinsic doesn't charge and report ~106k. Validate a motion on
  a chopsticks fork instead.
- EmergencyAdmin pays the gas in WETH (asset 20), one call at a time:
  it needs at least `gasLimit × maxFee` on hand.

**Before any TC vote:** decode the call data and check that
`blake2_256(proposal)` equals the proposal hash on-chain
(`TechnicalCommittee.ProposalOf`). The vote approves that hash, not the
description attached to it.

**Members.** `isMember` holds the TC seats' EVM addresses. Only the owner
changes it, one seat per `setMember(account, bool)` leg of a motion. The
contract cannot list members; `MemberSet` events are the record.

- Every TC membership change needs a matching `setMember` motion.
- Drift check: map each `TechnicalCommittee.Members` seat to its EVM
  address and check `isMember`; rebuild the set from `MemberSet` events to
  find seats that left the TC.

**Per-asset fallback:** `currencies.clear_ntt_minter(N)` gates mint and burn
of asset `N` without touching any NTT contract (`NttEmergencyOrigin`: Root,
TC majority or GeneralAdmin). It is a motion per asset and doesn't stop the
`hdx`/`hollar` locking legs, so it is not the fast path.

## Sui — pre-signed multisig blob (stopgap, discipline required)

Native k-of-n multisig: no on-chain proposal state. Pre-approval = tx bytes +
4 offline signatures stored for later broadcast. The bytes pin owned inputs by
`(id, version, digest)` — the blob is invalidated by **any admin op touching
the AdminCap** (every admin fn takes `&AdminCap`) and by **any spend of the
gas coin**. Failure shows up only at broadcast time.

1. Split a **dedicated gas coin** owned by the multisig; never touch it.
2. Build pause tx (`ntt::state::pause`, needs `AdminCap`,
   `sui/packages/ntt/sources/state.move:322`), collect 4 sigs (multisig
   toolkit), no expiration; store bytes + sigs in the TC vault.
3. **Re-sign after every Sui admin action** — closing step of every Sui
   runbook.
4. Watchdog **dry-runs the stored bytes daily** — staleness becomes an alert,
   not an incident-time surprise.
5. Execute: `sui client execute-combined-signed-tx` — any member, anywhere.

Sui is the locking hub for the `sui` leg (custody lives there). Long-term fix:
package upgrade adding a pause-only `PauserCap` held 1/N — the only variant
that can't rot. On roadmap, not urgent.

## Watchdog

P1 — page every member + group message (pause candidates):

- **Supply invariant per token**: Hydration representation supply vs hub
  custody (manager balance EVM / `config.custody` ATA Solana / `State`
  balance Sui — locations in `ops/CUSTODY.md`). Custody drop without matching
  burn, or drift beyond in-flight tolerance.
- **Unmatched mint**: every Hydration mint must trace to a VAA from the
  expected emitter (Wormholescan API) + a hub lock event.
- **Admin events with no TC decision**: EVM `OwnershipTransferred`,
  `PauserTransferred`, `Upgraded`, `PeerUpdated`, `TransceiverAdded/Removed`,
  `ThresholdChanged`, limit updates; NttPauser `MemberSet` / `Upgraded`;
  any Hydration manager whose `pauser()` is not NttPauser; Solana program
  upgrades / config owner
  change / `SetPaused` / **IDL writes** (IDL authority = hot payer keys);
  Sui txs touching `UpgradeCap` or `AdminCap`.
- **Pause flag flip either direction** — an unpause nobody ordered is the
  alarm of alarms.
- **Multisig events**: every new Safe/Squads proposal (all members hear about
  all proposals), signer/threshold changes, **Safe module enabled / guard
  changed** (bypasses threshold).
- **Hot key activity**: any tx from payer/deployer keys that should be
  dormant.

P2 — group channel:

- Rate-limit pressure: outbound utilization > 50% / 80%;
  `Outbound/InboundTransferQueued` (pause turns the 24h hold into a stop —
  queue events are when a human looks).
- Large single transfer (> ~25% of daily limit); velocity anomalies; many
  transfers sized just under the large-transfer threshold.
- Watchdog self-health: per-chain heartbeat + head-lag; silence itself pages
  (dead-man switch).
- NttPauser members drifting from the live TC (drift check under Hydration
  above).

Plumbing: TS poller per chain (RPCs from `overrides.json`, Dwellir for
Hydration) → Telegram/Discord bot; or Tenderly/Defender (EVM), Helius
webhooks (Solana programs + Squads), Sui object-change subscription.
**P1 alerts embed the action link** (Pauser-Safe tx / Squads proposal /
stored Sui blob location / NttPauser `pause(all managers)`) — reaction is one
click from the phone.

## Drill

Quarterly, one low-traffic token, end to end: fire the fast path, verify
transfers revert on-chain, unpause via full owner threshold. The fast path is
only real once it has been fired. Log date + tx hashes below. Hydration: a
seat calls NttPauser `pause([<one manager>])`, then an unpause motion for that
manager.

| Date | Leg | Pause tx | Unpause tx | Notes |
| ---- | --- | -------- | ---------- | ----- |
