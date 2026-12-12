# The published LeanPcs8288Verifier gas does not reproduce: three numbers, one measurement

The Wave 3 baseline records `6,644,467` Glamsterdam gas for the `MCA-128` profile at `B = 1`, split in the prose as `5,789,363` execution and `855,104` calldata, and independently records `6,641,037` in `artifacts/leanpcs-8288-128bit.evm-artifact.v1.json` as `5,781,837 + 859,200`. Re-measuring the same published bytecode against the same published vectors on a stock `revm` gives a third value, and the three do not agree.

## What was measured

- Runtime bytecode: `artifacts/leanpcs-8288-128bit.evm-artifact.v1.json`, `runtimeHex`, 10,134 bytes (matches the recorded `runtimeByteLength`).
- Calldata: `artifacts/vectors.json`, `mca128[b]` and `johnson128[b]`, ABI-encoded for `verify8288Batch(bytes32,uint32,bytes)` and `verify8288BatchProfile(bytes32,uint32,uint8,bytes)`.
- Harness: `anvil` 1.10.1 (revm), bytecode installed with `anvil_setCode`, gas from `eth_estimateGas` minus the 21,000 transaction base and minus 16 gas per calldata byte.
- The verification itself passes: `eth_call` returns `true` for every published vector, so this is a successful execution, not a revert.

| profile | B | calldata B | exec measured | exec artifact | Δ | total measured | total artifact |
|---|---:|---:|---:|---:|---:|---:|---:|
| mca128 | 1 | 53,700 | 5,767,424 | 5,781,837 | −14,413 | 6,626,624 | 6,641,037 |
| mca128 | 32 | 54,116 | 5,772,079 | 5,786,854 | −14,775 | 6,637,935 | 6,652,710 |
| mca128 | 64 | 53,508 | 5,770,349 | 5,784,479 | −14,130 | 6,626,477 | 6,640,607 |
| mca128 | 128 | 53,380 | 5,756,538 | 5,771,472 | −14,934 | 6,610,618 | 6,625,552 |
| mca128 | 256 | 53,668 | 5,775,698 | 5,790,467 | −14,769 | 6,634,386 | 6,649,155 |
| johnson128 | 1 | 86,756 | 9,324,035 | 9,344,042 | −20,007 | 10,712,131 | 10,732,138 |
| johnson128 | 64 | 86,756 | 9,323,574 | 9,343,389 | −19,815 | 10,711,670 | 10,731,485 |

The gap is not a hardfork artefact: `--hardfork osaka`, `prague` and `cancun` return byte-identical `gasUsed`, and the calldata lengths match the artifact's `calldataBytes` exactly for every row, so the inputs are the published ones.

## Where the prose figure comes from

`5,767,424 + 21,000 = 5,788,424`, which is `939` below the prose `5,789,363` and far from the artifact's `5,781,837`. The prose pair is therefore most likely an intrinsic-inclusive execution count, while its calldata term is added on top of it — the 21,000 base is then paid twice relative to a pure execution figure, and the artifact's pair omits it once. Under the strict definition the artifact uses (execution only, calldata priced separately at 16 gas/byte), the correct record for `B = 1` is `5,767,424 + 859,200 = 6,626,624`, and the transaction-level total including the base is `6,647,624`.

The two records also disagree about the proof itself: `53,554` proof bytes in the artifact against `855,104 / 16 = 53,444` bytes implied by the prose, a 110-byte difference in the witness and 256 bytes in the padded calldata.

## What this changes and what it does not

The `B*` crossover is unchanged: `6,626,624 / 25,000 = 265.06`, so the first batch size with at most 25,000 gas per claim is still 266, exactly as published. The amortized figure at `B = 64` moves from `103,759` to `103,538` gas per claim, and the ladder's starting point moves by `0.2%`. A later rung that claims to cross `1,500,000` gas would be unaffected by this magnitude, so nothing in the Wave 3 ladder collapses — but the recorded baseline is not reproducible as written, and a reader comparing a candidate against `6,644,467` is comparing against a number that no harness produces.

This note is a measurement audit, not an optimisation: it does not improve on the verifier, does not touch soundness, and claims nothing about the `revm` version the authors used. If their harness included an additional warm-up, precompile or account-access cost that a plain `anvil` deployment does not charge, the difference should be stated in the artifact, because in its current form the record cannot be reproduced from the files that ship with it.

## Reproduction

Requires `anvil` (Foundry) and the baseline checkout; no network access.

```python
import json, subprocess, time, urllib.request
ART = "baselines/evm-leanpcs-verifier/artifacts"
PORT, CALLER = 8551, "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266"
SEL = {"mca128": "83473f9f", "johnson128": "43ddb216"}

def rpc(m, p):
    r = urllib.request.Request(f"http://127.0.0.1:{PORT}", data=json.dumps(
        {"jsonrpc": "2.0", "id": 1, "method": m, "params": p}).encode(),
        headers={"Content-Type": "application/json"})
    o = json.loads(urllib.request.urlopen(r, timeout=180).read())
    if "error" in o: raise RuntimeError(o["error"])
    return o["result"]

def enc(dh, cc, prof, proof, out_len):
    d = bytes.fromhex(proof[2:]); pad = d + b"\x00" * ((-len(d)) % 32)
    head = dh[2:].rjust(64, "0") + f"{cc:064x}"
    if prof == "johnson128": head += f"{2:064x}"
    head += f"{out_len:064x}"
    return "0x" + SEL[prof] + head + f"{len(d):064x}" + pad.hex()

art = json.load(open(f"{ART}/leanpcs-8288-128bit.evm-artifact.v1.json"))
vec = json.load(open(f"{ART}/vectors.json"))
p = subprocess.Popen(["anvil", "--port", str(PORT), "--silent", "--hardfork", "prague"],
                     stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
try:
    for _ in range(60):
        try: rpc("web3_clientVersion", []); break
        except Exception: time.sleep(0.5)
    a = "0x0000000000000000000000000000000000000bEE"
    rpc("anvil_setCode", [a, art["runtimeHex"]]); rpc("anvil_setBalance", [CALLER, hex(10**22)])
    for prof in ("mca128", "johnson128"):
        for b, rec in sorted(art["glamsterdamBenchmarks"][prof].items(), key=lambda kv: int(kv[0])):
            v = vec[prof][b]
            cd = enc(v["depsHash"], int(v["claimCount"]), prof, v["whirProofHex"], 0x60 if prof == "mca128" else 0x80)
            used = int(rpc("eth_estimateGas", [{"from": CALLER, "to": a, "data": cd}]), 16)
            cdb = len(cd) // 2 - 1; cdg = 16 * cdb
            print(prof, b, cdb, used - 21000 - cdg, rec["execGas"], (used - 21000 - cdg) + cdg, rec["totalGlamGas"])
finally:
    p.terminate()
```
