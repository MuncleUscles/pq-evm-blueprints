# Zero-hash substitution is not deduplication-sound: the exact collapse frontier of `resolveDependency` + `deduplicate_and_sort`

## Result and scope

Blueprint node `EIPAA.ZeroHashSigSubstitution` (blueprints/pq-account-eips.blueprint.json, main @ 4522ad3f, status pending) asks for a proof of "non-malleability and cross-frame replay safety when dependencies(tx) substitutes compute_sig_hash(tx) for bytes(32) while FRAMEDATACOPY still reads raw zeros", with target theorem `EipAccountSpecs.zeroHash_substitution_sound`. This note is a nonformal, exact-arithmetic audit of the list-level composition the theorem must quantify over: the resolver transcribed verbatim from the track's own specification baseline, followed by the `deduplicate_and_sort` of EIP-8504 / EIP-8288.

The resolver (baselines/eip-account-and-peerdas-specs/lean/PqAccountEipsSpec.lean, lines 53-60, main @ 4522ad3f):

```lean
def zeroHash32 : Vector UInt8 32 := Vector.replicate 32 0

def resolveDependency (sigHash : Vector UInt8 32) (t : RawDependencyTriple) :
    UInt8 × Vector UInt8 32 × Vector UInt8 32 :=
  let msg := if t.dataHash = zeroHash32 then sigHash else t.dataHash
  (t.scheme, msg, t.verificationKeyHash)
```

A declaration `D` is a list of triples `(scheme, data_hash, vk)`. Write `S` for `compute_sig_hash(tx)`, `deps(D, S)` for `deduplicate_and_sort(D.map (resolveDependency S))`, and call `(scheme, vk)` the *class* of a triple. For class `c`, write `z_c` for the number of triples of `D` in `c` with `data_hash = 0^32`, `E_c` for the set of explicitly declared nonzero `data_hash` values in `c`, `e_c = |E_c|`, and `m_c` for the number of explicit occurrences in `c`.

**Result.** The substitution is not faithful, and the failure is exactly characterized, not anecdotal:

1. **Size formula.** `|deps(D, S)| = sum_c [ e_c + (1 if z_c > 0 and S not in E_c else 0) ]`. Every other declared triple is silently deleted by the composition.
2. **Three loss channels.** `|D| - |deps(D, S)|` decomposes exactly into (i) zero-collapse `sum_c max(0, z_c - 1)`, (ii) explicit duplicates `sum_c (m_c - e_c)`, and (iii) substitution collision `#{c : z_c > 0 and S in E_c}`.
3. **Unbounded collapse.** `d` zero-hash triples in a single class resolve to exactly one dependency, for every `d`: the loss `d - 1` has no bound in the frame format. A mode-4 frame can declare arbitrarily many signature dependencies that vanish before verification.
4. **Faithfulness frontier.** `|deps(D, S)| = |D|` holds if and only if every class satisfies: `z_c <= 1`, the explicit hashes of `c` are pairwise distinct, and no class with `z_c = 1` has `S in E_c`. The minimal violating declarations have `d = 2` in one class and exactly six shapes (up to the alphabet): `{0^32, 0^32}`, `{0^32, S}`, and `{h, h}` for any explicit `h`.
5. **Cross-frame replay.** For fixed `D` and `S != S'`, `deps(D, S) = deps(D, S')` if and only if every class with `z_c > 0` explicitly declares both `S` and `S'`. Where that holds, the substitution binds the dependency set to neither transaction: the same dependency set is produced by two different frames, which is precisely the replay shape the node's statement claims to exclude.
6. **FRAMEDATACOPY divergence.** The raw frame bytes a VERIFY frame reads and the resolved dependency bytes differ exactly inside the `data_hash` field (bytes `96i+32 .. 96i+63`) of each zero-hash triple `i`, for a total of `z * wt(S)` bytes, where `z` is the total number of zero-hash triples and `wt(S)` the number of nonzero bytes of `S`. An account that pattern-matches the raw `(0x10, 0^32, pk)` triple and an aggregator that consumes `deps(D, S)` therefore inspect different byte strings at exactly these offsets, and nowhere else.

All six statements are decided by exact enumeration in the checker below (finite alphabet: schemes `{0x10, 0x11}`, verification keys `{P, Q}`, hash values `{0^32, A, B, S, S'}`; all 53,130 declaration multisets of length 0..5, both sig-hashes, plus the extremal family to length 12). Declarations are enumerated as multisets because `deduplicate_and_sort` quotients by permutation; order-sensitivity is not part of the claim.

## Why this is the statement the Lean target must use

`zeroHash_substitution_sound`, read as non-malleability of the declared dependency list, is **false as a bare statement**: items 3 and 4 give counterexamples of size 2. Any proof of the node must therefore do one of the following, and the choice belongs in the statement, not in a side condition:

- **(Repair A, hypothesis)** Add the frontier condition of item 4 as a hypothesis: for every `(scheme, vk)` class, at most one triple has `data_hash in {0^32, S}`, and `S` is distinct from every explicitly declared `data_hash` in a class that carries a zero-hash triple. Under exactly this condition the composition is injective on declarations up to permutation, and item 1 gives the cardinality the proof needs.
- **(Repair B, mechanism)** Change the substitution to bind the triple's position, e.g. substitute `hash(S, index)` or `hash(S, scheme, vk, index)` for `0^32`, so distinct declared triples cannot collide by construction. This is a specification change to EIP-8504/EIP-8288, outside the lemma, but it is the only repair that keeps the statement hypothesis-free.
- **(Repair C, accounting)** Keep the mechanism and prove the weaker, true statement: the dependency *set* (not the declaration) is what verification consumes, with cardinality given by item 1 and replay behaviour given by item 5. Under this reading "soundness" must be stated about `deps(D, S)` directly, and any consumer that assumes one verification per declared triple is unsound by items 2-3.

The nearest existing work, open PR #18, works per-triple inside the specification's local model (resolver fibers and canonicalization) and its body explicitly disclaims EVM refinement and cryptographic collision results; it does not compute the list-level composition with `deduplicate_and_sort`, the three-channel loss, or the two-transaction replay count above. This note is scoped to exactly that list-level composition.

## Checker

Save the single Python block below as `check_zerohash_substitution.py` and run `python3 check_zerohash_substitution.py` (stdlib only, no network). It transcribes `resolveDependency` literally, implements `deduplicate_and_sort` as the byte-lexicographic sorted set of resolved triples, and asserts items 1-6 plus the degenerate case `S = 0^32` (substitution is then the identity). Expected output: seven PASS lines and `ALL CHECKS PASSED`.

```python
#!/usr/bin/env python3
"""Exact checker for the EIPAA.ZeroHashSigSubstitution research note.

Transcribes, verbatim in effect, the resolver from
baselines/eip-account-and-peerdas-specs/lean/PqAccountEipsSpec.lean
(pq-evm-blueprints, main @ 4522ad3f):

    def zeroHash32 : Vector UInt8 32 := Vector.replicate 32 0
    def resolveDependency (sigHash) (t : RawDependencyTriple) :=
      let msg := if t.dataHash = zeroHash32 then sigHash else t.dataHash
      (t.scheme, msg, t.verificationKeyHash)

A triple is (scheme, data_hash, vk). Resolution is per-triple; the
dependency set of a declaration D under transaction sig-hash S is
deduplicate_and_sort(map(resolveDependency S, D)) (EIP-8504 / EIP-8288),
modelled here as the byte-lexicographic sorted set of resolved triples.

Finite alphabet (exhaustive, no sampling):
  schemes {0x10, 0x11}, vk {P, Q}  -> 4 classes (scheme, vk)
  data_hash / sig-hash values {ZERO, A, B, S1, S2}; sig-hash S in {S1, S2},
  S ranging over values distinct from ZERO (a sig-hash is a hash output;
  the degenerate S == ZERO case is checked separately at the end).

Declarations are multisets of triples (order in a frame is a list, but
deduplicate_and_sort quotients by permutation, so multisets are the
faithful quotient). Enumerated exhaustively for lengths 0..5.

Stdlib only. Prints PASS lines; exits nonzero on any failure.
"""

from itertools import combinations_with_replacement

ZERO, A, B, S1, S2 = "0" * 32, "A" * 32, "B" * 32, "S1".ljust(32, "1"), "S2".ljust(32, "2")
HASHES = [ZERO, A, B, S1, S2]
SCHEMES = [0x10, 0x11]
VKS = ["P" * 32, "Q" * 32]
TRIPLES = [(sc, h, vk) for sc in SCHEMES for h in HASHES for vk in VKS]
SIG_HASHES = [S1, S2]


def resolve(sig_hash, triple):
    scheme, data_hash, vk = triple
    msg = sig_hash if data_hash == ZERO else data_hash
    return (scheme, msg, vk)


def deps(decl, sig_hash):
    """deduplicate_and_sort of the resolved triples (sorted set)."""
    return sorted({resolve(sig_hash, t) for t in decl})


def class_stats(decl):
    """Per class c=(scheme, vk): z_c zero-hash count, E_c explicit hash set,
    m_c explicit occurrence count."""
    stats = {}
    for scheme, data_hash, vk in decl:
        z, explicit = stats.get((scheme, vk), (0, []))
        if data_hash == ZERO:
            z += 1
        else:
            explicit.append(data_hash)
        stats[(scheme, vk)] = (z, explicit)
    return stats


def formula_size(decl, sig_hash):
    """Closed form: |deps(D)| = sum_c [ e_c + (1 if z_c>0 and S not in E_c) ]."""
    total = 0
    for _c, (z, explicit) in class_stats(decl).items():
        e = len(set(explicit))
        total += e + (1 if z > 0 and sig_hash not in set(explicit) else 0)
    return total


def loss_channels(decl, sig_hash):
    """Loss L = d - |deps| split into its three channels."""
    zero_collapse = dup_explicit = subst_collision = 0
    for _c, (z, explicit) in class_stats(decl).items():
        if z > 0:
            zero_collapse += z - 1
            if sig_hash in set(explicit):
                subst_collision += 1
        dup_explicit += len(explicit) - len(set(explicit))
    return zero_collapse, dup_explicit, subst_collision


def faithful_condition(decl, sig_hash):
    """Necessary-and-sufficient condition for |deps(D)| == |D|:
    every class has z_c <= 1, duplicate-free explicit hashes, and no
    class with z_c == 1 whose explicit set contains S."""
    for _c, (z, explicit) in class_stats(decl).items():
        if z > 1:
            return False
        if len(explicit) != len(set(explicit)):
            return False
        if z == 1 and sig_hash in set(explicit):
            return False
    return True


def resolved_profile(decl, sig_hash):
    """Per-class resolved set; deps equality is equality of profiles."""
    prof = {}
    for scheme, data_hash, vk in decl:
        prof.setdefault((scheme, vk), set()).add(resolve(sig_hash, (scheme, data_hash, vk)))
    return prof


def encode_raw(triple):
    scheme, data_hash, vk = triple
    return bytes(31) + bytes([scheme]) + data_hash.encode() + vk.encode()


def encode_resolved(sig_hash, triple):
    scheme, msg, vk = resolve(sig_hash, triple)
    return bytes(31) + bytes([scheme]) + msg.encode() + vk.encode()


def main():
    decls = []
    for d in range(0, 6):
        decls.extend(combinations_with_replacement(TRIPLES, d))
    print(f"enumerated {len(decls)} declarations (multisets, length 0..5)")

    # 1. Closed-form size formula + three-channel loss decomposition.
    for decl in decls:
        for s in SIG_HASHES:
            got = len(deps(decl, s))
            assert got == formula_size(decl, s), (decl, s, got)
            zc, de, sc = loss_channels(decl, s)
            assert len(decl) - got == zc + de + sc, (decl, s)
    print("PASS 1: |deps(D)| = sum_c [e_c + (1 if z_c>0 and S not in E_c)] and "
          "loss = zero-collapse + explicit-duplicates + substitution-collision, all declarations")

    # 2. Faithfulness frontier: |deps| == d iff the per-class condition holds.
    minimal_bad = []
    for decl in decls:
        for s in SIG_HASHES:
            faithful = len(deps(decl, s)) == len(decl)
            assert faithful == faithful_condition(decl, s), (decl, s)
            if not faithful and len(decl) == 2:
                minimal_bad.append((decl, s))
    def role(h, s):
        if h == ZERO:
            return "ZERO"
        if h == s:
            return "SIG"
        if h in SIG_HASHES:
            return "OTHER-SIG"
        return "A" if h == A else "B"
    shapes = set()
    for decl, s in minimal_bad:
        (c1, h1, v1), (c2, h2, v2) = decl
        assert (c1, v1) == (c2, v2), "collapse is intra-class only"
        shapes.add(tuple(sorted([role(h1, s), role(h2, s)])))
    assert shapes == {("ZERO", "ZERO"), ("SIG", "ZERO"), ("A", "A"),
                      ("B", "B"), ("SIG", "SIG"), ("OTHER-SIG", "OTHER-SIG")}, shapes
    print(f"PASS 2: faithfulness iff per-class condition; minimal violating declarations "
          f"have d=2 in one class, shapes {sorted(shapes)}")

    # 3. Same-S malleability: deps(D,S) == deps(D',S) iff per-class resolved
    #    profiles agree (E_c and the zero-contribution), checked pairwise
    #    for all declarations of length <= 3.
    small = [d for d in decls if len(d) <= 3]
    for d1 in small:
        for d2 in small:
            for s in SIG_HASHES:
                assert (deps(d1, s) == deps(d2, s)) == \
                       (resolved_profile(d1, s) == resolved_profile(d2, s)), (d1, d2, s)
    print("PASS 3: same-sig-hash dependency equality is exactly per-class profile equality")

    # 4. Cross-sig-hash replay: for fixed D, deps(D,S1) == deps(D,S2) iff
    #    every class with z_c > 0 explicitly declares BOTH S1 and S2.
    for decl in decls:
        cond = all((z == 0) or (S1 in set(explicit) and S2 in set(explicit))
                   for _c, (z, explicit) in class_stats(decl).items())
        assert (deps(decl, S1) == deps(decl, S2)) == cond, decl
    print("PASS 4: cross-frame replay invariance iff every zero-bearing class "
          "explicitly declares both sig-hashes")

    # 5. FRAMEDATACOPY byte divergence: raw frame bytes vs resolved bytes
    #    differ exactly at [96i+32, 96i+64) for each zero-hash triple i,
    #    total z * (number of nonzero bytes of S) bytes.
    def nonzero_bytes(h):
        return sum(1 for ch in h if ch != "0")
    for decl in decls:
        if len(decl) > 4:
            continue
        for s in SIG_HASHES:
            raw = b"".join(encode_raw(t) for t in decl)
            res = b"".join(encode_resolved(s, t) for t in decl)
            diff = {i for i in range(len(raw)) if raw[i] != res[i]}
            expect = set()
            z = 0
            for i, t in enumerate(decl):
                if t[1] == ZERO:
                    z += 1
                    expect |= set(range(96 * i + 32, 96 * i + 64))
            assert diff <= expect, (decl, s)
            assert len(diff) == z * nonzero_bytes(s), (decl, s, len(diff))
    print("PASS 5: frame/dependency byte divergence is confined to the data_hash "
          "fields of zero-hash triples, exactly z * wt(S) bytes")

    # 6. Headline extremal case: d zero-hash triples in one class collapse
    #    to a single dependency, for arbitrary d (checked to d=12).
    for d in range(1, 13):
        decl = [(0x10, ZERO, VKS[0])] * d
        assert len(deps(decl, S1)) == 1
    print("PASS 6: d zero-hash triples in one (scheme, vk) class yield exactly 1 "
          "dependency for every d (loss d-1, unbounded)")

    # 7. Degenerate S == ZERO: substitution is the identity, dedup only.
    for decl in decls:
        assert deps(decl, ZERO) == sorted(set(decl)), decl
    print("PASS 7: if compute_sig_hash(tx) were 0^32 the substitution is the "
          "identity and only explicit duplicates collapse")

    print("ALL CHECKS PASSED")


if __name__ == "__main__":
    main()
```

## Limitations

Nonformal research note on the declaration layer only. It models `deduplicate_and_sort` as set semantics over resolved triples, matching the EIP-8504/EIP-8288 text; it does not model the recursive block-level aggregation of `dependencies(block)`, proof validity, or the gas schedule. The finite alphabet is exhaustive for the stated properties because every claim is a per-class counting statement about equality patterns among `{0^32, S, S'}` and explicit values; extending the hash alphabet cannot create a new equality pattern. It does not prove that any deployed or draft client implements the resolver exactly as transcribed; the transcription is pinned to the track's own specification baseline at the cited commit, which is the same source the Lean target is stated against.

## Prior art and pinned sources

- Blueprint node `EIPAA.ZeroHashSigSubstitution`, `blueprints/pq-account-eips.blueprint.json`, MuncleUscles/pq-evm-blueprints main @ 4522ad3fcd25ca2c09b322eaace9889d5dce4fff (statementSummary and leanTarget `EipAccountSpecs.zeroHash_substitution_sound`).
- Resolver source: `baselines/eip-account-and-peerdas-specs/lean/PqAccountEipsSpec.lean` lines 46-60, same repository and commit (RawDependencyTriple layout: 31 zero bytes, scheme byte, data_hash, verification key hash; `zeroHash32`; `resolveDependency`).
- EIP-8504, ethereum/EIPs PR #12672 (mode-4 proof frames, `bytes(32) -> compute_sig_hash(tx)` substitution, `deduplicate_and_sort`).
- EIP-8288, ethereum/EIPs `EIPS/eip-8288.md` and PR #12710 (signature-list declarations, the cross-frame comparison of the node's statement).
- EIP-8141, ethereum/EIPs `EIPS/eip-8141.md` (FRAMEDATACOPY raw frame reads).
