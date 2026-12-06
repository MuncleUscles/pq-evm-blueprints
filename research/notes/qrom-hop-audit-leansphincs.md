# What a QROM certificate for the pinned leanSPHINCS would have to re-derive

Track `pq-evm-blueprints`, open front 2 (QROM security of `EthLib` `leanXMSS`, `leanSPHINCS`, `SPHINCS-`, `WOTS+C`, `FORS+C`). Pins: `ethereum/EthLib@212d502f4cdecf59985e427a7c31e5a623be5416`, `leanEthereum/leanVM@d3228718029c792de015f75f469624ba2ac8f080`. This is a non-formal audit note. It does not prove anything; it maps which parts of the existing proof survive a change of oracle model, which do not, and what the parameter consequence is.

## 1. What the pinned commit already proves, and in which model

`EthLib/Cryptography/Proofs/Sphincs/Security/README.md` states the result precisely. `Unforgeability.Bridge.unforgeable` (`Proofs/Sphincs/Unforgeability.lean`) gives, for one key and an adversary making at most `q >= 1` hash calls, forgery probability at most `q / 2^127`, with a cap of `2^30` signing requests. The model is the classical random oracle: the hash is an ideal random function that the adversary may only query.

The configuration is pinned: three layers of heights `10, 8, 8`, a FORS forest of `24` trees of height `10`, `N = 16`, `W = 2`, `CHAIN_LENGTH = 4` (`EthLib/Cryptography/Sphincs/Constants.lean`, lines 29, 67, 72). The proof is structured, and that structure is what makes the audit tractable:

- `SphincsSecurity/Scheme/` — byte layout of hash inputs, digest encoding, public-value recovery, correctness, encoding search, verification cost.
- `SphincsSecurity/Base/` — probability bounds that never mention the scheme: potentials of independent disclosures, Chernoff and Poisson tails.
- `Seed/` — programs key-derived outputs into a cache and couples the sampling.
- `Reduction/SeedElimination.lean` — bounds the advantage by a seed-free game plus `3 q / 2^256`.
- `CoverBound/`, `CoverPotential/`, `SmallBudget/`, `LargeBudget/` — the win bounds.
- `Certificates/` — numeric certificates checked by the kernel in exact rational arithmetic.

The `leanVM` README at the same commit records the consequence on the other side of the ledger: `125-bit ROM (62-bit QROM)`.

The two numbers are consistent: `125 / 2 = 62.5`, so a 125-bit classical level halves under the square-root rate. That halving, and what it does to the pinned parameter set, is the whole subject of this note.

## 2. Which hops survive a change of oracle model

The proof is not a single reduction. Its hops fall into three classes, and only the third needs work.

| Hop group | Depends on the oracle model? | Why |
|---|---|---|
| Byte layout, digest encoding, public-value recovery, correctness (`Scheme/`) | No | Pure functions of byte lists and 256-bit vectors. |
| Chernoff/Poisson tails, disclosure potentials (`Base/`) | No | Combinatorial statements about independent random variables. |
| `ADRS` domain separation (`Proofs/HashSig/DomainSeparation.lean`) | No, if read structurally | Separation is a syntactic property of the 32-byte eight-`UInt32` address layout, not a collision assumption. |
| `Seed/` programming and coupling | **Yes** | Programming a classical oracle is free; programming a compressed oracle is not. |
| `Reduction/SeedElimination.lean` (`3 q / 2^256`) | **Yes** | The term counts oracle calls that name a hidden value. Under a compressed oracle the analogous event is an oracle *operation* on a register, and the counting argument must be restated. |
| Forgery classification, `CoverBound/`, `SmallBudget/`, `LargeBudget/` | **Yes** | Every step that charges `q` for a search must charge the quantum search rate instead. |
| `Certificates/` numeric arithmetic | No | Exact rational evaluation; only the input budgets change. |

So the useful decomposition is: the *arithmetic* of the certificate survives, the *budget substitution* does not, and the seed-elimination slack is the one term whose form (not merely its constant) changes.

## 3. Three distinct loss rates, not one

It is tempting to say "replace `q` by `q^2` and rerun the certificate". That is right for one class of failure event and wrong for two others, and the difference is large enough to change the parameter choice.

**(a) Preimage-type failure events — `q^2`.** Grover's algorithm finds a preimage in a set of size `2^n` with `q` queries at success probability about `q^2 / 2^n`. Recovering a hidden seed value, or hitting a hidden row, is this shape. The `q / 2^127` bound becomes `q^2 / 2^127`.

**(b) Collision-type failure events — `q^3`.** The BHT algorithm finds collisions in `q^3 / 2^n`. Any hop whose failure event is "two distinct inputs collide under the oracle" degrades cubically, not quadratically. In this proof the explicit collision-shaped surface is narrow, because `ADRS` separation is syntactic and the digest binding is injective by byte length. That is a genuine strength of the pinned design and worth stating: the cubic rate has almost nothing to bite on here.

**(c) Rewinding-type failure events — `q^{1/2}` per reprogramming.** For Fiat-Shamir style reductions under measure-and-reprogram, the loss is a square root of the query bound rather than a square. This does not appear inside `leanSPHINCS` itself (it is not a Fiat-Shamir signature), but it does appear one level up, in `FORS+C` grinding and multi-round `WHIR` Fiat-Shamir, which is why front 2.3 has to be treated separately from 2.1 and 2.2.

The practical consequence: a QROM certificate cannot be produced by one global substitution. It needs a per-event table, and only after that table exists does the numeric certificate mean anything.

## 4. The parameter consequence, and why tightening `q` cannot fix it

Two different quantities must be kept apart, because they are routinely conflated.

**Advantage at a fixed budget.** Pay the pinned bound at each class's own rate, `q = 2^30`:

| Model / event class | Advantage at `q = 2^30` | Bits |
|---|---|---|
| Classical ROM | `2^30 / 2^127 = 2^-97` | 97 |
| QROM, preimage (`q^2`) | `2^60 / 2^127 = 2^-67` | 67 |
| QROM, collision (`q^3`) | `2^90 / 2^127 = 2^-37` | 37 |

**Work to break.** The security level is the log of the query count that reaches constant advantage. Classically that is `2^127`. Under Grover it is `sqrt(2^127) = 2^63.5`. This is the quantity `leanVM` reports, and it agrees with its own statement: `125 / 2 = 62.5`, read down to `62`.

The two readings give the same message, and the second one is decisive. Because the attack cost is governed by the square root of the preimage space, no choice of `q` moves it:

> With `N = 16` — a 127-bit preimage — every QROM adversary reaching constant advantage needs about `2^63.5` queries. Tightening the signing budget does not raise that number, because `q` is what the adversary spends, not what it is allowed.

So the ceiling is a property of the parameter, not of the accounting:

| Pinned parameter | Preimage bits | Classical level | QROM level |
|---|---|---|---|
| `N = 16` (current) | 127 | 127 | 63.5 |
| `N = 24` | 191 | 191 | 95.5 |
| `N = 32` | 255 | 255 | 127.5 |

Reaching 128-bit QROM requires a preimage of at least 256 bits, i.e. `N >= 32` — and at `N = 32` the figure is `127.5`, which rounds to 128 but is strictly short of it. A strict 128-bit QROM claim needs `N >= 33`. The commonly cited `N = 24` intermediate does not suffice: it lands at 95.5 bits, below both 128 and the classical figure it replaces.

This is not a defect in the pinned proof, and the note should not be read as claiming one. FIPS 205 level 1 is a classical statement, and `EthLib` proves exactly the classical statement it sets out to prove. The finding is narrower and more useful: **any blueprint that advertises the Ethereum post-quantum migration as delivering 128-bit security must state which oracle model it means, because the pinned parameter set delivers 128 bits classically and about 63.5 bits quantumly.** That gap is exactly the `125-bit ROM (62-bit QROM)` line in the `leanVM` README, and it is not closed anywhere in the pinned trees.

## 5. What a QROM certificate would have to contain

Concretely, and in dependency order:

1. A compressed-oracle restatement of `Seed/` programming, since the seed cache is programmed before the run (`Seed/Coupling.lean` proves the classical distribution is unchanged; that proof does not transfer).
2. A restatement of the `3 q / 2^256` slack in `Reduction/SeedElimination.lean` in terms of oracle operations on registers rather than classical queries.
3. A per-event rate table of the shape above, with each hop assigned to the preimage, collision, or rewinding class and an explicit justification.
4. A tweak-binding lemma for the `ADRS`-tweaked Keccak sponge under a compressed oracle (front 2.1), which is a different statement from `DomainSeparation.lean` even though the underlying byte layout is the same.
5. Only then the numeric certificate, re-evaluated by the existing exact-rational machinery with the substituted budgets.

Items 1, 2 and 4 are the ones with no existing partial result in the pinned trees. Item 3 is bookkeeping once the classification is agreed, and item 5 is mechanical.

## 6. Limitations

This is a source audit, not a proof. The bit figures are the standard rates for the three event classes, evaluated at the pinned parameters; they are not tight constants for `EthLib`'s specific games, and a real reduction would carry additional loss terms that could only lower them. The classification of individual hops was read from the proof's directory structure and its README's description of each subdirectory, not from a line-by-line reading of every Lean file, so a hop could be misclassified. Nothing here bears on `leanXMSS` beyond the fact that it shares `N = 16` and therefore the same square-root ceiling; `leanXMSS` has its own reduction whose hop structure was not audited. The `FORS+C` and `WHIR` rewinding class (front 2.3) is identified but not developed.
