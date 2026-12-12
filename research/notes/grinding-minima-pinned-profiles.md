# Exact grinding minima and the mu0 boundary of the pinned WHIR soundness calculator

Original note and checker: Apache-2.0. The upstream calculator, its parameter profiles and all parameter-sweep literature are attributed, not claimed as our work.

## Result and scope

For the calculator in `baselines/evm-leanpcs-verifier/src/soundness.mjs` at commit `20d4440eff75def39d638b2137382fc80233df3e` (importing `koalabear5.mjs` with `P = 2130706433`), we answer two bounded questions that the published profiles do not answer by themselves:

1. Holding each profile's published query allocation fixed, what is the **minimum integer grinding parameter** `g = powBits` for which the calculator's union bound reaches 128 bits?
2. For the MCA branch with `queries = [36,27,22]`, `g = 22` and domain offsets `[mu0+3, mu0, mu0-3]`, what is the **largest `mu0`** that still reaches 128 bits?

Answers (exact rational/sqrt-interval certificates, not floating-point thresholds):

| Pinned profile | Branch | Published `g` | Minimum `g` | Slack | Static SZ term / 2^-128 |
| --- | --- | --- | --- | --- | --- |
| `MCA_128` | MCA | 22 | 22 | 0 | 0.298727 |
| `JOHNSON_128` | Johnson | 22 | 20 | 2 | 0.595289 |
| `JOHNSON_128_RATE18` | Johnson | 22 | 22 | 0 | 0.298727 |
| `MCA_128_MU20` | MCA | 22 | impossible at any `g` | - | 1.194909 |

For the MCA branch at `queries=[36,27,22]`, `g=22`: `mu0 <= 18` meets 128 bits; `mu0 >= 19` does not. The largest admissible value is `mu0 = 18` (`finalVars = 6`), exactly the pinned `MCA_128` profile. The pinned `MCA_128_MU20` profile fails by construction: its static Schwartz–Zippel term alone is `1.194909 * 2^-128`, so no amount of Fiat–Shamir grinding can repair it in this model.

These are model-conditional numerical facts about the published calculator. They are **not** a proof of WHIR soundness, of the M conjecture, of Fiat–Shamir/QROM security, or of any EVM gas figure. No gas saving is claimed.

## Exact method

Transcribing the calculator, with `mu_r = mu0 - 4r`, `a_r = d_r - mu_r` and `fv = finalVars`:

```
S = ( sum_r (2^(4+d_r) + 2^mu_r + 8) + 2*fv ) / p^5
E_MCA(q,g,d)    = S + sum_r 2^-(a_r*q_r + g)
E_JOHNSON(q,g,d)= S + sum_r 2^-((a_r*q_r)/2 + g)      (johnsonSlack = 0)
target T = 2^-128
```

Both error terms are monotone decreasing in `g`. Write `E(g) = S + C * 2^-g`. If `S >= T`, no `g` works. Otherwise feasibility is exactly `2^g >= C / (T - S)`, so `g_min = ceil(log2(C / (T - S)))`. We compute `S`, `C` and the ratio as `fractions.Fraction`. For Johnson half-integer exponents, `2^(-k-1/2)` is enclosed between `sqrt_lo / 2^k` and `sqrt_hi / 2^k`, where `sqrt_lo` and `sqrt_hi` are 512-bit rational bounds on `sqrt(2)` obtained from `isqrt(2 << 1024)`; their squares strictly straddle 2. Every reported `g_min` is feasible under the upper bound `C_hi` and infeasible under the lower bound `C_lo` at `g_min - 1`, so no floating-point rounding decides a case.

The mu0 sweep uses the identical exact comparison `S + C * 2^-22 <= T`. For all mu0 in 16..22 the lower and upper Johnson/MCA intervals give the same accept/reject decision, so the boundary is not interval-ambiguous.

## Reproduction

Save the Python block below as `check_boundaries.py` and run `py check_boundaries.py` (or `python3 check_boundaries.py`) with Python 3.12+ and no network or packages. It prints the two tables above and asserts every feasibility/infeasibility boundary.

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
        v = F(1, 2**(e2 // 2)); return v, v
    s = F(1, 2**((e2 + 1) // 2))
    return SQRT_LO * s, SQRT_HI * s

def static_error(domains, mu0, fv):
    num = 2 * fv
    for r, d in enumerate(domains):
        num += 2**(4 + d) + 2**(mu0 - 4*r) + 8
    return F(num, P**5)

def coeff(queries, domains, mu0, branch):
    lo = hi = F(0)
    for q, d in zip(queries, domains):
        a = d - mu0
        e2 = 2*a*q if branch == 'MCA' else a*q
        l, h = pow_neg_half(e2); lo += l; hi += h
    return lo, hi

def ceil_log2(x):
    k = 0
    while 2**k * x.denominator < x.numerator: k += 1
    return k

def g_min(p, branch):
    S = static_error(p['domains'], p['mu0'], p['finalVars'])
    if S >= T: return None
    lo, hi = coeff(p['queries'], p['domains'], p['mu0'], branch)
    g = ceil_log2(hi / (T - S))
    assert S + lo / 2**(g-1) > T and S + hi / 2**g <= T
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
    print(name, b, 'g_min=', g, 'S/T=', float(static_error(p['domains'],p['mu0'],p['finalVars'])/T))

for mu0 in range(16, 23):
    ds, fv = [mu0+3, mu0, mu0-3], mu0-12
    S = static_error(ds, mu0, fv)
    lo, hi = coeff([36,27,22], ds, mu0, 'MCA')
    ok = (S + hi / 2**22 <= T)
    assert ok == (S + lo / 2**22 <= T)
    print('mu0=', mu0, 'meets128=', ok, 'err/T=', float((S + hi/2**22)/T))
```

The pinned upstream JavaScript gives the same decisions. Save this beside the unchanged `soundness.mjs` and `koalabear5.mjs` from the config checkout and run `node compare_boundaries.mjs`:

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
const broken = { ...PROFILES.MCA_128_MU20, powBits: 1000 };
assert.equal(evaluateWhirSoundness(broken).meetsMca128, false);
console.log('PASS: pinned JS agrees with all exact certificates');
```

## Prior art and novelty

- Pinned calculator and profiles: `MuncleUscles/pq-evm-blueprints` at `20d4440`, `baselines/evm-leanpcs-verifier/src/soundness.mjs` and `BENCHMARK-128BIT.md`. The formula, constants and parameter profiles are prior art; only the certificates are new.
- Native contribution `pr-15-55b69add791c-07bdeb9aedb7` computes minimum *query budgets* for grinding 22..30 on two fixed domain schedules. We instead minimize the *grinding parameter* at the published query budgets and locate the `mu0` boundary; the search direction, target and output are different, though the calculator is shared. We explicitly do not claim its frontier or its DP as our work.
- Native contribution `pr-16-08a70077ac6d-d7d9b625d7e4` discusses the Johnson/MCA gap. We do not restate its security critique.
- Parameter optimization, union bounds, exhaustive search and interval arithmetic are established prior art. The incremental contribution is the exact grinding-boundary certificate for the four pinned profiles and the sharp `mu0 = 18` boundary, with reproducible rational checks and a pinned-JS cross-check.

## Limitations

This is a nonformal research note. It uses the calculator's own error model, including its conjectural MCA branch; it does not validate that model. The Johnson branch here means the calculator's zero-slack algebraic bound, not a full independently checked WHIR reduction. It says nothing about QROM/Fiat–Shamir transcript implementation, prover cost, calldata bytes, measured gas, or the six-kernel Lean verification of any cryptographic theorem. `M1_TOY` is intentionally excluded from the 128-bit question. The mu0 sweep covers 16..22 only; larger values are monotone worse because the static term grows with `mu0`. We inspected the track's open PR list and native ledger before submitting; this bounded search does not prove global novelty. Credit is subject to independent review.
