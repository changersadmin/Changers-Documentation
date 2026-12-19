# Threat Model

This document describes what Changers protects, who might attack it, and the controls in place. It covers the web app, Appwrite Cloud, Neon Postgres, and the Vercel and Cloudflare layers in front of them.

## 1. System overview

- **Web app:** Next.js 16 (App Router) on Vercel. Serves public pages and authenticated pages. Route handlers run as serverless functions.
- **Identity and content:** Appwrite Cloud. Holds accounts, profiles, posts, events, messages, and tool documents. The web app talks to it with a project id and, on the server only, an API key.
- **Contact and DSAR store:** Neon Postgres (fra1). Holds contact and data-subject request messages, and rate-limit counters.
- **Media store:** Postgres metadata plus files on the server media root.
- **DNS and TLS:** Cloudflare for `changers.dev`. Vercel terminates TLS.
- **Email:** SMTP through nodemailer for contact replies and digests.

## 2. Assets

| Asset | Why it matters |
| --- | --- |
| Account credentials and sessions | Account takeover. |
| Personal data in profiles, messages, and DSAR requests | GDPR obligations. Many users are students, so the bar is higher. |
| Content from minors or about minors | Safeguarding duty. |
| Appwrite server API key | Full administrative access to the Appwrite project, including deleting accounts. |
| Neon `DATABASE_URL` | Read and write access to contact messages and rate-limit data. |
| Media files | Personal images and documents. |

## 3. Trust boundaries

1. Browser to Cloudflare and Vercel (public internet).
2. Vercel serverless functions to Appwrite Cloud (HTTPS, API key).
3. Vercel serverless functions to Neon (TLS with certificate verification).
4. Vercel functions to SMTP (credentials in environment variables).

`NEXT_PUBLIC_*` values are public by design. They never guard privileged operations. The Appwrite server key is read only from `APPWRITE_API_KEY` on the server.

## 4. Threats and controls

### 4.1 Account takeover and credential stuffing

- **Threat:** Attackers try many passwords against sign-in.
- **Controls:** Sign-in throttling (`lib/auth/throttle`). Appwrite handles password hashing and sessions. Password reset and email verification flows exist.
- **Residual risk:** Throttling state is per instance unless backed by a shared store. Consider a shared limiter or Appwrite-side limits before launch.

### 4.2 Abuse of public forms (DSAR, contact)

- **Threat:** Bots flood the DSAR and contact forms, filling the database or sending spam email.
- **Controls:** DSAR submissions are rate limited per IP in Postgres (`rate_limit_hits`), so the limit holds across serverless instances. Only a SHA-256 hash of the IP is stored. The default limit is 10 per hour.
- **Residual risk:** Contact form limits should be checked against the same store. Consider a CAPTCHA if abuse appears.

### 4.3 Cross-site scripting (XSS)

- **Threat:** User content (posts, comments, documents, code snippets, designs) runs script in other users' browsers.
- **Controls:** React escapes output by default. Content Security Policy in `next.config.ts` restricts sources, sets `frame-ancestors 'none'`, and limits `connect-src` to the Appwrite origin.
- **Controls (current):** `proxy.ts` generates a per-request nonce. `script-src` is `'self' 'nonce-…'` with no `'unsafe-inline'`. Next.js applies the nonce to its own scripts, and the root layout applies it to the theme bootstrap script. Verified in a browser with zero CSP violations on `/` and `/dsar`.
- **Residual risk:** `style-src` still allows `'unsafe-inline'` because the app uses inline style attributes. Inline scripts must take the nonce. Any new inline `<script>` needs the nonce from `x-nonce`, or it will be blocked.

### 4.4 Clickjacking and transport

- **Controls:** `frame-ancestors 'none'`, `X-Frame-Options`, HSTS with preload, and HTTPS only through Vercel and Cloudflare.

### 4.5 Secrets exposure

- **Threat:** API keys leak through git history, logs, or client bundles.
- **Controls:** `.env*` files are ignored by git. Server-only keys are not prefixed `NEXT_PUBLIC_`. Vercel stores production secrets. Error responses from Appwrite are truncated before they are thrown.
- **Known incident:** An Appwrite key was committed in an earlier version of the repo and is in git history. It has been removed from the working tree. **Action:** rotate it (expires 2027-01-16) and update the Vercel production variable.

### 4.6 Authorization and IDOR

- **Threat:** A user reads or changes another user's documents by guessing ids.
- **Controls:** Ownership and membership attributes are checked on every collection (`author_id`, `user_id`, `members`, `participants`). Erasure and export use the same ownership maps.
- **Residual risk:** Appwrite permissions are configured in the Appwrite console and in `scripts/setup-cloud.mjs`. Review them when collections change. Access-control test coverage should be expanded.

### 4.7 Personal data in logs and exports

- **Threat:** Personal data leaks through logs, or an export goes to the wrong person.
- **Controls:** Export and erasure are only available to the signed-in account. DSAR records store the IP as a hash. Error messages returned to clients are generic.
- **Residual risk:** The DSAR export is delivered in the signed-in session. There is no email delivery of data, so an attacker with a hijacked session can export data. Session security is therefore critical.

### 4.8 Erasure completeness

- **Threat:** Personal data survives an erasure request in one of the stores.
- **Controls:** Erasure covers Appwrite collections, the profile, the Appwrite account, media metadata and files, and DSAR rows matched by account email or user id. Anonymize mode keeps community content with the name removed and removes the user from member lists.
- **Residual risk:** Backups in Neon and Appwrite retain data for their own retention periods. This must be described in the privacy policy. Failures are reported back in the `errors` list, so an operator must review them.

### 4.10 Safeguarding of minors

- **Threat:** Adults contact minors, or harmful content is posted.
- **Controls:** Safeguarding policy and reporting route (`changersadmin@gmail.com`). Block and report features. Moderation tools for admins.
- **Residual risk:** Moderation response times and staff training are operational items, not code. They must be owned by a named person before launch.

### 4.9 Supply chain and dependencies

- **Threat:** A vulnerable or malicious dependency is shipped.
- **Controls:** `npm audit` in the release routine. `postcss` pinned by npm overrides. Next.js upgraded to 16.5.3 to clear the critical advisory. Planned: CodeQL and Trivy in CI.
- **Residual risk:** `zod` 3.x has a high advisory. The fix is a breaking upgrade to 4.x and is scheduled after launch.

## 5. Open items ranked by risk

1. Rotate the Appwrite server API key.
3. Confirm Appwrite collection permissions match the ownership rules.
4. Add shared-store rate limiting for sign-in and contact forms, if abuse appears.
5. Upgrade `zod` to 4.x.
6. Enable CodeQL and Trivy in GitHub Actions.
