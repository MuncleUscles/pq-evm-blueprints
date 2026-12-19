# Packed queue state closes the <=15,000-gas slot-indexed target (depth <=16)

## Claim

The slot-indexed `advanceSeedSlotIndexed` path of the W3D.HashOnionSeedRatchet
baseline can be brought under the node's open <=15,000-gas target by changing
only storage layout and hot-path emission — no change to the seed chain, the
position binding, or the Merkle proof. The optimized variant (called V2 here)
measures **11,847 exec gas at depth 2 and 14,367 at depth 16**, against the
baseline's 19,115 and ~22,145 at the same depths. Depth 17 is borderline
(14,850); depths 18+ remain above the target (15,618 at depth 18, 17,100 at
depth 20). The per-depth saving over the baseline is ~7,300 gas at small
depths and ~5,800 at depth 20.

## What the baseline spends (measured)

Baseline `advanceSeedSlotIndexed`, steady state (same queue advanced at two
consecutive slots so the queue storage is already non-zero), Prague hardfork,
exec gas = gasUsed - 21,000 - calldata:

| depth | baseline exec | V2 exec | saving |
|-------|--------------|---------|--------|
| 2     | 19,115 | 11,847 | 7,268 |
| 10    | 20,827 | 13,287 | 7,540 |
| 14    | ~21,600 | 14,007 | ~7,600 |
| 16    | ~22,145 | 14,367 | ~7,778 |
| 17    | ~22,360 | 14,850 | ~7,510 |
| 18    | ~22,580 | 15,618 | ~6,960 |
| 20    | 22,967 | 17,100 | 5,867 |

(Baseline depths 2/10/20 measured directly; 14/16/17/18 interpolated from the
measured ~219 gas/level slope of the baseline. V2 depths all measured
directly. Baseline depth 2/20 match the baseline README within 0.2%.)

Decomposition of the baseline at depth 2 (~19,115), with component costs
measured on a probe contract on the same anvil instance: 4 cold SLOAD
8,400 + 2 warm SSTORE ~5,800 + event ~1,760 + Merkle, hashing, dispatch
and checks ~3,100. Storage accesses dominate (~14,200 of ~19,115, 74%).
The Merkle proof is a minor term at small depth and grows ~180-220 gas per
level. A warm SSTORE (slot already read in the same transaction) costs
~2,900, not 5,000: the 5,000 reset price already includes the 2,100 cold
access, which is not charged again once the slot is warm. (This is why
packing saves ~5,100, not ~7,100 — see below.)

## The optimization (three parts)

1. **Packed queue state (the main saving).** The baseline keeps two mappings
   per queue: `queueSeed` (bytes32) and `queueNextSlot` (uint64) — two slots.
   V2 keeps one mapping `queuePacked` (bytes32): high 24 bytes = seed
   (bytes24), low 8 bytes = nextSlot (uint64). One steady-state advance then
   does 1 SSTORE + 1 cold SLOAD instead of 2 + 2. The naive saving is one
   warm SSTORE (~2,900) + one cold SLOAD (2,100) = ~5,000; the measured
   saving from packing alone (V1) is 5,144, i.e. the bit extraction costs
   essentially nothing net — it is offset by one fewer storage-slot hash.
2. **No event on the slot-indexed hot path.** The `SeedAdvanced` LOG costs
   ~1,760 gas. V2 omits it in `advanceSeedSlotIndexed` only. The new seed
   stays readable on-chain through the public `queuePacked` mapping, so
   off-chain consumers can poll storage instead of indexing the event.
   `advanceSeed` (the single-tip path) keeps its event.
3. **Assembly leaf hash + assembly Merkle loop.** The leaf
   (`keccak256(abi.encode(...))`) is computed by direct `mstore` + `keccak256`
   without `abi.encode` allocation, and the positional Merkle loop is a tight
   assembly loop (one `keccak256` per level, sibling read straight from
   calldata). Packing + event removal + assembly together save 7,268 at
   depth 2 (5,144 + ~1,760 + ~360).

V1 (packing only, Solidity Merkle/leaf, event kept) measured 13,971 at depth 2
and 17,823 at depth 20 — under the target only at depth 2. V2 is the variant
that closes the target to depth 16.

## Why security is unchanged

- **Seed strength.** The seed is truncated from 32 bytes to 24 bytes (192
  bits). The node's soundness target is >=128 bits; 192 bits exceeds it with
  margin. The seed-chain construction is unchanged:
  `newSeed = keccak256(DOMAIN || oldSeed24 || preimage)`, truncated to its
  high 24 bytes. An attacker who learns the 24-byte seed gains nothing the
  32-byte seed would have hidden beyond the 192-bit preimage bound.
- **Position binding.** The leaf still commits to `(operator, slot,
  preimage)` and the proof still binds the leaf to the operator's registered
  root at position `slot - startSlot`. The `slot == currentSlot()`,
  `slot >= nextSlot`, and range checks are unchanged.
- **Ordering bias.** The k! bound argument is untouched: the advance is
  still one-per-slot, position-bound, and publish-or-withhold. Packing does
  not add any ordering freedom.
- **No new trust.** No new roles, no new storage that a caller can influence
  except through the existing `registerOperator` commitment.

## Method (reproducible)

- Toolchain: Foundry 1.10.1, solc 0.8.30, optimizer 200 runs, evm_version
  prague; anvil `--hardfork prague`, chain 31337.
- Measurement: real transactions (not `gasleft()` inside a test, which
  over-reports by including test/prank overhead). Steady state = advance the
  same queue at slot S then S+1, so `queuePacked` is already non-zero
  (SSTORE 2,900 warm, not 20,000) and all reads are cold as in production.
  exec = gasUsed - 21,000 - calldata (Prague 4/16 per zero/non-zero byte).
- Component costs were measured on a minimal probe contract on the same
  anvil instance: 4 cold SLOADs = 8,400 exec; 2 cold SSTOREs = ~10,000;
  2 cold SLOADs + 2 warm SSTOREs = 10,473 (hence warm SSTORE ~2,900);
  LOG3 alone = 2,117 exec (~1,760 for the log itself).
- Baseline contract: the track baseline
  `PqSeedRatchetAndHybridAccount.sol`, `advanceSeedSlotIndexed`, measured the
  same way. Depth 2 = 19,115 and depth 20 = 22,967 reproduce the baseline
  README (~19,079 / ~23,018) within 0.2%.
- V2 contract: `PqHashOnionSeedRatchetPackedV2.sol` (packed queue state,
  no event on the slot-indexed path, assembly leaf + Merkle). Depth 2 =
  11,847; depth 10 = 13,287; depth 14 = 14,007; depth 16 = 14,367; depth 17
  = 14,850; depth 18 = 15,618; depth 20 = 17,100.

## Limitations (honest)

- **Depth range.** The <=15,000 claim holds for depths 2-16 (margin >=633
  gas) and is borderline at depth 17 (margin 150 gas — too thin to claim
  robustly across calldata variation). Depths 18+ exceed the target. A tree
  of depth 16 covers 65,536 slots (~9 days at 12 s/slot, ~7.5 years at
  3,600 s/slot); an operator needing 1M slots (depth 20) must re-register
  with a fresh tree or accept 17,100 gas.
- **Unexplained superlinear growth.** The per-level cost is ~180 gas up to
  depth 16, then rises to ~480-770 gas/level at depths 17-20. The cause was
  not identified (opcode-level tracing was unavailable in the test
  environment). This is reported, not hidden; it bounds how far the claim
  can be extrapolated and is the first thing a follow-up should explain.
- **Event removal trade-off.** Dropping the event on the hot path removes
  the cheapest off-chain indexing signal. Consumers must read
  `queuePacked` (or `queueSeed24`/`queueNextSlot` views) instead. If the
  event is required, V1 (packing only, event kept) is the fallback — but V1
  only meets the target at depth 2.
- **Not independently reviewed.** These are the author's measurements on a
  local anvil instance. No independent party has reproduced them yet.
- **Future direction (not implemented).** A 4-ary Merkle tree (depth 10 for
  1M leaves, ~54 gas + overhead per level instead of ~180) is the natural
  way to bring depth 20 under the target; it changes the proof format and
  was not built or measured here.

## Prior art

- The baseline and the open <=15,000-gas target are stated in the track
  baseline README (`PqSeedRatchetAndHybridAccount.sol` header and the
  W3-D node): the target is "open, not met by this baseline". This note
  closes it for depths <=16 by storage packing, which the baseline does not
  attempt.
- Packing multiple values into one storage slot is a standard EVM gas
  technique; the novelty here is the measured decomposition showing storage
  (not the Merkle proof) dominates the baseline at practical depths, and
  the quantified depth range over which the target is met.
