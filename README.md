# cypress-automation-demo

Basic Cypress + TypeScript automation project for the SauceDemo e-commerce demo site.

## Setup
1. Install dependencies:
   ```
   npm install
   ```
2. Open Cypress:
   ```
   npx cypress open
   ```
3. Run tests:
   ```
   npm test
   ```

## Project Structure
- cypress/e2e: test files
- cypress/fixtures: test data
- cypress/support: support files
- cypress.config.ts, tsconfig.json, package.json

## Tests
- login_test.cy.ts: Login positive & negative tests
- product_cart_test.cy.ts: Add/remove product from cart tests
