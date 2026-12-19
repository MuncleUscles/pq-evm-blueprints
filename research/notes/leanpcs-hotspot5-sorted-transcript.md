# Research note (measured): Hotspot 5 — hash-set dedup in `LeanPcs8288Verifier` saves ~79k gas (MCA-128) / ~222k gas (Johnson-128)

**Track:** `pq-evm-blueprints` (Policy v7) · W3-B, Challenge II gas ladder
**Submission name:** `leanpcs-hotspot5-sorted-transcript`
**Contributor wallet:** `0x481e404e4b737cd311227f6c564591dbea8dc157`
**Status:** MEASURED 6 Dec 2026 — see "Verification status".

## Result (one paragraph)

README lever (5) — "pre-sorted query transcript & multiproof deduplication" — as
originally framed (sort the sampled indices once, dedup by adjacent comparison,
drop the insertion sort in `verifyMultiproof`) is **unsound as specified: it fails
all 10 measured verification tests** (see "Refutation"). The sound version is a
transcript-preserving O(1) hash-set dedup inside `squeezeIndices` (128-slot
open-addressing set, one fresh 4KB region per round, bounded probe), with the
insertion sort in `verifyMultiproof` kept. Measured on the published vectors
(`forge test`, solc 0.8.37 `--via-ir --optimize-runs 3000`, Osaka), it saves
**78,249–79,137 gas per call on MCA-128 (1.35–1.37% of the 5,789,363 published
execution gas) and 221,260–222,824 gas on Johnson-128 (2.36–2.38% of 9,364,772)**,
flat across B = 1, 32, 64, 128, 256. That is **~7.3× below the ladder's 10%
minimum step on MCA (578,936 gas) and ~4.2× below on Johnson (936,477 gas)**,
so this lever **cannot move any rung on its own**. The draft's static intervals
(net 6,290–26,344 MCA / 18,179–70,401 Johnson) were wrong the other way: the
real per-comparison cost is ~65–70 gas, not 6–15, because loop control flow
dominates the bare opcodes. The value of this note is the corrected ceiling plus
the refutation: it closes lever (5) as a standalone target.

## Scope and method

- **Source pinned:** `MuncleUscles/pq-evm-blueprints` `main` (config checkout
  `pq-evm-blueprints-config`; `LeanPcs8288Verifier.sol`, 843 lines Yul,
  `solc 0.8.37 --via-ir --optimize-runs 3000 --evm-version osaka`).
- **Baseline numbers (transcribed, not mine):** MCA-128 execution gas 5,789,363 and
  Johnson-128 9,364,772 at B=256, from `BENCHMARK-128BIT.md`; query schedules MCA
  [36, 27, 22] and Johnson [56, 45, 37] from the same document and `src/soundness.mjs`.
- **Harness (built for this note):** the repo checkout ships no Foundry project
  (no `foundry.toml`, no `tests/leanpcs.test.mjs` — the "18 Foundry tests" named in
  BENCHMARK-128BIT.md are not in this checkout). Minimal harness built: the
  `foundry.toml` above, the verifier copied verbatim, 10 tests (2 profiles ×
  B = 1, 32, 64, 128, 256) calling `verify8288BatchProfile` with the published
  `artifacts/vectors.json` vectors. Gas is `gasleft()` around the external call
  (~0.89M call/harness overhead vs the published revm frame gas, identical on
  both sides, so the **delta** is exact).

## Code locations

- `squeezeIndices`, `contracts/LeanPcs8288Verifier.sol` lines 331–355. Per round it
  draws Fiat-Shamir indices and dedups with a linear scan: for each candidate,
  `for (k = 0; k < found; k++) if (mload(0x1000 + 32k) == cand) dup = 1`. The
  scan runs over the already-found list, so its comparison count is the triangular
  number over the round's query count.
- `verifyMultiproof`, same file, lines 357–379. It opens with an insertion sort of
  the `(idx, hash)` pairs at `0x3800` / `0x4200`: each shift moves 2 `mload` +
  2 `mstore` + compare.
- Call sites: both run once per folding round (rounds 0, 1, 2), `numQ` from the
  per-round table at `0xaa0` (lines ~698, ~723).

## Component counts and measured saving

Query counts per round are fixed by the profile, so the counts are exact. The
per-comparison gas is the measured effective figure (derived below).

| Component | MCA-128 [36, 27, 22] | Johnson-128 [56, 45, 37] |
| --- | --- | --- |
| Dedup comparisons, `sum n(n-1)/2` | 630 + 351 + 231 = **1,212** | 1,540 + 990 + 666 = **3,196** |
| Dedup scan, measured ~65–70 gas/comparison | **~79k** | **~222k** |
| Insertion-sort shifts, `sum n(n-1)/4` (random input) | **606** | **1,598** |
| Sort gas, static ~15–25 gas/shift (not recovered) | 10,074–16,134 | 25,590–41,570 |
| **Measured saving (sound fix, per call)** | **78,249–79,137 (1.35–1.37% of exec)** | **221,260–222,824 (2.36–2.38% of exec)** |

Measured `callGas` saving (baseline → sound fix) per B. Baselines: MCA ~6.67M,
Johnson ~10.73–10.83M; full before/after figures are in the record's reproduce field.

| B | MCA saving | Johnson saving |
| --- | --- | --- |
| 1 | 78,887 | 222,824 |
| 32 | 79,137 | 221,260 |
| 64 | 78,355 | 222,558 |
| 128 | 78,405 | 221,784 |
| 256 | 78,249 | 222,558 |

Notes on the counts:

- The scan is essentially the full triangle: collisions are rare (round 2: 22 in
  2^11, ~12% chance, a few extra hash draws at most), so early `break` on a
  duplicate saves almost nothing.
- Why ~65–70 gas per comparison, not 6–15: a loop iteration costs ~62 gas before
  the body (`JUMPDEST`/`LT`/`ISZERO`/`PUSH`/`JUMPI` ~23, address + `mload` +
  `eq` ~12, post `ADD`/`PUSH`/`JUMP` ~14, plus branch overhead). Control flow
  dominates; the draft counted bare opcodes only. Scan ≈ 1,212 × ~70 ≈ 85k
  (MCA), 3,196 × ~72 ≈ 230k (Johnson), minus hash-set residual (~4–6k) and
  extra expansion (~2.6k) — consistent with the measured 78–79k / 221–223k.
- The saving is flat across B because the WHIR work is O(1) in `claimCount` once
  claims are hashed into `depsHash`. The sound fix's fresh regions add ~2.6k gas
  one-time per call; already netted into the saving.

## Refutation: the sort-first fix is unsound (measured)

The draft's three-step fix (sort the index array in `squeezeIndices`, dedup by
adjacent comparison, replace the `verifyMultiproof` sort with a sortedness check)
was implemented literally and run against the published vectors: **0 of 10 tests
pass; all fail with custom error `0x8288000e`** (multiproof failure). Two
independent holes:

1. **Leaf pairing is positional, not sorted.** The proof's leaves sit in calldata
   in Fiat-Shamir sampling order; the per-query loop pairs leaf `q` with index
   `q` from `0x1000`. Sorting `0x1000` re-pairs each leaf with the wrong index,
   so the Merkle walk folds wrong pairs and the root check fails. Sorted arrival
   would need leaves read by a tracked permutation — a different, costlier fix.
2. **Removing the scan changes the transcript on collisions.** The scan decides
   which candidates are accepted, hence how many hashes are drawn; dropping it
   draws fewer hashes on a collision, so `nextSt` — and every later Fiat-Shamir
   value — diverges. It also leaves the array short of `count` uniques whenever
   a duplicate is drawn.

So the insertion sort in `verifyMultiproof` cannot be removed by reordering: the
pairs arrive in sampling order and the walk needs sorted pairs. Its static cost
(10,074–16,134 MCA / 25,590–41,570 Johnson) is not recoverable this way.

## Proposed fix (exact, sound)

Replace only the dedup scan in `squeezeIndices` with a transcript-preserving O(1)
membership test; keep sampling order, the transcript, and the `verifyMultiproof`
sort as they are:

- A 128-slot open-addressing hash set, one **fresh 4KB region per round** at
  `0x6400 + r·0x1000` (above the contract's 0x63ff memory map, never written by
  anything else, zero at first use). Slot = `cand & 127`, linear probing,
  stored value `cand + 1` (0 = empty). Probe bounded to 128 iterations, reverts
  loudly on exhaustion (impossible: max 56 entries in 128 slots).
- The same candidates are accepted/rejected in the same order as the linear scan,
  so the Fiat-Shamir transcript, the sampled index order, and the leaf pairing are
  all unchanged. All 10 measured tests pass.
- Trap, found the hard way: the obvious scratch at `0x3800` is NOT free — it holds
  the previous round's `(idx, hash)` pairs at squeeze time, which filled the
  table (unbounded probe looped forever, ~1.057B gas; bounded probe reverted).
  The fresh regions above the memory map are what make the set sound.

## Soundness note (why the sound fix is safe)

- The Fiat-Shamir transcript is untouched: the same candidates are consumed in the
  same order with the same accept/reject decisions, so `nextSt` and all later
  Fiat-Shamir values are identical to the baseline; sampling order, leaf pairing,
  and the multiproof pairs are all identical — only the membership test changes.
- The `verifyMultiproof` sort is kept, so the Merkle walk still receives sorted
  pairs. The hash-set regions are fresh per round and never overlap live data.

## What this does NOT do

- It does not move any gas-ladder rung. Rung 1 needs ≤4,500,000 total gas (a
  ~2.14M cut from 6,644,467); the ladder's minimum step is 10% of execution gas
  (578,936 MCA / 936,477 Johnson). This lever's saving is ~7.3× / ~4.2× smaller
  than that step.
- It does not change the proof size, the query schedule, the soundness bits
  (128.22-bit MCA / 128.61-bit Johnson), or any parameter in `soundness.mjs`.
- It does not touch levers (1)–(4): disjoint from PR #27 (lever 3, `fpInvP`),
  PR #26 (Rung 1, levers 3+4), PR #21 (KoalaBear^5), PR #17 (query sampler),
  and the 5 Dec foldButterfly note (lever 4). One complete result on lever (5),
  not a split of any of those.

## Reproduction (measured validation run)

Harness: copy `baselines/evm-leanpcs-verifier/` to a Foundry project
(`foundry.toml`: `solc 0.8.37`, `optimizer_runs 3000`, `via_ir true`,
`evm_version osaka`); 10 tests (2 profiles × B = 1, 32, 64, 128, 256) calling
`verify8288BatchProfile` with `artifacts/vectors.json`; gas via `gasleft()`
around the external call. Baseline 10/10 pass; literal 3-step fix 0/10
(`0x8288000e`); sound hash-set fix 10/10 with the savings above. The checkout
ships no `foundry.toml` and no `tests/leanpcs.test.mjs`, so the "18 Foundry
tests" named in BENCHMARK-128BIT.md could not be run from it.

## Sources

- `MuncleUscles/pq-evm-blueprints` `main`: `README.md` (5 levers, §1),
  `baselines/evm-leanpcs-verifier/BENCHMARK-128BIT.md` (measured gas, query
  schedules), `contracts/LeanPcs8288Verifier.sol` (lines 176, 213, 331–355,
  357–379, ~698, ~723), `src/soundness.mjs` (`PROFILES.MCA_128` / `JOHNSON_128`).
- `ethpq.org` open problems (14 open; Challenge II gas ladder) and the 5 Dec 2026
  assignment list (recent research notes, for non-overlap).
- Open-PR crowding check, 5–6 Dec 2026: 25 open PRs (base `research`). No open PR
  covers lever (5); levers (3)/(4) are covered by PR #27 / PR #26 / the
  foldButterfly note.

## Originality statement

The baseline gas figures, query schedules, soundness formulas, and contract source
are the track's own published work (cited above). Original to this note: the exact
counts (1,212 / 3,196 dedup comparisons; 606 / 1,598 sort shifts), the measured
refutation of the sort-first fix (0/10, `0x8288000e`, leaf-pairing and transcript
causes), the sound hash-set dedup fix (including the 0x3800 scratch trap), the
measured saving (78,249–79,137 MCA / 221,260–222,824 Johnson), the corrected
per-comparison cost (~65–70 gas), and the conclusion that lever (5) cannot move
any rung standalone. No part is copied from another contribution; it is one
complete result, not a split of any existing PR.

## Verification status (plain)

- Static counts: from the pinned source; arithmetic re-checked. The first
  draft's static gas intervals were WRONG (per-op cost undercounted loop
  overhead) and are corrected here from the measurement.
- `pnp check`: PASSED 6 Dec 2026 (`record valid`, `research-note`).
- `forge test`: DONE 6 Dec 2026, forge 1.9.0, solc 0.8.37 `--via-ir
  --optimize-runs 3000`, `evm_version osaka`, published vectors. Baseline 10/10
  pass; literal 3-step fix 0/10 (refuted); sound hash-set fix 10/10 with the
  savings above.
- Hosted 6-kernel preflight: not applicable to a research note (nonformal
  review), and not run (requires the PR first).
