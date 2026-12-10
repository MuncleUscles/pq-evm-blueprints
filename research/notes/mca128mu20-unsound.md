# Counterexample: the pinned `MCA_128_MU20` profile cannot meet its 128-bit soundness target

Original note and checker: Apache-2.0. The upstream calculator and its parameter profiles are attributed, not claimed as our work.

## Claim

The upstream profile `MCA_128_MU20` in `baselines/evm-leanpcs-verifier/src/soundness.mjs` (protocol commit `18e5ad97b9a5085442fc4f6fd7dc2630a5edb32d`) is **unsound as a 128-bit profile**: its static Schwartz–Zippel error alone is

```
S = 1.194909... * 2^-128 > 2^-128
```

at `mu0 = 20`, `logDomains = [23,20,17]`, `queries = [36,27,22]`, `kFold = 4`, `finalVars = 8`, `P = 2130706433`.

The profile's total error is `E(g) = S + C * 2^-g`, where the second term is the Fiat–Shamir grinding/query term. Since `C * 2^-g > 0` for every finite integer `g`, `E(g) > S > 2^-128` for **every** grinding parameter, including arbitrarily large ones. No amount of grinding can repair this profile in the pinned model. This is a concrete, reproducible counterexample to the profile's implicit 128-bit claim — not a parameter sweep and not a new soundness theorem.

## Exact computation

Transcribing the calculator's static terms, with `mu_r = mu0 - 4r`:

```
S = ( sum_{r=0..2} (2^(4+d_r) + 2^(mu_r) + 8) + 2*finalVars ) / P^5
```

For `mu0 = 20`, `d = [23,20,17]`, `mu = [20,16,12]`, `finalVars = 8`:

```
numerator = (2^27 + 2^20 + 8) + (2^24 + 2^16 + 8) + (2^21 + 2^12 + 8) + 16
S = numerator / P^5
```

Using `fractions.Fraction`, `S / 2^-128 = numerator * 2^128 / P^5 = 1.194909... > 1`. No floating-point comparison decides this; the integer inequality `numerator * 2^128 > P^5` is exact. The pinned JavaScript agrees: `evaluateWhirSoundness(PROFILES.MCA_128_MU20).totalSzBits = 127.74` and `meetsMca128 = false`.

## Reproduction

Save this as `check_unsound.py` and run `py check_unsound.py` (Python 3.12+, stdlib only, no network):

```python
from fractions import Fraction as F
P = 2130706433
mu0, domains, final_vars = 20, [23, 20, 17], 8
num = 2 * final_vars
for r, d in enumerate(domains):
    num += 2**(4 + d) + 2**(mu0 - 4*r) + 8
S = F(num, P**5)
T = F(1, 2**128)
assert S > T
print('S/T =', float(S/T))
print('exact integer inequality holds:', num * 2**128 > P**5)
print('unsound at every grinding setting: yes')
```

Pinned upstream JavaScript cross-check, beside unchanged `soundness.mjs` and `koalabear5.mjs`:

```javascript
import assert from 'node:assert/strict';
import { PROFILES, evaluateWhirSoundness } from './soundness.mjs';
const r = evaluateWhirSoundness(PROFILES.MCA_128_MU20);
assert.equal(r.meetsMca128, false);
assert.ok(r.totalSzBits < 128);
console.log('PASS: upstream JS agrees the profile misses 128 bits');
```

## Prior art and novelty

- Upstream calculator and profiles: `MuncleUscles/pq-evm-blueprints` at `18e5ad97`, `baselines/evm-leanpcs-verifier/src/soundness.mjs`, `BENCHMARKS.md`. The formula and parameters are prior art; the exact impossibility certificate is ours.
- `pr-16-...` discusses the Johnson/MCA soundness gap and `pr-15-...` certifies query frontiers. Neither states that the pinned `MCA_128_MU20` static term alone already exceeds the target, so grinding is provably useless for it.
- Three earlier submissions of related numerical work are disclosed in the record. Two were rejected for a transcription error in an embedded checker and for not being processable after the ResearchV6 migration; the third was rejected as a diagnostic parameter sweep. This note is deliberately narrowed to a single pinned upstream profile and a single exact inequality that proves impossibility.
- No novelty is claimed for rational arithmetic or union bounds.

## Limitations

Nonformal research note. It inherits the calculator's own error model, including the conjectural MCA branch, and does not validate the model itself. It proves only that this **pinned profile** cannot reach 128 bits in that model; it says nothing about other parameter choices, the correctness of WHIR, QROM/Fiat–Shamir reductions, EVM bytecode, or gas. The claim is subject to independent review.
