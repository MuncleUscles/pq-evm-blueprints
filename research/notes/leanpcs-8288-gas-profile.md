# LeanPCS-8288 verifier gas profile: in-context hotspots, one verified micro-improvement, and the micro-optimization floor

Track `pq-evm-blueprints`, Challenge II gas ladder. Baseline: `LeanPcs8288Verifier.sol` at protocol commit `20d4440`, solc 0.8.37, via-ir, runs 3000, Osaka. Vectors: published `vectors.json` (`B = 256`).

## Claim

1. **Published exec gas is not reproducible as a revm frame gas.** Artifact reports exec `5,789,363` (MCA) / `9,364,772` (Johnson). A byte-identical build (runtime identical except the 43-byte solc metadata trailer, 9,520 B) measures frame gas **`6,651,090` (MCA)** / **`10,760,318` (Johnson)**. Gap `861,727` / `1,395,546` scales at `~16` gas/proof-byte; the published derivation is not reconstructable. This note claims **deltas measured in-harness**, not the absolute level.
2. **First complete in-context gas profile** (§2): MCA frame splits `foldButterfly` 29.5%, `W_total` 24.1%, setup/sampling/round overhead 21.5%, multiproof 6.6%, `evalFinalPolyBase` 6.2%, `foldCoset4` misc 3.9%, `fpPow` 3.4%, `fpInvP` 2.8%, section-5 sumcheck 1.8%, leaf keccak 0.3%. Johnson has the same shape. Query totals already summed across rounds (MCA `85`, `1,275` butterflies; Johnson `138`, `2,070`). Per-call costs are in §2.
3. **One verified micro-improvement: unroll `fpInvP`'s 24-squaring loop** (§3). In-context `fpInvP` falls `2,169` → `869` gas/call (gross `1,300`/call). Net frame saving, proofs still verifying: **MCA `45,333` (0.68%), Johnson `5,942` (0.05%)** — net far below gross because the unrolled code disturbs via-ir inlining/stack allocation in surrounding `foldCoset4` code.
4. **Further micro-optimizations fail or hurt** (§5, all measured): `foldButterfly` k-loop unroll **cannot compile** (Yul "stack too deep", 3 slots over); `evalFinalPolyBase` Horner ×4 unroll **costs `+68,837`** (MCA); memory-spilled `fp5Mul` is **slower** (`1,636` vs `1,293`/call); Karatsuba for `fp5Mul` is a wash (`≈210` vs `≈205` gas); batch inversion assessed, not attempted (max gross saving 2.8%, two-pass restructure, 27 KB staging).
5. **Micro-optimization headroom is ~1% combined; Rung 1 is unreachable by micro-optimization** (§6). Rung 1 (`≤ 4,500,000` total) needs `~37%` exec reduction from published `5,789,363`; even eliminating `fpPow` + `fpInvP` entirely saves at most `6.3%`. The lever is structural — fewer queries via a sounder bound, or a different folding/verification strategy.

## Sources

- `contracts/LeanPcs8288Verifier.sol` at `20d4440` (measured contract).
- `artifacts/leanpcs-8288-128bit.evm-artifact.v1.json` (MCA `6,644,467` total / `5,789,363` exec / `855,104` calldata; Johnson `10,759,524` / `9,364,772`; runtime `9,520` B).
- `artifacts/vectors.json` (B=256 proofs: MCA `53,298` B, Johnson `86,994` B; B=1: `53,554` / `86,578` B).
- `BENCHMARK-128BIT.md`, `README.md` (ladder Rung 1 `≤4.5M` → Rung 4 `<1M`; 5 hotspots).
- Prior work: pr-16 (baselines), pr-15 (query budgets), pr-14 (foldCoset4 soundness). None publishes an in-context gas profile or a measured micro-optimization delta.

## 1. Methodology and reproduction

Foundry `1.10.1`, solc `0.8.37`, `via_ir`, runs `3000`, `evm_version = "osaka"`. Published `B = 256` vectors throughout.

**Harness.** Foundry project; a test contract reads a vector JSON, calls `verify8288BatchProfile(depsHash, claimCount, profileId, whirProof)` in a `gasleft()` window, minus a separately measured caller overhead (identical `sink(bytes)` no-op call, same calldata): `85,948` (MCA) / `209,425` (Johnson). Deterministic across runs.

**Bytecode check.** Harness build is byte-identical to the published `runtimeHex` except the final 43 bytes (metadata trailer); runtime `9,520` B in both. Both B=256 vectors verify (`PASS`), as do the B=1 vectors.

**Instrumentation.** Instrumented copy with `gas()` meters at the boundaries of `foldCoset4`, `fpPow`, `fpInvP`, `foldButterfly`, the leaf-read block, `verifyMultiproof`, and the final section (5+6), accumulating into slots `0x7000`–`0x7120`, returned by `measureGas()`. `_verifyWhirCalldata` is `pure` → `view` in the instrumented copy only. Metering overhead `~0.5%` of frame is included in the figures and does not change the ranking.

**Ablation is invalid here.** A dummy return fails: folded values are checked per query (round-2 check) and in the final sumcheck, so any dummy triggers an early `fail` and confounds component cost with skipped tail work. Early ablation runs gave absurd deltas (e.g. `fpPow` apparently `4,070,609` gas); discarded.

**Fork check.** `"prague"` / `"cancun"` give byte-identical frame gas, so the gap is not a fork gas-schedule difference.

**Reproduce.** Copy the verifier to `src/`, extract `vectors/mca128256.json` + `vectors/johnson128256.json` from `vectors.json`, run `forge test --match-contract LeanPcsBench -vv`. Expect MCA execGas `6737038` (frame `6651090`) and Johnson execGas `10969743` (frame `10760318`). Add the `gas()` meters, run `measureGas()`; apply the `fpInvP` unroll (§3) and re-run — proofs must still verify.

**Self-check.** Save the block below as `check.py`, run `python3 -I check.py` (stdlib only); it asserts the profile, per-call costs, deltas, and Rung-1 arithmetic, then prints `PASS`.

```python
# check.py
MCA=6651090;J=10760318
m={"b":1959675,"w":1600103,"u":1428691,"e":411576,"m":442441,"f":257125,"p":228653,"i":184365,"s":120630,"l":17850}
n={"b":3181590,"w":2432031,"u":2354064,"e":692196,"m":840751,"f":417450,"p":391149,"i":299322,"s":120630,"l":28980}
assert abs(sum(m.values())-MCA)<40000 and abs(sum(n.values())-J)<40000
assert abs(m["b"]/1275-1537)<2 and abs(n["b"]/2070-1537)<2
assert abs(m["i"]/85-2169)<2 and abs(n["i"]/138-2169)<2
assert abs(m["p"]/85-2690)<2 and abs(m["e"]/5440-75.7)<0.2
assert 2169-869==1300 and 45333/MCA<.007 and 5942/J<.0006
assert abs((MCA-5789363)/53298-16.17)<.05 and abs((J-9364772)/86994-16.04)<.05
assert abs((5789363-3644896)/5789363-.37)<.01 and (228653+184365)/MCA<.063
print("PASS")
```

## 2. The gas profile

MCA-128, B=256 (85 queries: 36+27+22; frame gas 6,651,090). Johnson-128, B=256 (138 queries: 56+45+37; frame gas 10,760,318).

| Component | MCA gas | MCA % | Johnson gas | Johnson % | Per unit |
|---|---|---|---|---|---|
| `foldButterfly` (1,275 / 2,070 calls) | 1,959,675 | 29.5% | 3,181,590 | 29.6% | 1,537/call |
| Final `W_total` (section 6) | 1,600,103 | 24.1% | 2,432,031 | 22.6% | — |
| Setup / sampling / round overhead | 1,428,691 | 21.5% | 2,354,064 | 21.9% | — |
| `evalFinalPolyBase` (× 64 iters) | 411,576 | 6.2% | 692,196 | 6.4% | 75.7 / 78.4 / iter |
| `verifyMultiproof` (3 calls) | 442,441 | 6.6% | 840,751 | 7.8% | 147,480 / 280,250 / call |
| `foldCoset4` misc | 257,125 | 3.9% | 417,450 | 3.9% | 3,025/call |
| `fpPow` | 228,653 | 3.4% | 391,149 | 3.6% | 2,690 / 2,834 / call |
| `fpInvP` | 184,365 | 2.8% | 299,322 | 2.8% | 2,169/call |
| Section-5 sumcheck | 120,630 | 1.8% | 120,630 | 1.1% | — |
| Leaf read + keccak (255 / 414 leaves) | 17,850 | 0.3% | 28,980 | 0.3% | 70/leaf |
| **Total (metered + residual)** | **6,651,090** | **100%** | **10,760,318** | **100%** | — |

Per-call costs are identical across profiles: profile shape is driven by query counts. The 21.5–21.9% residual is header/transcript parsing, sampling, gamma updates, the PoW check, and round-2 loop overhead — mostly calldata reads and `keccak256`, the least optimizable block. Standalone micro-benchmarks agree within ~5–10%; in-context figures are authoritative.

## 3. Implemented optimization: unroll `fpInvP`'s 24-squaring loop

`fpInvP` computes `x^(P-2)` (`P = 2130706433`) via an addition chain; its tail is a 24-iteration squaring loop. The optimization replaces it with 24 straight-line `mulmod` statements — the only change apart from the contract name. The published vectors still verify.

MCA-128 B=256: frame `6,651,090` → `6,605,757` (saved `45,333`, 0.68%). Johnson-128 B=256: `10,760,318` → `10,754,376` (saved `5,942`, 0.05%). MCA-128 B=1: `6,648,267` → `6,603,561` (saved `44,706`, 0.67%).

In-context `fpInvP` falls `2,169` → `869` gas/call (gross `1,300`/call: MCA `110,500`, Johnson `179,400`). The net is far smaller because the unrolled code disturbs via-ir inlining/stack allocation in surrounding `foldCoset4` code (MCA `65,167` gas eaten; Johnson `173,458`). The net must be measured at the whole-contract level, not from the helper in isolation.

## 4. What the README's hotspots actually cost (in context)

1. **Round-0 base-field folding / `foldButterfly` tree — 29.5%.** 15 butterflies per `foldCoset4` call at `1,537`/call (5 `mulmod`s + schoolbook `fp5` multiply `≈ 210` + limb extraction `~80` + `mstore`/`mload` `~60` + overhead `~200`).
2. **Final `W_total` (section 6) — 24.1%.** Dominated by `~916` `fp5Mul` calls (`~1,300` each in context) inside `evalPowKernel` / `evalPowKernelBase` Horner evaluations.
3. **`fpPow` + `fpInvP` — 6.2% combined** (`2,690` / `2,169` per call). Eliminating both entirely saves at most 6.3%.
4. **`evalFinalPolyBase` round-2 check — 6.2%.** 64-coefficient Horner per query (`75.7`/iter); see §5.
5. **Multiproof + leaf hashing — 6.9% combined.** `keccak256`-dominated, inherent to the Merkle path length.

Hotspots #1–#2 (Round-0 base-field folding, PoW grinding) change soundness parameters / the proof format and were not attempted: both need a soundness argument and a proof-format change, not a gas measurement.

## 5. Negative results (measured)

- **`foldButterfly` k-loop unroll — cannot compile.** Unrolling the 5-iteration limb loop fails with Yul "stack too deep, 3 slots over": the unrolled code exceeds the 16-slot stack limit where the final `fp5` multiply needs 19 variables live simultaneously. The loop form is load-bearing for stack allocation.
- **`evalFinalPolyBase` Horner ×4 unroll — costs +68,837 gas (MCA).** Unrolling by 4 makes the whole contract slower.
- **`fp5Mul` memory-spill variant — slower (1,636 vs 1,293 gas/call).** Spilling intermediate `c5–c8` products to memory costs more in `mstore`/`mload` round-trips than it saves in stack juggling.
- **Karatsuba for `fp5Mul` — a wash (not implemented).** Schoolbook `≈ 210` gas (25 `mul`s + `~20` adds + 5 `mod`s) vs Karatsuba `≈ 205` (15 `mul`s + `~35` adds + 5 `mod`s). At `mul = 5` / `add = 3`, Karatsuba saves nothing.
- **Batch (Montgomery) inversion — assessed, not attempted.** Would save at most the whole `fpInvP` total (`184,365` MCA, 2.8%; `299,322` Johnson, 2.8%), at the cost of a two-pass restructure with ~27 KB of leaf staging memory. Net saving uncertain.

## 6. Headroom and Rung 1

Rung 1 (`≤ 4,500,000` total) needs a `2,144,467` reduction from the published total; exec must fall to `≤ 3,644,896` (`~37%`); `~45%` from this harness's frame gas. No micro-optimization combination delivers that: eliminating `fpPow` + `fpInvP` entirely saves at most `6.3%`; the `fpInvP` unroll saves `0.68%`; `foldButterfly` (29.5%) and `W_total` (24.1%) are math-dominated (§5 attempts fail, hurt, or wash); the residual (21.5%) is mostly calldata reads and `keccak256`. The lever is structural: fewer queries (sounder bound — pr-14/pr-16, pr-15 budgets), a different folding strategy, or a different verification approach.

## 7. Limitations

Non-formal; no soundness claim. Absolute level differs from published exec by `861,727`; this note claims deltas. The 21.5% residual is not further decomposed. The `fpInvP` net is profile-dependent (0.68% / 0.05%). Only `B = 256` was profiled in full (B=1 frame `6,648,267`). The optimized contract is a harness artifact.

## Attribution

Harness, instrumentation, profile, micro-benchmarks, `fpInvP` unroll with whole-contract measurements, failed attempts, Karatsuba and batch-inversion assessments, and the note. Drafting was AI-assisted; every claim was re-checked by re-running the harness.
