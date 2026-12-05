# LeanPcs8288Verifier: overlapping index windows cap round 0, and an 80-query memory layout blocks proven 128-bit schedules

Track `pq-evm-blueprints`, Challenge II-B/II-C. Bytecode-level follow-up to pr-16 (which made no gas/bytecode claim). All lines refer to `baselines/evm-leanpcs-verifier/contracts/LeanPcs8288Verifier.sol` at main `62577ac8`. Every figure comes from the script below, which replays all 11 proofs in `artifacts/vectors.json` (every Fiat-Shamir index, Merkle multiproof to the root, and PoW).

## 1. Query sampler: overlapping windows (L331-355)

`squeezeIndices` takes candidate `s` as `(h >> 16s) & (2^D - 1)` for `s = 0..15` (L341). Here `D` is the Merkle depth: 17 in MCA-128 round 0 and 18 in Johnson-128 round 0 (L686-694). For `D > 16`, candidates `s` and `s+1` share `w = D - 16` hash bits, and slot 15 sees only bits 240-255, so it is below `2^16`. Rounds 1-2 (`D <= 15`) are unaffected.

The calculator charges `b^q` for `q` uniform queries, with `b = rho` (MCA) or `sqrt(rho)` (Johnson). A prover can choose the agreeing leaf set `S` of density `b`.
- **Johnson-128.** `S = {x : bit0 = bit16 = 0}` has density 1/4, but all candidates in `S` only needs hash bits `0, 16, 32, ...` to be zero. That is 1 bit per query instead of 2. For q = 56: `2^-57`, not `2^-112`.
- **MCA-128.** Adding bit 1 (density 1/8) gives `2^-73`, not `2^-108`.
- **Monte Carlo check** on the transcribed sampler: `log2 P[4 candidates in S]` is about -5.0; the uniform value is -8.

Putting these values back into a transcription of `soundness.mjs` (as in pr-16) gives MCA-128 **at most 95.0 bits** and Johnson-128 **at most 79.0 bits**. The calculator says 128.22 and 128.61. A Cauchy-Schwarz bound over the disjoint even- and odd-slot windows shows the round-0 term keeps at least 53 bits before grinding (75.0 total for Johnson). So the round-0 query exponent falls from 108 to between 53 and 73 (MCA) and from 112 to between 53 and 57 (Johnson).

**Fix:** use windows with stride `>= D`, for example 14 disjoint 18-bit windows per hash; this costs a few extra Keccak calls. README hotspot 5 treats `squeezeIndices` only as a gas cost.

## 2. 80-query cap (memory map L141-160)

Each per-query array has 80 32-byte slots: `qIndices` 0x1000, `shiftPts0/1/2` 0x1a00/0x2400/0x2e00, `activeIdx`/`activeHash` 0x3800/0x4200 and `foldedVals` 0x4c00. `finalCoeffs` sits at 0x5600. Nothing checks `numQ` (L678), and the profiles are hard-coded at L516-536. All eight bases appear as `PUSH2` immediates in the compiled runtime.

At `q >= 80`, slot `k` lands in the next array's slot `k - 80`. The script tracks writes and reads in order. (56,45,37) and (80,80,80) are clean. Reads that see another array's write:
- Round 0, `q = 81`: `qIdx[80]` is read at L702 after `shiftPts0[0]` (L718) overwrote it. `shiftPts0[80]`, read at L825, is overwritten by `shiftPts1[0]`.
- Every round: `activeIdx[k >= 80]` (L707) overwrites `activeHash[k - 80]`, and `activeHash[k >= 80]` overwrites `foldedVals`, which L736 reads.
- Round 2: `foldedVals[k >= 80]` overwrites `finalCoeffs` (loaded at L654-660, read at L754), and `shiftPts2[k >= 80]` overwrites `activeIdx`.

Honest proofs are then rejected; no malicious-prover claim is made.

**Consequence.** pr-16's proven unique-decoding minima, (118,113,110) / (109,104,103) / (129,118,114) / (119,110,105), all need at least 103 queries in every round. None of them can be instantiated by changing constants. With one grinding value for all rounds (the contract has a single `powShift`, L673), the smallest grinding that keeps every round at 80 or fewer queries is **56 bits** at the Johnson domains, with (80,77,77). At the MCA domains it is **62 bits**, with (80,75,74). One bit less is infeasible in both cases.

## 3. Exact proof bytes and calldata gas

From the parse at L550-805, proof bytes = `2546 + 320 Q + 32 sib` (with `finalVars = 6`; `926 + ...` for M1). All 11 proofs are consumed exactly. Sibling counts per round are measured, for example MCA B=1 (398,225,121). The exact expected sibling count for `q` distinct uniform leaves gives (394.6,226.5,125.9) for MCA and (633.7,388.8,220.3) for Johnson. The measured means are (387,225.4,124.4) and (635,385.4,222.4). ABI bytes for `verify8288BatchProfile` = `164 + ceil32(proof)`, at 16 gas/byte:

| Schedule | Q | E[proof B] | calldata gas | exec gas (estimate only) |
|---|---|---|---|---|
| MCA-128 | 85 | 53,650 | 861,248 | 5,781,586 (measured) |
| Johnson-128 | 138 | 86,477 | 1,386,560 | 9,343,661 (measured) |
| UD g22, J domains | 341 | 192,296 | 3,079,744 | ~22,987,080 |
| UD g22, MCA domains | 361 | 191,796 | 3,071,552 | ~24,331,260 |
| UD g56 cap-80 | 234 | 136,552 | 2,187,840 | ~15,795,721 |

The execution figures are only a linear interpolation between the two measured B=1 points (67,209 gas/query). They omit the quadratic dedup/sort loops, depth changes and memory growth.

Calldata alone for the 341/361-query schedules is about 12 times the Rung-3 calldata target (250,000 gas). If the execution estimate holds, execution plus calldata for every UD row exceeds the EIP-7825 per-transaction cap of 16,777,216 gas (`ethereum/EIPs@2531ce0`, eip-7825.md L35-42).

## Overlap and limits

- **Overlap:** pr-14 (fold arithmetic), pr-15 (calculator query budgets) and pr-16 (proximity gaps, UD counts) do not touch the sampler, memory map or proof bytes; open #3, #6, #8, #11, #13 concern other components.
- **Attack bound:** index collisions are ignored, and Fiat-Shamir/QROM is not analysed.
- **Optimality:** the attack sets are explicit, not proven optimal. Johnson's round-0 query term lies between 53 and 57 bits.
- **Testing:** no prover or modified contract was run; Section 2 is a byte-exact source trace, not an EVM run. This is a benchmark baseline, not a deployed system.

## Reproduction

`python3 -I q.py vectors.json leanpcs-8288-128bit.evm-artifact.v1.json` (~4 s) prints PASS.

```python
# python3 -I q.py vectors.json leanpcs-8288-128bit.evm-artifact.v1.json  (pycryptodome; both from
# baselines/evm-leanpcs-verifier/artifacts/ at main 62577ac8)
import json,sys,os
from math import comb,log2
from fractions import Fraction as Fr
from Crypto.Hash import keccak
H=lambda b:keccak.new(digest_bits=256,data=b).digest()
I=lambda b:int.from_bytes(b,'big')
def idx(st,q,D):  # squeezeIndices L331-355
    out=[]
    while len(out)<q:
        h=I(H(st+b'\2'));st=H(st+b'\0')
        for s in range(16):
            c=(h>>16*s)&(2**D-1)
            if len(out)<q and c not in out:out.append(c)
    return st,out
PR={0:((4,3,2),(11,7,3),0,16),1:((36,27,22),(17,14,11),6,22),2:((56,45,37),(18,15,12),6,22)}
def replay(pid,deps,cc,pf):  # transcript + Merkle multiproof, L550-760
    Q,D,fv,g=PR[pid];p=0
    def rd(n):
        nonlocal p;p+=n;assert p<=len(pf);return pf[p-n:p]
    sq=lambda st:H(st+b'\0')
    st=sq(H(b'leanPCS-WHIR-KoalaBear5-v2'+bytes([pid])+deps+cc.to_bytes(4,'big')))
    root=rd(32);st=H(sq(sq(H(st+root)))+rd(20));sib=[]
    for r in range(3):
        for _ in range(4):st=sq(H(st+rd(60)))
        if r<2:nx=rd(32);st=H(sq(H(st+nx))+rd(20))
        else:st=H(st+rd(20<<fv))
        st=H(st+rd(8));assert I(st)>>256-g==0
        st,ix=idx(st,Q[r],D[r]);a=sorted(zip(ix,[H(rd(320)) for _ in ix]))
        n=I(rd(2));S=[rd(32) for _ in range(n)];sib.append(n)
        for _ in range(D[r]):
            o=[];i=0
            while i<len(a):
                x,h=a[i]
                if i+1<len(a) and a[i+1][0]>>1==x>>1:o.append((x>>1,H(h+a[i+1][1])));i+=2
                else:s=S.pop(0);o.append((x>>1,H(h+s) if x%2==0 else H(s+h)));i+=1
            a=o
        assert not S and a==[(0,root)]
        if r<2:st=sq(st);root=nx
    for _ in range(fv):st=sq(H(st+rd(60)))
    assert p==len(pf);return sib
A=bytes.fromhex(json.load(open(sys.argv[2]))['runtimeHex'][2:]);pc=0;P2=set()
while pc<len(A):
    o=A[pc];n=o-0x5f if 0x60<=o<0x80 else 0
    if n==2:P2.add(I(A[pc+1:pc+3]))
    pc+=1+n
assert {0x1000,0x1a00,0x2400,0x2e00,0x3800,0x4200,0x4c00,0x5600}<=P2  # bases survive in the compiled runtime
FIX=lambda fv:52+720+104+(20<<fv)+24+6+60*fv
V=json.load(open(sys.argv[1]))
for k,pid in(('m1Toy',0),('mca128',1),('johnson128',2)):
    for b,v in V[k].items():
        pf=bytes.fromhex(v['whirProofHex'][2:]);s=replay(pid,bytes.fromhex(v['depsHash'][2:]),int(v['claimCount']),pf)
        assert len(pf)==int(v['whirProofBytes'])==FIX(PR[pid][2])+320*sum(PR[pid][0])+32*sum(s);print(k,b,len(pf),s)
def es(q,D):  # exact E[siblings], q distinct uniform leaves, depth D
    N=2**D;return sum(Fr(2**(D-h)*(comb(N-2**h,q)-comb(N-2**(h+1),q)),comb(N,q)) for h in range(D))
def trace(Q):  # memory map L141-160: which read sees a foreign write
    B=dict(qi=0x1000,s0=0x1a00,s1=0x2400,s2=0x2e00,ai=0x3800,ah=0x4200,fo=0x4c00,fc=0x5600);m={};bad=set()
    def w(n,i):m[B[n]+32*i]=(n,i)
    def r(n,i,L):
        if m.get(B[n]+32*i)!=(n,i):bad.add((L,n,m.get(B[n]+32*i,('?',))[0]))
    for d,q in enumerate(Q):
        if d==2:[w('fc',i) for i in range(64)]
        for k in range(q):[r('qi',j,344) for j in range(k)];w('qi',k)
        for k in range(q):r('qi',k,702);w('ai',k);w('ah',k);w('fo',k);w('s%d'%d,k)
        for k in range(q):r('ai',k,360);r('ah',k,361)
        for k in range(q):w('ai',k);w('ah',k)
        for k in range(q):
            r('fo',k,736)
            if d==2:r('s2',k,754);[r('fc',i,754) for i in range(64)]
    [r('s0',k,825) for k in range(Q[0])];[r('s1',k,836) for k in range(Q[1])];return sorted(bad)
assert trace((80,80,80))==[] and trace((56,45,37))==[]
for Q in((81,1,1),(1,81,1),(1,1,81)):print(Q,trace(Q))
P=2130706433;F=P**5;LF=log2(F)
def ud(dom,g,cap):  # pr-16 UD model, exact; min total, all q_i<=cap
    f=sum(Fr(2**(dom[i]-s)+3,F) for i in range(3) for s in range(1,5))+sum(Fr(2**(18-4*i),2*F)+Fr(401,F) for i in(1,2))
    Bd=Fr(1,2**128)-f;D=30*cap+g;lim=Bd.numerator*2**D//Bd.denominator
    t=[[(2**29+2**(29-dom[i]+18-4*i)+1)**q<<D-30*q-g for q in range(cap+1)] for i in range(3)];best=None
    for a in range(cap+1):
        for b in range(cap+1):
            rem=lim-t[0][a]-t[1][b];c=next((c for c in range(cap+1) if t[2][c]<=rem),None)
            if rem>=0 and c is not None and(best is None or a+b+c<sum(best)):best=(a,b,c)
    return best
assert ud([22,19,16],22,200)==(118,113,110) and ud([21,18,15],30,200)==(119,110,105)
for dom,g in(([22,19,16],56),([21,18,15],62)):assert ud(dom,g-1,80) is None;print(dom,g,ud(dom,g,80))
M,J=5781586,9343661;sl=Fr(J-M,138-85)
for n,Q,D in(('MCA',(36,27,22),(17,14,11)),('J',(56,45,37),(18,15,12)),('UD341',(118,113,110),(18,15,12)),('UD361',(129,118,114),(17,14,11)),('UD234',(80,77,77),(18,15,12))):
    pb=FIX(6)+320*sum(Q)+32*sum(es(q,d) for q,d in zip(Q,D));ab=164+32*-(-pb//32)
    print(n,round(float(pb)),ab,16*ab,'exec~',round(M+(sum(Q)-85)*sl))
def att(q,J):  # S={x: bits J zero}: P = 2^-(#distinct hash bits <256 forced)
    return sum(len({16*s+j for s in range(min(16,q-16*h)) for j in J}-set(range(256,300))) for h in range(-(-q//16)))
def cs(q,b,w):  # Cauchy-Schwarz, even/odd slots; slot 15 < 2^16
    e=sum(i%16%2==0 for i in range(q));t=sum(i%16==15 for i in range(q))
    return (q-t)/2*log2(1/b)+t/2*log2(1/min(1,b*2**w))
def calc(dom,q,base,r0):  # soundness.mjs (pr-16 transcription), r0 overridden
    e=sum((2**-(r0+22) if i==0 else base(2.0**(18-4*i-dom[i]))**q[i]*2**-22)+2**-(LF-4-dom[i])+2**(18-4*i-LF)+2**(3-LF) for i in range(3))
    return round(-log2(e+12*2**-LF),2)
a1,a2=att(36,(0,1,16)),att(56,(0,16));assert(a1,a2)==(73,57)
print('MCA r0',108,a1,round(cs(36,1/8,1),2),calc([21,18,15],(36,27,22),lambda r:r,108),calc([21,18,15],(36,27,22),lambda r:r,a1))
print('J r0',112,a2,round(cs(56,1/4,2),2),calc([22,19,16],(56,45,37),lambda r:r**.5,112),calc([22,19,16],(56,45,37),lambda r:r**.5,a2),calc([22,19,16],(56,45,37),lambda r:r**.5,cs(56,1/4,2)))
N=1<<18;h=sum(all(x&1==0 and x>>16&1==0 for x in idx(os.urandom(32),4,18)[1]) for _ in range(N))
print('MC log2 P[4 in S]',round(log2(h/N),2),'model -5, uniform -8');print('PASS')
```
