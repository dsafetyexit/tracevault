# TraceVault — Regulated Audit Traceability & Evidence Graph

> **Codegeist 2026** · *"Build with context. Ship with confidence."*  
> **100% Native Atlassian Forge** · **Runs on Atlassian Eligible** · **Zero External Egress**

**TraceVault** turns Atlassian's connected context layer (Jira, Confluence, Teamwork Graph, Rovo & Atlassian MCP) into a live, tamper-evident **Requirements Traceability Matrix (RTM) & Evidence Graph** for regulated industries (**FinTech PCI-DSS v4.0**, **MedTech FDA 21 CFR Part 11 / IEC 62304 / ISO 14971**, **SOC2**, and **ISO 26262**).

---

## Documentation & Legal
- [Privacy Policy](./PRIVACY.md) — 100% Runs on Atlassian, zero external egress, zero PII storage
- [Terms of Service](./TERMS.md)
- [Support & Quickstart](./SUPPORT.md)

## Open-Source External Agent Skill (Atlassian MCP)
Drop [`skills/tracevault-mcp/SKILL.md`](./skills/tracevault-mcp/SKILL.md) into **Claude Code**, **Cursor**, **Windsurf**, or any MCP-compatible AI coding agent connected to the **Atlassian Rovo MCP Server** with TraceVault installed.

### Exposed MCP Tools (`rovo:mcp` → `TraceVault MCP`)
| Tool Key | Verb | Purpose |
| :--- | :---: | :--- |
| `verify-control-traceability` | `GET` | Evaluates 5-layer control lineage and returns Audit Readiness Score (`0–100%`) & `auditVerdict` |
| `detect-stale-evidence` | `GET` | Pinpoints controls whose linked Confluence spec was amended after the latest CI verification run |
| `attach-ci-test-evidence` | `CREATE` | Seals a tamper-evident SHA-256 CI verification record onto a regulatory control |
| `create-remediation-task` | `CREATE` | Opens a linked Jira remediation task for stale, missing, or at-risk controls |
| `publish-audit-dossier` | `CREATE` | Publishes an auditor-ready Confluence ADF Requirements Traceability Matrix page |

---

## Live Screenshots

### 1. 5-Column Traceability Matrix & Live Spec Drift Detection
![Traceability Matrix Stale Alert](./screenshots/01_traceability_matrix_stale_alert.png)

### 2. Live Atlassian Teamwork Graph ARI Lineage (`/graphql/twg`)
![Teamwork Graph ARI Lineage](./screenshots/03_teamwork_graph_ari_lineage.png)

### 3. Rovo Audit Copilot Live Diagnosis (`rovo:agent` + `rovo:skill`)
![Rovo Audit Copilot Live](./screenshots/07_rovo_audit_copilot_live.png)

### 4. Confluence Page Byline Stale Alert & Published Audit Dossier
![Confluence Byline Alert](./screenshots/05_confluence_byline_stale_alert.png)
![Confluence Audit Dossier](./screenshots/06_confluence_audit_dossier_rtm.png)
