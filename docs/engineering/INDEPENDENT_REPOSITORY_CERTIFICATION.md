# Independent Repository Certification Standard

**Standard ID:** IRCS-1.0.0  
**Scope:** This repository, independently of every other repository in the portfolio.

## 1. Independence is mandatory

This repository MUST be independently understandable, checkable, and
maintainable. A checkout of this repository MUST NOT require another portfolio
repository to be present merely to inspect, lint, validate, build, test, or
certify the repository's own deliverables. Any genuine external runtime or
service dependency MUST be declared, versioned where practical, documented,
and replaceable by a deterministic local test double for offline tests where
feasible.

Each repository MUST own its:
-  purpose, supported interfaces, ownership/responsibility boundaries, setup
  and operator documentation;
-  dependency declarations and lockfiles (where the ecosystem supports them),
  configuration, license/provenance notices, and security policy;
-  test, lint, static-analysis, compatibility, build/package, and release
  workflows appropriate to its contents;
-  failure diagnostics, artifact retention, and commit-bound certification
  records.

No repository inherits another repository's successful check, approval,
artifact, license conclusion, or release status. Shared policy text, schemas,
finding identifiers, and reusable tools are allowed, but MUST be versioned and
independently validated in each consuming repository. A shared artifact may
count for a repository only when its applicability to that repository and
exact commit is explicitly demonstrated.

## 2. Common six-part acceptance criteria

Every repository MUST satisfy all applicable criteria below:

1.  **Independent repository:** clean checkout; declared inputs; no undeclared
   sibling-repository path, mutable cross-repo branch, local credential, or
   hidden workspace dependency.
2.  **Independent execution:** documented reproducible setup and the
   repository's applicable validation/build/test commands run from a clean
   checkout. Network access is not assumed unless declared. Offline behavior
   and external prerequisites are explicit.
3.  **Independent evidence:** this repository produces its own evidence bound
   to its exact full commit SHA, including command, tool/runtime version,
   timestamp, exit status, and retrievable logs/artifacts. Hash retained
   artifacts with SHA-256. Evidence from another repository cannot substitute.
4.  **Shared standards, not shared assumptions:** use common finding IDs and
   acceptance-criteria versions where a finding is genuinely the same. Keep
   repository-specific evidence records and claim-level results. Do not copy a
   PASS between repositories.
5.  **Independent certification:** assess this repository against the same
   acceptance criteria and evidence rules. Partial evidence is reported as
   partial and never promoted to PASS or treated as satisfying a mandatory
   release gate.
6.  **Optional integration:** cross-repository integrations are optional
   unless explicitly declared as a product requirement. When declared,
   document interface/schema/version/authentication/failure behavior and test
   the integration separately. Integration failure does not erase an
   independently proven local result; local success does not prove integration
   success.

## 3. Applicability by repository type

Repository type changes the applicable test set, not the independence or
evidence requirements. Record each check as applicable or NOT_APPLICABLE with
a reason and reviewer approval.

-  **Application, service, bot, or automation:** unit/integration tests, safe
  dry-run, authz/authn, secrets, dependency and supply-chain scans,
  runtime/build/package checks, and external-service contract tests. Live
  actions, payments, submissions, deployments, or destructive operations
  require separate explicit authorization and must not be used as ordinary CI
  tests.
-  **Notebook, dataset, or model:** notebook structural and execution checks,
  data/schema validation, deterministic or bounded reproducibility,
  leakage/provenance/license review, resource/runtime compatibility, and
  import/export round trips for supported formats. Record data/model versions
  and hashes. Do not claim model quality from a structural notebook check.
-  **Configuration-only repository:** syntax/schema validation, consumer/tool
  compatibility, deterministic formatting/lint, safe fixture-based behavior
  tests, and proof that configuration is discoverable and consumed as
  documented. Do not invent application runtime tests.
-  **Documentation/specification repository:** link/reference checks,
  schema/example validation, rendered-output/build checks, normative
  consistency, versioning, license and attribution review, and tests of
  executable examples where present. Documentation-only scope does not excuse
  broken examples or invalid normative artifacts.
-  **Build/bootstrap/toolchain configuration:** configure/generation, clean
  build or representative fixture build, supported toolchain matrix, platform
  compatibility, dependency integrity, and diagnostics. If a full build is not
  meaningful, document why and test the generated/configured behavior.
-  **Mixed-content repository:** apply the union of the relevant criteria,
  with explicit per-component ownership and results.

## 4. Equivalent findings and partial evidence

A finding is equivalent across repositories only when it uses the same stable
`finding_id`, acceptance-criteria version, scope, and mandatory claim set.
Keep a separate evidence record for every repository and exact commit.

For each finding, report:
- finding ID and acceptance-criteria version;
- repository and full commit SHA;
- mandatory claims and each claim's result;
-  evidence sufficiency: `COMPLETE`, `PARTIAL`, `INSUFFICIENT`, `MISSING`,
  `CONTRADICTORY`, or `NOT_REQUIRED`;
-  source citations separately from execution evidence, with exact locator,
  title/publisher, access time, and source digest where retained;
-  evidence artifact path/URI, SHA-256, producing command/tool version,
  timestamp, and result.

A repository may have stronger evidence than another for the same finding.
Report that difference without changing the acceptance criteria. `PARTIAL` is
a reporting classification, not a canonical PASS status. Citations support
external facts or requirements; citations alone do not prove that code ran,
tests passed, a control exists, or an artifact was produced. A missing log
remains missing even if a workflow status is visible.

## 5. Canonical status and release gate

Use only the canonical statuses defined by the portfolio evidence schema:
`PASS`, `FAIL`, `BLOCKED`, `UNVERIFIED`, `NOT_APPLICABLE`, `EXPIRED`,
`REVOKED`, `MISSING`, `NOT_IMPLEMENTED`, `SKIPPED`, `QUEUED`, and `RUNNING`.
Do not invent `PARTIAL_PASS` as a PASS-equivalent. Express partiality using
evidence sufficiency and claim-level results.

A `PASS` requires successful execution or direct verification against this
exact full commit SHA and retrievable, hashed evidence. `NOT_APPLICABLE`
requires a reason and reviewer approval. `EXPIRED` and `REVOKED` preserve the
prior record and identify the replacement or revocation basis. Queued/running
are non-terminal. Skipped, missing, unimplemented, blocked, unverified,
failed, expired, or revoked mandatory checks do not pass.

A repository release/certification gate passes only when every mandatory
applicable check is PASS, all required evidence is retrievable and complete,
and no mandatory check remains failed, blocked, unverified, missing, not
implemented, skipped, queued, running, expired, or revoked. A change to the
commit invalidates commit-bound evidence until rerun or explicitly proven
still applicable under a documented policy.

## 6. Integration and release boundaries

Keep local certification and integration certification separate. Integration
records MUST identify every participating repository, exact commit SHA,
interface/schema version, test environment, and evidence. A repository may be
independently certified while integration remains unverified; the portfolio
must not describe the combined system as certified until the integration gate
passes.

Do not merge, publish, deploy, submit live work, trigger payments, or release
credentials based solely on this document or a partial result. Follow
repository permissions, branch protections, review requirements, and explicit
operator authorization.

## 7. Required evidence record

For every mandatory check, retain a machine-readable record containing at
least: `check_id`, `finding_id` when applicable,
`acceptance_criteria_version`, `repository`, `commit_sha`, `status`,
`evidence_sufficiency`, `command`, `tool_versions`, `started_at`,
`completed_at`, `exit_code`, and evidence artifact references with SHA-256
digests. Record unavailable fields as explicitly unknown/unavailable; never
fabricate them.

## 8. Certification checklist

- [ ] Clean checkout and independent setup verified.
- [ ] No undeclared sibling-repository dependency.
- [ ] Repository-type applicability reviewed and justified.
-  [ ] Applicable tests, validation, security, compatibility, and build checks
  executed.
- [ ] Failures corrected and rerun; complete logs retained.
- [ ] Exact-commit evidence hashed and retrievable.
-  [ ] Equivalent findings use common criteria and separate repository
  evidence.
- [ ] Partial evidence remains partial and cannot satisfy release gates.
- [ ] Integration, if required, is separately tested and certified.
-  [ ] License, provenance, operator responsibilities, and release boundaries
  reviewed.
