---
name: trace-audit
description: Audits regulated requirements traceability across Confluence specs, Jira issues, risks, and CI test evidence to detect stale or broken compliance controls.
---

# TraceVault Regulated Audit Skill

Use this skill whenever a user or external coding agent needs to verify audit readiness, detect stale compliance evidence after a specification change, attach CI verification evidence, create remediation tasks, or publish an auditor-ready Requirements Traceability Matrix (RTM).

## Standard Audit Procedure

1. **Run Traceability Verification**: Call `verify-control-traceability` for the target Jira `projectKey` (and optional `framework` such as `PCI-DSS` or `IEC-62304`).
2. **Inspect Stale Evidence**: Call `detect-stale-evidence` to pinpoint any controls whose linked Confluence specification was modified after the latest CI test evidence timestamp.
3. **Remediate Gaps**:
   - If a control is `STALE`, `BROKEN`, or `AT_RISK`, call `create-remediation-task` to open a linked high-priority verification subtask in Jira with the exact control ID and gap reason.
   - Once fresh tests pass (e.g., from a CI pipeline or developer IDE), call `attach-ci-test-evidence` to seal a SHA-256 tamper-evident evidence record.
4. **Publish Dossier**: When readiness reaches the target threshold or leadership requests a snapshot, call `publish-audit-dossier` to generate a formatted Confluence RTM & Audit Dossier page.

## Output Standards

- Always cite exact Control IDs (e.g., `PCI-3.5`), Jira Issue Keys, Confluence Spec versions, and SHA-256 evidence seals.
- Never claim a control is `VERIFIED` if its specification timestamp is newer than its test evidence timestamp.
