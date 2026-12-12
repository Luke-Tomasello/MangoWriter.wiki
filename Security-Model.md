# Security Model

How MangoWriter protects your documents. This page is a plain-language overview,
not a formal specification.

## Encryption: AES-256-GCM

Document contents are encrypted with **AES-256 in GCM mode**. GCM is an
*authenticated* encryption mode, which means it provides two things at once:

- **Confidentiality** — without the key, the ciphertext reveals nothing.
- **Integrity / authenticity** — every encrypted document carries an
  authentication tag. If even one byte of the file is changed (corruption, or
  tampering), verification fails and MangoWriter **refuses to open it** rather than
  display altered or forged text.

## Key derivation: Argon2id

You don't type the encryption key — you type a password, and MangoWriter derives
the key from it with **Argon2id**. Argon2id is a modern, memory-hard
key-derivation function and the winner of the Password Hashing Competition. Being
memory-hard makes large-scale brute-force and GPU/ASIC cracking far more expensive
than with older hashes.

## Optional keyfile (second factor)

You can protect a document with a password **and** a keyfile (`.mwk`). The key is
derived from both, so:

- An attacker who learns your password still can't open the document without the
  keyfile.
- Someone who copies the keyfile still can't open it without the password.

Keep the keyfile somewhere separate from the document (for example, on a USB drive)
for the strongest protection. See [File Formats](File-Formats).

## Nothing sensitive at rest

- MangoWriter encrypts content **before** it is written to disk. There are **no
  temporary plaintext files and no caches** — only the encrypted document.
- While a document is unlocked, keys and other secrets are held in **secure memory**
  and are **wiped** when you lock the session, when auto-lock fires, and on exit.
- Your password itself is never written to disk.

## Locking and the clipboard

- **Session Lock** immediately clears keys from memory and masks the screen; you
  must re-authenticate to continue.
- **Auto-Lock** does the same automatically after a period of inactivity.
- The **clipboard is session-bound**: text copied inside MangoWriter is not exposed
  to other applications.
- Sensitive, irreversible-exposure actions — **printing** and **exporting** to
  plaintext or ZIP — require **re-authentication** first.

## Offline by design

MangoWriter makes **no network connections**. There is no telemetry, no cloud, no
account, and no AI. Your documents never leave your machine unless you explicitly
export or copy them.

## Open source

MangoWriter is free software under the **GNU GPL v3 or later**. The complete source
is public, so the security claims above can be inspected and verified:
https://github.com/Luke-Tomasello/MangoWriter
