# Exact grinding minima and the mu0 boundary of the pinned WHIR soundness calculator

Original note and checker: Apache-2.0. The upstream calculator, its parameter profiles and all parameter-sweep literature are attributed, not claimed as our work.

This is a corrected resubmission of the same bounded question. The earlier version (PR #295) had a transcription error in the embedded checker: it computed `a = d - mu0` instead of `a = d - (mu0 - 4r)`, so the published Python block could not certify its own table. The block below is the tested program; its round-corrected `coeff` function is the substantive correction. No other result is changed.

## Result and scope

For the calculator in `baselines/evm-leanpcs-verifier/src/soundness.mjs` at commit `20d4440eff75def39d638b2137382fc80233df3e` (`koalabear5.mjs`, `P = 2130706433`), holding each profile's published query allocation fixed:

| Pinned profile | Branch | Published `g` | Minimum `g` | Slack | Static SZ term / 2^-128 |
| --- | --- | --- | --- | --- | --- |
| `MCA_128` | MCA | 22 | 22 | 0 | 0.298727 |
| `JOHNSON_128` | Johnson | 22 | 20 | 2 | 0.595289 |
| `JOHNSON_128_RATE18` | Johnson | 22 | 22 | 0 | 0.298727 |
| `MCA_128_MU20` | MCA | 22 | impossible at any `g` | - | 1.194909 |

On the MCA branch with `queries = [36,27,22]`, `g = 22` and domain offsets `[mu0+3, mu0, mu0-3]`, `mu0 <= 18` meets 128 bits and `mu0 >= 19` does not; the sharp boundary is `mu0 = 18` (`finalVars = 6`). The pinned `MCA_128_MU20` profile cannot be repaired by more grinding: its static Schwartz–Zippel term alone is `1.194909 * 2^-128`.

These are model-conditional numerical facts about the published calculator. They are not a proof of WHIR soundness, the MCA conjecture, Fiat–Shamir/QROM security, or any EVM gas figure. No gas saving is claimed.

## Why this is useful, beyond reversing a search

The `W3B.FiatShamirGrinding` node in `leanpcs-8288-privacy.blueprint.json` is still `ready`. Two consequences are directly usable when selecting parameters for it and for the gas ladder:

1. **Redundant grinding budget.** `JOHNSON_128` publishes 22 grinding bits with queries `[56,45,37]`. The exact certificate shows those same queries are already sufficient at `g = 20`; `g = 19` is insufficient. Two grinding bits are therefore redundant under this calculator at unchanged query count and unchanged static terms. This narrows the grinding search space for that node without changing the proof size or the EVM verifier workload. We do **not** claim that reducing grinding is safe in a full Fiat–Shamir/QROM reduction; the statement is conditional on the pinned model.
2. **A hard `mu0` ceiling.** At the published MCA query budget, increasing `mu0` from 18 to 19 crosses 128 bits, and at `mu0 = 20` the static term alone exceeds the target. Grinding cannot compensate because it multiplies only the query-error sum, not the static Schwartz–Zippel sum. This explains why the pinned `MCA_128` sits at `mu0 = 18` and gives a concrete, checkable boundary for anyone proposing a larger `mu0` profile.

Native record `pr-15-...` minimizes *queries* at fixed grinding on two schedules. We fix the published queries instead and minimize *grinding*, then sweep `mu0`; the axes, the target table and the design consequence are different. We do not reuse or restate its frontier.

## Exact method

With `mu_r = mu0 - 4r`, `a_r = d_r - mu_r` and `fv = finalVars`:

```
S = ( sum_r (2^(4+d_r) + 2^(mu_r) + 8) + 2*fv ) / p^5
E_MCA(q,g,d)     = S + sum_r 2^-(a_r*q_r + g)
E_JOHNSON(q,g,d) = S + sum_r 2^-((a_r*q_r)/2 + g)        (johnsonSlack = 0)
T = 2^-128
```

`mu_r` depends on the round index; using `mu0` for every round would give `a = [3,0,-3]` for `MCA_128` and is precisely the error in the earlier submission. Here `a = [3,4,5]`, matching `soundness.mjs`.

`E(g) = S + C * 2^-g` is decreasing in `g`. If `S >= T`, no `g` works. Otherwise `E(g) <= T` iff `2^g >= C / (T - S)`, hence `g_min = ceil(log2(C / (T - S)))`. `S`, `C` and the ratio are `fractions.Fraction`. For an odd exponent `e`, `2^(-e/2) = sqrt(2) / 2^((e+1)/2)`; we enclose `sqrt(2)` between `sqrt_lo` and `sqrt_hi` from `isqrt(2 << 1024)` divided by `2^512`, whose squares strictly straddle 2. Every `g_min` is feasible under `C_hi` and infeasible under `C_lo` at `g_min - 1`, so no floating-point comparison decides an answer. The `mu0` sweep uses the same exact comparison and the intervals agree on every value 16..22.

## Reproduction

Save the Python block below as `check_boundaries.py` and run `py check_boundaries.py` (or `python3 check_boundaries.py`) with Python 3.12+, stdlib only, no network. It prints the two tables and asserts every boundary. It is the exact program used to produce this note.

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
    # exact interval for 2**(-e2/2); e2 >= 0 integer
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

The pinned upstream JavaScript agrees. Save this beside the unchanged `soundness.mjs` and `koalabear5.mjs` from the config checkout and run `node compare_boundaries.mjs`:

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

- Pinned calculator and profiles: `MuncleUscles/pq-evm-blueprints` at `20d4440`, `baselines/evm-leanpcs-verifier/src/soundness.mjs` and `BENCHMARKS.md`. Formula, constants and profiles are prior art; only the certificates are new.
- Native contribution `pr-15-55b69add791c-07bdeb9aedb7` computes minimum query budgets for grinding 22..30 on two fixed domain schedules. We fix the published queries, minimize grinding, and locate the `mu0` ceiling. The complementarity is deliberate: its frontier tells a designer how many queries to buy; ours tells them which grinding bits and which `mu0` are admissible once the queries are fixed.
- Native contribution `pr-16-08a70077ac6d-d7d9b625d7e4` discusses the Johnson/MCA gap; we do not restate its security critique.
- The earlier rejected submission of this note is disclosed above. Its only defect was the missing round correction in the embedded program; correcting it does not change the reported numbers.
- Parameter optimization, union bounds, exhaustive enumeration and interval arithmetic are established prior art and are not claimed as new.

## Limitations

Nonformal, model-conditional research note. It inherits the calculator's conjectural MCA branch and does not validate it. The Johnson branch is only the calculator's zero-slack algebraic bound, not an independently checked WHIR reduction. No QROM/Fiat–Shamir implementation proof, prover benchmark, calldata accounting, measured EVM gas or six-kernel Lean verification is established. `M1_TOY` is excluded from the 128-bit question. The `mu0` sweep covers 16..22; larger values are monotone worse because the static term grows with `mu0`. Reducing grinding from 22 to 20 is a statement inside this calculator only. We inspected the track's ledger and open PRs before submitting; this bounded search does not prove global novelty. Credit remains subject to independent review.
