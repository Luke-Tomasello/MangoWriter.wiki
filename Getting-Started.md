# Getting Started

## 1. Install

Download the latest self-contained Windows (x64) build from the
[Releases](https://github.com/Luke-Tomasello/MangoWriter/releases/latest) page and
run it — no .NET install required. See [Download & Install](Download) for the
signed installer and a note on SmartScreen.

## 2. Create a document

1. Start MangoWriter and begin typing, or open an existing text file.
2. Save as a MangoWriter document (`.mwe`). You'll be asked for a **password**.
3. Choose a strong password — it's the key to your document. MangoWriter derives
   the encryption key from it (see [Security Model](Security-Model)), and **there
   is no recovery if you forget it.**

## 3. (Optional) Add a keyfile

For stronger protection you can require a **keyfile** (`.mwk`) in addition to the
password. The document can then be opened only with *both*. Keep the keyfile
somewhere separate from the document. See [File Formats](File-Formats).

## 4. Lock when you step away

- Use **Session Lock** to instantly clear keys and mask the screen.
- Turn on **Auto-Lock** so MangoWriter locks itself after a period of inactivity.

You re-authenticate (password, and keyfile if set) to continue.

## 5. Redact and export when sharing

- Use [Redaction](Redaction) to permanently remove sensitive text.
- Export to plaintext or a **password-protected ZIP** when you need to send a copy.
  Exporting requires re-authentication.

## Opening from the command line

You can open a document (and optional keyfile) directly:

```powershell
MangoWriter.exe "Documents\Private Notes.mwe" -k "E:\Private Notes.mwk"
```

## Tips

- There is **no password recovery**. If a document matters, keep a secure backup of
  both the document and (if used) its keyfile.
- The in-app **Help → Tutorial** covers passwords, keyfiles, encryption, and
  redaction in more depth.
