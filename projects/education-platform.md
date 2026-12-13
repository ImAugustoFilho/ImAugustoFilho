# K-12 education platform

SaaS used by Chilean schools: academic records, enrollment, class diaries, grades and
regulatory reporting. It replaces the academic module of a legacy Laravel ERP, one piece
at a time, while both systems keep running.

**Apr 2026 – present · front-end technical lead, AI assistant author**

## What I built

- **One design system for the whole front end:** brought four developers onto a shared
  component library, rewrote the screens that didn't follow it, and authored every
  standardization change in the repository.
- **The AI assistant**, on Anthropic's Claude API, written directly on the SDK: it
  answers questions about the school's data, guides users to the right screen, and
  proposes changes that the user confirms before anything is saved.
- **Its evaluation suite (~3,000 lines):** 42 reference questions with expected answers,
  plus free checks that run without calling the model and stop the paid run when the
  prompt is already broken. Includes a check that the suite fails on an empty tool list,
  so it can't pass by accident.
- **Measuring intermittent failures properly:** a 1-in-20 error looks fixed or broken
  depending on luck, so I measure it as a rate over repeated runs and report when a fix
  is not statistically proven.
- **AI cost control:** simple questions go to a cheaper model and only hard ones are
  escalated, with prompt caching and token accounting checked against the provider's
  real invoices.
- **Safe write path:** the model never writes to the database; the browser re-runs the
  confirmed change through the normal endpoints, so permissions and audit rules are never
  duplicated or bypassed.
- **Login bridge with the legacy ERP:** single sign-on and switching between both
  systems.
- **Public marketing site, metrics dashboard and charting layer**, built end to end, plus
  the Android app.

## Stack

NestJS 11 · Prisma · PostgreSQL · Angular 21 (standalone, zoneless, signals) · Claude API · Capacitor · Docker

*Code is private (employer's property). Available to walk through in an interview.*
