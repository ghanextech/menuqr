# Project brief — MenuQR

## Name

MenuQR (`menuqr`)

## One-line description

Publish a mobile-friendly restaurant menu and a QR code.

## What is the project about?

A straightforward restaurant menu builder that produces a mobile-friendly menu page and printable QR code.

## User problem

Restaurants need to reprint menus whenever dishes, prices, or availability change. Printed menus become outdated and QR menu tools can be unnecessarily complex.

## Proposed idea

Let a restaurant create menu sections and items, preview a mobile page, and generate a QR code that points to the published menu.

## Target users

- Cafes and restaurants
- Food trucks
- Small hospitality businesses

## MVP scope

- [ ] Create menu sections, items, prices, and descriptions.
- [ ] Mark items unavailable or seasonal.
- [ ] Preview an accessible mobile menu.
- [ ] Generate a QR code and printable card.
- [ ] Support exportable static menu data for simple hosting.

## Out of scope for the first version

- User accounts, cloud sync, and paid plans unless a later issue demonstrates a real need.
- Unreviewed destructive actions or automatic submission of user data.
- Unsupported claims about accuracy, legal compliance, or guaranteed output quality.
- Mandatory third-party AI services where a useful local or manual workflow is possible.

## Proposed technology stack

| TypeScript + React | menu editor and display |
| Vite | client build |
| SQLite + lightweight Node API | optional hosted editing mode |
| qrcode | QR creation |
| Playwright | mobile menu tests |

## Acceptance criteria for the MVP

- A first-time user can understand the purpose and use the core workflow from the documentation.
- Input validation and failure states are clear.
- Output is verified before the application reports success.
- Automated tests cover the main transformation or workflow.
- Privacy-sensitive data is not collected or transmitted without explicit user action.
- Setup instructions are tested on at least one documented development environment.

## First contribution candidates

- **Define a versioned menu JSON schema**
- **Create an accessible mobile menu component**
- **Add a static-site export command**

## Project status

Documentation and product definition scaffold. Implementation has not yet been completed. Maintainers should update this section as working features land.
