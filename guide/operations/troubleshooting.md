# Troubleshooting

## API 500 after deployment

Check:

- D1 is bound as `DB`.
- `JWT_SECRET` exists and has at least 32 characters.
- `JWT_SECRET` is not the example value.
- Worker logs do not show database initialization errors.
- `NOTIFICATIONS_HUB` Durable Object migration and binding succeeded.

## Registration fails

Common causes:

- Weak or missing `JWT_SECRET`.
- Invalid email format.
- Frontend did not submit `publicKey` or `encryptedPrivateKey`.
- KDF parameters are below minimum requirements.
- Later user registration has no invite.

## Official client login fails

Check:

- Server URL does not include `/api`.
- Client can access `/identity/accounts/prelogin`.
- Password is correct.
- TOTP is required or not.
- Account is not disabled.
- Login failures did not trigger temporary lockout.

## Sync succeeds but the client cannot open the vault

Focus on:

- Whether a cipher `name` is not a valid EncString.
- Whether an attachment `fileName` is not a valid EncString.
- Whether an SSH key is missing `keyFingerprint`.
- Whether `UserDecryptionOptions` was broken.
- Whether abnormal data was recently imported.

## Attachment download returns 401

Possible causes:

- Download token expired.
- Token was already used once.
- `JWT_SECRET` changed.
- `cipherId` or `attachmentId` does not match.

## Remote backup fails

Check:

- WebDAV URL starts with `http://` or `https://`.
- WebDAV username and password are correct.
- S3 endpoint, bucket, access key, and secret key are complete.
- Remote path allows directory creation.
- Worker can reach the target storage.
- Another backup or restore task is holding the run lock.

## Restore fails

Check:

- ZIP came from a NodeWarden instance backup.
- File name hash matches.
- Target instance already has vault or Send data and may need replace-existing.
- Attachment storage is bound.
- KV mode did not hit a large attachment.

## Frontend pages or assets return 404

Check whether runtime `HIDE_WEB_VAULT` is `1`. It hides frontend assets and WebAuthn connector pages while keeping client APIs available. Remove it or set another value to restore the frontend; a PWA may still open from local cache. Also check the frontend build and `ASSETS` binding.

## Registration reports unavailable browser cryptography

Use HTTPS and a browser with Web Crypto support. The Web Vault checks secure-context and cryptographic capabilities before creating account keys, so this message points to the browser environment rather than an account or D1 failure.

## CLI login fails after receiving a token

Check for a 404 at `POST /api/accounts/key-management/user-key-id` or missing related sync fields. Update to server code with the endpoint and check schema initialization logs. Same-value retries and concurrent backfills should return empty 200. Do not reset the master password or delete accounts to address a compatibility mismatch.

## WebSocket returns 401 or stops pushing

Negotiate again with a Bearer header and connect to `/notifications/hub?id=...` with the new `connectionToken`. Tickets last 60 seconds and can be consumed only once; old `access_token=<JWT>` URLs no longer authenticate. Check that proxies preserve Upgrade, headers, and the ticket parameter.

## Saving an item reports a conflict

The server has a newer revision or a concurrent save happened during the request. Copy the draft changes you need, reopen the latest item, and apply them again. Omitting notes and custom fields from a full update means clearing them; integrations must not rely on omission to retain old values.
