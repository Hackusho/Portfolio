# Primal Tree — Revenue Operations Platform

**Status:** Original application snapshot recovered, December 19, 2026. Private migration verified; runtime verification pending. No deployment or payment processing is claimed.

## Problem and architecture

A small technical consultancy needs an integrated path from public service discovery and lead intake to prospect management, proposals, invoices and project tracking. The recovered implementation uses Next.js, TypeScript, React, Supabase and Stripe.

```mermaid
flowchart TD
 A[Public service website] --> B[Validated lead intake]
 B --> C[Supabase database]
 D[Authenticated admin] --> E[Server-side CRM API]
 E --> C
 E --> F[Checkout session creation]
 F --> G[Stripe]
 G --> H[Signature-verified webhook]
 H --> C
```

## Recovered implementation

- Public marketing pages, contact form, service catalog, SEO metadata, sitemap and robots configuration.
- Administrative interfaces for eight business resources: leads, prospects, tasks, proposals, invoices, projects, outreach drafts and packages.
- Server-side token validation, restricted administrator access, and SQL schema with row-level security enabled.
- Checkout-session and webhook integration; payment-state correctness and reconciliation require further hardening.
- Earlier static website preserved as a historical predecessor.

## Evidence and limitations

Both archives passed ZIP integrity verification and a preliminary credential-pattern scan. Selected source files were inspected. The 27-file platform snapshot has no dependency lockfile or automated tests; builds, live Supabase access, Stripe test payments and deployment were not verified. Proposed integrations for automated outreach and AI prospect discovery are not implemented.

## Repository preservation

The recovered platform and static predecessor are now present in a private Primal Tree repository. The remote tree contains 32 files, including the recovery notes and example configuration. No deployment or live payment test was performed.

## Next milestone

Establish reproducible local builds, test access controls and payment invariants using synthetic fixtures, and prepare a sanitized demonstration without customer data or real transactions. Cloud services and CI remain opt-in.

[Portfolio](../README.md)
