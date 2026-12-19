# PqPrivacyPool8288: Zero-Commitment Deposits Preserve `currentRoot` at Every Index and Overwrite `historicalRoots[currentRoot]`, Invalidating Pending Spends

## Summary

We audit the pinned `PqPrivacyPool8288.sol` baseline (`MuncleUscles/pq-evm-blueprints` `main@772ca9778504ccade6df3a44b2749ef3dcea61da`, `baselines/evm-leanpcs-verifier/contracts/PqPrivacyPool8288.sol`, L29-233) and exhibit a concrete, universal **1-wei griefing / proof-invalidation defect** that holds at **every** tree state $0 \le \text{nextLeafIndex} < 2^{20}$, together with two secondary protocol-binding gaps.

## Defect 1 (Primary): Universal Root Preservation & Epoch Overwrite on `deposit(bytes32(0))`

### Exact Code Path (`PqPrivacyPool8288.sol`)
1. **Constructor (L81-89):** Initializes `zeros[0] = bytes32(0)`, `zeros[i+1] = _hashPair(zeros[i], zeros[i])`, `filledSubtrees[i] = zeros[i]`, `currentRoot = z`, `currentEpoch = 1`, `historicalRoots[z] = 1`.
2. **`_insertLeaf(bytes32 leaf)` (L100-117):** Inserts `leaf` at `idx = nextLeafIndex`, increments `nextLeafIndex`, and folds `curHash` upward using `zeros[i]` whenever bit $i$ of `idx` is 0 and `filledSubtrees[i]` whenever bit $i$ is 1.
3. **`deposit(bytes32 commitment)` (L120-131):** Checks only `if (msg.value == 0) revert ZeroDeposit();` — **there is no check that `commitment != bytes32(0)`**. It then executes:
   ```solidity
   (leafIndex, newRoot) = _insertLeaf(commitment);
   depositedAmountByIndex[leafIndex] = msg.value;
   currentRoot = newRoot;
   currentEpoch += 1;
   historicalRoots[newRoot] = currentEpoch;
   ```
4. **`spend2In2Out(...)` (L175-176):**
   ```solidity
   uint64 rootEpoch = historicalRoots[merkleRoot];
   if (rootEpoch == 0 || rootEpoch != epoch) revert InvalidMerkleRoot();
   ```

### Inductive Proof (Holds for Every Hash Function $H$ and Every $0 \le \text{idx} < 2^{20}$)

**Theorem.** Let $T_n$ be the depth-$D$ ($D = 20$) full binary Merkle tree whose leaves are $(c_0, \dots, c_{n-1}, 0, \dots, 0)$ with $0 = \text{bytes32}(0)$. By the standard incremental Merkle tree invariant of `_insertLeaf` (L100-117), `currentRoot` equals $\mathrm{Root}(T_n)$ and `filledSubtrees[i]` stores the left-sibling subtree hash at level $i$ whenever bit $i$ of $n$ is 1. When `deposit(bytes32(0))` runs at `nextLeafIndex = n < 2^D`, the new leaf array is $(c_0, \dots, c_{n-1}, 0, 0, \dots, 0) = (c_0, \dots, c_{n-1}, 0, \dots, 0)$, which is **identical** to $T_n$. Hence:
$$\text{newRoot} = \mathrm{Root}(T_{n+1}) = \mathrm{Root}(T_n) = \text{currentRoot}.$$
Consequently, L127-128 increment `currentEpoch` from $E$ to $E+1$ and **overwrite** `historicalRoots[currentRoot]` from $E$ to $E+1$.

### Concrete Attack Impact
- **1-wei mempool griefing:** Any user who generates a valid EIP-8288 / WHIR proof for `spend2In2Out(merkleRoot = currentRoot, ..., epoch = E)` — even after `LeanPcs8288Verifier` has already approved the batch — can be front-run by any third party calling `deposit(bytes32(0))` with `msg.value = 1 wei`. `historicalRoots[currentRoot]` changes from $E$ to $E+1$, causing the honest spend to **permanently revert with `InvalidMerkleRoot()`** at L176.
- **Symmetric spend path:** `spend2In2Out` (L220-224) also omits any check on `cm0 != bytes32(0)` or `cm1 != bytes32(0)`, so a spend with `cm0 = cm1 = bytes32(0)` likewise leaves `newRoot == currentRoot` and overwrites `historicalRoots[currentRoot]`.

## Secondary Observations in `PqPrivacyPool8288.sol`

1. **Write-only `depositedAmountByIndex` (L48, L125):** `depositedAmountByIndex[leafIndex] = msg.value` is written in `deposit` but never read anywhere in the contract; `deposit` does not hash `msg.value` into the inserted leaf, so on-chain value-to-commitment binding relies entirely on an external circuit reading that storage mapping.
2. **Missing `block.chainid` in `encodeSpendDepClaim96` (L136-156):** `encodeSpendDepClaim96` binds `privacyCircuitVkHash`, `address(this)`, `MODE_TAG_PRIVACY_SPEND`, `preimageHash`, and `epoch`, but omits `block.chainid`. Under deterministic `CREATE2` multi-chain deployment or a chain split, an approved `DepClaim96` has identical bytes across chains.

## Minimal Repairs

1. **Reject zero commitments:** Add `error ZeroCommitment();` and require `commitment != bytes32(0)` in `deposit` (and `cm0 != bytes32(0) && cm1 != bytes32(0)` in `spend2In2Out`).
2. **Make root-epoch history non-overwriting:** Replace `mapping(bytes32 => uint64) public historicalRoots` with `mapping(uint64 => bytes32) public rootByEpoch` (storing `rootByEpoch[currentEpoch] = newRoot`) and check `if (epoch == 0 || rootByEpoch[epoch] != merkleRoot) revert InvalidMerkleRoot();` in `spend2In2Out`. Because `currentEpoch` is strictly monotonic, no subsequent deposit or spend can ever overwrite a prior epoch's root.

## Limitations

This is a code-level defect analysis, inductive proof, and executable Python 3 model PoC, not a 6-checker Lean 4.36 theorem or live `revm` gas benchmark. The Python PoC uses `hashlib.sha3_256` (stdlib) rather than Ethereum's Keccak-256, which is exact for the defect because the root-preservation theorem holds identically for every 32-byte hash function $H$.

## Appendix: Reproducible Executable PoC (Python 3 stdlib)

```python
#!/usr/bin/env python3
import hashlib

TREE_DEPTH, ZERO32 = 20, b"\x00" * 32
def h_pair(a, b): return hashlib.sha3_256(a + b).digest()

class Pool:
    def __init__(self):
        self.zeros, self.filled = [ZERO32]*TREE_DEPTH, [ZERO32]*TREE_DEPTH
        z = ZERO32
        for i in range(TREE_DEPTH):
            self.zeros[i] = self.filled[i] = z
            z = h_pair(z, z)
        self.next_idx, self.root, self.epoch = 0, z, 1
        self.hist = {z: 1}
        self.hist_fixed = {1: z}

    def _insert(self, leaf):
        idx = self.next_idx; self.next_idx += 1
        h = leaf
        for i in range(TREE_DEPTH):
            if (idx & 1) == 0:
                self.filled[i] = h; h = h_pair(h, self.zeros[i])
            else:
                h = h_pair(self.filled[i], h)
            idx >>= 1
        return h

    def deposit(self, cm):
        r = self._insert(cm)
        self.root = r; self.epoch += 1
        self.hist[r] = self.epoch
        self.hist_fixed[self.epoch] = r
        return r

p = Pool()
for step in range(25):
    if step in (0, 1, 2, 3, 4, 7, 8, 15, 16, 24):
        r0, e0 = p.root, p.epoch
        assert p.hist.get(r0) == e0
        r1 = p.deposit(ZERO32)
        assert r1 == r0 and p.hist.get(r0) == e0 + 1  # overwritten!
        assert p.hist.get(r0) != e0                   # pending spend REVERTS
        assert p.hist_fixed.get(e0) == r0             # repaired mapping preserves (e0, r0)
    else:
        p.deposit(hashlib.sha3_256(f"honest-{step}".encode()).digest())
print("VERIFIED: zero-leaf deposit preserves root and overwrites historicalRoots at all tested indices")
```
