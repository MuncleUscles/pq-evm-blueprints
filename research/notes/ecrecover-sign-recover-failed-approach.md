# Diagnostic note: the sign-to-recover reference is nanoda-fatal

## Target

Milestone `ethlib-eip8151-ecrecover-optin-isolation` (+2200 pts),
track `MuncleUscles/pq-evm-blueprints`, statement hash
`66666ab552a884abeb78a6571c81721db8b0e2d4554120064219f068b73f024c`,
theorem `processMessage_ecrecover_eip8151_optin_isolation`,
over `ethereum/EthLib@7e6e4b91`, under Policy v7 (Lean 4.36.0,
hosted six-kernel preflight suite, 1,100 s cap).

The enrolled statement is a conjunction. Part (a) is pure ECDSA
correctness: `Ecdsa.sign` followed by
`Precompiles.Ecrecover.outputSigner` returns the signer's address.
Part (b) is end-to-end `processMessage` execution over precompile
`0x01`. This note concerns part (a) only.

## Claim (scoped)

Part (a) is **not feasible via any library route tested here under
Policy v7 as pinned**. The reference to the sign-to-recover theorem
itself — not the imports, not the tactics — is what the nanoda kernel
rejects. This is a deliberately scoped claim: it does not assert that
no proof of part (a) exists in principle.

## The experiment: three probes, one variable each

All three probes were run as public preflight probes against
upstream/research (base `d7e4f733`, the research head at the time;
the earlier probes used base `3ea38c37`). Each probe is a separate
lemma PR, never signed, never submitted.

| Probe | Content | Preflight | Verdict |
|---|---|---|---|
| #453 `ethlib-eip8151-ecrecover-import-smoke` | The three enrolled imports only (`Proofs.Secp256k1.Sign`, `Proofs.Evm.Call.MessageCall`, `Proofs.Evm.Precompiles.Ecrecover`), trivial `rfl` lemmas forcing the modules to load, main theorem `True` | 6/6 checkers, **25 s** / 1100 s (Actions run 48223661654) | **PASS** |
| #454 `ethlib-eip8151-ecrecover-ecdsa-correctness` | Part (a) verbatim as a standalone lemma (`EcrecoverEcdsaCorrectness.ecdsa_sign_outputSigner`), proved from `recover_sign_rfc6979` + `compute_callData` + `output_of_recover` + `outputSigner_ofAddress`, with `simp`/`omega` for the small bounds | **305 s** verifier time (run 48224879810) | **FAIL** — `Kernel nanoda rejected serialized proof: Isolated stage rejected input: ` (empty) |
| #455 `ethlib-eip8151-ecrecover-recover-probe` | A lemma whose statement is exactly `recover_sign_rfc6979`, proved by direct application, **zero tactics** (no `simp`, `omega`, `decide`, or `rewrite`) | **294 s** verifier time (run 48226991803) | **FAIL** — the identical empty nanoda rejection |

### Why this is a bisection, not a sweep

Each probe holds everything constant except one factor:

- **#453 isolates the imports.** It loads exactly the three enrolled
  modules with a trivial proof. Passing in 25 s kills the leading
  hypothesis that the import closure itself exceeds the nanoda budget
  — the hypothesis the track's EL-A1 note (#413) made plausible, since
  the same import pulls in `MulAdd.commonJointTable_spec` /
  `Montgomery.scanProductDiff_spec` (~4.84M export nodes). That
  prediction turned out wrong for this milestone: the imports are
  clean.
- **#454 isolates the real proof.** It is part (a) proved the natural
  way, through the library's sign-to-recover theorem. It fails with
  the same empty nanoda rejection that killed the earlier attempts
  #405 (287 s) and #406 (361 s).
- **#455 isolates the reference.** It keeps the statement of
  `recover_sign_rfc6979` and removes every tactic. It fails
  identically. With zero tactics in the proof, the tactics cannot be
  the cause; with #453 passing, the imports cannot be the cause. The
  only remaining factor is the reference to the sign-to-recover
  theorem itself.

### Context: the four earlier attempts

| PR | Author | Preflight | Outcome |
|---|---|---|---|
| #386 | meitipro1 | 22 s | Source/exporter error (fast fail) |
| #405 | PowerVANO | 287 s | Same empty nanoda rejection, cause never isolated |
| #406 | acastellana | 361 s | Same empty nanoda rejection + `verifier-timeout-risk` warning |
| #443 | Taipe1989 | 14 s | Source error, invalid import at line 18 (fast fail) |

None of the four diagnosed the cause. This note supplies the
diagnosis they were missing.

## The import chain (mapped from the pinned source)

Read from `ethereum/EthLib@7e6e4b91` (`ethlib-src`, read-only):

- `Proofs.Secp256k1.Sign` imports `Secp256k1.Sign` (spec) +
  `Proofs.Secp256k1.Recovery`.
- `Proofs.Secp256k1.Recovery` imports `Proofs.Secp256k1.Ecdsa`.
- `Proofs.Secp256k1.Ecdsa` imports `Proofs.Secp256k1.MulAdd`
  (contains `commonJointTable_spec`).
- `Proofs.Secp256k1.MulAdd` imports `Proofs.Secp256k1.Montgomery`
  (`scanProductDiff_spec`).
- `Proofs.Evm.Precompiles.Ecrecover` also imports
  `Proofs.Secp256k1.Recovery`.
- `Proofs.Evm.Call.MessageCall` is clean (imports MapM, spec
  MessageCall, `Proofs.Evm.Interpreter`).

The sign-to-recover theorems and their locations:

- `recover_sign_rfc6979` — `EthLib/Cryptography/Proofs/Secp256k1/Sign.lean:99`
- `verify_sign_rfc6979` — `Sign.lean:82`
- `recover_sign` — `EthLib/Cryptography/Proofs/Secp256k1/Recovery.lean:169`
- `output_sign` — `EthLib/Execution/Proofs/Evm/Precompiles/Ecrecover.lean:288`

Every library route to sign-to-recover correctness lives in these
modules, and their transitive proof-term closure runs through
`sign_spec` / `signWith_spec` / `recover_sign` / `verify_sign` into
the MulAdd/Montgomery specs.

## Mechanism (inferred, stated as such)

The nanoda rejection is opaque — the diagnostic after
`Isolated stage rejected input: ` is empty, and the author is given
no further detail. The mechanism is therefore inferred, not directly
observed: the transitive proof-term closure of the sign-to-recover
correctness theorems reaches the MulAdd/Montgomery specs (~4.84M
export nodes), the same budget the track's EL-A1 note records as
exceeding nanoda and con-leche/con-ron. The bisection supports this
inference because it eliminates the two competing explanations
(imports, tactics) and the failure tracks exactly the presence of
the theorem reference.

A corroborating data point: PR #414 (zuoji-dev) passed preflight on
a neighbouring signer-code-check lemma using only `MessageCall` +
`Call.Run`, and its proof never references any Sign/Recovery
correctness theorem. Execution reasoning over the precompile is
checkable; sign-to-recover correctness reasoning is not, under the
pinned configuration.

## What was ruled out, and what remains open

Ruled out:

- The enrolled imports exceeding the kernel budget (#453 passes).
- Tactic terms (`simp`/`omega`/`decide`) causing the rejection
  (#455 uses none).
- A trivial source error (all three probes pass `pnp check`;
  #454/#455 fail deep in verification at ~300 s, not at parse time).

Open, and explicitly not claimed here:

- A from-spec rebuild of ECDSA recovery. It would mean rebuilding
  the whole verification stack (`MulAdd.lean` alone is 4,758 lines),
  and the resulting terms would very likely trip the same budget.
- A future pin or policy change that raises the kernel budget or
  restructures the library.
- Part (b) of the milestone. It is provable (#414 passed preflight),
  but without part (a) the enrolled conjunction cannot be assembled
  as a closer, and duplicating #414's lemma would add nothing.

## PR status at the time of writing

- #453: CLOSED, unsigned (commented with the pass result).
- #454: OPEN at the failing head, consistent with the track's other
  failed attempts (#405/#406/#386/#443).
- #455: CLOSED, unsigned (commented with the failure result).
- Nothing in this series was signed or submitted; 0 points claimed,
  0 Studio gas spent.

## Reproduction

Re-check the hosted preflight verdicts for PRs #453, #454, and #455
on `MuncleUscles/pq-evm-blueprints` (check `open-mathematics/preflight`,
Actions runs 48223661654, 48224879810, 48226991803), or re-run
`pnp preflight <PR> --wait` on any of them. No local Lean build is
needed: the evidence is the hosted six-kernel preflight verdicts
themselves. The import chain can be re-mapped from
`ethereum/EthLib@7e6e4b91` at the file paths listed above.

## References

- Enrolled milestone: track README (main), row
  `ethlib-eip8151-ecrecover-optin-isolation`, +2200 pts.
- Diagnostic-note rules and the EL-A1 budget note (#413): track
  AGENTS.md (main).
- Neighbouring passing lemma: PR #414 (zuoji-dev).
- Prior failing attempts: PRs #386, #405, #406, #443.
- Methodology precedent for a verified negative result about an
  enrolled milestone: `research/submissions/leansphincs-evm-m5-statement-unsound.json`
  (M5 statement-unsound diagnostic).
