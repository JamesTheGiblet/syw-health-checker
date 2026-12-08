# SYW Health Checker

A proposed local, read-only tool for checking a small set of project-assurance
documents and reporting evidence gaps for human review.

## Purpose and scope

The checker is intended to help a person find missing files and specified
documentation markers in a repository. It will report exactly what its
deterministic checks establish, not whether the documents are true or whether
the project conforms to SYW.

The proposed first version will inspect six allowlisted paths, produce JSON
and text reports outside the inspected repository, and make no network
requests. It will not run target code, modify the target, use AI to inspect
it, perform a security audit, approve work, or publish changes. See the
[specification](SPEC.md) for precise rules, limitations and acceptance tests.

The first four paths get presence and readability checks only. The other two,
`docs/testing.md` and `docs/SYW.md`, also get the marker checks listed in the
specification. The proposed tool will refuse redirected input paths and
existing or redirected report destinations; files over 1 MiB or not UTF-8
will be inconclusive. Results will be `pass`, `finding`, or `inconclusive`,
with exit codes 0, 1, and 2 respectively; errors also exit 2.

## Status and limits

**Specification draft only.** No checker, runnable commands, test results or
verified ledger exist yet. The initial spec and its Gemini review are retained
in [SPEC-DRAFT-v0.1.md](SPEC-DRAFT-v0.1.md) and
[SPEC-REVIEW-v0.1.txt](SPEC-REVIEW-v0.1.txt). The
[README alignment review](README-REVIEW-v0.1.txt) is also retained. The
project owner accepted the drafts; formal SYW sign-off remains outstanding.

The checks are deliberately narrow. Finding a marker cannot establish that
the associated information is correct or complete; absence of findings is
not proof that a repository is safe or conforms to SYW.

## How it will be tested

The [specification](SPEC.md#4-acceptance-and-fault-tests) defines fixture,
fault-injection, boundary, no-network and report-consistency tests. Their
results and commands must be recorded when an implementation exists.

## SYW and accountability

This project references [Show Your Working v1.1.3 at commit
`cda7fb507cb59b17f749137234a1e313270bb764`](https://github.com/JamesTheGiblet/SYW/tree/cda7fb507cb59b17f749137234a1e313270bb764).
It applies the Project Assurance Framework and credits SYW's documentation
and templates under CC BY 4.0.

The consequence class depends on the use and must be agreed by a human; the
checker cannot decide it. C3 requires two people. The project does **not yet
conform**: the necessary implementation, control evidence, signed records,
verification and human decision are not in place. The
[draft ledger](LEDGER-DRAFT.md) records the current evidence gaps; it is not
a signed, chained SYW ledger. The [sign-off and ledger preparation](SIGN-OFF-AND-LEDGER.md)
sets out the human review and remaining evidence. The [changelog](CHANGELOG.md)
tracks changes.

## Licence

Not yet chosen for this project. SYW's documentation and templates are
available under CC BY 4.0; its code has a separate MIT licence.
