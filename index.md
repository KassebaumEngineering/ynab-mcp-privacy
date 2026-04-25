# Privacy Policy — YNAB MCP Connector

**Last updated:** 2026-04-25
**Operator:** Kassebaum Engineering LLC
**Contact:** jak@kassebaumengineering.com

## Overview

The YNAB MCP Connector ("the Connector") is a self-hosted software service that bridges the YNAB API to Claude.ai via the Model Context Protocol (MCP). This policy describes what data the Connector accesses, how it is handled, and your rights.

The Connector is operated as a personal/internal tool by Kassebaum Engineering LLC. It is not offered to the public. Each instance is operated by and serves a single account holder.

## What Data Is Accessed

When you authorize the Connector via YNAB OAuth, it receives an access token scoped to your YNAB account. Using that token, the Connector may read and (when explicitly permitted) modify:

- Budget metadata (names, IDs, currency, last-modified timestamps)
- Account information (names, balances, types, on/off-budget status)
- Categories and category groups (names, balances, goals)
- Payees and payee location data
- Transactions (amounts, dates, payees, categories, memos, cleared/reconciled status)
- Scheduled transactions
- Months and month-level category balances
- User profile (YNAB user ID, default budget)

The Connector does **not** access YNAB account credentials (your YNAB password). Authorization is delegated entirely to YNAB's OAuth flow.

## How Data Is Used

YNAB data is fetched on demand in response to requests from the authorized MCP client (e.g., Claude.ai). It is used solely to fulfill the user's request — for example, listing accounts, summarizing spending, or recording a transaction.

The Connector does **not**:

- Sell, share, or transmit YNAB data to any third party
- Use YNAB data for advertising, profiling, or analytics
- Aggregate data across users (each instance serves one user)
- Train AI models on YNAB data

## Data Storage and Retention

- **OAuth tokens** are encrypted at rest using AES-256-GCM and stored on the server filesystem (or memory, depending on configuration). Tokens are kept until they expire, until you revoke access via YNAB, or until you delete the Connector instance.
- **YNAB data** is cached in memory for short periods (default 5 minutes) to reduce API load. The cache is per-process and is cleared when the Connector restarts.
- **Audit logs** record write operations (transaction creates, updates, deletes) with a tenant identifier, timestamp, and operation type. Logs are stored locally on the server and retained at the operator's discretion.
- **No persistent database** of YNAB content is maintained by default.

## Where Data Is Processed

The Connector runs on infrastructure operated by Kassebaum Engineering LLC. Data flows directly between:

1. The YNAB API (`api.ynab.com`)
2. The Connector instance
3. The authorized MCP client (Claude.ai)

No other data processors are involved.

## Security

- All communication uses HTTPS / TLS.
- OAuth tokens are encrypted at rest (AES-256-GCM).
- Per-user rate limiting and request scoping prevent cross-tenant data leakage.
- The default configuration is read-only; write operations require explicit opt-in via configuration.
- The source code is reviewed for common security issues (OWASP Top 10) prior to deployment.

## Your Rights

You may at any time:

- **Revoke access** via YNAB at https://app.ynab.com/settings/oauth-applications. Revocation is honored immediately by the Connector on the next request.
- **Delete cached data** by restarting the Connector instance.
- **Request deletion** of any persisted tokens or audit logs by contacting the operator.
- **Request a copy** of any data the Connector has stored about you.

## Children's Privacy

The Connector is not directed to children under 13 and does not knowingly collect data from them.

## Changes to This Policy

This policy may be updated as the Connector evolves. The "Last updated" date at the top of this document reflects the most recent revision. Material changes will be communicated to authorized users via the contact email on file with YNAB.

## Contact

Questions, concerns, or deletion requests:

**Kassebaum Engineering LLC**
jak@kassebaumengineering.com
