# EIP-8141/8288 frame-mode codec: reserved-tag and batch-flag boundary

## Claim

The active account blueprint declares four frame modes—`DEFAULT = 0`, `VERIFY = 1`, `SENDER = 2`, and `PROOF/DEP_VERIFY = 4`—but its `FrameMode` inductive has no numeric encoder, decoder, or invalid-tag relation. The missing boundary leaves two protocol obligations unexpressed: mode `3` and every other unassigned tag must be rejected, and mode `4` must remain distinct from EIP-8141's `ATOMIC_BATCH_FLAG = 0x04`, which is a flag bit rather than a frame mode.

EIP-8288 explicitly says mode `4` is added to EIP-8141's accepted mode set and that no other mode becomes valid. It also requires dependency frames to have `flags == 0`, so a mode-4 dependency frame cannot be inferred from the numeric value alone: dispatch must inspect `mode`, while batch membership must inspect `flags` and the preceding frame's flag.

## Source correspondence

- Active baseline `PqAccountEipsSpec.lean`, lines 30–36: `FrameMode` contains constructors with comments `0`, `1`, `2`, and `4`, but no encoding/decoding function.
- Active baseline, lines 38–39: scheme tags `0x10` and `0x11`.
- EIP-8141, current upstream text, `ATOMIC_BATCH_FLAG = 0x04`: the flag is independent of `frame.mode`.
- EIP-8288, current upstream text, lines 56–80: `DEP_VERIFY_FRAME_MODE = 4`, only the listed modes are accepted, dependency frames require `flags == 0`, and they cannot be part of an atomic batch.

## Minimal proposed interface

```text
encode : FrameMode -> UInt8
encode defaultMode = 0
encode verifyMode  = 1
encode senderMode  = 2
encode proofMode   = 4

decode : UInt8 -> Option FrameMode
```

The useful lemmas are `decode (encode m) = some m`, `decode 3 = none`, and rejection of every tag outside `{0,1,2,4}`. A separate predicate should state that a decoded `proofMode` frame is valid only when `flags = 0`, `value = 0`, absent target, and non-atomic predecessor conditions hold. This keeps the mode namespace and flag namespace separate.

## Executable check

```python
def encode(mode):
    return {"default": 0, "verify": 1, "sender": 2, "proof": 4}[mode]

def decode(tag):
    return {0: "default", 1: "verify", 2: "sender", 4: "proof"}.get(tag)

assert all(decode(encode(m)) == m for m in ("default", "verify", "sender", "proof"))
assert decode(3) is None
assert encode("proof") == 4
def valid_dependency_frame(mode, flags, previous_flags):
    return decode(mode) == "proof" and flags == 0 and previous_flags & 0x04 == 0

assert valid_dependency_frame(4, 0, 0)
assert not valid_dependency_frame(4, 4, 0)
assert not valid_dependency_frame(4, 0, 4)
assert not valid_dependency_frame(3, 0, 0)
print("PASS: frame-mode codec and distinct batch-flag rejection")
```

The final assertion is intentionally not a semantic proof: numeric equality is expected, while field separation is the protocol point. The formal predicate must carry `mode` and `flags` as different fields and reject `proofMode` when `flags != 0`.

## Novelty and limits

This is a boundary/interface integration result, not a claim that the EIP text is defective and not an EVM bytecode refinement. It is distinct from PR #23's pending-codeHash/retirement transition, PR #18's zero-hash resolver fibers, and the open PeerDAS, WHIR, and tweakable-hash contributions. It does not prove EIP-8141 execution, recursive STARK validity, gas, or cryptographic soundness. The source-to-model formalization and hosted checker remain the acceptance gates.
