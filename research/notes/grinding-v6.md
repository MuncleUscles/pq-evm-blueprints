# On-chain WHIR verifier grinding budget: exact minima for the deployed LeanPcs8288Verifier profiles

Original note and checker: Apache-2.0. The upstream calculator, the deployed verifier contract and its parameter profiles are attributed, not claimed as our work.

This is a diagnostic research note about the **on-chain** verifier `LeanPcs8288Verifier.sol` in `baselines/evm-leanpcs-verifier/` and its EIP-8288 batch-settlement parameter profiles. It is not a standalone WHIR-algebra claim and not a proof of any EVM refinement. It asks one bounded question about the soundness budget already published for that contract: which part of the 128-bit budget is actually consumed by the Fiat–Shamir grinding term at the deployed query counts?

## Result and scope

For the pinned soundness calculator (`soundness.mjs`, protocol commit `18e5ad97b9a5085442fc4f6fd7dc2630a5edb32d`), with each deployed profile's published query allocation held fixed:

| Deployed profile | Branch | Published `g` | Minimum `g` | Slack | Static SZ term / 2^-128 |
| --- | --- | --- | --- | --- | --- |
| `MCA_128` | MCA | 22 | 22 | 0 | 0.298727 |
| `JOHNSON_128` | Johnson | 22 | 20 | 2 | 0.595289 |
| `JOHNSON_128_RATE18` | Johnson | 22 | 22 | 0 | 0.298727 |
| `MCA_128_MU20` | MCA | 22 | impossible at any `g` | - | 1.194909 |

For the MCA profile with `queries=[36,27,22]`, `g=22` and domain offsets `[mu0+3, mu0, mu0-3]`, `mu0<=18` reaches 128 bits and `mu0>=19` does not; the sharp boundary is `mu0=18`. The `mu0=20` profile cannot be repaired by grinding: its static Schwartz–Zippel term alone is `1.194909 * 2^-128`.

Two consequences for the on-chain verifier parameter selection:

1. `JOHNSON_128`'s published queries `[56,45,37]` need only 20 grinding bits in this published model; `g=19` fails. Two grinding bits are redundant at unchanged query count, proof size and EVM workload.
2. At fixed MCA query budget, `mu0=19` already crosses the 128-bit line and `mu0=20` is unrecoverable because grinding multiplies only the query-error sum, not the static field term. This is a concrete boundary for anyone proposing a larger-parameter on-chain verifier.

These are model-conditional numerical facts about the published verifier baseline. They are not a proof of WHIR soundness, the MCA conjecture, Fiat–Shamir/QROM security, EVM bytecode refinement, or any gas measurement. No gas saving is claimed.

## Exact method

With `mu_r = mu0 - 4r`, `a_r = d_r - mu_r`, `fv = finalVars` and `T = 2^-128`:

```
S = ( sum_r (2^(4+d_r) + 2^mu_r + 8) + 2*fv ) / p^5
E_MCA(q,g,d)     = S + sum_r 2^-(a_r*q_r + g)
E_JOHNSON(q,g,d) = S + sum_r 2^-((a_r*q_r)/2 + g)
```

`E(g)=S+C*2^-g` decreases in `g`; if `S>=T` no `g` works, otherwise `g_min=ceil(log2(C/(T-S)))`. `S`, `C` and the ratio are `fractions.Fraction`. For odd exponent `e`, `2^(-e/2)=sqrt(2)/2^((e+1)/2)`; `sqrt(2)` is enclosed between rational bounds from `isqrt(2<<1024)/2^512` whose squares straddle 2. Every reported minimum is feasible under `C_hi` and infeasible under `C_lo` at one bit lower. The `mu0` sweep uses the same exact comparison and the intervals agree for 16..22.

## Reproduction

Save the block below as `check_boundaries.py` and run `py check_boundaries.py` (Python 3.12+, stdlib only). It prints both tables and asserts every boundary. This is the exact program used for the note.

```python
from fractions import Fraction as F
from math import isqrt
P = 2130706433
T = F(1, 2**128)
PREC = 512
ROOT = isqrt(2 << (2 * PREC))
SQRT_LO = F(ROOT, 2**PREC)
SQRT_HI = F(ROOT + 1, 2**PREC)
assert SQRT_LO**2 < 2 < SQRT_HI**2

def pow_neg_half(e2):
    if e2 % 2 == 0:
        v = F(1, 2**(e2 // 2))
        return v, v
    scale = F(1, 2**((e2 + 1) // 2))
    return SQRT_LO * scale, SQRT_HI * scale

def static_error(domains, mu0, fv):
    num = 2 * fv
    for r, d in enumerate(domains):
        num += 2**(4 + d) + 2**(mu0 - 4*r) + 8
    return F(num, P**5)

def coeff(queries, domains, mu0, branch):
    lo = hi = F(0)
    for r, (q, d) in enumerate(zip(queries, domains)):
        mu_r = mu0 - 4*r
        a = d - mu_r
        e2 = 2*a*q if branch == 'MCA' else a*q
        l, h = pow_neg_half(e2)
        lo += l
        hi += h
    return lo, hi

def ceil_log2(x):
    k = 0
    while 2**k * x.denominator < x.numerator:
        k += 1
    return k

def g_min(p, branch):
    S = static_error(p['domains'], p['mu0'], p['finalVars'])
    if S >= T:
        return None
    lo, hi = coeff(p['queries'], p['domains'], p['mu0'], branch)
    g = ceil_log2(hi / (T - S))
    assert S + lo / 2**(g-1) > T
    assert S + hi / 2**g <= T
    return g

PROFILES = {
 'MCA_128': dict(mu0=18, domains=[21,18,15], queries=[36,27,22], finalVars=6),
 'JOHNSON_128': dict(mu0=18, domains=[22,19,16], queries=[56,45,37], finalVars=6),
 'JOHNSON_128_RATE18': dict(mu0=18, domains=[21,18,15], queries=[72,54,44], finalVars=6),
 'MCA_128_MU20': dict(mu0=20, domains=[23,20,17], queries=[36,27,22], finalVars=8),
}
for name, p in PROFILES.items():
    b = 'MCA' if name.startswith('MCA') else 'Johnson'
    g = g_min(p, b)
    S = static_error(p['domains'], p['mu0'], p['finalVars'])
    print(name, b, 'g_min=', g, 'S/T=', float(S/T))

for mu0 in range(16, 23):
    ds, fv = [mu0+3, mu0, mu0-3], mu0-12
    S = static_error(ds, mu0, fv)
    lo, hi = coeff([36,27,22], ds, mu0, 'MCA')
    ok = S + hi/2**22 <= T
    assert ok == (S + lo/2**22 <= T)
    print('mu0=', mu0, 'meets128=', ok, 'err/T=', float((S + hi/2**22)/T))
```

Pinned upstream JavaScript cross-check (beside unchanged `soundness.mjs` and `koalabear5.mjs`):

```javascript
import assert from 'node:assert/strict';
import { PROFILES, evaluateWhirSoundness } from './soundness.mjs';
const expected = { MCA_128: ['meetsMca128', 22, 21], JOHNSON_128: ['meetsJohnson128', 20, 19],
  JOHNSON_128_RATE18: ['meetsJohnson128', 22, 21] };
for (const [name, [key, g, bad]] of Object.entries(expected)) {
  const p = { ...PROFILES[name], powBits: g };
  assert.equal(evaluateWhirSoundness(p)[key], true);
  assert.equal(evaluateWhirSoundness({ ...p, powBits: bad })[key], false);
}
assert.equal(evaluateWhirSoundness({ ...PROFILES.MCA_128_MU20, powBits: 1000 }).meetsMca128, false);
console.log('PASS: pinned JS agrees with all exact certificates');
```

## Prior art and novelty

- Deployed baseline and calculator: `MuncleUscles/pq-evm-blueprints` at protocol commit `18e5ad97`, `baselines/evm-leanpcs-verifier/contracts/LeanPcs8288Verifier.sol`, `BENCHMARK-128BIT.md`, `src/soundness.mjs`. Formula, constants, contract and profiles are prior art; only the boundary certificates are ours.
- Native contribution `pr-15-...` certifies minimum query budgets for grinding 22..30 on two schedules. We fix the deployed queries and minimize grinding, then locate the `mu0` ceiling for the on-chain profile. The design consequence (redundant grinding bits, hard `mu0` boundary) is new; we do not claim its frontier.
- Native note `pr-36-...` audits gas ladders. We do not claim any gas number.
- Two earlier versions of this note were rejected: one for a round-index transcription error in the embedded checker (fixed and tested here), one for not being processed after the track's ResearchV6 migration (this submission uses the current pins). Both are disclosed here.
- Interval arithmetic, exhaustive search and union bounds are established prior art and are not claimed as new.

## Limitations

Diagnostic, nonformal note. It inherits the published calculator's conjectural MCA branch and does not validate it. The Johnson branch is only that calculator's zero-slack algebraic bound. It establishes no QROM/Fiat–Shamir implementation proof, no EVM bytecode refinement, no prover benchmark, no calldata accounting and no measured gas. Reducing grinding 22 to 20 holds only in this published model. The `mu0` sweep covers 16..22. At most one diagnostic note per account per track may be credited here; credit remains subject to independent review.
