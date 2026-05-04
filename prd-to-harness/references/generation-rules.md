# Generation Rules

## PRD Extraction

When reading the PRD, extract:

- product name
- user roles
- target scenarios
- core user journeys
- modules
- entities and data types
- UI screens
- admin or operations surfaces
- privacy and permission requirements
- risk areas
- out-of-scope items

If the PRD is vague, do not block the whole task. Generate conservative defaults and list questions in `docs/HUMAN_DECISIONS.md`.

## Product-Type Defaults

### Social or Community Product

Usually include:

- identity/profile
- relationship or follow/block model
- content publishing
- feed/discovery
- interaction: like/comment/message
- moderation/reporting
- privacy and visibility

High-risk decisions:

- stranger messaging
- block behavior
- content deletion
- report handling
- recommendation transparency
- data retention after account deletion

### Admin or Internal Tool

Usually include:

- role permissions
- audit log
- bulk actions
- data export
- destructive operation confirmation
- operational rollback

High-risk decisions:

- who can export data
- who can change permissions
- what actions need approval
- audit retention

### Marketplace or Payment Product

Usually include:

- buyer/seller roles
- order flow
- payment/refund
- dispute handling
- fraud/risk controls
- finance reports

High-risk decisions:

- refund rules
- chargeback handling
- escrow or settlement timing
- tax and invoice obligations

### Content or Media Product

Usually include:

- content model
- publishing workflow
- review workflow
- recommendation or ranking
- copyright/reporting

High-risk decisions:

- takedown policy
- content visibility
- creator monetization
- ranking transparency

## Existing Folder Rules

- If target folder is empty, create the full lean structure.
- If target folder already has docs, read existing entry docs first.
- If `AGENTS.md` exists, patch it instead of replacing it.
- If `CONTEXT.md` exists and is long, create a compact version only if the user asked to clean it; otherwise add the cleanup rule without deleting content.
- Never delete files unless the user explicitly asks.

## Output Summary

Final response should include:

- created files count
- updated files count
- target folder
- whether unresolved human decisions were found
- verification performed, if any

