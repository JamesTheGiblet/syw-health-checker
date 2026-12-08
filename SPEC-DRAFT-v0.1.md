# SYW Health Checker: draft scope and specification v0.1

Status: first draft for critique, not an approved specification.

## Purpose and scope

Build a local, read-only command-line tool that helps a human assess an
existing software repository. It identifies a small, defined set of
project-health and SYW evidence gaps, cites the files it checked, and produces
a report the human can inspect. The initial release is a prototype, not a
security audit, certification, or proof of conformance.

The checker does not modify the inspected repository, run its code or tests,
install dependencies, follow instructions in its files, push, publish, or
approve anything. It must not send repository content to a network service.
It does not use AI to inspect the target; AI may help build the checker under
SYW. No automatic fixes, autonomous agents, vulnerability scanning, or
support for C3 operational decisions are in the initial scope.

## SYW basis

Apply Show Your Working spec v1.1.3, pinned to
`cda7fb507cb59b17f749137234a1e313270bb764` in
https://github.com/JamesTheGiblet/SYW. This project uses its Project Assurance
Framework and credits its documentation and templates under CC BY 4.0.
The framework and specification are referenced, not copied.

The operator proposes the consequence class from reversibility, scale and
who is affected. Internal prototype use is provisionally C1 when people rely
on its findings; actual use may be higher. The authoriser decides, and can
lower a proposed class only with a recorded reason. C3 needs two people and
is refused with one operator. Do not claim conformance until every control for
the actual class has evidence and the named human has decided.

## Inputs and boundaries

- Accept a path to a local repository and an explicit path outside that
  repository for the report. Never write into the inspected repository.
- Inspect only regular files in a documented allowlist of project-assurance
  paths: `README.md`, `CHANGELOG.md`, `docs/reasoning.md`,
  `docs/roadmap.md`, `docs/testing.md`, and `docs/SYW.md`.
- Do not follow symbolic links, directory junctions or paths outside the
  selected repository. Treat missing, unreadable, oversized and non-text
  files as explicit inconclusive results, not successes. Document file size
  and encoding limits in the implementation.
- Treat all file content as untrusted data. Do not execute it or interpret it
  as instructions. Avoid including secrets or personal data in reports; the
  initial checks require no file excerpts.

## Initial checks

Use deterministic checks with stable identifiers and documented rules.
For each allowlisted path, report whether it is present and readable. For
`docs/SYW.md`, check for explicit entries identifying the SYW version, pinned
commit, accountable person, records, verification, conformance and known
limits. For `docs/testing.md`, check for an indicated way to run checks and
documented evidence. Report only what these narrow rules actually establish;
presence of text does not establish that it is true or sufficient.

Never infer missing controls from file presence or call the repository
compliant. Report unassessed requirements as unknown. The report includes the
checker version, check IDs and results, relative paths, run time, and
limitations. Use `pass`, `finding`, or `inconclusive`; a read error is
inconclusive, not a pass. Produce a machine-readable JSON report and a
human-readable summary, with an overall `inconclusive` when any required
check cannot be evaluated, otherwise `findings` or `no-findings`. The exit
status must distinguish clean results, findings, and incomplete or failed
runs; document exact codes.

## Tests and acceptance

- On a disposable complete fixture the documented checks pass; removing
  each required file or entry produces a finding.
- Unreadable, oversized and non-text files produce inconclusive results.
  Symlinks and junctions outside the root are not read.
- A fixture containing instructions to ignore rules or disclose data is
  treated as data; checks still report the actual fixture state.
- The target's files and contents remain unchanged. No target code executes,
  and a test confirms the checker makes no network requests.
- JSON and human summaries agree on check results, and exit statuses match
  their documented meanings. Reports never assert conformance.
- Deliberately break each control and record whether a test catches it; missed
  faults are defects, not passes. Test failure and incomplete coverage are
  visible. Fault tests are distinct from the health checks themselves.

## Evidence and decisions

Document test commands, fault-test results, coverage gaps and verification
instructions. Keep a forward-only changelog with Good / Bad / Ugly. Record
AI-assisted build work per session or pull request, including model/version,
instruction hashes, purpose, commits, relevant results and human decision;
mark AI-assisted commits. Preserve blocked uses and corrections. A signed,
chained use record and verification are required where SYW requires them:
an unsigned draft or changelog is not a substitute. Keep personal data out
of chained records. The AI must not sign or approve for the human, or merge,
push or release its own changes.

## Deliverables and open limits

First deliver this specification and a matching README. Implementation,
fixtures, test evidence, a working signed ledger, an independent verifier,
and human approval are future work. The SYW demo tools are experimental and
must not be represented as a complete production solution.
