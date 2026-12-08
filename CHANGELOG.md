# Changelog

All notable changes to Flashcards are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Rewrote the README and community docs so they match the React and Firebase app, and replaced placeholder GitHub links and author names.

## [0.1.0] - 2025-04-11

Initial application, built in one day of commits on `master`. `package.json` version is `0.1.0`. Nothing was tagged in git.

### Added

- Create React App client with React Router: sign-in, deck list, create deck, and study screens.
- Firebase Authentication (email and password, Google, Apple), Cloud Firestore for decks and profiles, and private routes.
- Home, auth, create, and study layouts with the floating-card background.
- Web app manifest, `public/.htaccess`, `robots.txt`, and `sitemap.xml` for static hosting.
- Settings dialog that loads and saves preferences on the user document.
- Deck cover images via Cloud Storage, storage rules, and Google and Apple provider setup.
- Edit deck screen (title, cards, image replace and remove, delete) and an edit action on each home card.
- Shared alert dialog (`AlertProvider` / `AlertModal`) used by the edit screen.
- Project docs: README, licence, contributing guide, code of conduct, security policy, changelog, and GitHub issue and pull request templates.

[Unreleased]: https://github.com/Hum2a/Flashcards/compare/master...HEAD
[0.1.0]: https://github.com/Hum2a/Flashcards/commits/master
