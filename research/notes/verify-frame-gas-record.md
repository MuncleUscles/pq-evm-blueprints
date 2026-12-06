# EIPAA.VerifyFrameGasRecord: opcode-exact k-of-n VERIFY-frame introspection gas

**Result.** With signer keys in account code, a k-of-n check costs exactly **73 + 145k** execution gas under the EIP-8141 master `HASCLAIM` layout. That is **218** for 1-of-1, **363** for 2-of-3 and **4,684** for 32-of-96. Under the EIP-8504 #12672 mode-4 `FRAMEDATALOAD` layout it costs **107 + 198k** (305 / 503 / 6,414). All of these are below the blueprint's 28,000 baseline, and both layouts meet the 8,000 target up to the signer counts given below. Keeping keys in storage instead adds a cold `SLOAD` (2,100) per signer. That variant costs 4,504 gas for 2-of-3 and 70,985 for 32-of-96, so storage, not introspection, is what makes this check expensive.

The two drafts disagree on what an account may read. Under EIP-8504 #12672 as drafted, 32-of-96 cannot be put into one transaction at all.

## Sources (quoted rules)

- **EIP-8141**, `ethereum/EIPs@7188434ff8a816c192663fb8b150ae344ad52fa3`, the latest commit touching `EIPS/eip-8141.md`:
  - "`TXPARAM` … The gas cost of this operation is `2`."
  - "`FRAMEDATALOAD` … Gas cost: 3 (matches CALLDATALOAD)."
  - "`FRAMEDATACOPY` … calculated exactly as for `CALLDATACOPY`."
  - "`FRAMEPARAM` … The gas cost of this operation is `2`."
  - "`HASCLAIM` … The gas cost of this operation is `3`."
  - `APPROVE` "charges the memory expansion gas … with no additional execution-gas base cost, matching `RETURN`."
  - Mode `3` is `PROOF`, with frame data `key || msg || proof`. Under `frame_data`, "if frame.mode == PROOF: exceptional_halt()", so "No frame can read the `data` of a proof frame". `LEANSPHINCS_VERIFIER = address(0x81a3)` (provisional) and `MAX_FRAMES = 64`.
- **EIP-8504**, PR #12672 head `lambdaclass/EIPs@96da3c17047ad31608c40bfe75049db78dc4417d`:
  - `PROOF_FRAME_MODE = 4`, with data made of 96-byte triples `0^31‖0x10, data_hash, pk`.
  - Accounts read these with "`FRAMEPARAM` and `FRAMEDATACOPY`".
  - `MAX_SIGS_PER_TX = 16` (provisional), applied to the deduplicated `dependencies(tx)`.
- **Standard opcodes:** the current mainnet (Prague) schedule. PUSH1–32, DUP, SWAP, ADD, SUB, LT, GT, EQ, ISZERO, BYTE and SHL cost 3. PUSH0 and POP cost 2, MUL 5, JUMPI 10, JUMPDEST 1, CALLDATALOAD and MLOAD 3. CODECOPY costs 3 + 3·words + memory, where memory is 3a + a²/512. A cold SLOAD costs 2,100 (EIP-2929).

## Design (shared by both layouts)

- The VERIFY-frame calldata word 0 packs the signer indices `b ∈ 1..n`, one per byte, strictly increasing and zero-terminated.
- Strictly increasing indices mean each signer is counted at most once, as `HASCLAIM` requires: "A threshold check must count each authorized signer at most once."
- The count of verified signers equals the loop index `i`, and the account approves when `i ≥ K`.
- `key(b)` is the 32-byte word at `TABLE − 32 + 32b` in the account's own code, read with `CODECOPY` to memory 0 and then `MLOAD`.
- An index past the table reads key 0. A real key is never 0, so the check fails and the account reverts.
- Stack layout is `[i, prev, msg|f]`, top first.

### Layout B: EIP-8141 master, `HASCLAIM` (cheapest)

```
pre:    PUSH1 8 TXPARAM PUSH0 PUSH0                  ; msg=sig_hash, prev=0, i=0       9
loop:   JUMPDEST                                                                      1
        PUSH0 CALLDATALOAD DUP2 BYTE                 ; b = byte i of word 0           11
        DUP1 ISZERO PUSH2 done JUMPI                 ; b==0 -> done                   19
        DUP1 DUP4 LT ISZERO PUSH2 fail JUMPI         ; require prev < b               25
        SWAP2 POP                                    ; prev := b                       5
        DUP3                                         ; msg                             3
        PUSH1 32 DUP4 PUSH1 5 SHL PUSH2 T-32 ADD PUSH0 CODECOPY PUSH0 MLOAD  ; key(b) 31
        PUSH2 0x81a3 HASCLAIM ISZERO PUSH2 fail JUMPI ; claim must hold               22
        PUSH1 1 ADD DUP1 PUSH1 32 GT PUSH2 loop JUMPI ; i++, loop while i<32          28
        PUSH0                                        ; (i==32 exit aligns stack)
done:   JUMPDEST PUSH1 K DUP3 LT PUSH2 fail JUMPI    ; require i >= K                 23
        PUSH1 3 PUSH0 PUSH0 APPROVE                  ; scope 3, empty return           7
fail:   JUMPDEST PUSH0 PUSH0 REVERT
```

**Per signer:** 1+11+19+25+5+3+31+22+28 = **145**.

**Fixed part:** 9 for setup, plus 3 for the first memory word, plus 31 for the terminating `b == 0` pass (1+11+19), plus 23 to check the threshold, plus 7 for `APPROVE`. That is **73**.

When k = 32 the loop ends at `i == 32` instead of on a zero byte. That skips the terminating pass but adds `PUSH0`, giving 73 + 145·32 − 29 = **4,684**.

### Layout A1: EIP-8504 #12672 mode 4, `FRAMEDATALOAD` (one proof frame)

- The account reads triple `i` of proof frame `f`, given in calldata word 1, and needs signers listed in index order.
- One-time check: `FRAMEPARAM(2,f) == 4`.
- Per signer it checks `FRAMEDATALOAD(f, 96i+32) == 0` (the data_hash placeholder for `sig_hash`) and `FRAMEDATALOAD(f, 96i+64) == key(b)`.
- The protocol already enforces the scheme word (`triple[:31]==0`, `triple[31]==0x10`). Because the account computes offsets as `96i`, it never reads a misaligned word. A misaligned read would let a `data_hash` stand in for a `pk`.
- Reading past the end returns zeros, as `CALLDATALOAD` does. A zero word never equals a real key, so no length check is needed.
- Per signer, B's 56-gas claim check (the msg `DUP` at 3, `key(b)` at 31 and the `HASCLAIM` block at 22) becomes 109 gas:
  - two offset-computed `FRAMEDATALOAD`s at 23 each;
  - a zero test at 13;
  - `key(b)` at 31;
  - a compare at 19.

  That gives **198** per signer. Mode checking adds 34 to the setup, so the fixed part is **107**.

### Layout A2: same frame, one `FRAMEDATACOPY` then `MLOAD`

- The account copies all 96k bytes once, costing 3 + 9k plus memory expansion.
- Per signer that is **210**, plus a memory term that grows with k², and a fixed part of **129**. For 2-of-3 that is 549 gas against 503 for A1.
- Copying never pays here, because each triple needs only two of its three words, and two direct loads (6 gas) cost less than copying the 3 words (9 gas plus memory) and then reading them with `MLOAD`. pr-52's three loads are what it takes to distinguish arbitrary 96-byte payloads; a fixed-scheme equality test needs only two.

## Totals (execution gas of the account's VERIFY-frame code)

| layout | keys | 1-of-1 | 2-of-3 | 16-of-96 | 32-of-96 | formula (k<32) |
|---|---|---:|---:|---:|---:|---|
| B (8141 master) | code | **218** | **363** | **2,393** | **4,684** | 73+145k |
| A1 (8504 mode 4) | code | 305 | 503 | 3,275 | 6,414† | 107+198k |
| A2 (8504, copy) | code | 339 | 549 | 3,493 | 6,838† | 129+210k+mem |
| B | storage | 2,287 | 4,504 | 35,542 | 70,985 | 73+2,214k |
| A1 | storage | 2,374 | 4,644 | 36,424 | 72,715 | 107+2,267k |

† These cannot be sent: 32 distinct dependencies exceed EIP-8504's `MAX_SIGS_PER_TX = 16`.

**Against the blueprint:**
- **28,000 baseline:** code-keyed B is 77× below it for 2-of-3 and 6× below it for 32-of-96.
- **8,000 target:** met by B for every k ≤ 32, which is all one calldata word allows; in general B meets it for k ≤ 54. A1 meets it for every k ≤ 16, the most EIP-8504 allows.
- **Storage keys:** exceed 8,000 at k ≥ 4 and 28,000 at k ≥ 13. The baseline is therefore consistent with storage-held keys, not with the cost of introspection itself.

**Deployment:** for n = 96 the key table is 3,072 bytes and the runtime bytecode is 3,152 bytes for B and 3,187 for A1, both within the 24,576-byte limit.

## Why B is cheapest

`HASCLAIM` replaces two frame loads, two offset computations and a key compare with one 3-gas lookup. The client builds the set of resolved claims once per transaction, and that is the assumption behind the 3-gas price. The 31 gas of key retrieval and 58 gas of loop and ordering control are common to all layouts and dominate what remains.

## Checks performed

- I assembled the exact bytecode and ran it in a small gas-metered interpreter that implements the opcodes and costs above. The interpreter reproduces every table entry.
- It rejects:
  - a repeated index such as `[1,1]`;
  - unordered indices such as `[3,1]`;
  - a count below the threshold;
  - a missing claim, or a missing triple under A1.

The interpreter is not part of this two-file PR; I can publish it on request.

## Limits (read before relying on numbers)

- **Draft costs.** `TXPARAM`, `FRAMEDATALOAD`, `FRAMEDATACOPY`, `FRAMEPARAM`, `HASCLAIM` and `APPROVE` exist only in draft EIPs. They are not runnable in revm or on any client, so every cost above comes from the draft text, not from a measurement.
  - If `HASCLAIM` is repriced to c, B becomes 73 + (142+c)k.
  - If `FRAMEDATALOAD` becomes c, A1 becomes 107 + (192+2c)k.
  - A Glamsterdam general repricing would change the shared 145-gas core, opcode by opcode, using the listing above.
- **The two drafts conflict.** EIP-8504 #12672 makes mode 4 a readable triple frame. EIP-8141 master makes mode 3 `PROOF` unreadable and adds `HASCLAIM`. Layout A is only valid if #12672 is merged as drafted, and B only on master.
- **Out of scope:**
  - verification gas: 13,200 per leanSPHINCS proof frame on master; 3,000 per signature plus 495,360 witness gas under #12672;
  - intrinsic, calldata and frame-entry access gas;
  - deployment and code-deposit gas;
  - fetching keys through a Merkle commitment.

  Verification and witness gas exceed the introspection cost by 2 to 3 orders of magnitude. The 28,000 → 8,000 ratchet therefore targets a minor part of k-of-n account cost.
- **Not proved optimal.** This is an explicit construction and its exact count, not a lower bound. A Lean `verifyFrame_gas_bound` over `EthLib.Execution.Evm` remains open.

## Prior work and what is new

- **pr-52** proved the frame-read semantics and the ⌈n/32⌉ worst-case load bound. This note uses the fact that equality tests need fewer loads.
- **pr-50** derived wire-format and keccak costs for the mode-1 Yul wallet, where verification runs in EVM.
- **pr-68** gave Glamsterdam gas bounds for PeerDAS openings.

**New here:**
- the first opcode-exact gas for the `EIPAA.VerifyFrameGasRecord` node;
- the master-versus-#12672 layout conflict and its consequence for the node, namely that `FRAMEDATACOPY` cannot read proof frames on master;
- the `MAX_SIGS_PER_TX` infeasibility of 32-of-96;
- the explanation of the baseline by storage-held keys.
