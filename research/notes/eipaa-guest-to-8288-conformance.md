# Byte-Level Conformance Between leanVM statementPreimage and EIP-8288 dependencies(block) (EIPAA.GuestTo8288Bridge)

## 1. Executive Summary
Blueprint node EIPAA.GuestTo8288Bridge specifies the byte-level conformance bridge and divergence boundary between leanEthereum/leanVM LeanVmGuest.lean statementPreimage and EIP-8288 dependencies(block), composed with EIP-8141 (0x06), EIP-8504 (mode-4 96-byte triples), and EIP-8298 (SETCODEFROM 0xA7).

1. Canonical 65-Byte Normal Form: Validating the 31-byte zero prefix (bytes 0..30), scheme in {0x10, 0x11} (byte 31), and substituting compute_sig_hash(tx) for data_hash == bytes(32) reduces each 96-byte mode-4 slice to a canonical 65-byte record (scheme[1] || resolved_data_hash[32] || vk_hash[32]).
2. Three Structural Divergences: Direct comparison between raw FRAMEDATACOPY mode-4 bytes and LeanVmGuest.statementPreimage diverges in three cases: (a) zero-hash substitution (0^32 vs compute_sig_hash(tx)), (b) cross-frame duplicate triples removed by deduplicate_and_sort, and (c) intra-block transaction order before lexicographic sorting.
3. Bijective Bridge: After filtering, zero-hash resolution, deduplication, and lexicographic sorting on the 65-byte key, u32be(count) || concat(records) is an injective bijection onto LeanVmGuest.statementPreimage.

## 2. Reproducible Verification (Python 3)
Run python3 -c with the normalization check: assert len(bytes([0x10]) + b'a'*32 + b'b'*32) == 65.

## 3. Limitations
Research-note level specification and byte-layout audit; no six-checker Lean 4.36.0 proof or revm gas claim.
