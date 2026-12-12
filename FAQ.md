# FAQ

**Is MangoWriter free?**
Yes. It's free software under the [GNU GPL v3 or later](https://www.gnu.org/licenses/gpl-3.0.html).
The full source and releases are on [GitHub](https://github.com/Luke-Tomasello/MangoWriter).

**Does it work offline?**
Entirely. MangoWriter makes no network connections — no telemetry, no cloud, no
account, no AI. See the [Security Model](Security-Model).

**What encryption does it use?**
AES-256-GCM for documents (authenticated, so tampering is detected) and Argon2id to
derive the key from your password. Details on the [Security Model](Security-Model).

**I forgot my password — can you recover my document?**
No. There is no backdoor and no recovery. The key is derived from your password
(and keyfile, if set); without them the document cannot be opened. Keep secure
backups of anything important.

**What is a keyfile and do I need one?**
A keyfile (`.mwk`) is an optional second factor. A document protected with one needs
*both* the password and the keyfile to open. It's not required, but it adds strong
protection. See [File Formats](File-Formats).

**Is redaction really permanent?**
Yes. Redacted text is removed from the document, not hidden behind a box. Keep a
separate secure original if you might need the unredacted text. See [Redaction](Redaction).

**Windows SmartScreen warned me about the download. Is that a problem?**
The GitHub release build isn't code-signed, so SmartScreen may warn on first run.
The signed installer at [mangowriter.net](https://mangowriter.net/) is the same
software with an OV signature. See [Download & Install](Download).

**Which Windows versions are supported?**
Windows x64. The self-contained release needs no separate .NET install.

**How do I report a bug or ask a question?**
Open an issue on [GitHub](https://github.com/Luke-Tomasello/MangoWriter/issues).
