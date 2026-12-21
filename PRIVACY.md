# TraceVault Privacy Policy

**Effective Date:** December 17, 2026  
**Publisher:** TraceVault Labs (`vodyce@gmail.com`)

## 1. Runs on Atlassian — Zero External Data Egress
TraceVault is built 100% natively on Atlassian Forge and is eligible for the **Runs on Atlassian** program. TraceVault does **not** transmit, mirror, or store customer Jira issues, Confluence pages, or personal data on any external third-party servers.

## 2. Data Accessed & Stored
- **Stored in Atlassian Forge Key-Value Store (`storage:app`)**: Regulatory control mappings (Control ID, framework label, Jira issue key, Confluence page ID), CI verification metadata (test run ID, pass rate, timestamp, SHA-256 integrity hash), and audit dossier snapshot metadata.
- **Read-Only Live Lookups**: Jira issue status/summary, Confluence page version/timestamp, and Atlassian Teamwork Graph ARIs (`/graphql/twg`) executed under standard Atlassian permission boundaries (`asUser()` / `asApp()`).
- **Personal Data**: TraceVault does **not** store personal data (PII). User identities are never persisted outside Atlassian's native API responses.

## 3. Data Retention & Deletion
All app-scoped compliance records reside inside your Atlassian Cloud site's Forge storage partition and are automatically isolated per tenant. Uninstalling TraceVault removes app access immediately; tenant storage can be purged on request via `vodyce@gmail.com`.
