# EIP-8479 (`LeanDA`) Folding into EIP-8288: `0x12` vs. `0x11` Scheme Mismatch, `get_deps_hash` Scheme-Omission Collision, Fixed `262,144`-Byte `GF(2^128)` Blobs, and `BLOBHASH` Byte-0 Truncation

## Summary

Blueprint node `DAS.LeanDa8288Folding` in [`blueprints/peerdas-leanda-blobs.blueprint.json` (L61–L78)](https://github.com/MuncleUscles/pq-evm-blueprints/blob/4522ad3fcd25ca2c09b322eaace9889d5dce4fff/blueprints/peerdas-leanda-blobs.blueprint.json#L61-L78) and [`PeerDasLeanDaSpec.lean` (L26–L52)](https://github.com/MuncleUscles/pq-evm-blueprints/blob/4522ad3fcd25ca2c09b322eaace9889d5dce4fff/baselines/eip-account-and-peerdas-specs/lean/PeerDasLeanDaSpec.lean#L26-L52) specifies folding **EIP-8479 (`#12604`)** variable-size (`2–512 KiB`) KoalaBear Reed–Solomon blob proofs into **EIP-8288** under **`LEANSTARK (0x11)`**.

A line-by-line audit of pinned **EIP-8479 (`#12604@6884a13b`)** against the active blueprint and **EIP-8288 (`master@2531ce09` & `#12787@87000095`)** identifies five concrete specification/blueprint divergences and two explicit commitment-binding collisions:

1. **Scheme-ID mismatch & rejection (`0x12` vs. `0x11`):** EIP-8479 (`#12604` L69, L330, L357) defines **`LEANDA_SCHEME = 0x12`** (not `0x11` `LEANSTARK_SCHEME`), with `verification_key_hash == LEANDA_GUEST_VERIFICATION_KEY_HASH`. Meanwhile, EIP-8288 `master@2531ce09` (L75) rejects all schemes except `0x10` (reserving `0x11` and omitting `0x12`), and EIP-8288 `#12787@87000095` (L89, L125) asserts `all(scheme == 0x10 ...)`—rejecting both `0x11` and `0x12`.
2. **`get_deps_hash` scheme-omission collision:** EIP-8479 (L348) extends EIP-8288's `get_deps_hash` to `LEANDA_SCHEME` using EIP-8288's existing `(data_hash, verification_key_hash)` digest encoding (`keccak256(b"".join(msg + key for scheme, msg, key in deps))`, `#12787` L126), which **omits `scheme` from the hashed bytes**. Consequently, `[(0x10, H, V)]` (`LEANSPHINCS`) and `[(0x12, H, V)]` (`LEANDA`) produce the **exact same `block_deps_hash`**, breaking scheme binding at the commitment level unless `scheme` is hashed or per-scheme digests are domain-separated.
3. **Fixed `262,144`-byte blobs vs. variable `2–512 KiB` blobs:** `PeerDasLeanDaSpec.lean` (L30–L36) models `ValidVariableBlobBytes` (`2^11..2^19`) and `blobByteLength : Nat`, whereas EIP-8479 (`#12604` L63–L66, L86, L96) mandates strictly fixed-width `BLOB_BYTES = 262144` (`SYSTEMATIC_BYTES = 131072`, `PARITY_BYTES = 131072`, `CELL_BYTES = 2048`) and explicitly states: *"Commitments carry no blob-length metadata."*
4. **Binary tower field `GF(2^128)` vs. `KoalaBear`:** `peerdas-leanda-blobs.blueprint.json` (L46, a direct dependency of `DAS.LeanDa8288Folding`) specifies systematic Reed–Solomon over prime field **KoalaBear** ($p = 2^{31} - 2^{24} + 1$), whereas EIP-8479 (`#12604` L180, L220–L253) uses **additive Reed–Solomon over `GF(2^128)`** (`K = GF(2)[t]/(t^64 + t^4 + t^3 + t + 1)`, `FieldElement = K[Y]/(Y^2 + tY + 1)`) with two 16-byte challenges derived via `LEANDA_CHALLENGE_V1 = 0x15000000`.
5. **`BLOBHASH` byte-0 truncation gap:** EIP-8479 (L321) sets `blob_commitment_to_versioned_hash(c) = 0x02 || c[1:]`, overwriting byte `0` of the 32-byte Merkle root (`248`-bit EVM binding), while `required_leanda_dependency(tx)` (L355–L364) hashes full 32-byte `tx.blob_commitments`. Distinct commitments differing only in byte `0` collide under `BLOBHASH(i)` while producing distinct `required_leanda_dependency(tx)` hashes.

---

## 1. Line-by-Line Spec vs. Blueprint Audit Table

| Dimension | `peerdas-leanda-blobs` Blueprint / `PeerDasLeanDaSpec.lean` | Pinned EIP-8479 (`#12604@6884a13b`) | Pinned EIP-8288 (`master@2531ce09` / `#12787@87000095`) |
| --- | --- | --- | --- |
| **Scheme ID** | `LEANSTARK (0x11)` (blueprint L63). | `LEANDA_SCHEME = 0x12` (L69, L330, L357). | Only `0x10` accepted; `0x11` reserved, `0x12` undefined (`master` L75, `#12787` L89/L125). |
| **`get_deps_hash` binding** | Assumes EIP-8288 `block_deps_hash` binds folded blob proofs (L64). | Reuses `(data_hash, verification_key_hash)` digest encoding (L348). | `keccak256(concat(msg + key))` omits `scheme` (`#12787` L126): `(0x10, H, V)` and `(0x12, H, V)` collide. |
| **Blob byte width** | Variable `2^k` for `11 <= k <= 19` (`2–512 KiB`) with `blobByteLength` (spec L30–L36). | Fixed `BLOB_BYTES = 262144` (`CELL_BYTES = 2048`, `MERKLE_DEPTH = 7`); no length metadata (L63–L67, L96). | N/A (`MAX_AGGREGATED_DEPS = 87381`, `#12787` L40). |
| **RS code field** | Systematic RS over prime field `KoalaBear` (blueprint L46). | Additive RS over `GF(2^128) = K[Y]/(Y^2 + tY + 1)` with 2 challenges from `0x15000000` (L180–L253). | N/A. |
| **EVM `BLOBHASH`** | Models 32-byte `blobMerkleRoot` without `PQ_VERSION` truncation (spec L38). | `BLOBHASH(i)` returns `0x02 \|\| commitment[1:]` (L321–L326); `required_leanda_dependency` hashes full 32-byte `commitment` (L355–L364). | N/A. |

---

## 2. Minimal Reproducible Checker (Python 3, Standard Library)

```python
import hashlib
from typing import List, Tuple

LEANSPHINCS_SCHEME = 0x10
LEANSTARK_SCHEME = 0x11
LEANDA_SCHEME = 0x12
PQ_VERSION = 0x02

BLOB_BINDING_DOMAIN_V1 = bytes.fromhex("14000000")
LEANDA_CHALLENGE_V1 = bytes.fromhex("15000000")
LEANDA_PUBLIC_INPUT_V1 = bytes.fromhex("16000000")

# Any collision-resistant 32-byte hash reproduces structural digest collisions
# (Keccak-256 and SHA-256 behave identically on identical preimages).
def h32(b: bytes) -> bytes:
    return hashlib.sha256(b).digest()

def get_deps_hash_eip8288_omitting_scheme(deps: List[Tuple[int, bytes, bytes]]) -> bytes:
    # EIP-8288 #12787 L126 + EIP-8479 L348: hashes (data_hash, verification_key_hash) only
    return h32(b"".join(msg + key for _scheme, msg, key in deps))

def get_deps_hash_scheme_bound(deps: List[Tuple[int, bytes, bytes]]) -> bytes:
    # Fix: include 32-byte padded scheme word (or 1-byte scheme tag) in every entry
    return h32(b"".join(scheme.to_bytes(32, "big") + msg + key for scheme, msg, key in deps))

def encode_blob_commitments(cs: List[bytes]) -> bytes:
    return len(cs).to_bytes(8, "little") + b"".join(cs)

def required_leanda_data_hash(cs: List[bytes]) -> bytes:
    binding = h32(BLOB_BINDING_DOMAIN_V1 + encode_blob_commitments(cs))
    challenges = h32(LEANDA_CHALLENGE_V1 + encode_blob_commitments(cs))  # 32B = two 16B GF(2^128) elems
    return h32(LEANDA_PUBLIC_INPUT_V1 + binding + challenges)

def blobhash_v2(commitment: bytes) -> bytes:
    assert len(commitment) == 32
    return bytes([PQ_VERSION]) + commitment[1:]

# 1. Scheme-ID divergence: blueprint uses 0x11, EIP-8479 uses 0x12, EIP-8288 accepts only 0x10
assert LEANDA_SCHEME != LEANSTARK_SCHEME
assert LEANDA_SCHEME not in {LEANSPHINCS_SCHEME}

# 2. Concrete get_deps_hash scheme-omission collision between 0x10 and 0x12
H = b"\x11" * 32
V = b"\x22" * 32
dep_sphincs = [(LEANSPHINCS_SCHEME, H, V)]
dep_leanda = [(LEANDA_SCHEME, H, V)]
assert dep_sphincs != dep_leanda
assert get_deps_hash_eip8288_omitting_scheme(dep_sphincs) == get_deps_hash_eip8288_omitting_scheme(dep_leanda)
assert get_deps_hash_scheme_bound(dep_sphincs) != get_deps_hash_scheme_bound(dep_leanda)

# 3. Fixed blob geometry check (EIP-8479 L63-L67)
assert 128 * 2048 == 262144 == 131072 + 131072

# 4. BLOBHASH byte-0 truncation collision vs. full-root LeanDA dependency binding
c1 = b"\x00" + b"\xaa" * 31
c2 = b"\xff" + b"\xaa" * 31
assert c1 != c2
assert blobhash_v2(c1) == blobhash_v2(c2)  # identical EVM BLOBHASH(0)
assert required_leanda_data_hash([c1]) != required_leanda_data_hash([c2])  # distinct LeanDA data_hash
print("ALL_CHECKS_PASSED")
```

---

## 3. Proposed Corrected Proof Interface for `DAS.LeanDa8288Folding`

A formal Lean 4 artifact targeting `DAS.LeanDa8288Folding` should:

1. **Pin `LEANDA_SCHEME := 0x12` and fixed `BLOB_BYTES := 262144`** (retiring `ValidVariableBlobBytes` for EIP-8479 `#12604` conformance, or parameterizing variable-size blobs separately).
2. **Prove `get_deps_hash` scheme-omission non-injectivity** (`∃ d1 d2, d1 ≠ d2 ∧ getDepsHashNoScheme d1 = getDepsHashNoScheme d2`) and prove injectivity modulo Keccak-256 collision for the repaired `getDepsHashWithScheme` (hashing `scheme || msg || key` per sorted, deduplicated entry).
3. **Separate the two RS fields explicitly:** formalize EIP-8479's additive `GF(2^128)` dual-challenge membership check (`verify_reed_solomon_relation`, L223–L253) rather than assuming `KoalaBear` RS from `DAS.ReedSolomonSamplingSound`, and state the `248`-bit (`BLOBHASH`) vs. `256`-bit (`blob_commitments`) binding boundary explicitly.

---

## 4. Novelty and Limitations

- **Novelty:** Checked against all open and merged PRs on `pq-evm-blueprints` as of 2026-12-06; PR `#13` / `#116` cover `DAS.KeccakColumnSpec` / cell openings, PR `#29` / `#33` cover hypergeometric sampling, and PR `#81` covers L1 cell/slice opening gas. None audits `DAS.LeanDa8288Folding` or identifies the `0x12` vs. `0x11` scheme mismatch, `get_deps_hash` scheme-omission collision, fixed `262,144`-byte / `GF(2^128)` drift, or `BLOBHASH` byte-0 truncation gap.
- **Limitations:** Source-audit `research-note` with a Python witness (using SHA-256 as a stand-in for Keccak-256 to demonstrate structural preimage equality), not a Lean 4 / six-kernel proof, `PolyFun` RS soundness theorem, or STARK verifier proof. EIP-8479 (`#12604`) and EIP-8288 (`#12787`) are active drafts and may change after the pinned SHAs (`6884a13b`, `2531ce09`, `87000095`).
