# Email and SMTP

NodeWarden can send transactional email: account verification, new-device alerts, two-step login codes, password hints, email changes, and account deletion links.

Email is optional. Without it, the server still runs, but a few features change behaviour:

- Registration verification (`SIGNUPS_VERIFY`) and email two-step login (`EMAIL_2FA_ENABLED`) are only active when email works.
- Requesting a master password hint shows the hint on screen instead of emailing it (see `SHOW_PASSWORD_HINT`).

Everything in this page is configured with Worker **Variables and Secrets**. Store credentials such as `SMTP_PASSWORD` and `RESEND_API_KEY` as **Secrets**.

## What you need

- This NodeWarden Worker. Cloudflare Workers can open outbound TCP/TLS to ports `587` and `465`; **port `25` is blocked**.
- A sender account: either an **SMTP** mailbox or a **Resend** API key.
- `APP_URL` set to the public address of your instance, so links inside emails point at the right place.

## Quick start with Resend

Resend sends email over an HTTPS API, so there is no outbound TCP to worry about.

1. Create a Resend account, verify a domain (or use their test sender), and copy an API key.
2. Add these to the Worker:
   - `RESEND_API_KEY` (Secret) — your API key.
   - `RESEND_FROM` — the verified sender, for example `NodeWarden <noreply@example.com>`.
   - `APP_URL` — for example `https://nodewarden.example.workers.dev`.
3. Save and redeploy. Mail is now on.

`MAIL_FROM` works as an alias for `RESEND_FROM`, so you can set just `MAIL_FROM` if you prefer.

## Quick start with SMTP

1. Get SMTP credentials from your mail provider (host, port, username, password).
2. Add these to the Worker:
   - `SMTP_HOST` — for example `smtp.example.com`.
   - `SMTP_PORT` — `587` (STARTTLS) or `465` (implicit TLS). Do not use `25`.
   - `SMTP_SECURITY` — `starttls` (default), `force_tls`, or `off`.
   - `SMTP_USERNAME` / `SMTP_PASSWORD` — set both, or neither.
   - `SMTP_FROM` — the sender address, for example `NodeWarden <noreply@example.com>`.
   - `APP_URL` — your public URL.
3. Save and redeploy.

Notes:

- Port `25` is refused by Cloudflare Workers. Use `587` with STARTTLS or `465` with implicit TLS.
- `SMTP_USERNAME` and `SMTP_PASSWORD` must be set together.
- TLS certificates are always validated; `SMTP_ACCEPT_INVALID_CERTS` and `SMTP_ACCEPT_INVALID_HOSTNAMES` are accepted but have no effect.

## Choosing a transport

`MAIL_TRANSPORT` selects the transport explicitly:

| Value | Transport |
| --- | --- |
| `smtp` | SMTP over Cloudflare outbound TCP |
| `resend` | Resend HTTPS API |

If `MAIL_TRANSPORT` (or its alias `EMAIL_TRANSPORT`) is not set, NodeWarden picks automatically:

1. `resend` if `RESEND_API_KEY` is present;
2. otherwise `smtp` if `SMTP_HOST` is present;
3. otherwise email is disabled.

## Verify it works

Administrators can open the admin email tools and send a preview of every template to an address, or send a single test message. If a message does not arrive, check the Worker logs for the transport error.

## Variables

### Transport selection and sender

| Variable | Default | Purpose |
| --- | --- | --- |
| `MAIL_TRANSPORT` | auto | Force `smtp` or `resend`. |
| `EMAIL_TRANSPORT` | — | Alias for `MAIL_TRANSPORT`. |
| `APP_URL` | request origin | Public base URL used in email links. Recommended in production. |
| `DOMAIN` | — | Alias for `APP_URL` (Vaultwarden-compatible). |
| `MAIL_FROM` | — | Shared sender address for either transport. |
| `MAIL_FROM_NAME` | `NodeWarden` | Display name for the sender. |

### SMTP

| Variable | Default | Purpose |
| --- | --- | --- |
| `SMTP_HOST` | — | SMTP server hostname. Required for SMTP. |
| `SMTP_PORT` | `587` (`465` with `force_tls`) | SMTP port. `25` is blocked. |
| `SMTP_SECURITY` | `starttls` | `starttls`, `force_tls`, or `off`. |
| `SMTP_SSL` | `false` | Legacy alias; `true` means `force_tls`. |
| `SMTP_EXPLICIT_TLS` | `false` | Legacy alias; `true` means `starttls`. |
| `SMTP_FROM` | — | Sender address. Required for SMTP if `MAIL_FROM` is not set. |
| `SMTP_FROM_NAME` | — | Sender display name. |
| `SMTP_USERNAME` | — | SMTP username; set together with `SMTP_PASSWORD`. |
| `SMTP_PASSWORD` | — | SMTP password; set together with `SMTP_USERNAME`. |
| `SMTP_AUTH_MECHANISM` | negotiated | Comma list of `plain`, `login`, `xoauth2`. |
| `SMTP_TIMEOUT` | `15` | Seconds, `5`–`25`. |
| `SMTP_HELO_NAME` | `nodewarden` | SMTP `EHLO` name. |
| `HELO_NAME` | — | Alias for `SMTP_HELO_NAME`. |
| `SMTP_DEBUG` | `false` | Log SMTP conversation details. |
| `SMTP_ACCEPT_INVALID_CERTS` | `false` | Accepted but ignored (TLS is always validated). |
| `SMTP_ACCEPT_INVALID_HOSTNAMES` | `false` | Accepted but ignored (TLS is always validated). |

### Resend

| Variable | Default | Purpose |
| --- | --- | --- |
| `RESEND_API_KEY` | — | Resend API key. Required for Resend. |
| `RESEND_FROM` | — | Sender address. Required for Resend if `MAIL_FROM` is not set. |
| `RESEND_FROM_NAME` | — | Sender display name. |
| `RESEND_API_URL` | `https://api.resend.com` | API base URL (must be `https://`). |
| `RESEND_REPLY_TO` | — | Optional Reply-To address. |

### Email-backed features

| Variable | Default | Effect |
| --- | --- | --- |
| `SIGNUPS_VERIFY` | `false` | When email is on, new accounts must verify their address before they can log in. |
| `EMAIL_2FA_ENABLED` | `true` | Allows the email two-step login provider when email is configured. |
| `PASSWORD_HINTS_ALLOWED` | `true` | Allows requesting a master password hint at all. |
| `SHOW_PASSWORD_HINT` | `true` | When email is **off**, whether the hint is shown on screen instead. |
| `EMAIL_TOKEN_SIZE` | `6` | Number of digits in email codes (`6`–`12`). |
| `EMAIL_EXPIRATION_TIME` | `600` | Email code lifetime in seconds (`60`–`3600`). |
| `EMAIL_ATTEMPTS_LIMIT` | `3` | Attempts allowed per email code (`1`–`20`). |

## Emails the server sends

| Email | Sent when |
| --- | --- |
| Welcome | A new account is created and verification is not required. |
| Welcome (verify) | A new account is created while `SIGNUPS_VERIFY` is on. |
| Verify email | A user asks to resend the verification email. |
| New device logged in | A login is seen from a device the account has not used before. |
| Two-step login code | A user signs in with the email two-step provider. |
| Two-step login reminder | A sign-in needs email verification and the user has not finished it. |
| Recover two-step login | A user recovers access with a recovery code. |
| Password hint | A user requests their master password hint. |
| Send access code | Someone opens a file Send that is protected by an email code. |
| Change email | A user requests to change their email address (code to the new address). |
| Change email (taken) | The requested address already belongs to an account. |
| Change email (invited) | The requested address belongs to an invited account. |
| Delete account | A user requests account deletion (link to confirm). |
| SMTP test | An administrator sends a test message. |
| Register verification | Bitwarden-compatible registration verification emails. |

## Troubleshooting

- **Nothing arrives.** Confirm a transport resolves: `RESEND_API_KEY`, or `SMTP_HOST` plus a from address. Check the Worker logs; the reason is logged there.
- **Connection fails on SMTP.** You are almost certainly on port `25`. Use `587` or `465`.
- **Links in emails are wrong.** Set `APP_URL` to your public URL; otherwise links fall back to the request origin.
- **Password hint shows on screen instead of emailing.** Email is not configured, and `SHOW_PASSWORD_HINT` is on. Configure a transport to email it.
- **A template looks right but never arrives.** Some templates are for flows that only run when their feature is enabled (for example `SIGNUPS_VERIFY`).
