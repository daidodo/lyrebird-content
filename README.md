# Lyrebird daily stories

Encrypted, signed daily English-learning story feed for the Lyrebird app.

- `index.enc` / `index.sig` — encrypted manifest of all stories,
  digitally signed; the app verifies the signature before decrypting.
- `articles/YYYY/MM/DD-<id>.enc` — one encrypted story per file,
  integrity-pinned by SHA-256 in the signed manifest.

These files are published for delivery to the Lyrebird app only.

© Zhao Dai. All rights reserved. No license is granted to copy,
redistribute, or reuse the content.
