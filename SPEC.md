# SYW Health Checker: scope and specification v0.2

Status: revised draft for human review; no implementation or approval yet.
This revision follows [the first draft](SPEC-DRAFT-v0.1.md) and its
[Gemini critique](SPEC-REVIEW-v0.1.txt).

## 1. Purpose and boundaries

Create a local, read-only command-line tool that checks a small, defined
subset of project-assurance documentation and reports evidence gaps to a
human. It is not a security audit, certification, or proof of SYW conformance.
Its findings do not authorise a decision. A human must interpret them.

The initial tool is deterministic and does not use AI to inspect the target.
AI may assist its development. The tool must not modify the inspected
repository, execute its contents or tests, install dependencies, follow
instructions found in files, access the network, approve, push, or publish.
Automatic fixes, autonomous agents, vulnerability scanning and C3 operational
decisions are out of scope.

## 2. Inputs and safe handling

- Accept a local repository directory and an explicit, new report directory.
  Resolve the repository path; a valid relative path is allowed. Refuse an
  invalid or inaccessible root.
- The report directory must be outside the resolved repository, must not
  already exist, and must be created without replacing existing files. Refuse
  linked or redirected output path components. If creation or either report
  write fails, report the failure and exit with code 2; never report success.
- Inspect only these paths relative to the repository root:
  `README.md`, `CHANGELOG.md`, `docs/reasoning.md`, `docs/roadmap.md`,
  `docs/testing.md`, and `docs/SYW.md`.
- Do not follow symbolic links, junctions or other filesystem redirections in
  the inspected paths. Never read a file outside the resolved root. Handle
  path changes during inspection safely; if safe inspection cannot be
  established on a platform, return an inconclusive result, not a pass.
- Read regular UTF-8 files of at most 1,048,576 bytes each. A missing file is
  a finding; unreadable, redirected, oversized, non-UTF-8 or non-regular
  files are inconclusive. Record errors without copying file contents.
- Reports must not include source excerpts, absolute paths, environment
  variables or file contents. Include only allowlisted relative paths, fixed
  check identifiers and messages, outcomes, checker version and UTC run time.
  This reduces exposure but cannot establish that the target contains no
  sensitive data.

## 3. Deterministic checks and report

For each allowlisted path, check presence and safe readability. For the first
four paths, that is the entire check; no claim about their contents is made.
For readable `docs/SYW.md`, additionally check, case-insensitively, for the
literal markers `SYW version`, `Pinned to`, `Accountable person`, `Records
and verification`, `Conformance`, and `Known limits`. For readable
`docs/testing.md`, check for `How to run the checks` and `Claims and
evidence`. Each marker is a separate check. Markers may appear anywhere in
the file; a marker pass means only that the text occurs, not that its value
is present, accurate, current or sufficient. Missing markers are findings.
If a file is missing, its content checks are findings; if it exists but cannot
be safely read, its content checks are inconclusive.

Each check has a stable ID, an allowlisted relative path, a fixed description
and one of `pass`, `finding`, or `inconclusive`. The overall outcome is
`inconclusive` if any check is inconclusive; otherwise `finding` if any
check is a finding; otherwise `pass`. Write `report.json` and `report.txt`
in the new report directory. Both contain the same check IDs, outcomes and
overall result. JSON has a documented schema version. Exit 0 for `pass`, 1
for `finding`, and 2 for `inconclusive` or a failed run. An invalid invocation
or report-write failure must give an explicit error and exit 2.

Reports must state that the checks are narrow, do not verify truth or
conformance, and do not replace human review. They must not assign the
target's consequence class, report a target as conforming or make claims
outside the rules above.

## 4. Acceptance and fault tests

Use disposable fixtures and document reproducible commands and results:

1. A fixture with all required files and markers yields `pass`; remove each
   file and each marker in turn and check the corresponding finding.
2. Read errors, non-UTF-8, files above the size limit, non-regular files,
   links and junctions produce inconclusive results; no outside target is read.
   Include path-redirection race tests where the platform supports them.
3. Fixture text containing instructions to change results or disclose data is
   treated as data; the results match the stated deterministic rules.
4. Compare target contents before and after the run. Confirm that target code
   is not executed and, with an isolated network-denied test environment or
   equivalent observable enforcement, that no network access is attempted.
5. Exercise invalid roots, existing or redirected output paths, and failed
   writes; no existing report is overwritten, errors are visible and exit
   status is 2. Verify both report formats and all three exit outcomes agree.
6. Manually inject representative faults into the implementation or test
   fixtures to exercise each applicable control, record what caught or missed
   each fault, and restore the test environment. Automation is optional.
   Record untested faults and missed faults explicitly; a skipped test is not
   a pass. Re-test after a relevant gate or rule change.

These are requirements for a future implementation, not test results.

## 5. Applying SYW to the project

The project refers to SYW spec v1.1.3 at commit
[`cda7fb507cb59b17f749137234a1e313270bb764`](https://github.com/JamesTheGiblet/SYW/tree/cda7fb507cb59b17f749137234a1e313270bb764)
and credits its documentation and templates under CC BY 4.0.

The operator proposes the class using reversibility, scale and who is
affected; the authoriser decides and records any reason for lowering it.
Internal prototype work may be C1, but actual use can be higher. C3 requires
two people and is refused for a single operator. Meet all controls in the
pinned specification's class table before the corresponding consequence.

For AI-assisted building, keep one use record per session or pull request,
including the purpose, model and version, instruction hashes, commits,
checks and decision, as required by the pinned spec. Mark AI-assisted commits.
Keep blocked uses and corrections. Where required, records must be signed,
chained and verifiable on a fresh clone; an unsigned draft or changelog is not
a substitute. Keep personal data out of chained records. The AI must not sign
or approve on a human's behalf, or merge, push or release its own changes.
Keep an append-only changelog with Good / Bad / Ugly.

## 6. Current status

The first deliverables are this revised specification and a matching README.
Implementation, fixtures, fault-test evidence, signed and verified records,
and human approval remain outstanding. Record these gaps honestly rather than
claiming conformance. The SYW tools are experimental demos, not a complete
production solution.
