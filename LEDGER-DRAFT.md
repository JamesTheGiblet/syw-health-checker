# Draft evidence ledger

This is a forward-only working log, **not** a signed, chained SYW use ledger.
Entries are not approvals. Do not edit or delete entries; append corrections.
The project does not yet conform to SYW. A human must choose and operate the
appropriate signing, verification and authorisation process.

## 2026-12-08: initial specification and documentation

- Purpose: draft the health-checker scope and specification, obtain one Gemini
  critique, revise the spec, and prepare a README for an alignment critique.
- Evidence: [first draft](SPEC-DRAFT-v0.1.md),
  [specification critique](SPEC-REVIEW-v0.1.txt),
  [revised specification](SPEC.md), and [README](README.md).
- AI: Copilot SDK assistant and Gemini CLI 0.71.1. Provider model names and
  versions and full instruction hashes are not established in this draft.
- Class: not yet agreed. Checks and fault tests: not yet performed; there is
  no implementation. Commits: none recorded.
- Decision: pending human review; no authoriser or signature recorded.
- Gaps: complete the required use record, signing, chaining, verification,
  separation and human decision before claiming SYW conformance. Do not put
  personal data in a chained record.

## 2026-12-08: README alignment review

- Gemini CLI 0.71.1 reviewed the README against the revised specification:
  [review](README-REVIEW-v0.1.txt). Its output identifies no direct
  overclaims and recommends making operational limits clearer.
- The README was updated to describe the path checks, output safeguards,
  outcomes and exit codes. The spec was clarified so missing files yield
  findings for their content checks rather than an ambiguous result.
- Decision remains pending; this entry is neither a signature nor an approval.

## 2026-12-08: draft acceptance and sign-off preparation

- The project owner said, "i like it i accept all", in response to the draft
  specification and README. This is draft acceptance, not a completed SYW
  authorisation, competence statement, signature or seal.
- Prepared [human sign-off and ledger guidance](SIGN-OFF-AND-LEDGER.md).
  Formal evidence, classification, signing and verification remain open.

## 2026-12-08: signed sign-off recorded

- The spec and README sign-off is now a signed row in [the project ledger](ledger/README.md) (row 1). This draft log stays as written; new records go in the signed ledger.
