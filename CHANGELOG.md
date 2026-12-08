# Changelog

Forward only: add entries; do not edit or remove past entries.

## v0.1.0 (draft), 2026-12-08: scope and specification

### Good
- Recorded a first scope and specification, a Gemini critique, and a revised
  specification with a matching project README.
- Referenced the pinned SYW practice and created a draft evidence ledger.

### Bad
- No implementation, acceptance or fault-test results, signed use records,
  independent verification, or human approval exist yet.

### Ugly
- The draft ledger is not a signed, chained SYW ledger and cannot establish
  conformance. The review does not prove that the specification is correct.

## v0.1.1 (draft), 2026-12-08: README alignment review

### Good
- Retained the Gemini README review and clarified operational limits and
  outcomes in the README. Clarified the spec's missing-file outcomes.

### Bad
- The README changes have not been independently re-reviewed; the requested
  single review is preserved rather than repeated.

### Ugly
- A review is not an approval or proof of conformance; the draft ledger
  remains unsigned.

## v0.1.2 (draft), 2026-12-08: preparing human sign-off

### Good
- Recorded the owner's acceptance of the drafts and prepared
  [sign-off and ledger guidance](SIGN-OFF-AND-LEDGER.md) for human review.

### Bad
- Formal classification, evidence, authorisation, signed records and
  verification remain outstanding.

### Ugly
- The acceptance is not a signature or evidence that the required controls
  passed; the draft ledger remains unsigned and unchained.

## v0.2.0 (draft), 2026-12-08: spec signed off; build may start

### Good
- James Gilbert signed off SPEC.md and README.md (C1, approved) as the basis to build: [ledger](ledger/README.md) row 1, signed with his personal key and verified with its checkpoint. The record pins the exact SHA-256 of the five reviewed files.
- Repository initialised with `* -text` so pinned hashes keep their bytes.

### Bad
- The sign-off covers design documents only. No code, gate results or fault tests exist yet; each build session needs its own row.
- Provider model versions and instruction hashes for the drafting sessions were not captured; the row records this gap.

### Ugly
- One person holds every role (separation `none`), and the demo ledger tool is experimental. The README review predates later README and spec edits.
