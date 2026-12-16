# Contributing to Musterboard

Thanks for helping. Musterboard is in its design phase, so contributions of every kind count: code, design, documentation, testing, and knowledge of how training academies actually work.

## Ways to help

- **Tell us how your academy works.** Answer the [open questions](docs/open-questions.md) in a GitHub Discussion. Leave out names and personal details.
- **Report a problem or suggest a feature** with an issue template.
- **Pick up an issue.** Issues labeled `good first issue` are small and well described. Comment on the issue to say you are taking it, so two people don't do the same work.
- **Improve the docs.** Typos, unclear requirements and missing acceptance criteria are all welcome fixes.

## Before you start bigger work

Open an issue or Discussion first for anything that changes the requirements, the data model or the architecture. Decisions that are hard to undo are recorded as ADRs in [docs/adr/](docs/adr/); a change to one starts with a new ADR in a pull request.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep each pull request to one change. Reference the requirement ID (for example `REG-03`) or issue number in the description.
3. Add or update tests for any behavior change, and update the docs if behavior or requirements change.
4. Make sure checks pass. (Tooling arrives with the first code milestone: `pnpm lint`, `pnpm test`, `pnpm e2e`.)
5. A maintainer reviews. Expect questions; they are about the change, not about you.

Use clear commit messages in the imperative mood, for example `Add waitlist promotion job`.

## Data and privacy rules

These are strict, because training records describe real people, sometimes minors.

- **Never commit, paste or screenshot real personal data**: names, contact details, ID numbers, rosters, or exports from any real system.
- Use [sample-data/](sample-data/) or generated fake data in code, tests, issues and screenshots.
- Don't include proprietary code, screenshots or documentation from commercial products.
- Report security issues privately as described in [SECURITY.md](SECURITY.md), not in public issues.

## Licensing of contributions

By submitting a contribution, you agree that it is licensed under the [Apache License 2.0](LICENSE), as described in section 5 of that license.

## Code of Conduct

Everyone taking part agrees to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
