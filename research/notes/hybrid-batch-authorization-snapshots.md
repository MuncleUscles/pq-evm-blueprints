# Hybrid sunset authorization is an admission-snapshot property

Integration note for W3D.Erc4337HybridSunsetAccount, 2026-12-05. This is a reproducible scope correction, not a cryptographic break or a closure of the bytecode-refinement node.

## Result and sources

The baseline validates credentials in `validateUserOp`, but `execute` checks only whether the caller is EntryPoint or the account itself. EntryPoint v0.7 validates **all** operations before executing any. Therefore a key rotation cannot revoke another operation already validated earlier in the same bundle. Likewise, a pre-sunset hybrid envelope can execute after sunset although that same envelope no longer passes the current decoder. Neither observation supplies an ECDSA-only authorization: both signatures were required at admission.

Pinned sources:

- [Account, lines 275–342](https://github.com/MuncleUscles/pq-evm-blueprints/blob/9c20dbed771fe8d9e5be9d6df8f0515a1dbc0141/baselines/pq-rollup-consensus-and-accounts/contracts/PqSeedRatchetAndHybridAccount.sol#L275). SHA-256 `f86439cdcaa6a56395fb8ca9acc0644c396a14571b95010f640db66230a0e859`.
- [EntryPoint handleOps, lines 174–206](https://github.com/eth-infinitism/account-abstraction/blob/7af70c8993a6f42973f520ae0752386a5032abe7/contracts/core/EntryPoint.sol#L174): validation loop followed by execution loop. This sequencing is prior art, not a new ERC-4337 vulnerability.
- [HybridSunsetNoBypass](https://github.com/MuncleUscles/pq-evm-blueprints/blob/9c20dbed771fe8d9e5be9d6df8f0515a1dbc0141/baselines/pq-rollup-consensus-and-accounts/lean/PqRollupConsensusSpec.lean#L330) requires authorization of a state-changing transition. Instantiation must identify **which** authorization snapshot its credential fields denote.

## Exact traces and corrected obligation

Deploy the unchanged account with the official EntryPoint and a pure deterministic verifier fixture. Sign distinct, consecutive-nonce operations A and B under the initial credentials. A self-calls `rotatePqKey(newKey)`; B calls `Marker.mark()`. Submit `[A,B]` to real `EntryPoint.handleOps`. Both success events are true and the marker increments. Afterwards `isValidSignature(hashB,sigB)` returns `0xffffffff` under the new key. A fresh old-key operation is rejected by EntryPoint. Thus the current-state authorization predicate cannot characterize all execution transitions without admission state.

Repeat with A self-calling `sunsetEcdsa()`. B's hybrid-encoded operation executes after retirement, while that envelope is now rejected by ERC-1271. A fresh PQ-only operation succeeds. Controls reject outsider admin/execute calls and ECDSA-only signatures.

For bytecode refinement, model a trusted EntryPoint, its validation phase, and an admission record `(account, userOpHash, nonce, credentialState)` consumed at execution. Prove PQ authorization **at admission**, monotonic retirement, and erased-owner persistence separately. Do not silently equate admission credentials with fresh verification under current storage. The constructor also requires a trusted EntryPoint premise. These are specification obligations, not kernel-checked results here.

If immediate revocation within a bundle is desired, a possible design is an account authorization epoch included in signed `executeWithEpoch` calldata and checked again during execution; increment it on key changes and sunset. That intentionally invalidates later operations admitted in the old epoch. It requires implementation and verification and is not tested or claimed as a completed repair here. Simply changing signature decoding during validation does not revalidate queued operations.

## Reproduce

In an empty directory, install `solc@0.8.37 ethers@6.16.0 @ethereumjs/vm@10.1.0 @ethereumjs/common@10.1.0 @ethereumjs/util@10.1.0 @account-abstraction/contracts@0.7.0 @openzeppelin/contracts@5.6.1` with `npm install --ignore-scripts --save-exact`. Download the pinned account source above as `Baseline.sol`, save the code below as `audit.mjs`, and run `node audit.mjs`. Expected: all assertions pass and the three result groups report true. The test compiles both actual contracts; it does not replace EntryPoint with a fake caller. It uses zero gas prices, no paymaster, and consecutive nonces, isolating validation order. Shanghai execution establishes behavior, not a Glamsterdam/revm gas result. The mock PQ verifier isolates control flow and establishes no SPHINCS-/QROM security. No six-kernel proof, production exploit, payout claim, Safe guard, or EIP-7702 closure is asserted.

```javascript
import fs from 'node:fs';
import path from 'node:path';
import assert from 'node:assert/strict';
import solc from 'solc';
import {Interface, AbiCoder, SigningKey, computeAddress, solidityPackedKeccak256, concat, toBeHex} from 'ethers';
import {Common, Mainnet, Hardfork} from '@ethereumjs/common';
import {createVM} from '@ethereumjs/vm';
import {Account, createAddressFromString, hexToBytes, bytesToHex} from '@ethereumjs/util';

const root=path.dirname(new URL(import.meta.url).pathname);
const baseline=fs.readFileSync(process.env.BASELINE_FILE || path.join(root,'Baseline.sol'),'utf8');
const epPath='@account-abstraction/contracts/core/EntryPoint.sol';
const mocks=`// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;
contract TestVerifier {
 function verify(bytes calldata pk,bytes32 message,bytes calldata sig) external pure returns(bool) {
  return sig.length==32 && bytes32(sig)==keccak256(abi.encodePacked(pk,message));
 }
}
contract Marker { uint256 public count; function mark() external { count++; } }
`;
const input={language:'Solidity',sources:{'Baseline.sol':{content:baseline},[epPath]:{content:fs.readFileSync(path.join(root,'node_modules',epPath),'utf8')},'Mocks.sol':{content:mocks}},settings:{optimizer:{enabled:true,runs:200},evmVersion:'shanghai',outputSelection:{'*':{'*':['abi','evm.bytecode.object']}}}};
const output=JSON.parse(solc.compile(JSON.stringify(input),{import:p=>{try{return {contents:fs.readFileSync(path.join(root,'node_modules',p),'utf8')}}catch{return {error:'Missing '+p}}}}));
const errors=(output.errors||[]).filter(e=>e.severity==='error');
assert.equal(errors.length,0,errors.map(e=>e.formattedMessage).join('\n'));
const vm=await createVM({common:new Common({chain:Mainnet,hardfork:Hardfork.Shanghai})});
const caller=createAddressFromString('0x10000000000000000000000000000000000000aa');
await vm.stateManager.putAccount(caller,new Account(0n,10n**22n));
const abi=AbiCoder.defaultAbiCoder();
async function raw(to,data){return vm.evm.runCall({caller,origin:caller,...(to?{to:createAddressFromString(to)}:{}),data:hexToBytes(data),gasLimit:30_000_000n});}
async function deploy(file,name,args=[]){
 const c=output.contracts[file][name], iface=new Interface(c.abi);
 const r=await raw(null,'0x'+c.evm.bytecode.object+iface.encodeDeploy(args).slice(2));
 assert.equal(r.execResult.exceptionError,undefined,'Deployment '+name+': '+r.execResult.exceptionError);
 return {address:r.createdAddress.toString(),iface};
}
async function call(c,method,args=[],allowFailure=false){
 const r=await raw(c.address,c.iface.encodeFunctionData(method,args));
 if(!allowFailure)assert.equal(r.execResult.exceptionError,undefined,method+': '+r.execResult.exceptionError+' '+bytesToHex(r.execResult.returnValue));
 return r;
}
async function read(c,method,args=[]){const r=await call(c,method,args);return c.iface.decodeFunctionResult(method,bytesToHex(r.execResult.returnValue));}
const ep=await deploy(epPath,'EntryPoint');
const verifier=await deploy('Mocks.sol','TestVerifier');
const marker=await deploy('Mocks.sol','Marker');
const signer=new SigningKey('0x'+'00'.repeat(31)+'01');
const owner=computeAddress(signer.publicKey), oldKey='0x01020304', newKey='0x05060708';
async function account(){return deploy('Baseline.sol','HybridPq4337Account',[ep.address,verifier.address,owner,oldKey]);}
function op(account,nonce,callData){return {sender:account.address,nonce:BigInt(nonce),initCode:'0x',callData,accountGasLimits:concat([toBeHex(1_000_000,16),toBeHex(1_000_000,16)]),preVerificationGas:100_000n,gasFees:toBeHex(0,32),paymasterAndData:'0x',signature:'0x'};}
async function sign(op,key=oldKey,pqOnly=false){
 const hash=(await read(ep,'getUserOpHash',[op]))[0];
 const pq=solidityPackedKeccak256(['bytes','bytes32'],[key,hash]);
 op.signature=pqOnly?pq:abi.encode(['bytes','bytes'],[signer.sign(hash).serialized,pq]);
 return hash;
}
function exec(account,target,data){return account.iface.encodeFunctionData('execute',[target,0,data]);}
const results=[];
async function batch(ops){
 const r=await call(ep,'handleOps',[ops,caller.toString()]);
 const events=r.execResult.logs.flatMap(l=>{try {const e=ep.iface.parseLog({topics:l[1].map(bytesToHex),data:bytesToHex(l[2])});return e?.name==='UserOperationEvent'?[e.args.success]:[];} catch{return [];}});
 assert.equal(events.length,ops.length);assert(events.every(Boolean));return events;
}

const a=await account();
const first=op(a,0,exec(a,a.address,a.iface.encodeFunctionData('rotatePqKey',[newKey])));
const second=op(a,1,exec(a,marker.address,marker.iface.encodeFunctionData('mark')));
await sign(first);const secondHash=await sign(second);
assert.equal((await read(a,'isValidSignature',[secondHash,second.signature]))[0],'0x1626ba7e');
await batch([first,second]);
assert.equal((await read(a,'pqPubKey'))[0],newKey);
assert.equal((await read(marker,'count'))[0],1n);
assert.equal((await read(a,'isValidSignature',[secondHash,second.signature]))[0],'0xffffffff');
const stale=op(a,2,exec(a,marker.address,marker.iface.encodeFunctionData('mark')));await sign(stale);
const failed=await call(ep,'handleOps',[[stale],caller.toString()],true);
assert(failed.execResult.exceptionError);
assert.equal((await read(marker,'count'))[0],1n);
results.push({case:'PQ rotation in a batch',bothUserOpsSucceeded:true,laterCallExecutedUnderPriorKey:true,priorSignatureCurrentlyRejected:true,freshBatchWithPriorKeyReverted:true});

const b=await account();
const sunset=op(b,0,exec(b,b.address,b.iface.encodeFunctionData('sunsetEcdsa')));
const after=op(b,1,exec(b,marker.address,marker.iface.encodeFunctionData('mark')));
await sign(sunset);const afterHash=await sign(after);
await batch([sunset,after]);
assert.equal((await read(b,'ecdsaRetired'))[0],true);
assert.equal((await read(b,'ecdsaOwner'))[0],'0x0000000000000000000000000000000000000000');
assert.equal((await read(b,'isValidSignature',[afterHash,after.signature]))[0],'0xffffffff');
assert.equal((await read(marker,'count'))[0],2n);
const fresh=op(b,2,exec(b,marker.address,marker.iface.encodeFunctionData('mark')));await sign(fresh,oldKey,true);await batch([fresh]);
assert.equal((await read(marker,'count'))[0],3n);
results.push({case:'Sunset in a batch',bothHybridUserOpsSucceeded:true,retired:true,ownerErased:true,laterHybridEnvelopeCurrentlyRejected:true,freshPqOnlyUserOpSucceeded:true});

for(const [method,args] of [['sunsetEcdsa',[]],['rotatePqKey',[oldKey]],['rotateEcdsaOwner',[owner]],['execute',[marker.address,0,marker.iface.encodeFunctionData('mark')]]]) {
 assert((await call(b,method,args,true)).execResult.exceptionError);
}
const h=toBeHex(123,32), ecdsaOnly=signer.sign(h).serialized;
assert.equal((await read(b,'isValidSignature',[h,ecdsaOnly]))[0],'0xffffffff');
const c=await account();
assert.equal((await read(c,'isValidSignature',[h,abi.encode(['bytes','bytes'],[ecdsaOnly,'0x'])]))[0],'0xffffffff');
results.push({case:'Control checks',directAdminAndExecuteRejected:true,ecdsaOnlyRejectedInBothPhases:true});
console.log(JSON.stringify({solc:solc.version(),evm:'Shanghai; behavior test, no gas claim',entryPointPackage:'@account-abstraction/contracts@0.7.0',mockPq:'deterministic hash fixture; no cryptographic-security claim',results},null,2));

```
