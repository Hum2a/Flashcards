# Flashcards

**Study smarter.** Create your own decks, flip through the cards, and keep them under your account.

[![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-11-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![MUI](https://img.shields.io/badge/MUI-7-007FFF?logo=mui&logoColor=white)](https://mui.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

Flashcards is a single-page study app. You sign in, build decks of front-and-back cards, optionally attach a cover image, and review a deck one card at a time. Decks live in Cloud Firestore under your user id, and cover images live in Cloud Storage. The interface is built with React and Material UI.

There is no hosted demo in this repository. Run it locally with your own Firebase project.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Usage](#usage)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

- **Accounts.** Email and password, Google, and Apple sign-in through Firebase Authentication. Signed-out visitors are sent to `/auth`.
- **Decks.** Create a titled deck, add as many cards as you need, and remove cards before saving. Each card has a front and a back.
- **Cover images.** Attach one image per deck (images only, up to 5 MB). It is stored in Cloud Storage and shown on the home grid.
- **Study mode.** Flip a card, move forward and back, and see which card you are on. Arrow keys move between cards; space flips the current card.
- **Editing.** Change the title, cards, and cover image, or delete a deck. Destructive actions use an in-app confirmation dialog.
- **Home.** Your decks, newest first, with an empty state when you have none yet.
- **Profile.** A dialog with the fields stored on your user document (flashcard count, study sessions, cards studied, member since) and account deletion.
- **Preferences.** A settings dialog saves theme, colour, font size, animation, notification, sound, and language choices to Firestore.
- **Web app manifest.** `public/manifest.json` lets supporting browsers offer “Add to Home Screen”. The app does not register a service worker, so it does not cache for offline use.

A few things the interface stores but does not yet drive the study screen: the saved theme stays in Firestore while the app theme is fixed to light mode, and the profile counters are written when an email account is created and are not updated as you study.

## Tech stack

| Area | Choice |
| --- | --- |
| UI | React 19, React Router 7, Material UI 7 |
| Data and auth | Firebase Auth, Cloud Firestore, Cloud Storage |
| Tooling | Create React App (`react-scripts` 5) |
| Tests | Jest and React Testing Library (the CRA defaults) |
| Language | JavaScript |

## Getting started

### Prerequisites

- Node.js 18 or newer, and npm
- A Firebase project with Authentication, Firestore, and Storage enabled
- Git

In the Firebase console, turn on Email/Password, Google, and Apple under Authentication if you want those sign-in methods. Apple sign-in also needs Apple’s provider setup in Firebase.

### Install

```bash
git clone https://github.com/Hum2a/Flashcards.git
cd Flashcards
npm install
```

### Environment variables

Copy the example file and fill in the Firebase web app config from **Project settings → Your apps**. Do not commit `.env`.

```bash
cp .env.example .env
```

The app reads these variables in `src/firebase.js`:

```env
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=
```

Leave a value empty if your Firebase app does not use it (measurement id is optional). `.env.example` also lists other keys from an earlier template. The current source does not read them.

Restart `npm start` after you change `.env`. Create React App only inlines variables that start with `REACT_APP_`.

### Security rules

Deck documents are stored at `users/{uid}/flashcards/{deckId}`. Cover images are stored at `deck-images/{uid}/{fileName}`.

- Firestore rules: `backend/firestore.rules`
- Storage rules: `storage.rules`

Publish them from a machine where the Firebase CLI is logged in:

```bash
firebase deploy --only firestore:rules,storage
```

`backend/deploy-rules.js` deploys the Firestore rules only (`node backend/deploy-rules.js`). It expects `firebase` on your `PATH`.

### Run

```bash
npm start
```

The dev server opens at `http://localhost:3000`.

## Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Development server with hot reload |
| `npm test` | Jest in watch mode |
| `npm run build` | Production bundle in `build/` |
| `npm run eject` | Irreversible eject from Create React App |

There is no separate lint or coverage script. `npm test` is the test command that ships with this project.

## Project structure

```
.
├── backend/
│   ├── firestore.rules     # Per-user deck access
│   └── deploy-rules.js     # Optional Firestore rules deploy helper
├── public/                 # Static host files, manifest, Apache .htaccess
├── src/
│   ├── components/         # Navbar, profile, settings, alerts, private route
│   ├── config/auth.js      # Google and Apple sign-in helpers
│   ├── context/            # Auth and alert providers
│   ├── pages/              # Auth, home, create, edit, study
│   ├── styles/             # Page and component CSS
│   ├── firebase.js         # Firebase app, Firestore, Auth, Storage
│   ├── navigation.js       # Routes
│   └── App.js              # MUI theme and alert provider
├── storage.rules
├── .env.example
└── package.json
```

Routes:

| Path | Who can open it | Screen |
| --- | --- | --- |
| `/auth` | Signed out | Sign in and register |
| `/` | Signed in | Deck list |
| `/create` | Signed in | New deck |
| `/study/:deckId` | Signed in | Flip through one deck |
| `/edit/:deckId` | Signed in | Edit or delete one deck |

## Usage

1. Register or sign in.
2. Choose **Create New Deck**, name it, fill in card fronts and backs, and save. A cover image is optional.
3. On the home grid, choose **Start Studying**. Flip the card, then move to the next one.
4. Use the pencil icon to edit a deck, or the navbar icons for profile, settings, and sign out.

## Deployment

`npm run build` writes a static `build/` directory. `public/.htaccess` is copied into that build and is aimed at Apache: gzip, cache headers, a few security headers, and an SPA fallback to `index.html`.

Point the host at `build/`. Set the same `REACT_APP_FIREBASE_*` variables in the build environment before you run `npm run build`, and add the production origin to Firebase Authentication’s authorised domains.

This repository does not pin a live site URL. `public/index.html` and `public/sitemap.xml` still mention `https://flashcards.com/` as placeholder metadata; that address is not a deployment of this project.

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Security reports go through [SECURITY.md](SECURITY.md). Questions about using the app are in [SUPPORT.md](SUPPORT.md).

The default branch is `master`.

## Licence

MIT. See [LICENSE.md](LICENSE.md). Copyright (c) 2026 Humza Butt.

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a)

Repository: [https://github.com/Hum2a/Flashcards](https://github.com/Hum2a/Flashcards)
