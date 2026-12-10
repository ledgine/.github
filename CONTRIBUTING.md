# Contributing to Ledgine

Thank you for helping. Ledgine is in early development, so the most useful contributions right now are clear bug reports, fixes with tests, documentation corrections and focused improvements to an existing module.

This guide applies to every repository in the organization unless a repository has its own contributing guide. Each repository's readme file says how to build and test it.

## Before you start

1. Search existing issues and pull requests first.
2. For anything larger than a small fix, open an issue to describe the problem and agree on the approach before writing code. The programming interface contract and the data model are shared by every client, so a change in one place usually affects several repositories.
3. Report a security problem privately through the repository's Security tab ("Report a vulnerability"), never in a public issue.

## Where changes belong

| Change | Repository |
| --- | --- |
| Data model, permissions, business rules, the OpenAPI contract | `ledgine-api` |
| Web interface | `ledgine-app-web` |
| Read-only tools for automated assistants | `ledgine-mcp` |
| Command-line client | `ledgine-cli` |
| Mac and Windows apps | `ledgine-app-swift`, `ledgine-app-csharp` |
| Deployment | `selfhosted-docker-ledgine`, `terraform-azurerm-ledgine`, `terraform-aws-ledgine` |
| Organization profile, architecture and contributor files | `.github` |

Business rules live in the programming interface. A client never gets private server logic, so a rule change goes to `ledgine-api` first, and clients follow once the contract is updated.

## Making a change

1. Fork the repository, or create a branch if you have write access. Branch from the latest `main` and name the branch `<type>/<short-description>`, where type is `feature`, `fix`, `docs` or `chore`.
2. Keep each pull request to one change. Unrelated cleanups go in their own pull request.
3. Run the repository's checks locally before you push. They are the same checks continuous integration runs, and they are listed in the readme file.
4. Add or update tests for behavior you change. Add or update documentation for anything a user can see.
5. Write commit messages and pull request descriptions in plain prose that says what changed and why. Use an imperative subject line, such as "Reject contradictory pages before exposing a cursor".
6. Open the pull request against `main` and fill in the template. Link the issue it closes.

## Data and secrets

Never commit credentials, keys, tokens, real inventory exports or personal data. Tests, fixtures and screenshots use fictional data only.

## Review and merge

A maintainer reviews every pull request. Expect questions, and expect a request to split a large change. A pull request is merged when its checks pass and a maintainer approves.

## Licensing

Repositories use different licences, and each states its own in its `LICENSE` file. By submitting a contribution you agree that it may be distributed under the licence of the repository you contribute to.

## Conduct

Everyone taking part is expected to follow the [code of conduct](CODE_OF_CONDUCT.md).

## Labels

Issues and pull requests use a shared set of labels: a type (`bug`, `enhancement`, `documentation`, `question`), an area (`area: api`, `area: web`, `area: mcp`, `area: cli`, `area: mac`, `area: windows`, `area: infrastructure`, `area: docs`), a module (`module: inventory`, `module: assets`, `module: cmdb`, `module: procurement`, `module: tickets`, `module: erp`), and a state (`needs triage`, `blocked`, `breaking change`). Maintainers apply them; `good first issue` and `help wanted` mark where outside help is most welcome.
