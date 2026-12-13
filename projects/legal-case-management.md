# Legal case management

Internal system for a Chilean law firm that handles debt collection: client portfolios,
lawsuits, work orders and the vehicle registry data used to locate assets.

**Sep 2026 – present · technical lead and main author** — I lead the project and wrote
about 84% of the live back-end code and 96% of the front-end code, by git blame.

## What I built

- **The foundation, from scratch:** identity, roles and a permission matrix, audit log,
  file storage on S3, an in-app AI assistant and an Android build.
- **Bulk import of debt portfolios and vehicle data** from the spreadsheets the firm
  receives, with clear error messages when a file has problems.
- **Analysis screens and a dashboard** that keep the monthly view and the historical
  view separate.
- **Work orders and multi-lawsuit handling.**
- **PDF documents generated on the server.**
- **Security hardening:** tokens stored only as SHA-256 hashes and secure HTTP headers.

## Stack

NestJS 11 · Prisma 7 · PostgreSQL 18 · Angular 21 (standalone, zoneless) · Docker · Capacitor

*Code is private (employer's property). Available to walk through in an interview.*
