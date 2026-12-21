---
name: tracevault-mcp
description: Pre-merge regulated compliance gate using TraceVault via Atlassian Rovo MCP (PCI-DSS, FDA/IEC 62304, SOC2, ISO 26262).
---

# TraceVault Pre-Merge Compliance Gate (External Agent Skill)

Drop this open-source `SKILL.md` into **Claude Code**, **Cursor**, **Windsurf**, or any MCP-compatible AI coding agent connected to the **Atlassian Rovo MCP Server** with **TraceVault** installed.

## When to Activate
- Before opening or merging a Pull Request in a regulated codebase (FinTech, MedTech, Automotive, Aerospace, Enterprise SaaS).
- After running local or CI verification test suites to seal tamper-evident SHA-256 evidence back into Jira & Confluence.
- Whenever a Confluence specification has been amended and engineering needs to check which controls became `STALE`.

## Workflow
1. Call `verify-control-traceability` with `{ "projectKey": "<PROJECT_KEY>" }` to check current Audit Readiness Score and `auditVerdict`.
2. Call `detect-stale-evidence` with `{ "projectKey": "<PROJECT_KEY>" }`.
   - If `staleCount > 0`, **block merge recommendation** and list the exact Control ID, Jira Issue Key, and Confluence spec version delta.
3. After executing the compliance test suite locally or in CI with 100% pass rate, call `attach-ci-test-evidence` with `{ "projectKey": "<PROJECT_KEY>", "controlId": "<CONTROL_ID>", "testRunId": "<RUN_ID>", "suiteName": "<SUITE>", "passRate": 100 }`.
4. If an engineering follow-up is required, call `create-remediation-task`.
5. Once `auditVerdict === "AUDIT_READY"`, call `publish-audit-dossier` to archive the Requirements Traceability Matrix (RTM) to Confluence.
