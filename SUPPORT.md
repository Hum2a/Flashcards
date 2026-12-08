# Support

Flashcards is a personal project maintained by [Humza Butt](https://github.com/Hum2a).

## Using the app

1. Create a Firebase project and enable Authentication, Firestore, and Storage.
2. Copy `.env.example` to `.env` and paste your Firebase web config into the `REACT_APP_FIREBASE_*` variables.
3. Deploy `backend/firestore.rules` and `storage.rules`.
4. Run `npm install` and `npm start`.

Sign-in methods in the UI are email and password, Google, and Apple. Each one must be enabled in the Firebase console or that button will fail.

If the home page is blank after sign-in, check the browser console for a missing Firebase key or a Firestore rules error. The dev server must be restarted after `.env` changes.

## Where to ask

| Topic | Where |
| --- | --- |
| Bug in this repository | [Bug report](https://github.com/Hum2a/Flashcards/issues/new?template=bug_report.md) |
| Idea or missing behaviour | [Feature request](https://github.com/Hum2a/Flashcards/issues/new?template=feature_request.md) |
| Security issue | [Private advisory](https://github.com/Hum2a/Flashcards/security/advisories/new) — see [SECURITY.md](SECURITY.md) |

There is no hosted support desk and no public demo site for this repository.
