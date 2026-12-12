# Research note: leanXMSS (4, 58, 106) QROM EUF-CMA certifies 43.4 bits at (2^40, 2^32) — and never 128 bits under the credited accounting

Date: 2026-12-12. Track: `pq-evm-blueprints`, blueprint node
`W3C.LeanXmss458106QromEufCma` (pending, `claim: null`). Status:
research note (written argument, not a compiled Lean proof). Every
number below is recomputed from the pinned sources by the script in
§8 (Python 3.12, standard library, exact integer arithmetic).

## Claim

Instantiating only credited bounds — pr-112
(`W3C.ZhandryMultiTargetSearchBound`), the credited Merkle-subtree
extractor, and the credited target-sum-106 grinding record — at
EthLib's pinned leanXMSS parameters (`w = 4, v = 58, T = 106`,
lifetime `2^32`, pin `212d502f`), the QROM EUF-CMA composition
certifies **43.4 bits** at `(q_H, q_S) = (2^40, 2^32)`, bottlenecked
by the Merkle leg (`2^-44`), then WOTS+C (`2^-45`). It never
certifies 128 bits at any query cap: the quantum legs alone are at
best `2^-123.42` (at `q_H = 1`), and the classical signing term caps
the lifetime at 63 bits. The binding fact is the 128-bit digest
width (`DIGEST_LEN = 16`): every quantum recording leg carries
`8q_H^2 / 2^128`, so the certificate loses two bits per doubling of
`q_H` from a 125-bit ceiling.

## 2. The composition

The adversary makes `q_H` quantum random-oracle queries and `q_S`
signing queries (one leaf each, no reuse — the node's budget and
EthLib's `Valid`). A forgery must break WOTS+C at some leaf, or
break the Merkle authentication, or guess a seed. The advantage is
at most the sum of the legs below.

**Leg 1 — WOTS+C chain inversion: `8 q_H^2 / 2^128`.** Two distinct
digit vectors with the same target sum differ in both directions, so
a same-leaf forgery yields a strict-prior preimage or a forward
second preimage at one specific tweak; an unsigned-leaf forgery
needs a direct preimage of a chain endpoint. Either way the
recording event is a per-input singleton target set, and pr-112
clause (2) with `k = 1` gives `8 q_H^2 / |Y|` with `|Y| = 2^128` —
no multi-target blowup in `v` or `w`. This is the shape of open PR
#284 (unmerged); the leg here is re-derived from pr-112 plus the
one-line incomparability argument and does not depend on #284.

**Leg 2 — Merkle extraction: `16 q_H^2 / 2^128`.** The credited
extractor's joint bound is `8 q_H^2 (k_int + k_leaf) / |Y|`. Each
node position has exactly one honest value, so `k_int = k_leaf = 1`
(the record's own concrete instance: `2^-44` at `q_H = 2^40`).

**Leg 3 — seed guesses: `16 q_H^2 / 2^256`.** Two 256-bit seeds
(`S_0`, `S`), one guess each per the classical decomposition, each
bounded by pr-112 clause (2) with `k = 1`. Negligible at every cap
(`2^-172` at `q_H = 2^40`).

**Classical terms (from EthLib's proved bound, §3).** The signer's
own hash calls are charged at the classical rate of two units of
`2^-128` per call. A request makes at most `2 * 2^32` grinding
trials plus one bottom-tree build (`<= 13,434,881` calls), i.e. at
most `8,603,369,473` calls, so the signing term is `q_S * 2^-94.00`
(the Security README independently states more than `2^-95` per
request). Tree builds add at most `min(q_S, 2^16) * 2^-103.32`
(`2^-87.32` over the lifetime). The classical one-time slack is
`2^20 / 2^128 = 2^-108`. Key generation (`13,434,881` calls) is not
charged: the classical decomposition counts post-keygen calls only.

Total: `Pr[forgery] <= 24 q_H^2 / 2^128 + 16 q_H^2 / 2^256 +
q_S * 2^-94.00 + min(q_S, 2^16) * 2^-103.32 + 2^-108`.

## 3. The classical base

EthLib proves (`XmssSecurity.Bridge.realGame_security`, pin
`212d502f`) that strong unforgeability in the random-oracle model
satisfies `Pr <= q / 2^127`, where `q` counts every hash call of the
game. Its decomposition is the model's game `(2(q - K) + 2^20) /
2^128` with `K = 13,434,881` keygen calls, plus `(q - K) / 2^256`
and `(q - 1) / 2^256` for the two seed guesses. The composition
above replaces the adversary's query-dependent part of the model's
game — two units of `2^-128` per call — by the quantum recording
masses of legs 1–3 (the seed-elimination hop of the leanSPHINCS
record, applied at the XMSS parameters), and keeps the honest-call
charges classical. The secrets themselves are never a multi-target
charge: EthLib derives every chain secret through `SeedPrf`, which
the classical proof replaces as a whole, so there is no
`58 * 2^32`-position hidden-value term — the chain secrets are not
programmed oracle outputs at public positions.

## 4. Parameters and checkpoints

Pinned parameters (recomputed, §8): `DIGEST_LEN = 16`
(`|Y| = 2^128`), `V = 58`, `CHAIN_LENGTH = 4`, `DIGITS = 64`,
`TARGET_SUM = 106`, `CHAIN_HASHES = 3 * 58 - 106 = 68`,
`LAYER_HEIGHT = 16`, `LOG_LIFETIME = 32`, `SIG_SIZE = 2404`
(`4 + 2 * 1200`), public key 32 bytes. Exact codeword count
(credited record, re-derived by DP): `323504418562481994618807509487594`
(`2^108.00`); density `2^-20.005` over digests. Expected codewords
in `2^32` trials: `4083.2 > 4000`, so the grinding envelope is met —
by only 2%. At sum 107 the expectation is `3112.8 < 4000`: the
`exp(-4000)` guarantee is sharp at 106. A quantum codeword search
costs about `2^10` Grover queries (density `2^-20`), a query cost,
not a probability term — negligible at every cap in §5.

## 5. Certified bits

| `q_H` | `q_S = 1` | `q_S = 2^16` | `q_S = 2^32` | bottleneck at `2^32` |
| --- | --- | --- | --- | --- |
| `2^20` | 83.4 | 78.0 | 62.0 | signing term |
| `2^30` | 63.4 | 63.4 | 61.5 | signing term |
| `2^40` | 43.4 | 43.4 | 43.4 | Merkle leg |
| `2^50` | 23.4 | 23.4 | 23.4 | Merkle leg |
| `2^62` | −0.6 | −0.6 | −0.6 | none (vacuous) |

Thresholds: the quantum legs stay under `2^-64` only up to `q_H =
2^29.71`; they meet the lifetime signing term (`2^-62`) at `q_H =
2^30.71`. Best achievable over `q_H >= 1, q_S >= 1` is 94.0 bits
(at `q_H = 1, q_S = 1`, bottleneck: signing term). Even with no
signatures (`q_S = 0`) the certificate caps at 108.0 bits, set by
the classical one-time slack; the quantum legs alone would allow
123.4 bits there. No `(q_H, q_S)` certifies 128 bits.

## 6. What is new here, and what it is not

The credited records give the pieces only: pr-112 the generic
recording bounds, the Merkle extractor the joint bound, the
target-sum record the grinding sub-step, the leanSPHINCS record the
hidden-value method for a different scheme. None composes them at
the leanXMSS parameters, computes the certified bits at stated
query caps, or identifies the bottleneck legs. The eip8288 batch
note states explicitly that "no claim is made about leanXMSS"; this
note supplies the per-key claim that note's composition reduces to.
It is not a formal Lean proof, not a new parameter record, and not
a re-proof of any bound.

It is also not the closed 62-bit QROM-floor material: no Theorem
7.22, no `d >= 930`, no sponge floor is used or mentioned as a
result. This note is a `>= 128`-bit composition audit at
`(4, 58, 106)`; the floor question belongs to a different track and
a different, already-credited note.

## 7. Limitations

Research note, not a compiled Lean proof. The composition inherits
the gap of its credited parts: pr-112 bounds database mass, not yet
the adversary's output probability (its limitations name the
compressed-to-standard indistinguishability and the
record-and-re-run steps as open), so the total here is a recording
bound composed in the leanSPHINCS record's seed-elimination shape,
not a machine-checked EUF-CMA theorem. The signing term uses the
classical proof's uniform per-call charging; a finer analysis of
the grinding trials could raise the lifetime cap above 63 bits.
The one-time slack `2^20 / 2^128` is carried over from the
classical decomposition conservatively. The WOTS+C leg is derived
here from pr-112, not imported from open PRs #284/#172/#156; if
their formalisation lands first, it corroborates rather than
replaces this leg. Only the stated `(q_H, q_S)` grid is certified;
no claim is made outside it.

## 8. Reproduction

Run `verification.py` beside this note (Python 3.12, standard
library). It recomputes the parameter identities, the exact
codeword counts for sums 106 and 107 by DP, the grinding envelope
and its sharpness, the three quantum legs, the classical signing
term, the certified-bits table and the thresholds — 20 checks, all
passing.
