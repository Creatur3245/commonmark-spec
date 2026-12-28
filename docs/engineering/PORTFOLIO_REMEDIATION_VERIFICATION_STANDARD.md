# Portfolio-wide remediation and verification standard

Status: normative control baseline; not a certification, execution report, or authorization to deploy.

## Scope and applicability
Apply to every repository, notebook, script, dataset, model, database, API, agent, bot, workflow, container, cloud integration, and generated submission artifact actually present or explicitly connected. Inventory first. Mark each control PASS, FAIL, BLOCKED, NOT RUN, or NOT APPLICABLE; every NOT APPLICABLE needs a reason. Never infer an artifact or service exists because a plan mentions it.

## Evidence identity
Every audit record identifies repository, branch, full commit SHA, path/resource ID, artifact SHA-256 where applicable, tool/version, runtime/platform, UTC start/end, command or workflow/run/job ID, exit status, logs, artifact references, reviewer, and disposition. Evidence must be retrievable and tied to the exact reviewed commit. Any source, dependency, data, configuration, or workflow change invalidates prior exact-head certification until affected checks rerun.

## GitHub and repository controls
- Protect default branches with rulesets; require PRs, independent review, required checks, latest-push approval, and CODEOWNERS for sensitive paths where supported.
- Set workflow token permissions read-only by default; grant minimum job-level permissions. Keep secrets out of source, logs, notebook outputs, artifacts, issues, and PR comments.
- Pin third-party Actions to verified full-length commit SHAs or an approved dependency lockfile; verify the SHA belongs to intended upstream.
- Treat PR code/artifacts as untrusted. Never expose privileged secrets or write tokens to untrusted fork code.
- Enable applicable secret scanning/push protection, dependency review/Dependabot, code scanning, license review, and artifact provenance. Missing/unavailable scanner = BLOCKED, not PASS.
- Require reproducible build/test evidence, SBOM and provenance for releasable binaries/images where supported, and verify attestations before relying on them.

## Notebook controls
For every .ipynb: validate JSON/schema; inspect all code, markdown, metadata, attachments, widgets, outputs, execution order, shell/network operations, package installs, credentials, filesystem access, and external side effects. Clear sensitive/stale outputs. Pin dependencies and record runtime, Python, OS, CPU/GPU, accelerator and package versions. Prefer deterministic fixture tests; execute full notebooks only with authorized real inputs and platform-compatible limits. Preserve explicit archive guards for disabled notebooks. Schema pass is not execution pass.

## Dataset and file controls
Inventory input, intermediate, output, cached, archived, mounted, and generated files. Record source URI, owner, acquisition time, version, license/terms, permitted purpose, privacy classification, schema, row/record counts, size, encoding, units, timezone, missing-value policy, transformation lineage, and SHA-256. Validate schemas, duplicate keys, ranges, referential integrity, corruption, path traversal, archive expansion, parser limits, and unexpected file types. Do not commit restricted, personal, confidential, or oversized data without documented authorization and approved storage design. Label synthetic data and never present it as observed or competition data.

## Model and ML controls
Record model family/version, code SHA, training/evaluation data versions and hashes, feature definitions, preprocessing, hyperparameters, seeds, framework/runtime versions, training job ID, model artifact hashes, metrics and definitions. Use leakage-safe splits appropriate to the problem (time/group/entity/scaffold as applicable), held-out evaluation, baselines, uncertainty/error analysis, and bias/safety review where consequential. Distinguish synthetic demos from trained models. Register/version models only after owner approval; preserve lineage, rollback, and deployment approval. No performance claim without reproducible evidence.

## Database, API, agent and bot controls
Review schema/migrations, constraints, indexes, transaction boundaries, concurrency, idempotency, retention/deletion, backup/restore, encryption, audit immutability, and disaster recovery. Test least-privilege identity, tenant/owner isolation, object authorization, input validation, rate limits, replay, duplicate delivery, timeout, retry/backoff, dead-letter handling, and partial failure. Audit records must be redacted and must not store passwords, bearer tokens, API keys, payment secrets, or raw sensitive payloads. Human approval is required for external submissions, payments, destructive operations, and production changes unless separately approved policy explicitly authorizes automation.

## Cloud and platform controls
### Google Colab / Drive
Treat notebooks and outputs as shareable content. Inspect saved outputs/comments/attachments for secrets and personal data; grant Drive access only when needed and only to reviewed code. Record runtime/resource availability; do not assume free runtimes, GPUs, persistence, or unlimited execution. Follow current managed-runtime restrictions. Do not use Colab as a persistent server, proxy, distributed worker, or prohibited workload.
### Kaggle
For each competition, archive current rules, accepted terms, data sources, external-data restrictions, internet setting, runtime/accelerator limits, submission format, and metric. Respect notebook-only submission requirements where applicable. Validate sample schema and paths; prevent leakage and duplicate submissions; distinguish public leaderboard from private evaluation. Label synthetic datasets and honor source licenses and collaboration rules.
### Azure
Use managed identities/workload identity and least-privilege RBAC; store secrets in Key Vault or approved secret store. Version data and model assets; record immutable asset versions, job/run IDs, environment definitions, lineage and access policies. Apply private networking/storage controls required by data classification. Separate dev/staging/prod; require explicit approval and rollback for endpoint, registry, image, and infrastructure changes.
### Other providers
Do not assume provider connectivity/configuration. Apply current official identity, access, data residency, encryption, logging, quota, retention, backup, artifact, and deployment controls only when integration is present and authorized. Record provider and documentation version/date.

## Security, legal and supply-chain gates
Run applicable secret, SAST, dependency/SCA, license, IaC, container, SBOM, provenance, and vulnerability scans. Triage by exploitability, reachability, severity, exposure and compensating controls. No suppression without owner-approved rationale, scope, expiry, and compensating control. Verify licenses/terms separately for source, datasets, weights, pretrained models, and generated assets. A repository license does not override third-party terms.

## Required verification gates
1. Intake: owner, purpose, data classification, authorization, applicable rules, asset inventory.
2. Static: format/lint/type/schema/notebook validation, secret scan, dependency and license checks.
3. Unit: deterministic parsing, validation, business-rule, authorization and error tests.
4. Integration: isolated fixtures/emulators or approved sandbox; no production secrets by default.
5. Reproducibility: clean environment, pinned dependencies, deterministic seeds where meaningful, hashed inputs/outputs.
6. Resilience: unavailable provider/database, timeout, retry, duplicate/replay, partial writes, rollback and recovery.
7. Security: negative authorization, tenant isolation, secret redaction, vulnerability triage and artifact verification.
8. Platform: supported runtime, offline/online policy, quotas, accelerator and submission constraints.
9. Independent review: source, data rights, claims, logs, exact SHA.
10. Release: explicit owner approval, required checks green, verified provenance, backup/rollback, monitoring and post-release evidence.

## Evidence ledger and notification
Maintain one non-duplicative ledger entry per repository and material artifact. Record finding ID, severity, affected path/resource, evidence, root cause, remediation commit, retest run, result, residual risk, owner, due date and closure authority. Preserve failed/skipped/unavailable scans as findings. Notify configured owner through approved channel with redacted summary and evidence links. Never invent a recipient or send email without configured destination and authorization.

## Certification vocabulary
- PASS: required check executed successfully on exact reviewed SHA with retrievable evidence.
- FAIL: check executed and found a defect or returned failing result.
- BLOCKED: cannot execute/decide because prerequisite, permission, input, service, or evidence is missing.
- NOT RUN: execution was not attempted.
- NOT APPLICABLE: control does not apply, with documented reason.

This standard alone does not authorize merge, deployment, publication, competition submission, production write, payment, destructive migration, or external communication.
