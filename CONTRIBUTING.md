# Contributing to RYAZI-YAR SIX

Thanks for helping Iranian sixth-graders learn math! Contributions of every size
are welcome: bug reports, content fixes, new practice questions, accessibility
improvements, translations and code.

## Ways to contribute

- **Report a bug** – open an issue with the *Bug report* template.
- **Fix or add content** – a wrong answer, a confusing hint, a new question or
  lesson flow. Use the *Content issue* template, then follow
  [docs/CONTENT_AUTHORING.md](docs/CONTENT_AUTHORING.md).
- **Suggest a feature** – use the *Feature request* template.
- **Pick up an issue** – look for the `good first issue` and `help wanted`
  labels. Comment on the issue so nobody duplicates the work.

## Development setup

Requires Node.js 18+ (20+ recommended). No API keys or accounts are needed.

```bash
git clone https://github.com/aresmaeily2/RYAZI-YAR-SIX.git
cd RYAZI-YAR-SIX
npm ci
npm run dev
```

Before opening a pull request, run the same gates CI runs:

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

## Pull request workflow

1. Fork the repository and create a branch from `main`
   (`fix/short-name`, `feat/short-name`, `content/short-name`, `docs/short-name`).
2. Keep each PR focused on one change, and add or update tests for any behavior
   change.
3. Use [Conventional Commits](https://www.conventionalcommits.org/) for commit
   messages (`fix:`, `feat:`, `docs:`, `test:`, `chore:`).
4. Fill in every section of the PR template and link the issue (`Closes #123`).
5. CI must be green (typecheck, lint, tests, build, dependency audit, secret
   scan). A maintainer reviews every PR, usually within a few days.

## Content guidelines

- Persian text, right-to-left; keep Latin digits and operators inside math
  islands as described in [docs/ACCESSIBILITY_UX.md](docs/ACCESSIBILITY_UX.md).
- Child-safe tone: encouraging, no rankings, no shaming.
- Author content independently; never copy text or images from the official
  textbook or other copyrighted sources.
- Every wrong multiple-choice option should map to a real misconception with a
  remediation hint.

## Security and privacy

Please do not report vulnerabilities in public issues; follow
[SECURITY.md](SECURITY.md). The app collects no personal data; contributions must
keep it that way (see [docs/PRIVACY.md](docs/PRIVACY.md)).

## Code of Conduct

This project follows the [Code of Conduct](CODE_OF_CONDUCT.md). By participating
you agree to uphold it.

## License

By contributing you agree that your contributions are licensed under the
[MIT License](LICENSE).
