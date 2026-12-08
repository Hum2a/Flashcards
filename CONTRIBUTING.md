# Contributing to Flashcards

Thanks for helping improve Flashcards. This is a small React and Firebase app, and contributions are reviewed by [Humza Butt](https://github.com/Hum2a).

By participating, you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- Report a bug with the [bug template](.github/ISSUE_TEMPLATE/bug_report.md)
- Suggest a change with the [feature template](.github/ISSUE_TEMPLATE/feature_request.md)
- Open a pull request against `master`

Questions about running the app belong in [SUPPORT.md](SUPPORT.md). Vulnerability reports belong in [SECURITY.md](SECURITY.md), not in a public issue.

## Development setup

1. Fork [Hum2a/Flashcards](https://github.com/Hum2a/Flashcards) and clone your fork.
2. `npm install`
3. Copy `.env.example` to `.env` and add your own Firebase web config. Never commit `.env` or real keys.
4. `npm start` and open `http://localhost:3000`.

Branch from `master`:

```bash
git checkout -b feature/short-description
```

## Pull requests

- Describe what changed and why. Link a related issue when there is one.
- Keep the change focused. A drive-by rewrite of unrelated files is harder to review.
- If you change behaviour a reader would notice, update the README so it stays accurate.
- Note user-facing changes in [CHANGELOG.md](CHANGELOG.md) under **Unreleased**.
- Run `npm test` when you touch application code. The suite is the Create React App default (`react-scripts test`). There is no `lint` or `format` script in `package.json`.
- Prefer functional React components and hooks, matching the files already in `src/`.
- Do not commit secrets, `.env` files, `node_modules`, or production `build/` output.

One approving review is enough to merge. Maintainer review is by `@Hum2a` ([CODEOWNERS](.github/CODEOWNERS)).

## Commit messages

Use the imperative mood and a subject of about 72 characters or fewer, for example `Add keyboard shortcut hint on the study screen`.

## Reporting bugs

Include the route you were on, what you expected, what happened, and the browser. Auth and Firestore problems usually need the Firebase error code from the browser console, with project ids and keys removed.
