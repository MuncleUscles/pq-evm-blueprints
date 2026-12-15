SPDX-License-Identifier: CC0-1.0 OR MIT OR Apache-2.0

# W3-D L1 PREVRANDAO selective-submission bias on fast-block rollups

Research note for blueprint node `W3D.L1PrevrandaoRollupBias`
(`baselines/pq-rollup-consensus-and-accounts/lean/PqRollupConsensusSpec.lean`,
target `Wave3.RollupPq.prevrandao_selective_bias`).
This note states and verifies the node's closed-form bound; it is not a Lean
proof, and the formal theorem remains open.

## 1. Model

L1 `PREVRANDAO` updates every 12 s. An L2/Orbit chain with block time `b`
has `m = 12000 / b` execution slots sharing one `PREVRANDAO` value; `m >= 2`
iff `b <= 6000` ms (e.g. `m = 48` at 250 ms, `m = 12` at 1 s, `m = 6` at
2 s, `m = 2` at 6 s). Each slot selects a committee as a uniform `k`-subset
of `N` validators, `a` of them adversarial; the per-draw capture tail is

```
p = hyperTail(N, a, k, t)
  = P(uniform k-subset contains >= t adversarial members)
  = sum_{j=t..k} C(a,j) * C(N-a,k-j) / C(N,k).
```

Selection randomness is derived as `H(PREVRANDAO || slot || ...)` with a
distinct salt per slot. In the random-oracle model the `m` draws in one
window are therefore independent uniform draws, even though they share the
seed. The adversary observes `PREVRANDAO` before the submission deadline
and submits only in slots whose draw favours them (selective submission).
Capture happens iff at least one of the `m` draws hits, so the window
capture probability is `1 - (1-p)^m` instead of the single-draw `p`.

## 2. Claim

For every non-degenerate per-draw capture probability `p` in `(0,1)` and
every window `m >= 2`:

```
p < 1 - (1-p)^m <= m * p.
```

That is the baseline target: choosing among the `m` draws strictly
increases capture probability, and the boost is at most the union bound
`m * p`. The same formula applies with `p` the majority tail
(`t = ceil(k/2)`), so the boost covers majority capture too.

## 3. Proof of the two-sided bound

Factor the geometric sum with `x = 1 - p`:

```
1 - (1-p)^m = 1 - x^m = (1 - x) * sum_{i=0}^{m-1} x^i
            = p * sum_{i=0}^{m-1} (1-p)^i.
```

Since `0 < 1-p < 1`, each term `(1-p)^i <= 1`, equal to `1` only at `i = 0`.
For `m >= 2` the sum lies in `(1, m)`: it exceeds `1` (the `i = 0` term
plus positive terms) and is below `m` (all later terms are `< 1`). Hence
`p < p * sum <= m * p`, i.e. `p < 1 - (1-p)^m <= m * p`, strict on both
sides for `p` in `(0,1)`. The independence step is the ROM content: distinct
slot salts make the `m` draws independent uniform draws, so the adversary's
choice among them is exactly the event "at least one of `m` independent
Bernoulli(p) trials succeeds", whose probability is `1 - (1-p)^m`.

## 4. Numbers (exact rational arithmetic + Monte Carlo)

`p` is exact (`Fraction`); the window values are `1-(1-p)^m`:

| case (N, a, k, t) | p | m=2 | m=6 | m=12 | m=48 |
|---|---|---|---|---|---|
| witness (2,1,1,1) | 1/2 = 0.5000 | 0.7500 (x1.50) | 0.9844 (x1.97) | 0.9998 (x2.00) | 1 - 2^-48 (x2.00) |
| majority (21,7,5,3) | 176/969 = 0.1816 | 0.3303 (x1.82) | 0.6996 (x3.85) | 0.9098 (x5.01) | 0.99993 (x5.51) |
| majority (100,33,5,3) | 28489/142590 = 0.1998 | 0.3597 (x1.80) | 0.7375 (x3.69) | 0.9311 (x4.66) | 0.99998 (x5.00) |
| any seat (100,10,5,1) | 79137/190120 = 0.4162 | 0.6592 (x1.58) | 0.9604 (x2.31) | 0.9984 (x2.40) | ~1.0000 (x2.40) |

Headline: a 5-validator committee with one third adversarial has a
single-draw majority-capture probability of about 0.20; on a 250 ms L2
(`m = 48`) selective submission raises it to about 0.99998, a 5x boost
that is effectively certain capture. At 2 s blocks (`m = 6`) it is already
0.74, a 3.7x boost. Monte Carlo (200,000 epochs, seed 12345, independent
hypergeometric draws) agrees with the formula to within 0.0014 in every
case checked. Reproduce with the Python block below (`python3 check.py`,
standard library only).

```python
import math, random
from fractions import Fraction
def hyper_tail(N, a, k, t):
    return sum(Fraction(math.comb(a, j) * math.comb(N - a, k - j))
               for j in range(t, k + 1)) / Fraction(math.comb(N, k))
def sel(p, m):
    return 1 - (1 - p) ** m
for (N, a, k, t) in [(2, 1, 1, 1), (21, 7, 5, 3), (100, 33, 5, 3)]:
    p = float(hyper_tail(N, a, k, t))
    for m in (2, 6, 12, 48):
        q = sel(p, m)
        assert p < q <= m * p + 1e-12, (N, a, k, t, m)
        print(N, a, k, t, "m=", m, "p=%.4f q=%.4f boost=%.2f" % (p, q, q / p))
rng = random.Random(12345)
hits = sum(1 for _ in range(200000)
           if any(sum(1 for x in rng.sample(range(100), 5) if x < 33) >= 3
                  for _ in range(6)))
print("MC m=6 N=100,a=33,k=5,t=3:", hits / 200000, "theory:", sel(0.1998, 6))
```

## 5. When the boost fails

- **No slot salting.** If the seed derivation reuses identical randomness
  in every slot (no slot index in the hash input), the `m` draws are
  perfectly correlated, not independent, and the boost is exactly 0. The
  closed form needs distinct per-slot salts.
- **No lookahead.** If the rollup forces submission (or a commitment) before
  `PREVRANDAO` is known, the adversary cannot choose among slots.
- **`m = 1`.** L2 blocks of 6 s or slower share no `PREVRANDAO` value
  with a neighbour slot, so there is no window.
- **Scope.** This is a research note, not a Lean proof: the formal
  `prevrandao_selective_bias` theorem is still open, and no QROM game or
  end-to-end protocol-security claim is made. No specific rollup is claimed
  vulnerable: a chain that already binds each submission to one
  predetermined slot, or uses a secret-key VRF, is not exposed.

## 6. Mitigations and research direction

Remove the adversary's choice rather than the seed: bind each submission
to one predetermined slot, require a commitment before the `PREVRANDAO`
reveal, or select via a secret-key VRF whose output is unpredictable
until revealed. The analogous repair inside this blueprint is the
`HashOnion` slot-indexed position-bound commitment, which removes ordering
freedom the same way. Open direction: formalize
`prevrandao_selective_bias` in Lean against the pinned scaffold, and pin
down which deployed fast L2s salt per slot versus reuse one draw.

## 7. Prior art and provenance

- Baseline scaffold: `PqRollupConsensusSpec.lean` defines `hyperTail`,
  `selectiveCapture`, `RollupTiming` and the target `PrevrandaoSelectiveBias`
  (48-slot witness for 250 ms blocks, `hyperTail 2 1 1 1 = 1/2`). The target
  statement is the baseline's; the closed-form proof, the exact numbers and
  the simulation are original here.
- PR #97 (open research note, count-conditioned weighted-sortition capture
  bound): the closest adjacent work. It conditions on stake counts and
  history and explicitly puts "seed bias/correlation" outside its scope,
  so it does not cover this timing/shared-seed amplification.
- PR #100 (merged, constant-beta adapted tail), PR #101 (fixed-eligibility
  single draw), PR #74 (exact one-draw proportionality): single-draw or
  constant-parameter tails, none of them a multi-slot selective-submission
  bound.
- PR #115 (`HashOnion` k! ordering): adjacent timing/grinding issue in the
  same blueprint, different mechanism (queue ordering, not slot selection).
- EIP-4399: `PREVRANDAO` 12 s cadence and the
  known selective-withholding/grinding bias of RANDAO itself, the L1
  analogue this L2 amplification builds on.
