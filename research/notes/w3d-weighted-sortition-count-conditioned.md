# W3-D weighted sortition: count-conditioned committee capture bound

Status: original research candidate; exact Python checks pass. This is not a Lean proof, six-kernel preflight, PNP credit, accepted contribution, or GLP.

## Result

The merged `W3D.WeightedRejectionSortitionExact` theorem in PR #74 establishes the exact conditional law of each accepted draw and a per-draw adversarial probability bound. Its own limitations explicitly leave the step from those history-dependent per-draw bounds to a committee capture tail open.

This candidate gives a state-conditioned Bellman upper envelope for that missing step. Let the initial adversarial stake be `A`, honest stake `H`, and the maximum stake of any positive-stake honest validator be `h`. After `i` selections, suppose `c` selected validators were adversarial. Each selected adversarial validator had integer stake at least one, so remaining adversarial stake is at most `A-c`. At most `(i-c)h` honest stake has been removed, so remaining honest stake is at least `max(0, H-(i-c)h)`. Therefore the next adversarial selection probability is at most

`β(i,c) = (A-c) / ((A-c) + max(0, H-(i-c)h))`,

with `β=0` when `A-c≤0`.

For `k` draws and capture threshold `t`, set `U_k(c)=1` when `c≥t`, and `0` otherwise. Backwards, define

`U_i(c) = max(U_{i+1}(c), (1-β(i,c))U_{i+1}(c) + β(i,c)U_{i+1}(c+1))`.

At a history with conditional adversarial probability `p≤β(i,c)`, the next-step continuation value is affine in `p`; its maximum over `[0,β]` is attained at an endpoint. Induction over remaining draws therefore bounds the capture probability for any adapted process satisfying this conditional bound, including the weighted-without-replacement process of the scaffold. The checker also compares this sharper envelope with the looser Poisson-binomial tail obtained from the stage-only bound `b_i=A/(A+max(0,H-i h))`.

Example: five unit-stake validators, four adversarial, sample four without replacement, threshold four. Exact capture probability is `1/5`; the count-conditioned bound is also `1/5`, while the stage-only Poisson-binomial bound is `4/5`.

## Model assumptions and limits

- Stakes are positive integers for active validators; zero-stake validators are irrelevant to stake-proportional sampling and should be removed before applying the result.
- The sampling process follows the scaffold's accepted rejection-sampling law. The bound concerns a committee sampled without replacement. It makes no claim about biased/correlated seed derivation, proposer choice, censorship, or an end-to-end PREVRANDAO/QROM security game.
- `h` is a supplied maximum honest validator stake. The result does not infer it from a deployed protocol configuration.
- The recurrence is a proof plan and an executable exact-rational model, not a formal proof. No probability reduction is claimed as six-kernel verified.
- This does not repeat the geometric expected-trials calculation (standard and not credit-worthy on its own), WHIR lookup work, PR #80, or test-only PR #88.

## Pinned source and prior art

- Upstream repository: [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints).
- Research base at the initial scope scan: `f4430e0e9b04c587bdf021624d6233a9931abbfe` (base SHA in open PRs #91, #92, and #85). Draft PR #96 was opened later against the then-current `research` base `4cd05dd9aead3cd6c27c35b22e26bbdc0a0a2253`.
- Baseline semantics: `baselines/pq-rollup-consensus-and-accounts/lean/PqRollupConsensusSpec.lean`, node `W3D.WeightedRejectionSortition`, source copied in PR #74 from `main@80798fa`.
- PR #74 is merged. Its body proves exact one-draw stake proportionality and the per-draw bound, and explicitly says stochastic domination from a history-dependent per-draw bound to `capture ≤ binomTail` is not proved. It also says the seed source is not modeled.
- Current open PR scan found no competing W3-D weighted-sortition theorem. Relevant current open work includes #85 (QROM commit-reveal), #91 (stateless VRF target vacuity), and #92 (EIP-8298 retirement); none states this count-conditioned capture envelope. This is a title/body scope scan, not knowledge of private or unsubmitted work.
- Current policy blob: `.open-math/open-policy.json` `23453dbe6f74b73cb133537b02b8df063fa9f5b5` (Policy v7, Lean 4.36, six independent checkers). Intake manifest blob: `.open-math/wallet-intake.json` `d5226dc92cfca0e8f5e82c5bd24d00628790375a`; chain 61999; submission intake `0xF57518B5682a029664B3156a1c137268Fd412C5c`; credit ledger `0x7529Ac80cf3e6F4E24525C6627512dEbB7bD81C4`; client pin `e48e360c59536e557e36bd38bb22077cc2b20d60`.
- All four official track `AGENTS.md` files were read in this run. Each requires checking current briefs and PRs; nonformal notes are capped at one credited note/account/track and cannot split one result. The `pq-evm-blueprints` guide requires Policy v7 for formal artifacts and hosted preflight before any claim.

## Exact local validation

The checker uses `fractions.Fraction`; it exhaustively enumerates every positive integer weight vector in `{1,2,3}^n` for `n=2..5`, every adversarial subset, every draw count `k=1..n`, and every threshold `t=1..k`. It checks every reachable conditional state bound, computes the exact weighted-without-replacement capture distribution, and verifies `exact ≤ Bellman envelope ≤ stage-only Poisson-binomial tail` in 131,004 cases.

Reproduce with Python 3.12+ and the standard library:

```sh
python3 check_committee_tail.py
```

Output on 2026-12-06:

```text
PASS: 131,004 exact committee/threshold cases; all reachable states satisfy p_actual <= beta(i,c); capture <= Bellman bound <= stage-only Poisson-binomial bound
W=(1,1,1,1,1), A={0,1,2,3}, k=t=4: exact=1/5, count-conditioned=1/5, stage-only=4/5
```

## Submission and execution status

The existing fork branch `w3d-weighted-sortition-count-conditioned-20261206` contains the two candidate files, and draft PR #96 is open against `MuncleUscles/pq-evm-blueprints:research`. No official PNP preflight, claim signature/comment, 61999 transaction, PNP credit, or GLP was completed. This environment has no authenticated `gh` CLI, no Lean or Docker, and the connected Agent 49 signer only exposes chain 61997. The connected PNP Portal task is still at zero credited runs. Current 61999 balance is not available through the existing private MCP capability.

## Reproducible checker source

The following script is the exact checker used for the reported run.

```python
#!/usr/bin/env python3
"""Exact finite-model checks for a count-conditioned committee-capture bound.

Model: weighted sampling without replacement, with integer validator stakes.
At each round an unselected validator is sampled with probability proportional
to its remaining stake. Let A and H be initial adversarial and honest stake,
and m a bound on any honest validator's stake. After i selections, c of which
were adversarial, the next adversarial probability is bounded by

  beta(i,c) = (A-c) / ((A-c) + max(0, H-(i-c)*m)),

with beta=0 when A-c <= 0. This follows because every selected adversarial
validator has integer stake at least one, while at most (i-c)*m honest stake
can have been removed. The Bellman recurrence takes the maximum over all
conditional probabilities p in [0,beta(i,c)] and bounds the probability of
reaching at least t adversarial selections by k rounds.

This script checks exact rational consequences of the model. It is not a Lean
proof, a six-checker result, a PRNG/seed-source proof, or GLP credit.
"""

from fractions import Fraction
from functools import lru_cache
from itertools import product


def beta_state(adversarial_stake: int, honest_stake: int, honest_max: int,
               round_index: int, adversarial_count: int) -> Fraction:
    """Conditional adversary-probability upper bound at state (i,c)."""
    adv_left_upper = adversarial_stake - adversarial_count
    if adv_left_upper <= 0:
        return Fraction(0)
    honest_selected = round_index - adversarial_count
    honest_left_lower = max(0, honest_stake - honest_selected * honest_max)
    return Fraction(adv_left_upper, adv_left_upper + honest_left_lower)


def conditioned_capture_bound(A: int, H: int, honest_max: int,
                              rounds: int, threshold: int) -> Fraction:
    """Bellman envelope for any adapted draw process with p(i,c) <= beta(i,c)."""

    @lru_cache(None)
    def value(i: int, c: int) -> Fraction:
        if i == rounds:
            return Fraction(int(c >= threshold))
        beta = beta_state(A, H, honest_max, i, c)
        fail_value = value(i + 1, c)  # endpoint p = 0
        success_value = value(i + 1, c + 1)
        at_beta = (1 - beta) * fail_value + beta * success_value
        # The objective is affine in p on [0,beta], so its maximum is at an endpoint.
        return max(fail_value, at_beta)

    return value(0, 0)


def poisson_binomial_tail(probabilities: list[Fraction], threshold: int) -> Fraction:
    """Independent Bernoulli tail, used as the looser stage-only comparison."""
    dp = [Fraction(1)] + [Fraction(0)] * len(probabilities)
    used = 0
    for p in probabilities:
        nxt = [Fraction(0)] * len(dp)
        for c in range(used + 1):
            nxt[c] += dp[c] * (1 - p)
            nxt[c + 1] += dp[c] * p
        dp = nxt
        used += 1
    return sum(dp[threshold:], Fraction(0))


def exact_capture_distribution(weights: tuple[int, ...], adversaries: frozenset[int],
                               rounds: int) -> list[Fraction]:
    """Exact weighted-without-replacement distribution for the adversarial count."""
    n = len(weights)

    @lru_cache(None)
    def visit(mask: int, c: int) -> tuple[Fraction, ...]:
        if mask.bit_count() == rounds:
            out = [Fraction(0)] * (rounds + 1)
            out[c] = Fraction(1)
            return tuple(out)
        left = [i for i, weight in enumerate(weights)
                if weight > 0 and not (mask >> i) & 1]
        total = sum(weights[i] for i in left)
        out = [Fraction(0)] * (rounds + 1)
        for i in left:
            p = Fraction(weights[i], total)
            child = visit(mask | (1 << i), c + int(i in adversaries))
            for j, prob in enumerate(child):
                out[j] += p * prob
        return tuple(out)

    return list(visit(0, 0))


def check_state_probability_bounds(weights: tuple[int, ...], adversaries: frozenset[int],
                                   rounds: int) -> None:
    """Check p_actual <= beta(i,c) for every reachable selected-set state."""
    n = len(weights)
    A = sum(weights[i] for i in adversaries)
    H = sum(weights[i] for i in range(n) if i not in adversaries)
    m = max((weights[i] for i in range(n) if i not in adversaries), default=0)

    def visit(mask: int, i: int, c: int) -> None:
        if i == rounds:
            return
        left = [j for j, weight in enumerate(weights)
                if weight > 0 and not (mask >> j) & 1]
        total = sum(weights[j] for j in left)
        adv_left = sum(weights[j] for j in left if j in adversaries)
        p_actual = Fraction(adv_left, total)
        assert p_actual <= beta_state(A, H, m, i, c), (
            weights, adversaries, rounds, mask, i, c, p_actual,
            beta_state(A, H, m, i, c))
        for j in left:
            visit(mask | (1 << j), i + 1, c + int(j in adversaries))

    visit(0, 0, 0)


def main() -> None:
    checked_thresholds = 0
    strict_example = None
    for n in range(2, 6):
        for weights in product(range(1, 4), repeat=n):
            W = sum(weights)
            for bits in range(1 << n):
                adversaries = frozenset(i for i in range(n) if (bits >> i) & 1)
                A = sum(weights[i] for i in adversaries)
                H = W - A
                honest_max = max((weights[i] for i in range(n)
                                  if i not in adversaries), default=0)
                for rounds in range(1, n + 1):
                    check_state_probability_bounds(weights, adversaries, rounds)
                    actual = exact_capture_distribution(weights, adversaries, rounds)
                    stage_probs = [
                        Fraction(A, A + max(0, H - i * honest_max)) if A else Fraction(0)
                        for i in range(rounds)
                    ]
                    for threshold in range(1, rounds + 1):
                        exact = sum(actual[threshold:], Fraction(0))
                        conditioned = conditioned_capture_bound(A, H, honest_max,
                                                                rounds, threshold)
                        stage_only = poisson_binomial_tail(stage_probs, threshold)
                        assert exact <= conditioned, (
                            weights, adversaries, rounds, threshold, exact, conditioned)
                        assert conditioned <= stage_only, (
                            weights, adversaries, rounds, threshold, conditioned, stage_only)
                        checked_thresholds += 1

                        # Keep a non-vacuous example where the tighter bound is exact.
                        if weights == (1, 1, 1, 1, 1) and adversaries == frozenset({0, 1, 2, 3}) \
                                and rounds == 4 and threshold == 4:
                            strict_example = (exact, conditioned, stage_only, stage_probs)

    assert strict_example == (
        Fraction(1, 5), Fraction(1, 5), Fraction(4, 5),
        [Fraction(4, 5), Fraction(1), Fraction(1), Fraction(1)])
    print(f"PASS: {checked_thresholds:,} exact committee/threshold cases; "
          "all reachable states satisfy p_actual <= beta(i,c); "
          "capture <= Bellman bound <= stage-only Poisson-binomial bound")
    print("W=(1,1,1,1,1), A={0,1,2,3}, k=t=4: "
          "exact=1/5, count-conditioned=1/5, stage-only=4/5")


if __name__ == "__main__":
    main()
```
