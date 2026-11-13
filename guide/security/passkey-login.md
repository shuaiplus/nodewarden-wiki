# Passkey Login

NodeWarden supports WebAuthn/FIDO2 account login and optional PRF-based vault unlock. Keep your master password and a recovery method available: authentication and access to the encrypted vault key are separate steps.

## Three different passkey features

| Feature | Purpose |
| --- | --- |
| Account passkey login | Authenticate to NodeWarden without typing the master password. A verified account passkey satisfies the login 2FA requirement. |
| PRF vault unlock | Use authenticator PRF output to unwrap the vault key locally. This requires a credential with a saved encrypted keyset and a browser/authenticator that returns PRF output. |
| Passkey as a second factor | Add WebAuthn verification to password login. These credentials have a separate purpose from account-login credentials. See [Two-Step Login and Devices](/guide/security/two-factor-devices). |

Windows native credential integration in Bitwarden Desktop is another client capability. NodeWarden advertises `windows-native-credential-sync: true` in its configuration; that flag is not proof that every desktop release supports account passkey login or PRF unlock.

## Create and manage an account passkey

1. Sign in to the Web Vault and open the account passkey controls in security settings.
2. Add a passkey, verify the master password, and give the credential a recognizable name.
3. Follow the browser or authenticator prompt. Enable vault unlock when the device supports PRF.
4. Try the login flow before relying on it as your main way to enter the vault.

Each account supports up to five account-login passkeys; the two-factor passkey list has its own five-credential limit. Security settings also allow deletion and PRF keyset updates, with master-password verification for sensitive changes.

If a credential only authenticates the account, the vault still needs the master password to unlock. The **Enable for unlock** action can add a PRF keyset to an existing credential when supported.

## Login and client compatibility

In the NodeWarden Web Vault, choose **Login with Passkey**, select a credential, and complete the device prompt. Direct vault unlock succeeds only when the saved keyset and current PRF capability are both available.

| Environment | What the current repository provides |
| --- | --- |
| NodeWarden Web Vault | Account login, management, and PRF unlock flows. Browser and authenticator capabilities determine availability. |
| Official Chromium extensions | Built-in trusted extension origins and account WebAuthn APIs. The client version must expose the corresponding login flow. |
| Official desktop clients | Trusted `bw-desktop-file://bundle` origin, WebAuthn connector compatibility, settings-dialog and Windows native credential feature flags. |
| Official mobile clients | A mobile WebAuthn connector with callback handling for verification workflows; this alone does not establish account passkey login support in every mobile release. |
| Other browser extensions | Availability depends on their WebAuthn/RP-ID support and client implementation; do not infer support from the web browser alone. |

The repository provides protocol support rather than an exhaustive device acceptance matrix. When reporting a failure, include client version, OS, browser, authenticator, and whether account login, PRF unlock, or 2FA failed.

## Connector pages and deployment

Official-client verification can use `/webauthn-connector.html` and `/webauthn-mobile-connector.html`, with their matching JS assets. Keep their exact URLs: serving the SPA shell, redirecting away from `.html`, or imposing an extra frame restriction can break the protocol. The Worker makes a framing exception for the desktop/browser connector, whose code validates its parent.

Use the current Wrangler asset configuration with `html_handling = "none"`. `HIDE_WEB_VAULT=1` also hides connector assets, so account for that when choosing client login methods. Domain/RP-ID changes can make existing credentials unavailable; configuration is covered in [Configuration and Secrets](/guide/deployment/configuration).

## PRF key handling and offline use

The frontend derives encryption and authentication keys from authenticator PRF output and decrypts the wrapped user key locally. PRF output is not sent to the NodeWarden server. Registered public credentials and encrypted keysets are stored in `webauthn_credentials`; authenticator private keys remain with the authenticator.

Account login still requires the server. Offline unlock is a separate flow that requires previously cached vault data and an offline unlock record. See [Offline Usage](/guide/client/offline-usage) before depending on it.

## Troubleshooting

- Creation fails: check HTTPS, WebAuthn availability, the five-credential limit, and the configured RP ID/origins.
- Verification succeeds but the vault stays locked: check whether the credential has an unlock keyset and whether the current authenticator returns PRF output. Use the master password if needed.
- Official-client prompts fail: inspect connector requests for redirects, `404`, SPA HTML, or frame-policy errors; check proxies and `HIDE_WEB_VAULT`.
- A client offers no passkey action: check that client's feature support instead of assuming the server can add the UI.

## API and implementation

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/identity/accounts/webauthn/assertion-options` | Public account-login challenge. |
| `POST` | `/identity/connect/token` | Account passkey authentication with `grant_type=webauthn`. |
| `GET`, `POST`, `PUT` | `/api/webauthn` | List credentials, create a credential, or update its encryption keyset. |
| `POST` | `/api/webauthn/attestation-options` | Registration options after master-password verification. |
| `POST` | `/api/webauthn/assertion-options` | Options for updating a credential's keyset. |
| `POST` | `/api/webauthn/{id}/delete` | Delete a credential after verification. |

See `src/handlers/account-passkeys.ts`, `src/utils/account-passkeys.ts`, `src/utils/origins.ts`, and `webapp/src/lib/account-passkeys.ts`. Connector regression checks use `npm run test:webauthn-connectors`; broader account APIs are listed in [API Reference](/guide/core/api-reference).
