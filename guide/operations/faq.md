# FAQ

## Can I change `JWT_SECRET` casually?

No. Changing it invalidates old tokens and breaks backup settings runtime decryption. Production instances should keep it as a long-lived Cloudflare Secret.

## Can I recover a forgotten master password by editing the database?

No. `master_password_hash` is only for login verification, not vault decryption. Editing the database cannot decrypt the existing vault.

## Does backup include Send?

Current instance backups do not export the `sends` table or Send files. They mainly back up users, ciphers, folders, domain rules, attachments, and backup settings.

## Why are attachment files missing from remote backup ZIPs?

Remote backups store attachment bodies separately in the remote `attachments/` directory so attachments can be reused incrementally. The ZIP manifest records references. Restore reads those blobs as needed.

For a complete local export, if attachments are selected, the frontend fetches blobs and repackages a ZIP that includes attachment files.

## Why do large attachments fail in KV mode?

Cloudflare KV has a single-object size limit. NodeWarden caps attachment and Send files to 25 MiB in KV mode. Use R2 for large attachments.

## Do updates require manual SQL?

Usually no. The Worker automatically runs idempotent schema initialization based on `config.schema.version`.

## Why is the first user an administrator?

During first registration, if the `users` table is empty, the server assigns the first user `admin` role and writes `registered=true`.

## Does Password Security upload my passwords?

No. The Web Vault checks **exposed** passwords with Have I Been Pwned’s **k-anonymity** range API: only the first five hex characters of a local SHA-1 leave the browser. Reuse and weak checks stay fully local. Nothing goes through the NodeWarden Worker for this feature. See [Password Security Check](/guide/security/password-security).

## Should I report NodeWarden issues to Bitwarden?

No. NodeWarden is an independent project and is not affiliated with Bitwarden. Report NodeWarden issues in the NodeWarden project.

## I found a mistake in this wiki. How do I report it?

Documentation lives in a separate repository: [github.com/shuaiplus/nodewarden-wiki](https://github.com/shuaiplus/nodewarden-wiki).

- **Quick fix:** On any page, use **Edit this page on GitHub** (top right) and open a pull request.
- **Discussion:** Open an [Issue](https://github.com/shuaiplus/nodewarden-wiki/issues) with the page URL and what is wrong.
- **Product bugs** (login, sync, backup, clients): use [NodeWarden Issues](https://github.com/shuaiplus/NodeWarden/issues), not the wiki repo.

## Why is JWT_SECRET missing after I configured it

Configure it as a runtime Secret under the Worker's Variables and Secrets. Build variables are available only during the build and do not replace runtime Secrets. KV CLI deployments use `npx wrangler secret put JWT_SECRET -c wrangler.kv.toml`. Keep the existing Secret when updating rather than generating a replacement.

## Why does redeployment still require an invite

Redeploying or deleting a Worker does not automatically remove users and registration settings from D1. Reusing the original database keeps the existing invite requirement. Preserve these records when upgrading an existing instance.

## Can I keep only official-client access

Set runtime `HIDE_WEB_VAULT=1` to hide server-hosted frontend pages and static assets while preserving client APIs. Cached PWAs can still open, and verification flows that need WebAuthn connector pages are affected. See [Configuration and Secrets](/guide/deployment/configuration).

## Does the generator automatically save passwords or SSH private keys

It does not automatically write them to the vault. Options are saved in the browser, while SSH key pairs stay in page memory. Save the private key before leaving or generating another pair. See [Password and Key Generator](/guide/core/generator).
