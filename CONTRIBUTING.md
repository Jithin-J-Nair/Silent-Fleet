# Contributing to Silent Fleet

Thank you for wanting to improve this NASA Space Apps Challenge 2026 project. These rules keep reviews small and the story accurate.

## Before you write code

Open or claim an issue before any non-trivial pull request. Non-trivial means a change to behavior, mission data, assets, dependencies, or anything larger than a typo or an equally small documentation correction.

One focused change per pull request. Do not mix a bug fix, a content update, and a refactor in the same PR.

Discuss a new dependency in the issue before you add it. Do not add packages in the pull request as a surprise.

## Branches and commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
type(scope): short imperative summary
```

`type` is one of `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `ci`, or `chore`. The subject is imperative, lowercase after the type, and has no trailing period.

Name the branch `type/short-description` in lowercase kebab-case. Examples: `fix/atlas-hotspot`, `docs/attribution-note`.

## Checks

There is no test script. Before you open a pull request, run the commands that exist:

```bash
npm ci
npm run lint
npm run build
```

Use Node.js 22, the version in `.github/workflows/build.yml`. `npm run lint` must exit successfully. It may print existing warnings. `npm run build` must exit successfully. Vite may warn that some chunks are larger than 500 kB. That warning does not fail the build.

The same lint and build commands run in GitHub Actions on pull requests and on pushes to `main`.

## What not to include

- No secrets, credentials, tokens, or personal data. Do not add phone numbers, personal email addresses, street addresses, or private life details.
- No generated or bulk AI-dumped code without review. If you use an assistant, read and understand the diff yourself. The project already discloses AI-assisted code. That disclosure is not permission to paste an unreviewed dump.
- Do not present creative dossier text as a NASA recording. The UI label is `CREATIVE MONOLOGUE · NOT A RECORDING`.
- Do not imply NASA endorsement. Keep credits in the attribution files when you change media.
- Do not commit `node_modules` or `dist`.

## Review

A maintainer reviews every pull request before it is merged. Maintainers may close pull requests that ignore these rules.

Questions about conduct go through [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Security reports go through [SECURITY.md](SECURITY.md), not a public issue.
