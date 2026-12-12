# File Formats

MangoWriter uses two file types.

## `.mwe` — encrypted document

A MangoWriter document. The contents are encrypted with AES-256-GCM; the file on
disk is ciphertext plus the information MangoWriter needs to verify and decrypt it
with your credentials. You open a `.mwe` with its password (and keyfile, if one was
set). See the [Security Model](Security-Model).

MangoWriter can also open plain text files; when you save them as a MangoWriter
document they become `.mwe`.

## `.mwk` — keyfile

An optional **second factor**. When a document is protected with a keyfile, the
encryption key is derived from your password **and** the keyfile, so both are
required to open the document.

Guidelines:

- **Keep it separate** from the document — for example on a USB drive — so that a
  copy of one file isn't enough to open your documents.
- **Back it up securely.** If you lose the keyfile, documents that require it
  **cannot be opened** — there is no recovery.
- Treat the keyfile like a key: anyone with both it and your password can open the
  document.

## Compatibility

Existing MangoWriter documents open with the same format and credentials across
versions.

## Related

- [Getting Started](Getting-Started)
- [Security Model](Security-Model)
