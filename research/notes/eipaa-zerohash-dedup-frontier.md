# Zero-hash substitution is not deduplication-sound: the exact collapse frontier of `resolveDependency` + `deduplicate_and_sort`

## Result and scope

Blueprint node `EIPAA.ZeroHashSigSubstitution` (blueprints/pq-account-eips.blueprint.json, main @ 4522ad3f, status pending) asks for a proof of "non-malleability and cross-frame replay safety when dependencies(tx) substitutes compute_sig_hash(tx) for bytes(32) while FRAMEDATACOPY still reads raw zeros", target theorem `EipAccountSpecs.zeroHash_substitution_sound`. This note is a nonformal, exact-arithmetic audit of the list-level composition the theorem must quantify over: the resolver below, transcribed verbatim from the track's own specification baseline, followed by `deduplicate_and_sort` (EIP-8504 / EIP-8288).

The resolver (baselines/eip-account-and-peerdas-specs/lean/PqAccountEipsSpec.lean, lines 53-60, main @ 4522ad3f):

```lean
def zeroHash32 : Vector UInt8 32 := Vector.replicate 32 0

def resolveDependency (sigHash : Vector UInt8 32) (t : RawDependencyTriple) :
    UInt8 × Vector UInt8 32 × Vector UInt8 32 :=
  let msg := if t.dataHash = zeroHash32 then sigHash else t.dataHash
  (t.scheme, msg, t.verificationKeyHash)
```

Notation: a declaration `D` is a list of triples `(scheme, data_hash, vk)`; `S` is `compute_sig_hash(tx)`; `deps(D, S)` is `deduplicate_and_sort(D.map (resolveDependency S))`; a *class* `c` is a `(scheme, vk)` pair; `z_c` counts triples in `c` with `data_hash = 0^32`; `E_c` is the set of explicitly declared nonzero `data_hash` values in `c`, `e_c = |E_c|`; `m_c` counts explicit occurrences in `c`.

**Result.** The substitution is not faithful; the failure is exactly characterized:

1. **Size.** `|deps(D, S)| = sum_c [ e_c + (1 if z_c > 0 and S not in E_c else 0) ]`. Every other declared triple is silently deleted.
2. **Loss channels.** `|D| - |deps(D, S)|` is exactly (i) zero-collapse `sum_c max(0, z_c - 1)`, (ii) explicit duplicates `sum_c (m_c - e_c)`, (iii) substitution collision `#{c : z_c > 0 and S in E_c}`.
3. **Unbounded collapse.** `d` zero-hash triples in one class resolve to exactly one dependency, for every `d`; the loss `d - 1` has no bound in the frame format. A mode-4 frame can declare arbitrarily many signature dependencies that vanish before verification.
4. **Faithfulness frontier.** `|deps(D, S)| = |D|` iff every class has `z_c <= 1`, pairwise distinct explicit hashes, and no class with `z_c = 1` has `S in E_c`. Minimal violations have `d = 2` in one class, exactly six shapes (up to the alphabet): `{0^32, 0^32}`, `{0^32, S}`, `{h, h}` for any explicit `h`.
5. **Cross-frame replay.** For fixed `D` and `S != S'`, `deps(D, S) = deps(D, S')` iff every class with `z_c > 0` explicitly declares both `S` and `S'`. Where that holds, the same dependency set is produced by two different frames, the replay shape the node's statement claims to exclude.
6. **FRAMEDATACOPY divergence.** The raw frame bytes a VERIFY frame reads and the resolved dependency bytes differ exactly inside the `data_hash` field (bytes `96i+32 .. 96i+63`) of each zero-hash triple `i`, for a total of `z * wt(S)` bytes (`z` = total zero-hash triples, `wt(S)` = nonzero bytes of `S`). An account pattern-matching the raw `(0x10, 0^32, pk)` triple and an aggregator consuming `deps(D, S)` inspect different byte strings at exactly these offsets, and nowhere else.

All six are decided by exact enumeration in the checker (finite alphabet: schemes `{0x10, 0x11}`, vks `{P, Q}`, hashes `{0^32, A, B, S, S'}`; all 53,130 declaration multisets of length 0..5, both sig-hashes, plus the extremal family to length 12). Declarations are multisets because `deduplicate_and_sort` quotients by permutation; order-sensitivity is not part of the claim.

## Why this is the statement the Lean target must use

`zeroHash_substitution_sound`, read as non-malleability of the declared dependency list, is **false as a bare statement**: items 3-4 give counterexamples of size 2. Any proof must therefore do one of the following; the choice belongs in the statement, not a side condition:

- **(Repair A, hypothesis)** Add item 4's frontier condition as a hypothesis: in every `(scheme, vk)` class at most one triple has `data_hash in {0^32, S}`, and `S` is distinct from every explicitly declared `data_hash` in a class carrying a zero-hash triple. Under exactly this condition the composition is injective on declarations up to permutation, and item 1 gives the cardinality the proof needs.
- **(Repair B, mechanism)** Change the substitution to bind the triple's position, e.g. substitute `hash(S, index)` or `hash(S, scheme, vk, index)` for `0^32`, so distinct declared triples cannot collide by construction. This is a specification change to EIP-8504/EIP-8288, outside the lemma, but the only repair that keeps the statement hypothesis-free.
- **(Repair C, accounting)** Keep the mechanism and prove the weaker, true statement: the dependency *set* (not the declaration) is what verification consumes, with cardinality from item 1 and replay behaviour from item 5. Under this reading "soundness" must be stated about `deps(D, S)` directly, and any consumer assuming one verification per declared triple is unsound by items 2-3.

Open PR #18 works per-triple inside the specification's local model (resolver fibers, canonicalization) and explicitly disclaims EVM refinement and cryptographic collision results; it does not compute the list-level composition with `deduplicate_and_sort`, the three-channel loss, or the two-transaction replay count above. This note is scoped to exactly that list-level composition.

## Checker

Save the Python block below as `check_zerohash_substitution.py` and run `python3 check_zerohash_substitution.py` (stdlib only, no network). It transcribes `resolveDependency` literally, implements `deduplicate_and_sort` as the byte-lexicographic sorted set of resolved triples, and asserts items 1-6 plus the degenerate `S = 0^32` case (substitution is then the identity). Expected output: seven PASS lines and `ALL CHECKS PASSED`.

```python
#!/usr/bin/env python3
"""Exact checker for the EIPAA.ZeroHashSigSubstitution note.
Transcribes resolveDependency from baselines/.../PqAccountEipsSpec.lean
(pq-evm-blueprints main @ 4522ad3f); deps = deduplicate_and_sort of the
resolved triples (EIP-8504/EIP-8288), as a sorted set. Exhaustive over the
finite alphabet: schemes {0x10,0x11}, vk {P,Q}, hashes {ZERO,A,B,S1,S2};
all 53,130 declaration multisets of length 0..5, S in {S1,S2}, extremal
family to length 12, degenerate S==ZERO checked last. Stdlib only.
"""
from itertools import combinations_with_replacement
ZERO,A,B,S1,S2="0"*32,"A"*32,"B"*32,"S1".ljust(32,"1"),"S2".ljust(32,"2")
HASHES=[ZERO,A,B,S1,S2];SCHEMES=[0x10,0x11];VKS=["P"*32,"Q"*32]
TRIPLES=[(sc,h,vk) for sc in SCHEMES for h in HASHES for vk in VKS]
SIG=[S1,S2]
def res(s,t):
    return (t[0],s if t[1]==ZERO else t[1],t[2])
def deps(d,s):return sorted({res(s,t) for t in d})
def cs(d):
    st={}
    for sc,h,vk in d:
        z,e=st.get((sc,vk),(0,[]))
        if h==ZERO:z+=1
        else:e.append(h)
        st[(sc,vk)]=(z,e)
    return st
def fsz(d,s):
    return sum(len(set(e))+(1 if z>0 and s not in set(e) else 0) for z,e in cs(d).values())
def loss(d,s):
    zc=de=sc=0
    for z,e in cs(d).values():
        if z>0:
            zc+=z-1
            if s in set(e):sc+=1
        de+=len(e)-len(set(e))
    return zc,de,sc
def faith(d,s):
    return all(z<=1 and len(e)==len(set(e)) and not(z==1 and s in set(e)) for z,e in cs(d).values())
def prof(d,s):
    p={}
    for t in d:p.setdefault((t[0],t[2]),set()).add(res(s,t))
    return p
def eraw(t):return bytes(31)+bytes([t[0]])+t[1].encode()+t[2].encode()
def eres(s,t):
    m=res(s,t);return bytes(31)+bytes([m[0]])+m[1].encode()+m[2].encode()
def main():
    decls=[]
    for n in range(6):decls.extend(combinations_with_replacement(TRIPLES,n))
    print(f"enumerated {len(decls)} declarations (multisets, length 0..5)")
    for d in decls:
        for s in SIG:
            assert len(deps(d,s))==fsz(d,s)
            zc,de,sc=loss(d,s);assert len(d)-len(deps(d,s))==zc+de+sc
    print("PASS 1: size formula and three-channel loss decomposition")
    bad=[]
    for d in decls:
        for s in SIG:
            f=len(deps(d,s))==len(d);assert f==faith(d,s)
            if not f and len(d)==2:bad.append((d,s))
    def role(h,s):
        return "ZERO" if h==ZERO else "SIG" if h==s else "OTHER-SIG" if h in SIG else "A" if h==A else "B"
    sh=set()
    for d,s in bad:
        (c1,h1,v1),(c2,h2,v2)=d;assert (c1,v1)==(c2,v2)
        sh.add(tuple(sorted([role(h1,s),role(h2,s)])))
    assert sh=={("ZERO","ZERO"),("SIG","ZERO"),("A","A"),("B","B"),("SIG","SIG"),("OTHER-SIG","OTHER-SIG")}
    print(f"PASS 2: faithfulness iff per-class condition; minimal violations d=2, shapes {sorted(sh)}")
    small=[d for d in decls if len(d)<=3]
    for d1 in small:
        for d2 in small:
            for s in SIG:assert (deps(d1,s)==deps(d2,s))==(prof(d1,s)==prof(d2,s))
    print("PASS 3: same-S equality is exactly per-class profile equality")
    for d in decls:
        c=all(z==0 or (S1 in set(e) and S2 in set(e)) for z,e in cs(d).values())
        assert (deps(d,S1)==deps(d,S2))==c
    print("PASS 4: cross-frame replay invariance iff every zero-bearing class declares both S1 and S2")
    def nzb(h):return sum(1 for ch in h if ch!="0")
    for d in decls:
        if len(d)>4:continue
        for s in SIG:
            raw=b"".join(eraw(t) for t in d);r=b"".join(eres(s,t) for t in d)
            diff={i for i in range(len(raw)) if raw[i]!=r[i]};exp=set();z=0
            for i,t in enumerate(d):
                if t[1]==ZERO:z+=1;exp|=set(range(96*i+32,96*i+64))
            assert diff<=exp and len(diff)==z*nzb(s)
    print("PASS 5: byte divergence confined to data_hash of zero triples, exactly z*wt(S) bytes")
    for n in range(1,13):assert len(deps([(0x10,ZERO,VKS[0])]*n,S1))==1
    print("PASS 6: d zero triples in one class yield exactly 1 dependency (loss d-1, unbounded)")
    for d in decls:assert deps(d,ZERO)==sorted(set(d))
    print("PASS 7: S==0^32 makes substitution the identity; only explicit duplicates collapse")
    print("ALL CHECKS PASSED")
if __name__=="__main__":main()
```

## Limitations

Nonformal research note on the declaration layer only. It models `deduplicate_and_sort` as set semantics over resolved triples, matching the EIP-8504/EIP-8288 text; it does not model recursive block-level aggregation of `dependencies(block)`, proof validity, or the gas schedule. The finite alphabet is exhaustive because every claim is a per-class counting statement about equality patterns among `{0^32, S, S'}` and explicit values; a larger hash alphabet creates no new equality pattern. It does not prove any deployed or draft client implements the resolver exactly as transcribed; the transcription is pinned to the track's specification baseline at the cited commit, the same source the Lean target is stated against.

## Prior art and pinned sources

- Blueprint node `EIPAA.ZeroHashSigSubstitution`, `blueprints/pq-account-eips.blueprint.json`, MuncleUscles/pq-evm-blueprints main @ 4522ad3fcd25ca2c09b322eaace9889d5dce4fff (leanTarget `EipAccountSpecs.zeroHash_substitution_sound`).
- Resolver source: `baselines/eip-account-and-peerdas-specs/lean/PqAccountEipsSpec.lean` lines 46-60, same repo and commit (RawDependencyTriple layout; `zeroHash32`; `resolveDependency`).
- EIP-8504, ethereum/EIPs PR #12672 (mode-4 proof frames, `bytes(32) -> compute_sig_hash(tx)` substitution, `deduplicate_and_sort`).
- EIP-8288, ethereum/EIPs `EIPS/eip-8288.md` and PR #12710 (signature-list declarations; the cross-frame comparison of the node's statement).
- EIP-8141, ethereum/EIPs `EIPS/eip-8141.md` (FRAMEDATACOPY raw frame reads).
