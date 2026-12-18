# Private encrypted notes

Files ending in `.enc` are encrypted with OpenSSL AES-256-CBC (PBKDF2, 600000 iterations, base64-encoded).

Decrypt example:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -base64 -in card-01.md.enc -out card-01.md
```

You will be prompted for the passphrase. Keep the passphrase somewhere safe; it is not stored in this repository.

## Web access

`index.html` is the homepage. It links to encrypted reader pages (`card.html`, `story-01.html`, `material-01.html`, `material-02.html`, `material-03.html`); each is a self-contained decryption page (AES-256-GCM, PBKDF2) served via GitHub Pages. Open a page in a browser and enter the passphrase to read. Decryption happens locally in the browser; only ciphertext is stored in this repository.
