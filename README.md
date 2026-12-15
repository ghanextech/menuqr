# MenuQR

> Publish a mobile-friendly restaurant menu and a QR code.

**An open-source utility by [Ghanex Tech](https://github.com/ghanextech).** Built in the open so developers, students, designers, and users can contribute.

![Project status](https://img.shields.io/badge/status-project%20scaffold-blue) ![License](https://img.shields.io/badge/license-Apache--2.0-green) ![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen)

## What is MenuQR?

A straightforward restaurant menu builder that produces a mobile-friendly menu page and printable QR code.

This repository starts with the product definition, technical direction, and contributor documentation. **It is a project scaffold, not a finished application.** Features below are planned until code, tests, and release notes demonstrate otherwise.

## The problem we want to solve

Restaurants need to reprint menus whenever dishes, prices, or availability change. Printed menus become outdated and QR menu tools can be unnecessarily complex.

## The idea

Let a restaurant create menu sections and items, preview a mobile page, and generate a QR code that points to the published menu.

## Who can use it?

- Cafes and restaurants
- Food trucks
- Small hospitality businesses

## Planned MVP

The first useful version should focus on these user-visible capabilities:

- [ ] Create menu sections, items, prices, and descriptions.
- [ ] Mark items unavailable or seasonal.
- [ ] Preview an accessible mobile menu.
- [ ] Generate a QR code and printable card.
- [ ] Support exportable static menu data for simple hosting.

## Proposed technology stack

The stack is a starting proposal. Contributors may suggest alternatives through an issue before a large dependency or architecture change.

| Technology | Purpose |
|---|---|
| TypeScript + React | menu editor and display |
| Vite | client build |
| SQLite + lightweight Node API | optional hosted editing mode |
| qrcode | QR creation |
| Playwright | mobile menu tests |

## Suggested repository structure

```text
menuqr/
├── docs/                 # Product, architecture, roadmap, and development docs
├── tests/                # Automated tests and safe fixtures
├── .github/              # Issue and pull request templates
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── SUPPORT.md
├── PRIVACY.md
└── LICENSE
```

The application source folders will be added with the first implementation PR; see [Development setup](docs/DEVELOPMENT.md).

## Getting started

1. Read [the project brief](docs/PROJECT_BRIEF.md) to understand scope and acceptance criteria.
2. Read [CONTRIBUTING.md](CONTRIBUTING.md) before making changes.
3. Check open issues and choose an issue labelled `good first issue` or `help wanted`.
4. Follow [Development setup](docs/DEVELOPMENT.md). The scaffold does not yet contain a runnable application, so implementation PRs should add the relevant package manifests and tests.

## How can anyone contribute?

You do not need to be an employee of Ghanex Tech. Contributions are welcome from beginners and experienced contributors, including:

- **Developers:** implement features, fix bugs, improve performance, write tests, and review code.
- **Designers:** improve usability, responsive layouts, accessibility, and icons.
- **Technical writers:** improve setup guides, examples, troubleshooting, and translations.
- **Testers and users:** report reproducible issues, test edge cases, and suggest useful workflows.
- **Domain contributors:** review requirements, file-format behaviour, privacy, and accessibility.

Start with an issue or discussion for larger changes. Small documentation corrections can usually be submitted directly as a pull request.

## Roadmap

- [ ] **Milestone 1:** Local menu builder and preview
- [ ] **Milestone 2:** Static export and QR code
- [ ] **Milestone 3:** Optional hosted menu editor with authentication

Track detailed tasks in [docs/ROADMAP.md](docs/ROADMAP.md). Roadmap items are proposals, not delivery promises.

## Privacy and safety

Do not collect customer data in the basic menu. If hosted editing is introduced, use secure authentication and document what business data is stored. Keep QR destinations under the business owner’s control.

Read [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md) before submitting data-handling or security-sensitive changes.

## Project documentation

- [Project brief and requirements](docs/PROJECT_BRIEF.md)
- [Architecture proposal](docs/ARCHITECTURE.md)
- [Development setup](docs/DEVELOPMENT.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributing guide](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [Privacy notes](PRIVACY.md)
- [Support](SUPPORT.md)

## License

Licensed under the [Apache License 2.0](LICENSE). Contributions are submitted under the same license unless a separate written agreement says otherwise.

## Repository topics

`restaurant, qr-code, digital-menu, small-business, open-source`

---

Maintained in the open by [Ghanex Tech](https://github.com/ghanextech). Suggestions and contributions are welcome.
