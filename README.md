# Cypress Automation Framework

End-to-end test automation in **Cypress** (JavaScript) for the public demo store
[automationexercise.com](https://automationexercise.com/), using the Page Object Model, generated test data and
merged Mochawesome/JUnit reports, run in GitHub Actions.

The same scenario is also implemented with Playwright in
[playwright-framework](https://github.com/Luca-De-Maio/playwright-framework), which makes the two tools easy to
compare side by side.

## What it covers

`cypress/e2e/automation-test-store/AutomationExercise.cy.js`:

- **Checkout as a new user** — view a product, add 30 units, validate the cart total, register a new account
  with Faker data and a fixture address, place the order with a comment, pay with a generated card and log out.
- **Contact support** — log in with an existing user (credentials from Cypress env `email` / `password`), fill
  the Contact Us form and verify the success message.

## Design

- **Page objects** in `cypress/support/page_objects/` (`pages/` plus a shared `navigation/` object), exported as
  ready-to-use instances (`onHomePage`, `onCheckoutPage`, …) so specs read as a sequence of user actions.
- **Custom query** `cy.getByDataQA(id)` in `cypress/support/commands.js`, selecting elements by the site's
  `data-qa` attributes instead of brittle CSS.
- **Test data**: `@faker-js/faker` for users and cards, `cypress/fixtures/address.json` for the address.
- **Reporting**: `cypress-multi-reporters` writes spec output, JUnit XML and Mochawesome JSON
  (`reporter-config.json`); npm scripts merge them into a single HTML report.
- **Config** (`cypress.config.js`): base URL, 1920×1080 viewport, screenshots on failure, no video.

## Running

Requires Node.js 18+.

```bash
npm install
npm test                    # cypress run, headless
npm run test-chrome         # in Chrome
npm run cypress-e2e-pack    # clean results, run, and build the merged Mochawesome report
```

The contact-support test needs an existing account, e.g.
`npx cypress run --env email=you@example.com,password=...`.

Reports: `mochawesome-report/mochawesome.html` (merged HTML) and `cypress/results/junit/` (JUnit XML).

## CI

`.github/workflows/cypress.yml` runs `npm run cypress-e2e-pack` on every push to `main` and uploads the
Mochawesome report as an artifact.

## Project structure

```
cypress/
  e2e/automation-test-store/   specs
  fixtures/                    static test data
  support/commands.js          custom commands and queries
  support/page_objects/        page objects
cypress.config.js              Cypress configuration
reporter-config.json           multi-reporter configuration
```
