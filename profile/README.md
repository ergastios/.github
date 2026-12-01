![Ergastios: Every feature. Every user. One plan.](banner.png)

# Ergastios

**A modern LIMS for testing labs. Built in Canada.**

Ergastios is a laboratory information management system for independent and mid-size testing labs. It covers the full path from sample receipt to signed certificate to paid invoice, without per-seat pricing, long implementations or dated interfaces.

Learn more at [ergastios.com](https://ergastios.com).

## Who it's for

Testing labs working in:

- Cannabis
- Food and beverage
- Environmental
- Agriculture
- Oil and gas
- Cosmetics
- Industrial chemicals

## What it does

- **Receiving and custody:** submissions, labels and barcode scanning, and an append-only chain of custody.
- **Methods and tests:** a versioned catalogue under change control.
- **Work assignment:** work queues built around analyst competence rules.
- **Runs, batches and QC:** QC samples, run review, hold-time checks and read-only trending.
- **Instrument data import:** bring instrument output straight into runs instead of retyping it.
- **Results and calculations:** typed entry with exact decimals, specifications and rounding, calculations, calibration curves and measurement uncertainty, with full version history. The value as entered is always kept.
- **Review and approval:** independence rules and electronic signatures that re-authenticate the signer.
- **Certificates of analysis:** archival PDF/A output with tamper-evident fingerprints, amendments and withdrawals, and secure delivery links.
- **Quality management:** QMS included on every plan.
- **Client portal and mobile app:** clients submit samples, follow their work, download certificates and pay invoices online.
- **Billing:** quotes, invoicing, lab-configured tax, credit notes, statements, and online payments through the lab's own merchant account.
- **Builder:** configure fields and forms without code.
- **Import and integrations:** bulk import with mapping and dry runs, plus a REST API.
- **Sign-in:** sign in with Google or Microsoft, with full SSO on Enterprise.

## How it's built

- **Integrity first:** audit logs, custody, result versions, signatures and payments are append-only and enforced in the database. Each lab's audit log is hash-chained.
- **Tenant isolation:** every lab's data is separated at the database level with row-level security that fails closed. Larger labs can run on dedicated infrastructure.
- **Data residency:** lab data stays in the region the lab chooses: Canada, the United States or the European Union.
- **Unlimited users:** pricing is based on usage, not seats.
- **Bring your own payment provider:** labs connect their own merchant accounts. Ergastios never holds a lab's funds.
- **Built-In Intelligence, with limits:** AI assistance helps with tasks like mapping imported columns, using structural information only. It never sees result values or personal data, and it never produces results, calculations or pass/fail decisions.

## Security

If you believe you've found a security issue, please contact us privately through [ergastios.com](https://ergastios.com) rather than opening a public issue.

---

© Ergastios. All rights reserved.
