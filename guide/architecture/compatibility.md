# Compatibility Strategy

NodeWarden's compatibility goal is that common official Bitwarden clients can log in, sync, read and write vault data, upload attachments, and use Send.

## Not a full enterprise protocol

NodeWarden explicitly does not implement:

- Organizations
- Collections
- Member permissions
- SSO
- SCIM
- Enterprise policies

Therefore empty `collections` and `policies` in sync responses are expected.

## EncString validation

Encrypted cipher fields must match Bitwarden EncString shape. The server validates key fields so bad data does not enter sync responses.

Examples:

- Cipher `name` must be a valid EncString before sync returns it.
- Login username, password, TOTP, and URI are normalized.
- Field names and values are normalized.
- Attachment `fileName` must be valid, or the attachment is not emitted.

## Android compatibility points

The code intentionally keeps several fields needed by Android clients:

- Token payload `email_verified` and `amr`.
- `UserDecryptionOptions` and camelCase `userDecryption`.
- SSH key `keyFingerprint`.
- Non-empty attachment `url`.
- 2FA recovery-code provider compatibility across historical values.

## Extended cipher types

The Web Vault and `/api/sync` support Bitwarden extended types such as **bank account**, **driver's license**, and **passport**, in addition to login, card, identity, secure note, and SSH key flows. Icons and import/export paths treat them like other ciphers with EncString validation.

## Unknown field passthrough

Cipher save preserves unknown fields, and responses pass them through. If clients add fields that do not conflict with server-controlled fields, NodeWarden should not eat them.

The server primarily overwrites identity, ownership, timestamps, permissions, attachments, deletion state, and archive state.

## Stale update protection

When a client update includes `lastKnownRevisionDate`, the server checks whether the client copy is too old. If the current server `updatedAt` is newer than the client-known time beyond the threshold, the update is rejected so an old copy does not overwrite newer data.

## Debugging compatibility issues

Start with:

- Client version.
- Last `/api/sync` response before failure.
- Whether the failing cipher has invalid EncString data.
- Whether the issue involves SSH keys, FIDO2, attachments, or UserDecryption fields.
- Whether only one platform fails.

## Current client response compatibility

`src/config-response.ts` advertises the API/identity/notifications/icon endpoints and supported feature states. The reported Bitwarden server version is a compatibility value from `LIMITS`, not NodeWarden's package version. Keep configuration, prelogin, account-key, token, and sync responses aligned; newer clients may fail even after a successful token response when an expected field or follow-up endpoint is missing.

`POST /api/accounts/key-management/user-key-id` supports the user-key ID backfill used by newer clients, including CLI 2026.9+. The request accepts `userKeyId` or `UserKeyId` with 32 lowercase hex characters. It is metadata and cannot decrypt a vault. The first write uses a conditional update; repeated or concurrent writes of the same ID return empty `200`, while a different ID is rejected. A successful first write bumps the vault revision so the next sync returns `UserKeyId`.

The config enables the desktop settings dialog and `windows-native-credential-sync`, while official desktop and extension origins are centralized in `src/utils/origins.ts`. WebAuthn connectors and their headers must be checked together. See [Passkey Login](/guide/security/passkey-login) for the distinction between account login, 2FA, PRF unlock, and native credential integration.
