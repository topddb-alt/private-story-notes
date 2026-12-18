# Private encrypted notes

Files ending in `.enc` are encrypted with OpenSSL AES-256-CBC (PBKDF2, 600000 iterations, base64-encoded).

Decrypt example:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -base64 -in card-01.md.enc -out card-01.md
```

You will be prompted for the passphrase. Keep the passphrase somewhere safe; it is not stored in this repository.

## Web access

`index.html` is a self-contained decryption page (AES-256-GCM, PBKDF2). Serve it via GitHub Pages or any static host, open it in a browser, and enter the passphrase to read the note. Decryption happens locally in the browser.
