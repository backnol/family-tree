# Ancestral Lineage Archive

Static GitHub Pages deployment for a private, client-side encrypted genealogical explorer.

## Security Architecture

- **Key Derivation:** `PBKDF2-HMAC-SHA256` (`600,000` iterations, `128`-bit random salt)
- **Authenticated Encryption:** `AES-256-GCM` (`96`-bit random nonce, `128`-bit authentication tag)
- **Zero Plaintext Storage:** All genealogical records, dates, places, and annotations are encrypted prior to build and decrypted exclusively in memory inside the browser via the Web Cryptography API (`window.crypto.subtle`). No passphrase or decrypted data is ever transmitted over the network.
