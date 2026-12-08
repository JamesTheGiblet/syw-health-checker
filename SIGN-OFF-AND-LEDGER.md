# Human sign-off and ledger preparation

This is preparation, not a signed decision or a completed SYW use record.
On 2026-12-08 the project owner said, "i like it i accept all", referring to
the draft specification and README. That expresses acceptance of the drafts;
it does not establish the checks, competence statement, signature or seal
required by SYW. Do not treat it as permission to publish or deploy.

## What to review

Read [SPEC.md](SPEC.md), [README.md](README.md), the
[first draft](SPEC-DRAFT-v0.1.md), and the two Gemini reviews
([specification](SPEC-REVIEW-v0.1.txt),
[README](README-REVIEW-v0.1.txt)). The README and spec were edited after the
README review; that review does not cover those later edits.

The project follows the pinned
[SYW v1.1.3](https://github.com/JamesTheGiblet/SYW/tree/cda7fb507cb59b17f749137234a1e313270bb764)
as a reference. Use its sections 7–10, its
[permit](https://github.com/JamesTheGiblet/SYW/blob/cda7fb507cb59b17f749137234a1e313270bb764/templates/permit-to-work.md),
and [use-record form](https://github.com/JamesTheGiblet/SYW/blob/cda7fb507cb59b17f749137234a1e313270bb764/templates/use-record.md)
as the authoritative checklist and field definitions.

## Evidence to gather before a formal decision

- The operator proposes a class using reversibility, scale and who is
  affected. The authoriser agrees or raises it; lowering it needs a recorded
  reason. C3 requires two people and is refused for a single operator.
- Identify each AI use or build session, its actual provider and model
  version, instructions, inputs, outputs and resulting commits. The model
  versions and full instruction hashes for the draft session have not been
  established. If any cannot be recovered, record the gap; do not guess.
- Hash the exact bytes of the documents and evidence being reviewed. From
  this project directory, PowerShell can display hashes, for example:

  ```powershell
  Get-FileHash -Algorithm SHA256 SPEC.md, README.md, SPEC-DRAFT-v0.1.md, SPEC-REVIEW-v0.1.txt, README-REVIEW-v0.1.txt
  ```

  Record the results against their filenames and keep those exact bytes.
  Compute instruction, input and raw-output hashes separately where their
  exact bytes are available; file hashes alone do not supply them. Follow
  SYW's keyed or salted hashing rule for personal data.
- Gather the applicable gate rules and results, fault-test coverage, and
  verification evidence. The checker has not been built or tested, and no
  gate or fault-test evidence for these drafts has been established.
- For C1+, complete the permit and all required use-record fields, including
  any applicable mandate, authoriser statement, separation and seal
  reference. C2 and C3 have additional controls in the class table. Record
  blocked uses too. Missing evidence is a stop, not a pass.

## Decision form for the human authoriser

Complete only after reviewing the actual evidence; leave unknowns blank.
This form itself is not a HAL seal or a signed ledger row.

| Item | Human entry |
|---|---|
| Documents and exact SHA-256 hashes reviewed | |
| Purpose and consequence of the proposed action | |
| Proposed / agreed class and classification reasons | |
| Applicable permit and evidence references | |
| Known gaps and limits | |
| Decision: approve / return / reject | |
| Reason, including any class reduction | |
| Authoriser identity and date (UTC) | |
| Competence, time and information to check; at C2+, what was checked | |
| Separation: verified / none, with explanation | |
| Human signature or seal reference, when actually made | |

If competence, time, information or a required control is missing, return the
work rather than approving it. A draft can be liked or accepted without
claiming a consequential use conforms.

## Ledger procedure

1. Prepare a complete use record from the pinned template, with real
   evidence and the human's actual decision. Keep personal data out of the
   chained record; use the separate erasable store and keyed or salted hashes
   required by the spec. The [draft log](LEDGER-DRAFT.md) is not that record.
2. Select an appropriate signing and verification process and protect the
   private key. The human must perform their own decision and signing; an AI
   assistant must not do so on their behalf. Never commit private keys.
3. Append the record to a **project-specific** signed, chained ledger; never
   edit or delete previous entries. Corrections are new entries. Preserve
   blocked uses and retain an independently held checkpoint to detect tail
   truncation.
4. Verify on a fresh clone using an independently trusted public key and the
   checkpoint. For C2+, record independent verification; C3 requires a second
   identity. Record the verifier, result and relevant limitations. A valid
   signature checks integrity and key possession, not truth or human identity.

The SYW
[ledger demo](https://github.com/JamesTheGiblet/SYW/blob/cda7fb507cb59b17f749137234a1e313270bb764/tools/syw_ledger/README.md)
and [independent verifier demo](https://github.com/JamesTheGiblet/SYW/blob/cda7fb507cb59b17f749137234a1e313270bb764/tools/syw_verify/README.md)
describe example append and verification commands. They are experimental:
their field checks do not establish that the record is true, and the demo HAL
cannot issue a human approval. Do not treat the demos or this form as a
complete authorisation or production signing system.
