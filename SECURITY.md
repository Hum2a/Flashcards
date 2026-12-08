# Security policy

## Supported versions

| Version | Supported |
| --- | --- |
| 0.1.x (current `master`) | Yes |

This app is not published to npm. Security fixes land on `master`.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub:

[https://github.com/Hum2a/Flashcards/security/advisories/new](https://github.com/Hum2a/Flashcards/security/advisories/new)

Include what you found, how to reproduce it, and the impact you expect. Do not open a public issue for a security report, and do not include live API keys, passwords, or tokens.

You should hear back within 7 days. Please give the maintainer a reasonable window to ship a fix before disclosing the details publicly.

## What this app relies on

Authentication is Firebase Authentication. Deck documents and the user profile are in Cloud Firestore. Cover images are in Cloud Storage. Access is limited by `backend/firestore.rules` and `storage.rules`: a signed-in user may write only their own deck documents and their own `deck-images/{uid}/` objects.

Firebase web config values in `.env` (`REACT_APP_FIREBASE_*`) are client-side by design. They are not secret keys. Do not put Firebase Admin credentials, service account JSON, or OAuth client secrets in the repository or in `REACT_APP_` variables.

The static `public/.htaccess` file sets a few response headers when the build is served by Apache. It is not a substitute for Firebase rules.
