# Email Architecture

NodeWarden's email support is optional and self-contained. This page explains how it is built so you can extend it without reading every file.

For setup and variables, see [Email and SMTP](/guide/deployment/email).

## Where the code lives

```text
src/services/mail/
  config.ts     resolveMailConfig, feature flags, code size/TTL/attempts
  index.ts      sendMail dispatcher, every send*Email function, queueMail
  templates.ts  HTML and text templates, shared renderLayout
  codes.ts      one-time code generation and HMAC hashing
  links.ts      signed email link tokens and buildEmailLink
  mime.ts       MIME message builder, mailbox parsing, header-injection checks
  smtp.ts       SMTP transport over Cloudflare outbound TCP
  resend.ts     Resend HTTPS transport
  types.ts      MailConfig, MailMessage, MailError, status types
```

Handlers that send mail:

- `src/handlers/accounts.ts` — welcome, verification, password hint, change email, delete account
- `src/handlers/identity.ts` — new device, incomplete two-step login
- `src/handlers/two-factor-email.ts` — email two-step codes and recovery
- `src/handlers/sends-shared.ts` — file Send access codes
- `src/handlers/admin-email.ts` — template previews and test sends

## Configuration resolution

Everything starts from `resolveMailConfig(env)` in `config.ts`:

1. Pick a transport: explicit `MAIL_TRANSPORT`, else `resend` when `RESEND_API_KEY` is present, else `smtp` when `SMTP_HOST` is present, else `null`.
2. Resolve the sender (`RESEND_FROM` / `SMTP_FROM` / `MAIL_FROM`) and display name.
3. Validate the transport details (SMTP host/port/TLS/auth, Resend key/URL).
4. Return `{ config, warnings, error }`.

`isMailConfigured(env)` is just `!!resolveMailConfig(env).config`. Feature flags such as `isEmail2faEnabled` and `isSignupsVerifyEnabled` are `isMailConfigured(env) && flag(...)`, so they are off automatically when no transport resolves.

The `Env` interface in `src/types/index.ts` documents every supported variable.

## Sending a message

`index.ts` exports one `send*Email` function per email. Each one:

1. Calls `resolveMailConfig(env)` and returns early if mail is off.
2. Builds the content from a template in `templates.ts`.
3. Calls `sendMail(env, message)`, which dispatches to `sendSmtpMail` or `sendResendMail`.

`sendMail` returns the transport's message id. Failures throw a `MailError`; the caller decides whether that matters.

`mime.ts` builds the raw message (`multipart/alternative` HTML + text), encodes headers, and rejects header injection so user-supplied values can never add headers.

## Templates

`templates.ts` renders both an HTML and a plain-text body through a shared `renderLayout`. Rules:

- Every user-supplied value is escaped (`escapeHtml` in HTML, `oneLine` in text).
- Security alerts (new device, two-step login, recovery) must **not** tell the reader they can "safely ignore" the email.
- Low-risk emails carry their own "you can safely ignore this" line; there is no blanket footer sentence.
- Device labels come from one canonical Bitwarden device-type map in `src/utils/device.ts`.

## One-time codes and signed links

Two mechanisms sit beside the templates:

- **Codes** (`codes.ts`): `generateEmailCode(length)` produces an unbiased numeric code. `hashEmailCode(secret, { scope, id, code })` stores an HMAC, never the code itself, and `verifyEmailCodeHash` compares in constant time. The secret is `JWT_SECRET`.
- **Links** (`links.ts`): `createEmailLinkToken` signs a token with a `purpose` (`verify-email`, `register-verify`, `delete-account`), a subject (`sub`), the email, and an expiry (default 24 hours). `verifyEmailLinkToken(env, token, purpose)` checks the purpose, signature, and expiry. `buildEmailLink` appends the token to an `APP_URL`-based path.

## Background delivery

Emails are dispatched with `queueMail(promise, label)` so the HTTP request is not held open while a transport connects. `queueMail` uses the Worker's `waitUntil` and logs failures instead of throwing into the request path. Triggers that must not leak timing (for example an unknown address on password-hint or delete-recover) always take the same code path.

Public endpoints run a rate-limit budget check that **fails open on timeout**, so a stalled limiter store can never wedge a request.

## Flows

| Flow | Entry points | Storage touched |
| --- | --- | --- |
| Registration welcome | `POST /api/accounts/register` | `users.email_verification_required` |
| Email verification | `verify-email` link → `POST /api/accounts/verify-email-token` | `users.email_verified_at` |
| New device alert | login in `identity.ts` | `devices` |
| Email two-step login | `two-factor-email.ts` | `email_two_factor` |
| Send access code | `sends-shared.ts` | `sends_otp` |
| Password hint | `POST /api/accounts/password-hint` | `users.master_password_hint` |
| Change email | `POST /api/accounts/email-token`, `POST /api/accounts/email` | `users.email_new`, `users.email_new_token` |
| Delete account | `POST /api/accounts/delete-recover`, `POST /api/accounts/delete-recover-token` | deletes the user |

Change email works in two steps: `email-token` verifies the master password, confirms the new address is free, emails a code, and stores `email_new` / `email_new_token`; `email` verifies the code, swaps the address and key, rotates the security stamp, and revokes refresh tokens. Delete account emails a signed link; the link handler deletes the user and their stored files.

## Adding an email

1. Add a `*Template` (HTML + text) in `templates.ts`.
2. Add a `send*Email` in `index.ts`.
3. Call it from the trigger with `queueMail(...)`.
4. Add a preview entry in `admin-email.ts` so admins can test it.
5. Add a render check in `scripts/mail.test.ts` (`npm run test:mail`).

## Tests

- `npm run test:mail` — MIME building, code/link round-trips, template rendering, device labels.
- `npm run test:email-account-flows` — change-email and delete-account handlers over a fake D1.
- `npm run test:client-compat` — public endpoints reachable from official client origins.

Because the transport talks to a real network, transport behaviour is covered by unit tests around message building and by the admin test-send path rather than by network integration tests.
