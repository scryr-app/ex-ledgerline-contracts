# Ledgerline Contracts

This repository contains the shared API and event contracts for the Ledgerline multi-repo SaaS example. Service repos link to these files from their Scryr manifests so data lineage and release gates can be traced across repository boundaries.

## Contents

- `events/payment_posted.schema.json`: emitted after the ledger records a processor payment.
- `events/payout_reconciled.schema.json`: emitted by the reconciler after payout settlement checks.
- `events/account_adjusted.schema.json`: emitted after manual or automated balance correction.
- `openapi/ledger-api.yaml`: customer-facing ledger API.
- `openapi/webhook-gateway.yaml`: processor webhook ingress API.

## Contract Policy

- Breaking changes require coordinated PRs in service repos.
- Additive fields must be optional for one release window.
- CI validates that schemas and OpenAPI specs are present and parseable.
