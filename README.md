# SauceDemo E2E Automation Framework (Cypress + Allure)

End-to-end UI test automation suite for [SauceDemo](https://www.saucedemo.com) built with **Cypress 14**, **JavaScript**, the **Page Object Model (POM)**, data-driven **JSON fixtures**, and **Allure HTML reporting**.

---

## Test Architecture

```text
SauceLab-Cypress/
├── .github/workflows/cypress.yml     # Automated CI execution + Allure report artifact
├── cypress.config.js                 # Base URL (saucedemo.com) & allureCypress reporter
├── package.json                      # Scripts: npm test / npm run test:headed
└── cypress/
    ├── e2e/                          # Feature-based E2E specs (7 test suites)
    │   ├── login.cy.js
    │   ├── product.cy.js
    │   ├── cart.cy.js
    │   ├── checkoutInformation.cy.js
    │   ├── checkoutOverview.cy.js
    │   ├── checkoutComplete.cy.js
    │   └── hamBurgerMenu.cy.js
    ├── support/
    │   ├── Pages/                    # Page Object Model classes (7 pages)
    │   ├── commands.js               # Custom Cypress commands
    │   └── e2e.js
    ├── util/                         # Reusable flow helpers (loginUtil, productUtil, CheckoutInformationUtil)
    ├── fixtures/                     # Externalized test data (loginData.json, checkoutInfo.json, users.json)
    └── report/index.html             # Generated Allure HTML report preview
```

---

## Positive & Negative Test Scenarios

| Spec File | Positive Scenarios | Negative / Boundary Scenarios |
| :--- | :--- | :--- |
| `login.cy.js` | Valid username & password login | Invalid password, empty input fields, valid username with empty password |
| `product.cy.js` | Product list populated, Z→A sorting, Price low→high & high→low sorting, add/update cart items, hamburger links | Ensures adding extra items updates rather than overwrites cart state |
| `cart.cy.js` | Cart page details, added items visible, remove order, Continue Shopping, Checkout navigation | — |
| `checkoutInformation.cy.js` | All checkout fields visible, proceed to Checkout Overview with valid details | Blocked from Checkout Overview with empty fields or invalid checkout details |
| `checkoutOverview.cy.js` | Overview features visible, total price calculation validated, reach Checkout Complete | — |
| `checkoutComplete.cy.js` | Confirmation features visible, Back Home redirects to Product Page | — |
| `hamBurgerMenu.cy.js` | Menu navigation and successful user logout | — |

---

## Running Tests Locally

```bash
npm ci
npm test                 # Headless Cypress run
npm run test:headed      # Headed run + single-file Allure report generation
```

---

## Automated Execution & Reports

- **CI Pipeline:** `.github/workflows/cypress.yml` runs the full Cypress suite on `ubuntu-latest` for every `push` and `pull_request` to `main`.
- **Test Reports:** Generates Allure results and uploads the **`saucelab-cypress-allure-report`** artifact (plus screenshots on failure). A sample HTML report is also included at `cypress/report/index.html`.
