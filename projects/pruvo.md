# PRUVO

A platform where professionals back each achievement with evidence and have it verified,
so employers can trust what they read. From the verified profile it generates resumes,
cover letters and application packages.

**Nov 2025 – Mar 2026 · sole author, end to end** — about 39,000 lines, 146 REST endpoints,
62 entities and 24 pages, from the API contract to the deployed app.

## What I built

- **A credit ledger that can't lose updates:** credits are spent first from the lot that
  expires soonest, using conditional SQL updates that stay correct under concurrent
  requests, with distinct errors for "not enough credit" and "try again".
- **A multi-reviewer verification engine:** a claim is approved when enough reviewers
  agree, and the vote and the state change are saved together. If a document is refuted,
  every claim that cites it is invalidated.
- **Upload security:** file types are checked by their real content, not by what the
  browser says, which closed a stored-XSS hole. HTML is sanitized with an allow-list.
- **Deny-by-default access:** every endpoint requires login unless marked public, and
  other users' records answer 404 instead of revealing that they exist.

## Stack

NestJS · TypeORM · PostgreSQL · Next.js · React · OpenAPI

*Code is private for now. Available to walk through in an interview.*
