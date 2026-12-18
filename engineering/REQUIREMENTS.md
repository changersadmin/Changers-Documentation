# Platform Requirements

This document lists what the Changers platform must do before and after launch. It describes the current state of each requirement so a reader can see what is done, what is partly done, and what is still open.

Status key: **Done** (shipped and verified), **Partial** (shipped with known gaps), **Open** (not yet built).

## 1. Hosting and infrastructure

| Requirement | Status | Notes |
| --- | --- | --- |
| Web app hosted on Vercel (team `changers4`, project `changers`) | Done | Root Directory is `web`. Pushes to `master` on GitHub deploy to production. |
| Custom domain `changers.dev` managed in Cloudflare DNS | Done | Resolves to Vercel. |
| Auth, profiles, and content stored in Appwrite Cloud (region fra) | Done | Project `6b22b884003cb5421622`, database `changers`. |
| Contact and DSAR records in Postgres (Neon, region fra1) | Done | Tables: `contact_messages`, `rate_limit_hits`. Schema is created on first use. |
| Uploaded media stored in the media database | Done | Media rows and files are removed during erasure. |
| Production security headers (CSP, HSTS, frame-ancestors none) | Partial | `script-src` still allows `'unsafe-inline'`. Nonce-based CSP is open. |

## 2. Accounts and access

| Requirement | Status | Notes |
| --- | --- | --- |
| Quick sign-up with email and password | Done | Email verification page at `/verify-email`. |
| Sign-in, password reset, and first-run admin setup | Done | `/sign-in`, `/reset-password`, `/setup-admin`. |
| Sign-in attempts are throttled | Done | Throttle module has unit tests. |
| Admin can moderate content | Partial | Moderation tools exist. End-to-end moderation test coverage is limited. |

## 3. Community features

| Requirement | Status | Notes |
| --- | --- | --- |
| Posts, comments, saved posts, follows, blocks | Done | |
| Clubs, rooms, and projects with membership | Done | Leaving or deleting a club updates memberships. |
| Events with RSVPs | Done | |
| Messaging (rooms and threads) | Done | |
| Built-in tools: documents, slideshows, tables, code, designs, films | Done | Each item can be private or shared. |
| Search across public content | Done | Built from a search index field. Erasure rebuilds it. |
| Badges | Done | |

## 4. Safeguarding and public information

| Requirement | Status | Notes |
| --- | --- | --- |
| Public pages: about, terms, privacy, safeguarding, code of conduct | Done | Content lives in the `policies` folder of the docs repo. |
| Safeguarding reporting route | Done | Reports go to `changersadmin@gmail.com`. |

## 5. Data protection (GDPR)

| Requirement | Status | Notes |
| --- | --- | --- |
| Public DSAR form at `/dsar` | Done | Returns a reference number. Stored in Postgres. |
| DSAR submissions are rate limited per IP | Done | Default 10 per hour, set with `CONTACT_RATE_LIMIT_MAX`. Only a SHA-256 hash of the IP is stored. |
| Signed-in data export (Article 15/20) | Done | Includes Appwrite documents, media metadata, and DSAR messages matched by account email or user id. |
| Account erasure (Article 17), with a delete mode and an anonymize mode | Done | Anonymize keeps community content with identity removed. Delete removes owned documents. Both remove DSAR rows matched by account email. |
| Retention of DSAR records | Open | No automatic purge yet. Needs a retention period decided by the team. |
| Records of processing and data processing agreements | Open | Needs to be written and signed by the team. |

## 6. Mobile

| Requirement | Status | Notes |
| --- | --- | --- |
| Installable as a PWA on iOS Safari and Android Chrome | Partial | Manifest and icons are in place. Install flow still needs testing on a real iPhone and Android device. |

## 7. Engineering quality

| Requirement | Status | Notes |
| --- | --- | --- |
| TypeScript strict check passes | Done | `tsc --noEmit`. |
| Unit tests | Done | 117 tests in 16 files (Vitest). |
| Production build | Done | `next build` on Next.js 16.5.3. |
| Dependency advisories | Partial | One high advisory remains: `zod` 3.x (upgrade to 4.x is a breaking change, deferred). |
| Static analysis and container/dependency scanning in CI | Open | CodeQL and Trivy workflows are planned in `.github/workflows/`. |
| End-to-end browser tests | Partial | Playwright is set up. Coverage of the DSAR and erasure flows is still to add. |

## 8. Launch checklist

- [ ] Rotate the Appwrite server API key (expires 2027-01-16) and update the Vercel production variable.
- [ ] Remove test DSAR rows in Neon (test addresses only).
- [ ] Verify the PWA install flow on iPhone Safari and Android Chrome.
- [ ] Enable GitHub Actions for the scanning workflows.
- [ ] Decide the DSAR retention period and write it into the privacy policy.
