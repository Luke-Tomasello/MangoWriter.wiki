# Features

A full tour of what MangoWriter does. For the cryptographic details behind these,
see the [Security Model](Security-Model).

## Strong, authenticated encryption

- Documents are encrypted with **AES-256-GCM**, so a file is both kept secret and
  tamper-evident: if an encrypted document is altered, authentication fails and
  MangoWriter refuses to open it rather than show you corrupted or forged text.
- Your password is hashed with **Argon2id**, a modern memory-hard key-derivation
  function that resists brute-force and GPU cracking.
- Optional **keyfile** second factor: combine a `.mwk` keyfile with your password
  so that neither alone can open the document.

## Nothing sensitive left behind

- **Zero plaintext at rest** — content is encrypted before it ever touches
  storage. No temp files, no caches; only the encrypted document is written.
- Keys live in **secure memory** while a document is unlocked and are **wiped**
  on lock, on auto-lock timeout, and on exit; your password is never written to disk.
- Optional **encrypted automatic backups** to a folder you choose.

## Stay locked down while you work

- **Session Lock** — one click masks the screen and clears keys; you
  re-authenticate to continue.
- **Auto-Lock** after a configurable period of inactivity.
- **Session-bound clipboard** — text you copy inside MangoWriter isn't readable
  by other applications.
- Sensitive operations (printing, exporting to plaintext or ZIP) require
  **re-authentication**.

## Redaction

- **Permanently** black out text — single-click redaction of a selection, plus
  **bulk redaction** across a whole document using reusable presets.
- See [Redaction](Redaction) for details.

## Secure export

- Export to plaintext or to a **password-protected (encrypted) ZIP** when you need
  to share.

## Everyday editing

- Find and Find/Replace, zoom, line numbers, status bar, and a recent-files list.
- Open a document (and optional keyfile) straight from the command line — see
  [Getting Started](Getting-Started).

## Private by design

- Runs **100% offline** — no network, no telemetry, no cloud, no account, no AI.
