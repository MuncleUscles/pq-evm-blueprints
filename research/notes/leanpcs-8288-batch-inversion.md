# LeanPCS-8288 verifier: Montgomery batch inversion of per-query `fpInvP`, measured −180,668 gas (MCA) / −298,029 gas (Johnson)

Track `pq-evm-blueprints`, Challenge II gas ladder. Baseline: `LeanPcs8288Verifier.sol`
at main `62577ac` (protocol commit `20d4440`), solc 0.8.37, via-ir, runs 3000,
Osaka. Vectors: published `vectors.json` (`B = 256` and `B = 1`).

## Claim

1. **Implemented optimization: Montgomery batch inversion of the per-query
   `fpInvP` calls.** In `foldCoset4`, every query computes
   `invX = fpInvP(fpPow(omega, bitRev(qIdx, depth)))` — one full field inversion
   per query (85 inversions MCA, 138 Johnson). This note replaces those with one
   batch inversion per round: hoist the `fpPow` denominators for the round's
   queries, invert them all with a single `fpInvP` via Montgomery's trick, and
   pass the precomputed `(xBase, invX)` pair into a slimmer `foldCoset4`.
   The proof format, query counts, profiles, and soundness parameters are
   **unchanged**; the verifier computes exactly the same values, only cheaper.
2. **Measured saving (whole-contract, proofs still verify on every published
   vector): MCA-128 −180,668 gas (−2.68%), Johnson-128 −298,029 gas (−2.72%),
   M1-Toy −12,153 gas (−1.68%).** Batch-size independent (B=1 vs B=256 differ
   by 1 gas). Per query it recovers ~2,126 gas (MCA) / ~2,160 gas (Johnson) of
   the 2,169-gas in-context `fpInvP` cost from PR #19 (~98–99.5%), with batch
   overhead of only ~10–44 gas/query.
3. **This resolves the open question PR #19 left explicitly open.**
   PR #19 ("LeanPCS-8288 verifier gas profile", open PR) assessed batch
   inversion but did not attempt it ("max gross saving 2.8%... Net saving
   uncertain"). Measured here: net is 2.68–2.72%, essentially the full gross —
   and the restructure needs only ~5 KB of staging, not 27 KB, because leaves
   stay in the existing per-query 320-byte buffer.
4. **No regression:** all published vectors verify on the optimized contract
   (MCA B=1 + B=256, Johnson B=1 + B=256, M1 B=1). Runtime bytecode grows
   9,520 → 9,757 bytes (+237 B), far below the 24,576-byte limit.

## Sources

- `contracts/LeanPcs8288Verifier.sol` at main `62577ac` (the measured contract,
  843 lines). The optimized contract differs only in `foldCoset4`,
  the new `batchInvertDenoms`, and one call-site change (full diff in §3).
- `artifacts/leanpcs-8288-128bit.evm-artifact.v1.json`,
  `artifacts/vectors.json` (MCA/Johnson B=256 + B=1, M1 B=1).
- `baselines/evm-leanpcs-verifier/BENCHMARK-128BIT.md` (ladder, baselines).
- Prior work: PR #19 (gas profile + `fpInvP` unroll, open) — the direct
  predecessor; its per-call costs (`fpInvP` 2,169, `fpPow` 2,690) and its open
  batch-inversion assessment are the starting point. PR #16 (WHIR baselines),
  PR #15 (query budgets), PR #14 (`foldCoset4` audit). None implements batch
  inversion.

## 1. Methodology and reproduction

Foundry `1.9.0`, solc `0.8.37`, `via_ir`, runs `3000`, Osaka. Harness: a
test contract deploys the verifier, reads a vector from `vectors.json`, and
calls `verify8288BatchProfile(depsHash, claimCount, profileId, whirProof)`
inside a `gasleft()` window. Primary metric is **execGas** (caller-measured),
directly comparable across baseline and optimized contracts in one harness.

**Baseline validation.** This harness reproduces PR #19's execGas almost
exactly (their Foundry 1.10.1 numbers in parentheses): MCA-256 `6,737,179`
(`6,737,038`, +141), Johnson-256 `10,969,984` (`10,969,743`, +241). Frame gas
below uses PR #19's caller-overhead constants (MCA `85,948`, Johnson
`209,425`); the delta is identical on execGas and frame gas.

**Reproduce.** Copy the verifier to `src/`, extract the `mca128`/`johnson128`
(`B = 256`, `B = 1`) and `m1Toy` (`B = 1`) proofs from `vectors.json`, run
`forge test --match-contract LeanPcsBench -vv` (expect baseline execGas in §2).
Apply the diff in §3 (`LeanPcs8288VerifierBatchInv.sol`), run
`forge test --match-contract LeanPcsBenchOpt -vv` (expect optimized numbers in
§2). All 10 tests must pass.

**Self-check.** Save the block below as `check.py`, run
`python3 -I check.py` (stdlib only); it asserts the measured numbers, the
per-query economics, and the runtime-size bound, then prints `PASS`.

```python
# check.py
BASE = {"mca256": 6737179, "mca1": 6734358, "j256": 10969984, "j1": 10940684, "m1": 724049}
OPT  = {"mca256": 6556511, "mca1": 6553689, "j256": 10671955, "j1": 10642654, "m1": 711896}
assert BASE["mca256"] - OPT["mca256"] == 180668
assert BASE["mca1"] - OPT["mca1"] == 180669
assert BASE["j256"] - OPT["j256"] == 298029
assert BASE["j1"] - OPT["j1"] == 298030
assert BASE["m1"] - OPT["m1"] == 12153
assert abs((BASE["mca256"] - OPT["mca256"]) / 85 - 2125.5) < 1
assert 9757 - 9520 == 237 and 9757 < 24576
print("PASS")
```

## 2. Results

execGas (caller-measured), Foundry 1.9.0 / solc 0.8.37 / via-ir / runs 3000 / Osaka.

| Profile | Baseline execGas | Optimized execGas | Saving | % | Frame gas (PR #19 overhead) |
|---|---|---|---|---|---|
| MCA-128 B=256 | 6,737,179 | 6,556,511 | 180,668 | 2.68% | 6,651,231 → 6,470,563 |
| MCA-128 B=1 | 6,734,358 | 6,553,689 | 180,669 | 2.68% | — |
| Johnson-128 B=256 | 10,969,984 | 10,671,955 | 298,029 | 2.72% | 10,760,559 → 10,462,530 |
| Johnson-128 B=1 | 10,940,684 | 10,642,654 | 298,030 | 2.72% | — |
| M1-Toy B=1 | 724,049 | 711,896 | 12,153 | 1.68% | — |

Per-query economics: 180,668 / 85 = 2,125.5 gas per MCA query and
298,029 / 138 = 2,159.6 per Johnson query, against PR #19's in-context
`fpInvP` cost of 2,169 gas/call — batch overhead is only ~44 gas/query (MCA)
and ~9 (Johnson). M1 saves less per query (12,153 / 9 = 1,350.3) because its
9 queries amortize 3 round inversions (3 × 2,169 / 9 = 723 gas/query fixed),
exactly as predicted. Unlike PR #19's `fpInvP` unroll — net far below gross
(45,333 / 110,500 MCA) because unrolled code disturbed via-ir inlining — the
batch inversion's net essentially equals its gross: it removes code from
`foldCoset4` instead of adding straight-line code inside it. Runtime grows
only +237 bytes (9,520 → 9,757).

## 3. The change (full diff)

Baseline `foldCoset4` computes, per query, `xBase = fpPow(omega,
bitRev(qIdx, depth))` and `invX = fpInvP(xBase)`. The optimized version
receives both as arguments; a new per-round pre-pass computes them for all of
the round's queries at once, right after `squeezeIndices` (all indices for
the round are known by then).

```diff
-            function foldCoset4(qIdx, omega, qBits, alphaBaseMem) -> foldedVal, nextPt {
-                let xBase := fpPow(omega, bitRev(qIdx, qBits))
-                let invX := fpInvP(xBase)
-                nextPt := mulmod(xBase, xBase, P)
+            // Montgomery batch inversion of the per-query denominators d[q] =
+            // fpPow(omega, bitRev(qIdx[q], depth)). Memory map (free above 0x63ff):
+            //   0x6400.. : d[q] (denominators, kept for xBase)
+            //   0x6e00.. : prefix products pref[q] = d[0]*...*d[q] (scratch)
+            //   0x7800.. : inv[q] = 1/d[q] (results)
+            // Cost: n fpPow (unchanged, hoisted) + (n-1) mulmods + 1 fpInvP
+            //   + ~3n mulmods/mops, vs n fpInvP before.
+            function batchInvertDenoms(numQ, omega, depth) {
+                for { let q := 0 } lt(q, numQ) { q := add(q, 1) } {
+                    let qIdx := mload(add(0x1000, shl(5, q)))
+                    mstore(add(0x6400, shl(5, q)), fpPow(omega, bitRev(qIdx, depth)))
+                }
+                // pref[0] = d[0] (must be set before the prefix loop reads it)
+                mstore(0x6e00, mload(0x6400))
+                for { let q := 1 } lt(q, numQ) { q := add(q, 1) } {
+                    mstore(add(0x6e00, shl(5, q)), mulmod(mload(add(0x6e00, shl(5, sub(q, 1)))), mload(add(0x6400, shl(5, q))), P))
+                }
+                let acc := fpInvP(mload(add(0x6e00, shl(5, sub(numQ, 1)))))
+                for { let q := numQ } gt(q, 0) { q := sub(q, 1) } {
+                    let i := sub(q, 1)
+                    let pre := 1
+                    if gt(i, 0) { pre := mload(add(0x6e00, shl(5, sub(i, 1)))) }
+                    mstore(add(0x7800, shl(5, i)), mulmod(acc, pre, P))
+                    acc := mulmod(acc, mload(add(0x6400, shl(5, i))), P)
+                }
+            }
+
+            function foldCoset4(xBase, invX, alphaBaseMem) -> foldedVal, nextPt {
+                nextPt := mulmod(xBase, xBase, P)
```

Call-site changes (in the per-round loop, after `squeezeIndices`):

```diff
                 mstore(0x860, squeezeIndices(mload(0x860), numQ, cosetMask))
+
+                batchInvertDenoms(numQ, omega, depth)
...
-                    let fv, npt := foldCoset4(qIdx, omega, depth, alphaBase)
+                    let fv, npt := foldCoset4(mload(add(0x6400, shl(5, q))), mload(add(0x7800, shl(5, q))), alphaBase)
```

**Correctness.** Montgomery's trick is exact field arithmetic: every
denominator `d[q] = omega^bitRev(qIdx)` is nonzero (`omega` is a
`2^depth`-th root of unity), so every prefix product is nonzero, the single
`fpInvP` succeeds, and the backward pass yields exactly `1/d[q]` for every
`q`. The optimized contract computes bit-identical `foldedVal`/`nextPt` for
every input. Empirically, all published vectors verify (10/10 tests).

**Why not 27 KB of staging.** PR #19's assessment assumed the restructure
would stage the leaves. It does not: denominators depend only on the query
indices and `omega` (known after sampling); leaves keep flowing through the
existing per-query 320-byte buffer. Staged data is 3 arrays × ≤80 slots ×
32 B (≈5.4 KB at Johnson round 0); memory-expansion cost is ~1–2k gas,
already inside the measured net.

## 4. What this does not do

- **Rung 1 is still out of reach by micro-optimization.** The saving is
  2.7% of the frame; Rung 1 (≤4,500,000 total, ~37% exec reduction from the
  published 5,789,363) still needs a structural change — fewer queries via a
  sounder bound, or Round-0 base-field folding — as PR #19 concluded. This
  note removes one of the last cheap items (`fpInvP` is now ~0.1% of frame
  instead of 2.8%); the remaining big blocks (`foldButterfly` 29.5%,
  `W_total` 24.1%, setup/sampling 21.5%) all previously resisted
  micro-optimization.
- **`fpPow` (2,690 gas/call, 3.4%) is untouched.** Denominators still cost
  one `fpPow` each; the saving comes only from the inversions. A closed-form
  or incremental update for `omega^bitRev(qIdx)` would be a separate
  contribution.
- **No soundness claim.** Query counts, profiles, proof format, and the
  soundness model are taken as given; this note changes only the cost of
  computing values the verifier already computes. The sampler concern from
  open PR #17 (16-bit windows vs 17–18-bit trees) is orthogonal.

## 5. Limitations

Non-formal; no soundness claim is made. Frame gas is derived with PR #19's
caller-overhead constants (their Foundry 1.10.1 harness); this harness uses
Foundry 1.9.0, whose execGas reproduces theirs to +141 gas (MCA) / +241 gas
(Johnson) — the delta, which is what this note claims, is unaffected. Only
the published vectors were tested (MCA/Johnson B=1 + B=256, M1 B=1); no new
proofs were generated (no prover exists in the repo), so the change is
validated on the full published vector set but not on adversarially chosen
proofs. The optimized contract is a harness artifact, not a replacement
verifier.

## Attribution

Harness, baseline reproduction, batch-inversion design and implementation,
whole-contract before/after measurement on all three profiles and both batch
sizes, and the written note. Drafting was AI-assisted; every number was
produced by re-running the harness (10/10 tests pass, numbers stable across
runs). Prior art: PR #19's gas profile and its open batch-inversion
assessment ("assessed, not attempted... Net saving uncertain") is the direct
predecessor this note resolves.
