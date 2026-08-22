# Contributing to Hilbras

Thanks for your interest in contributing! 🎉
We're a small team, so every PR, issue, or doc fix genuinely helps.

## 🧭 Ground rules

- Be respectful. Read our [Code of Conduct](./CODE_OF_CONDUCT.md).
- Search existing issues before opening a new one.
- Keep PRs focused — one fix or feature per PR.

## 🛠️ How to contribute

1. **Fork** the repo
2. Create a branch: `git checkout -b fix/short-description`
3. Make your changes
4. Test locally
5. **Open a PR** using the [PR template](./.github/PULL_REQUEST_TEMPLATE.md)
6. Respond to review feedback within a reasonable window

## 📦 Commit conventions

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add streaming support to SDK
fix(sdk): resolve circuit breaker not resetting after recovery
docs: update API reference for v0.2.0
chore: bump dependencies
```

## 🧪 Local setup

Each repo has its own README with setup instructions. General pattern:

```bash
git clone https://github.com/Hilbras/<repo-name>.git
cd <repo-name>
npm install    # or bun install
npm test       # run tests
```

## 🤝 Reporting issues

Use the [bug report template](https://github.com/Hilbras/.github/issues/new?template=bug_report.yml) or [feature request template](https://github.com/Hilbras/.github/issues/new?template=feature_request.yml).

## ❓ Questions?

Open a [Discussion](https://github.com/Hilbras/.github/discussions) on the relevant repo.
