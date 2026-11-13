# Password and Key Generator

Open **Tools → Generator** in the Web Vault, or use `/generator`. Select a mode, adjust its options, then copy or download the result and save it where needed. Generating a value does not create or update a vault item automatically.

## Generation modes

| Mode | Options and behavior |
| --- | --- |
| Password | Length, uppercase/lowercase, digits, symbols, minimum counts for each enabled character type, and avoidance of ambiguous characters. If the minimum counts exceed the chosen length, the generated length grows to satisfy them. |
| Passphrase | Word count, separator, capitalization, optional number, and the built-in EFF or a custom word list. |
| PIN | Numeric codes with a configurable length. |
| Username | Word count, delimiter, capitalization, numbers, a custom word, and EFF or custom word lists. |
| Email alias | Plus-addressed, catch-all, or subdomain-style address strings. This does not create a mailbox or configure an email provider. |
| SSH key | Ed25519 or RSA with 2048, 3072, or 4096 bits, a public-key comment, and a SHA-256 fingerprint. |

## Local generation and saved options

Random values are generated in the browser with `crypto.getRandomValues`; SSH key pairs use Web Crypto. The generator does not send the generated secret to the NodeWarden server. HTTPS and a browser with the required cryptographic APIs are needed for SSH generation.

Generator options are saved in this browser's localStorage, including custom word lists and email/domain inputs. Generated SSH key pairs remain in page memory rather than being saved as generator settings. Save the private key before navigating away, changing key options, or generating another pair.

The downloaded OpenSSH private key is not encrypted with a passphrase. Store it securely. Email aliases require matching support or configuration at your mail provider.

## Related features

- [Password Security Check](/guide/security/password-security) checks existing vault passwords for exposure, reuse, and weakness.
- [Import and Export](/guide/core/import-export) moves existing vault items; it is separate from generating new values.

Implementation: `PasswordGeneratorPage.tsx`, `lib/password-generator.ts`, and `lib/ssh-key-generator.ts` under `webapp/src/`.
