# Contributing to Evenbeam

Thank you for your help. These rules apply to all repositories in the [Evenbeam](https://github.com/evenbeam) organization, unless a repository has its own `CONTRIBUTING.md`.

## Report a problem

- Use the issue form of the repository that has the problem. If you do not know which repository, use [evenbeam/evenbeam](https://github.com/evenbeam/evenbeam/issues).
- Do not report a security problem in a public issue. Read [SECURITY.md](https://github.com/evenbeam/.github/blob/main/SECURITY.md).

## Propose a change

1. For a large change, open an issue first. Agree on the design before you write code.
2. Fork the repository and make a branch from `main`.
3. Make one change in one pull request.
4. Run the tests and the linters. The README of each repository tells you how. Continuous integration (CI) must pass before a merge.
5. Add a line to `CHANGELOG.md` for a change that users can see.
6. Open a pull request to `main` and complete the template.

A maintainer reviews each pull request. The maintainer merges with "squash and merge".

## Code and text style

- Python: class-based code. Put models and errors in their own modules. `ruff check` must pass.
- TypeScript: `npm run lint` and `npm run build` must pass.
- Commit messages: short, with a type prefix, for example `feat: invite links` or `fix: logout in the demo`.
- Documentation: [ASD-STE100](https://www.asd-ste100.org/) Simplified Technical English.

## License

Evenbeam uses the [Apache License 2.0](LICENSE). When you send a contribution, you agree that it is under the same license (section 5 of the license). You do not sign a separate agreement.

## Conduct

All contributors obey the [Code of Conduct](https://github.com/evenbeam/.github/blob/main/CODE_OF_CONDUCT.md).
