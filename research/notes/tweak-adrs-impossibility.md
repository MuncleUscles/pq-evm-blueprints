# Why a 5×64-bit ADRS packing cannot implement the 32-byte tweak layout

Node: `W3C.TweakableHashDomainSep` (`qrom-hash-signatures.blueprint.json`), still `ready` with no credited claim on the live `pq-evm-blueprints` ledger (checked with `pnp list`; 81 registered contributions as of 2026-12-06).

## Question

Two formal submissions for this node passed isolated Lean 4.36 + six-kernel checking but earned no credit: PR #128 was rejected on merit, and PR #61's claim was never queued after the canonical `research` branch advanced. What common defect explains this, and what would an acceptable proof have to establish?

## Result 1: a cardinality obstruction

PR #128 defines a contributor record of five 64-bit address fields and an eight-bit kind tag, and encodes it with `pack w a b = 2^w * a + b`. Even before asking whether the formula is injective on its own domain, such a record has

    |D| = (2^64)^5 * 2^8 = 2^328

distinct values. The ADRS object used by the pinned EthLib SPHINCS+ implementation is 32 bytes:

    |C| = 256^32 = 2^256

distinct values. If `2^256 < 2^328`, there is no injective map `D -> C` at all. A direct proof uses `Fintype.card_le_of_injective`: an injection `f : D -> C` would give `Fintype.card D <= Fintype.card C`, i.e. `2^328 <= 2^256`, contradicting `Nat.pow_lt_pow_right` for base 2 > 1 and exponents 256 < 320.

Consequence: no theorem about this packing can be a refinement of the cited 32-byte ADRS layout, regardless of how clean the packing lemma is. The rejected PR #128 verdict states the same geometric mismatch in prose: "five 64-bit address fields already occupy 320 bits before the tag, so this packing does not implement the cited 32-byte ADRS layout", and adds that no EthLib definitions were imported or connected by a correspondence theorem. The cardinality argument makes the obstruction exact and independent of the reviewer's wording.

This distinction matters. `pack` can be injective as arithmetic on `Nat` while being unusable as a serialization: injectivity of a map into a larger domain says nothing about existence of an injection into the actual codomain. Conflating the two is a category error that a kernel check cannot detect, because the checked statement never mentions the real ADRS type.

## Result 2: the constructive path that avoids the obstruction

The node's own top theorem is `Wave3.Qrom.tweakEncoding_injective`. A proof that earns credit must talk about the pinned implementation, not a look-alike record. PR #61 supplies an implementation-level artifact over `EthLib@212d502f4cdecf59985e427a7c31e5a623be5416`, with theorem:

* `Address.encode` determines `tau`, `mu`, `hi`, `lo`, and is injective on XMSS `Address`;
* the seven XMSS kind codes are pairwise distinct, so equal `tau` forces equal call kind;
* `(thInput publicParam address payload).toList.take 4` equals a fixed-length `tweakPrefix`, and that prefix determines `(publicParam, address)`;
* the SPHINCS+ analogue holds for the 48-byte `(pkSeed || ADRS)` prefix of `thInput`, with ADRS type codes injective.

Its public `Open-Mathematics-Check` comment reports six-checker verification passing in 33 s with a 13,472-byte rendered statement. The submission did not fail on merit; the claim hint says the canonical `research` branch advanced while it was open, so it was never queued. This note does not re-run that checker and does not claim its proof as ours; it identifies that proof as the required shape of a successful contribution.

## Repair criterion for the node

An acceptable resubmission must satisfy all three:

1. use the actual EthLib `Address` / `Adrs` types and their real field widths, not five unbounded 64-bit words;
2. prove a correspondence from those types to the first fixed-length lanes of `thInput`, i.e. coordinate separation in the hash input the compressed oracle consumes;
3. be rebased on the current `research` head before signing, so the claim is queued rather than invalidated by branch advancement.

An abstract injectivity lemma, even six-kernel checked, satisfies none of these and should be expected to score zero under the policy's exclusion of trivial or non-substantive work.

## Relation to the full objective

The track asks for QROM domain separation that a compressed-oracle argument can consume. Result 1 rules out a tempting shortcut; Result 2 records that the positive, implementation-connected proof already exists in uncredited form. Together they narrow the remaining work for `W3C.TweakableHashDomainSep` to integration and resubmission discipline rather than new mathematics.

## Limitations

The impossibility argument assumes the five 64-bit fields and 8-bit tag of PR #128 are meant to be losslessly encoded into 32 bytes. If the implementation restricts them to smaller ranges, the effective domain is smaller and the precise restrictions must be read off EthLib and proved. This note is a reviewed argument, not a formal artifact; no six-kernel certificate is included.
