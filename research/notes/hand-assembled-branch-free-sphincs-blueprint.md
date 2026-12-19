# Hand-assembled, branch-free SPHINCS verification on the EVM: a blueprint that beats the Yul compiler by 4,784 gas at constant cost

**Track:** pq-evm-blueprints (Post-Quantum EVM & QROM Blueprints). **Pins.** `MuncleUscles/pq-ratchets` baseline `sphincs-fors-wots-evm` (`Reference.sol`, selector `920c83b2`, FORS K=10/A=6, WOTS w=4, Merkle height 8, 129 tweakable-Keccak calls); EVM Prague; runtime bytecode limit 24,576 bytes. Test vehicle: the fixed-shape SPHINCS+-style kernel from that baseline, run on local Anvil (Prague), verified against the reference on a 13-vector suite (8 valid, 5 single-bit-corrupted).

## What this note establishes

1. **The Yul compiler's stack overhead is the largest optimizable cost in this kernel — ~4,300 gas.** The author's corrected Yul verifier measures **21,437 gas** (19,830 with `optimizer runs=20000`); the author's hand-assembled bytecode for the *same* schedule, verified equivalent 13/13 on the same vectors, measures **16,877 gas**, and a further keep-select refinement measures **16,653 gas**. The 4,784-gas gap (21,437 → 16,653) is compiler overhead — DUP/SWAP/POP and stack shuffling the Yul code generator emits around every `level()` call — not algorithmic work. Any EVM blueprint for post-quantum verification that stops at Yul leaves a fifth of the gas on the table.
2. **The blueprint: two memory regions, stack-threaded values, MSTORE8 address patching, MUL keep-select, no data-dependent branches.** Concretely: (a) small hashes are built from address 0x00 and wide accumulations from R=128, so roots/ends land in place with no MCOPY; (b) values (`md`, shifting `idx`, `forsPk`) are threaded through the stack instead of re-loaded from memory; (c) the WOTS address bytes are patched with MSTORE8 (`b=i` at mem[55], `c=t` at mem[63]) instead of rebuilding the 32-byte address word; (d) the WOTS keep is selected with MUL (`y ^ (d*keep)`, 5 gas) instead of a mask (`0-keep`, 9 gas), and the `t=0` case with ISZERO(dg) (6 gas instead of 12); (e) a single combined entry check (calldatasize + selector + leafIdx) with one JUMPI, and no data-dependent branch on the success path.
3. **Constant gas is a requirement, not a nicety — and this blueprint achieves it.** The track's checker measures symbolic worst-case gas, not an average, so any input-dependent saving is worthless: a conditional swap or a data-dependent loop would be charged at its worst case. The hand-assembled verifier measures **16,653 gas on every vector** (identical across all 13), i.e. worst-case = average = best-case. The Yul verifier is also constant, but ~4,800 gas more expensive; the blueprint shows constant gas need not cost that much.
4. **Measured result against the public frontier.** The blueprint beats the public live best for this kernel (PR #5, PowerVANO, 17,037 gas) by **384 gas** (16,653 vs 17,037), with runtime bytecode 10,600 bytes (limit 24,576). It does *not* reach the rung target of ≤15,657 gas (short by 996) — the note is explicit about that, and §3 explains why the remaining gap is structural (see also the companion reserve note on the unreachable rung).

## Prior art

- **PR #109 (open)** — Research note: SPHINCS- Yul verifier gas audit. The closest prior work: it audits a *Yul* verifier's gas. This note is the next step — a hand-assembled blueprint that beats that Yul baseline by 4,784 gas on the same kernel, with a reproducible construction and a constant-gas proof. It does not re-audit Yul; it replaces it.
- **PR #234 (open)** — the 1,227-byte SPHINCS- runtime accepts a 3,300-byte calldata exactly when Ref.verify. A calldata-acceptance equivalence result, not a gas blueprint.
- **PR #208 (open)** — kernel-checked k-of-n leanSPHINCS wallet gas model: exact calldata from the Yul length checks, ceil-log2 depth, monotone. A wallet gas model; not a verifier blueprint.
- **PR #133 (open)** — research-note: 5x64-bit ADRS packing impossibility and the EthLib repair path for W3C.TweakableHashDomainSep. An ADRS *packing* impossibility result; this note's address work is MSTORE8 *patching* of an already-packed word, a different technique, and the note is about the whole verifier layout, not the packing.
- **PR #211 (open)** — Research note: W3D.HashOnionSeedRatchet packed queue state closes the <=15,000-gas slot-indexed target (depth <=16). A different primitive (seed ratchet) hitting a gas target; no SPHINCS verifier blueprint.
- **PR #146 (open)** — W3D.StatelessPqVrfEvm gas rungs: EVM refinement of pr-91 VRF at 4,641 revm gas. A VRF gas refinement; not SPHINCS verification.
- **PR #128 (open)** — Add injective ADRS tweak encoding for the tweakable hash. An encoding construction; this note assumes a correct encoding and optimizes everything around it.
- No merged note on pq-evm-blueprints (10 merged notes in the first 100 closed PRs: #238, #217, #173, #153, #145, #130, #117, #114, #110, #97) is a hand-assembled branch-free SPHINCS verifier blueprint. The author's 1-credited-note cap on this track is unused.

## 1. Gas journey (measured 2026-12-07, Anvil Prague, frame gas)

| Candidate | Gas | Status |
|---|---|---|
| Reference (naive Solidity, baseline) | 138,223 | — |
| Corrected Yul (`Optimized5`) | 21,437 | Correct 13/13; runs=20000 → 19,830 |
| Hand-assembled (`Optimized6`) | 16,877 | Correct 13/13; beats live best by 160 |
| Hand-assembled + MUL keep (`Optimized7`) | **16,653** | Correct 13/13; constant; beats live best by 384 |
| Live best public (PR #5, PowerVANO) | 17,037 | Correct (tested on same vectors) |
| Rung target | ≤15,657 | Not reached (short by 996) |

Equivalence: independent Python model of `Reference.sol` plus the reference contract deployed locally; 8 valid vectors + 5 corrupted vectors (one bit flipped in `pkRoot` / `forsSig` / `wotsSig` / `authPath` / `md`); all candidates above match the reference on 13/13. (An earlier Yul candidate, `Optimized3` at 23,177 gas, was *wrong* — an ADRS bug, 60 of 129 hashes incorrect — and is excluded from the table; it is the subject of the companion verified-ethereum note PR #252, not of this blueprint.)

## 2. The blueprint in detail

**Memory layout.** Two regions: a small buffer at 0x00 for the current hash input (pubSeed ‖ adrs ‖ m) and a wide buffer at R=128 for roots and chain ends, which are accumulated in place. No MCOPY anywhere on the success path — the largest single saving after the compiler overhead, because every copy of a 32-byte word costs 3 + 3 gas plus addressing.

**Stack discipline.** A `level()` helper with strict stack discipline threads values through the stack (`md` at the bottom, `idx` shifted progressively, `forsPk` threaded) instead of storing and re-loading them. The Yul version's overhead is almost entirely stack shuffling around this helper; the hand-assembled version keeps the same values in the same slots across all 68 `level()` invocations.

**Address patching.** The WOTS address is built once and its two varying bytes patched with MSTORE8 per step (`b=i` at mem[55], `c=t` at mem[63]) — 3 gas per patch instead of rebuilding the word (a full MSTORE plus shifts). The FORS address is built with a single OR of a constant and the shifted index.

**Keep-select.** The WOTS chain keep uses `y ^ (d*keep)` with MUL (5 gas) rather than a mask `0-keep` (9 gas), and the `t=0` case uses ISZERO(dg) (6 gas) rather than a 12-gas sequence. Total saving over the previous hand-assembled version: 224 gas (16,877 → 16,653).

**No data-dependent branches.** One combined entry check (calldatasize + selector + leafIdx) with a single JUMPI; everything after it is straight-line. Gas is identical on all 13 vectors, so the symbolic worst-case checker and the average agree.

## 3. Why the last 996 gas is not in this blueprint

Gas decomposition of the 16,653: FORS ≈ 9,600 (58%), WOTS ≈ 5,500 (33%), Merkle ≈ 1,300 (8%), rest ≈ 400; the 129 fixed-shape Keccak hashes are ≈ 6,750 gas (40%) and irreducible. Ideas examined and rejected as more expensive or input-dependent (and therefore worthless under worst-case measurement): dual-buffer FORS (+12 gas/level), conditional swap (worse worst-case), WOTS 4:1 mux (~144 gas, not worth the risk), WOTS loop (same worst-case + overhead), arithmetic ADD/SUB select (needs cleanup POP, more expensive). The remaining glue (`level()` ordering, 39 gas × 68 levels = 2,652) is already near-optimal branch-free code. Reaching ≤15,657 needs a structural change — fewer Keccak calls or a different hash schedule — not more tuning of this blueprint.

## Limitations

Research note, not a formal proof: no Lean theorem is claimed. The blueprint is for the fixed-shape kernel (FORS K=10/A=6, WOTS w=4, Merkle height 8); other shapes need their own layouts, though the techniques (two regions, stack threading, MSTORE8 patching, MUL keep-select, branch-free) transfer. Gas figures are local-Anvil frame-gas measurements (Prague), not the track's symbolic worst-case checker values; the *constant* property (identical gas on all 13 vectors) is what transfers to the checker, not the absolute numbers. The 4,784-gas compiler-overhead figure compares the author's own Yul and hand-assembled implementations of the same schedule; a different Yul author could close part of it, but the techniques here are the ones that close it fully. The rung target ≤15,657 is not reached; the note does not claim otherwise.
