# HybridPq4337Account: a public Foundry harness for the sunset fuse, with 22 checks and 6 mutants

Track `pq-evm-blueprints`, node `W3D.Erc4337HybridSunsetAccount`. Measured 2026-12-06 against
`baselines/pq-rollup-consensus-and-accounts/contracts/PqSeedRatchetAndHybridAccount.sol` at `main` f1196683.

## What this is

README section 3 lists behaviour "checked in the Foundry harness", but no harness file is in the repository: the
baseline folder holds only the README, the contract and the Lean spec. Merged #183 proves `HybridSunsetNoBypass`
for an abstract `referenceStep` and says it is "not bytecode refinement". This note publishes a self-contained harness
(below) that runs the compiled account. It checks every account item in the README list and adds checks for the
`onlySelf` admin path, the EntryPoint gate, a second sunset, low-s ECDSA, ERC-1271 after the sunset and `rotatePqKey`
after the sunset. It is a test, not a proof. It shows these 22 behaviours on these bytes, not the property for all inputs.

## Result

`forge test`: 1 test, 22 of 22 checks pass. Foundry 1.9.0, solc 0.8.37, optimizer 200 runs, `evm_version = osaka`.
The account's runtime is 4,203 B, which matches README section 3.

How each clause of `HybridSunsetNoBypass` (spec Node 7, as stated in #183) maps to the checks. These are component checks:
the harness tests authorization (`validateUserOp`, `isValidSignature`) and the guarded mutations separately. It impersonates
the EntryPoint and the account itself with `vm.prank`, so it assumes the ERC-4337 EntryPoint calls `execute` only after
`validateUserOp` returned 0. No check runs a full EntryPoint `handleOps` flow that links a validated signature to a state change.

| Clause | Checks |
| --- | --- |
| (a) the fuse is monotone | 11, 12, 13 (a second `sunsetEcdsa` reverts and `ecdsaRetired` stays true) |
| (b) every state change needs `authorized` (component checks, trusted-caller assumption above) | 1 to 10 (hybrid AND before the sunset; ECDSA with a bad PQ part, a wrong key, high-s, PQ-only and malformed signatures rejected; non-EntryPoint `validateUserOp`, external admin calls and third-party `execute` revert), 16 to 22 (PQ-only after the sunset; hybrid and bare-ECDSA encodings rejected, including in ERC-1271) |
| (c) an erased owner stays erased | 12, 14, 15 (`rotateEcdsaOwner` after the sunset reverts directly and through `execute`; `ecdsaOwner` stays zero) |

## Mutants

Six one-line edits of the contract, each run against the unchanged harness. All six fail it, on the check named:

| Mutant | Failing check |
| --- | --- |
| drop `onlySelf` from `sunsetEcdsa` | 9 |
| drop the `ecdsaRetired` guard in `rotateEcdsaOwner` | 14 |
| drop `delete ecdsaOwner` in `sunsetEcdsa` | 12 |
| `sunsetEcdsa` toggles the fuse (`ecdsaRetired = !ecdsaRetired`, no guard) | 13 |
| drop the low-s bound in `_ecdsaValid` | 5 |
| take the PQ-only path before the sunset when the signature is 32 bytes | 6 |

## Limits

- The PQ verifier is a mock that accepts `keccak256(expectedDigest, message)`, as in README section 3. Rejections that depend
  on the verifier, such as checks 18 and 20, hold for this mock only.
- The harness makes one call per step. It does not model EntryPoint batches (see open #89, admission snapshots) or
  EIP-7702 delegation (README section 2 caveat), and it does not touch the ERC-1271 cross-account replay of merged #86.
- No gas figure is claimed. README:97 says stipulated gas constants earn nothing.
- Nothing here is a Lean proof or an EthLib refinement of the bytecode.

## Reproduce

```
mkdir -p h/src h/test && cd h
git show f1196683:baselines/pq-rollup-consensus-and-accounts/contracts/PqSeedRatchetAndHybridAccount.sol > src/PqSeedRatchetAndHybridAccount.sol   # run inside a clone
printf '[profile.default]\nsrc="src"\ntest="test"\nout="out"\nlibs=[]\nevm_version="osaka"\noptimizer=true\noptimizer_runs=200\nsolc_version="0.8.37"\n' > foundry.toml
# save the Solidity block below as test/HybridSunsetChecks.t.sol
forge test -vv
forge inspect HybridPq4337Account deployedBytecode   # 0x + 8,406 hex digits = 4,203 B
```

Mutants: apply one edit at a time to `src/PqSeedRatchetAndHybridAccount.sol`, run `forge test`, restore the file.

| Mutant | Exact edit |
| --- | --- |
| 1 | `function sunsetEcdsa() external onlySelf {` to `function sunsetEcdsa() external {` |
| 2 | delete the line `if (ecdsaRetired) revert EcdsaAlreadyRetired();` inside `rotateEcdsaOwner` |
| 3 | delete the line `delete ecdsaOwner;` |
| 4 | in `sunsetEcdsa`, replace `if (ecdsaRetired) revert EcdsaAlreadyRetired();` and `ecdsaRetired = true;` with `ecdsaRetired = !ecdsaRetired;` |
| 5 | `if (uint256(s) > SECP256K1_HALF_N \|\| (v != 27 && v != 28)) return false;` to `if (v != 27 && v != 28) return false;` |
| 6 | in `_isAuthorized`, `if (ecdsaRetired) {` to `if (ecdsaRetired \|\| signature.length == 32) {` |

## Harness (`test/HybridSunsetChecks.t.sol`)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;
import "../src/PqSeedRatchetAndHybridAccount.sol";

interface Vm {
    function prank(address msgSender) external;
    function sign(uint256 privateKey, bytes32 digest) external pure returns (uint8 v, bytes32 r, bytes32 s);
    function addr(uint256 privateKey) external pure returns (address);
}

// Stand-in PQ verifier: accepts sig == keccak256(expectedDigest, message) (32-byte ABI word).
contract MockPqVerifier is IPqSignatureVerifier {
    bytes32 public expectedDigest;
    function setDigest(bytes32 d) external { expectedDigest = d; }
    function verify(bytes calldata, bytes32 message, bytes calldata signature) external view override returns (bool) {
        if (signature.length < 32) return false;
        return abi.decode(signature, (bytes32)) == keccak256(abi.encodePacked(expectedDigest, message));
    }
}

contract CallTarget { uint256 public counter; function bump() external { counter += 1; } }

contract HybridSunsetChecks {
    Vm constant vm = Vm(address(uint160(uint256(keccak256("hevm cheat code")))));
    uint256 constant N = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141;
    address constant EP = 0x0000000071727De22E5E9d8BAf0edAc6f37da032;
    uint256 constant OWNER_KEY = 1;
    MockPqVerifier pq; HybridPq4337Account acct; CallTarget target;
    bytes32 constant H = keccak256("userop-hash-1");
    uint256 public checks;

    function setUp() public {
        pq = new MockPqVerifier();
        acct = new HybridPq4337Account(EP, IPqSignatureVerifier(address(pq)), vm.addr(OWNER_KEY), hex"0102030405060708090a0b0c0d0e0f10");
        target = new CallTarget();
        pq.setDigest(H);
    }

    function _pqSig() internal pure returns (bytes memory) { return abi.encode(keccak256(abi.encodePacked(H, H))); }
    function _ecdsa(uint256 key) internal pure returns (bytes memory) {
        (uint8 v, bytes32 r, bytes32 s) = vm.sign(key, H);
        return abi.encodePacked(r, s, v);
    }
    function _highS(bytes memory sig) internal pure returns (bytes memory) {
        bytes32 rr; bytes32 ss; uint8 vv;
        assembly { rr := mload(add(sig, 0x20)) ss := mload(add(sig, 0x40)) vv := byte(0, mload(add(sig, 0x60))) }
        return abi.encodePacked(rr, bytes32(N - uint256(ss)), vv == 27 ? uint8(28) : uint8(27));
    }
    function _op(bytes memory sig) internal view returns (PackedUserOperation memory op) {
        op = PackedUserOperation({sender: address(acct), nonce: 0, initCode: hex"",
            callData: abi.encodeCall(HybridPq4337Account.execute, (address(target), 0, abi.encodeCall(CallTarget.bump, ()))),
            accountGasLimits: bytes32(uint256(200_000) << 128 | uint256(200_000)), preVerificationGas: 50_000,
            gasFees: bytes32(uint256(1 gwei) << 128 | uint256(1 gwei)), paymasterAndData: hex"", signature: sig});
    }
    function _validate(bytes memory sig) internal returns (uint256) { vm.prank(EP); return acct.validateUserOp(_op(sig), H, 0); }
    function _ok(bool c, string memory m) internal { require(c, m); checks += 1; }
    function _selfCall(bytes memory cd) internal returns (bool ok) { vm.prank(address(acct)); (ok, ) = address(acct).call(cd); }

    function test_SunsetChecks() public {
        bytes memory hybrid = abi.encode(_ecdsa(OWNER_KEY), _pqSig());
        // Before the sunset: hybrid AND rule.
        _ok(_validate(hybrid) == 0, "1 hybrid accepted");
        _ok(acct.isValidSignature(H, hybrid) == bytes4(0x1626ba7e), "2 hybrid 1271 accepted");
        _ok(_validate(abi.encode(_ecdsa(OWNER_KEY), hex"00")) == 1, "3 ECDSA with bad PQ part rejected");
        _ok(_validate(abi.encode(_ecdsa(2), _pqSig())) == 1, "4 wrong ECDSA key rejected");
        _ok(_validate(abi.encode(_highS(_ecdsa(OWNER_KEY)), _pqSig())) == 1, "5 high-s ECDSA rejected");
        _ok(_validate(_pqSig()) == 1, "6 PQ-only rejected before sunset");
        _ok(_validate(hex"deadbeef") == 1, "7 malformed signature rejected");
        (bool okNotEp, ) = address(acct).call(abi.encodeCall(HybridPq4337Account.validateUserOp, (_op(hybrid), H, 0)));
        _ok(!okNotEp, "8 validateUserOp from non-EntryPoint reverts");
        // Admin is onlySelf.
        (bool a, ) = address(acct).call(abi.encodeCall(HybridPq4337Account.sunsetEcdsa, ()));
        (bool b, ) = address(acct).call(abi.encodeCall(HybridPq4337Account.rotateEcdsaOwner, (address(0xBEEF))));
        (bool c, ) = address(acct).call(abi.encodeCall(HybridPq4337Account.rotatePqKey, (hex"aabb")));
        _ok(!a && !b && !c, "9 external admin calls revert");
        (bool x, ) = address(acct).call(abi.encodeCall(HybridPq4337Account.execute, (address(target), 0, abi.encodeCall(CallTarget.bump, ()))));
        _ok(!x && target.counter() == 0, "10 execute from a third party reverts");
        // Sunset.
        _ok(_selfCall(abi.encodeCall(HybridPq4337Account.sunsetEcdsa, ())), "11 self sunset succeeds");
        _ok(acct.ecdsaRetired() && acct.ecdsaOwner() == address(0), "12 sunset sets fuse and erases owner");
        _ok(!_selfCall(abi.encodeCall(HybridPq4337Account.sunsetEcdsa, ())) && acct.ecdsaRetired(), "13 second sunset reverts, fuse stays");
        _ok(!_selfCall(abi.encodeCall(HybridPq4337Account.rotateEcdsaOwner, (address(0xBEEF)))) && acct.ecdsaOwner() == address(0),
            "14 self rotateEcdsaOwner reverts after sunset, owner stays erased");
        vm.prank(EP);
        (bool viaExec, ) = address(acct).call(abi.encodeCall(HybridPq4337Account.execute,
            (address(acct), 0, abi.encodeCall(HybridPq4337Account.rotateEcdsaOwner, (address(0xBEEF))))));
        _ok(!viaExec && acct.ecdsaOwner() == address(0), "15 rotateEcdsaOwner via execute reverts after sunset");
        // After the sunset: PQ-only rule.
        _ok(_validate(_pqSig()) == 0, "16 PQ-only accepted after sunset");
        _ok(acct.isValidSignature(H, _pqSig()) == bytes4(0x1626ba7e), "17 PQ-only 1271 accepted after sunset");
        _ok(_validate(hybrid) == 1, "18 hybrid encoding rejected after sunset");
        _ok(_validate(_ecdsa(OWNER_KEY)) == 1, "19 bare ECDSA signature rejected after sunset");
        _ok(acct.isValidSignature(H, hybrid) == bytes4(0xffffffff), "20 hybrid 1271 rejected after sunset");
        _ok(_selfCall(abi.encodeCall(HybridPq4337Account.rotatePqKey, (hex"aabbccdd")))
            && keccak256(acct.pqPubKey()) == keccak256(hex"aabbccdd"), "21 self rotatePqKey still works after sunset");
        vm.prank(EP); acct.execute(address(target), 0, abi.encodeCall(CallTarget.bump, ()));
        _ok(target.counter() == 1, "22 EntryPoint execute works after sunset");
        require(checks == 22, "count");
    }
}
```
