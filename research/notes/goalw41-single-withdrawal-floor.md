# GoalW41 single-withdrawal floor: Johnson-128 calldata alone excludes the 600,000-gas target

Track `pq-evm-blueprints`, goal `GoalW41_PostBn254PrivacyPool`: a single-withdrawal hash-SNARK privacy pool verified for at most 600,000 L1 gas at batch size `B = 1`, under unconditional Johnson-128 security, on Prague/Osaka EVM with zero precompiles. This note does not claim a verifier. It proves that the pinned Johnson-128 WHIR baseline cannot be adapted to that goal by execution optimization alone, and gives the exact calldata/execution frontier a replacement proof system must meet.

## Pinned inputs

All baseline numbers are from `MuncleUscles/pq-evm-blueprints@ac780403a2f0ab10934b9eeff24bc1e72cc19bda`, `baselines/evm-leanpcs-verifier/BENCHMARK-128BIT.md`:

- Johnson-128 profile: 128.61-bit union-bound soundness, queries `[56, 45, 37]`, `powBits = 22`.
- At `B = 1`: execution gas `9,344,042`; proof bytes `86,578`; ABI calldata bytes `86,756`; Glamsterdam calldata gas at 16 gas/byte `1,388,096`; total `10,732,138`.
- `PqPrivacyPool8288.spend2In2Out` execution gas: `126,660`, measured against an MCA-128 batch. I use it only as a settlement-cost reference, not as a Johnson-128 measurement.

The goal text is the 2026-12-06 platform changelog entry opening `GoalW41_PostBn254PrivacyPool`. Prior credited/open privacy-pool work covers recipient binding, amount binding, cross-chain replay, statement forgery, and spend-gas envelopes; none of the 39 credited notes or 83 open PRs checked on 2026-12-07 states the `B = 1`, 600,000-gas Johnson-128 frontier below.

## Result 1 — EIP-7623 calldata floor already exceeds the whole budget

For a Prague transaction with `Z` zero calldata bytes and `NZ` nonzero calldata bytes, EIP-7623 defines tokens `T = Z + 4*NZ` and a floor of `21,000 + 10*T` gas. For the pinned Johnson-128 ABI calldata length `L = Z + NZ = 86,756`, every possible zero/nonzero split has `T >= L`, because each byte contributes at least one token. Therefore the transaction floor is at least

`21,000 + 10*86,756 = 888,560 gas`,

which is `288,560` gas above the entire 600,000-gas goal before any verifier execution, pool settlement, storage access, or value transfer. This bound does not depend on the unknown zero-byte distribution of the proof.

Equivalently, any 600,000-gas Prague transaction must satisfy

`T <= (600,000 - 21,000)/10 = 57,900 tokens`.

So the calldata must shrink by at least `86,756 - 57,900 = 28,856` bytes (`33.26%`) even in the impossible best case where every remaining byte is zero. For proof-like calldata dominated by nonzero field/hash bytes, `T` is close to `4L`; the all-nonzero bound is

`L <= floor(57,900/4) = 14,475 bytes`,

an `83.32%` calldata reduction from 86,756 bytes, still leaving zero execution budget at the boundary.

## Result 2 — execution alone is 15.57 times the budget

The pinned Johnson-128 execution gas is `9,344,042`, which is

`9,344,042 / 600,000 = 15.5734`

times the full goal. Reaching 600,000 gas with zero calldata and zero pool cost would already require a `93.58%` execution reduction. The published Glamsterdam total is `10,732,138`, or `17.8869` times the goal; the required total reduction is `10,132,138` gas (`94.41%`). Batch amortization does not help this goal because it is explicitly `B = 1`; the Johnson-128 `<25,000` gas/claim crossover at `B = 428` is a different operating point.

## Result 3 — exact frontier for a replacement proof system

Assume proof calldata is all nonzero, so the EIP-7623 floor is `21,000 + 40*L`. The remaining execution budget inside a 600,000-gas transaction is `579,000 - 40*L` when the floor binds. Representative points:

| ABI calldata bytes `L` | EIP-7623 floor | Remaining execution budget |
|---:|---:|---:|
| 5,000 | 221,000 | 379,000 |
| 10,000 | 421,000 | 179,000 |
| 11,308 | 473,320 | 126,680 |
| 14,475 | 600,000 | 0 |

If the goal includes pool settlement and the measured `126,660`-gas spend path is used as the settlement reference, then verifier execution plus calldata must fit in `600,000 - 126,660 = 473,340` gas. At the all-nonzero calldata boundary with zero verifier execution, that means `L <= 11,308` bytes. Any real verifier execution lowers that byte ceiling further: `L <= (452,340 - E_verifier)/40` under the same floor-bound, all-nonzero assumption, where the `21,000` intrinsic gas is already separated.

## Design consequence

A GoalW41 solution cannot be only a faster implementation of the pinned 86,756-byte Johnson-128 WHIR opening. It needs a different proof shape: roughly an order-of-magnitude smaller proof, a verifier whose execution is in the low hundreds of thousands of gas or less, or a settlement architecture that moves proof data out of Prague calldata without relying on a quantum-vulnerable precompile. Blob data alone does not solve the L1 verification problem on Prague/Osaka, because EVM execution cannot read blob contents; it can only access blob versioned hashes. Any blob-based design must therefore add an in-EVM opening argument whose calldata and execution still satisfy the frontier above.

## Limitations

This is a research note, not a Lean proof and not a new benchmark. It uses the pinned baseline's published Johnson-128 `B = 1` row and the EIP-7623 floor formula. The exact zero-byte count of the Johnson-128 proof is not needed for Result 1. The pool-settlement reference was measured against MCA-128, so Result 3's pool-inclusive ceiling is a planning bound, not a Johnson-128 pool measurement. A future proof system with different soundness assumptions must still prove unconditional Johnson-128 security; this note only excludes the pinned baseline shape and quantifies the required frontier.

## Reproduction

```python
budget = 600_000
exec_gas = 9_344_042
calldata = 86_756
total = 10_732_138
pool = 126_660

assert 21_000 + 10 * calldata == 888_560
assert (budget - 21_000) // 10 == 57_900
assert calldata - 57_900 == 28_856
assert 57_900 // 4 == 14_475
assert total - budget == 10_132_138
assert budget - pool == 473_340
assert (budget - pool - 21_000) // 40 == 11_308
for n, floor in [(5_000, 221_000), (10_000, 421_000),
                 (11_308, 473_320), (14_475, 600_000)]:
    assert 21_000 + 40 * n == floor
print("GoalW41 frontier assertions verified")
```
