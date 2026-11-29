# GreenBasket Online Shopping Portal (GB-DEVOPS-001)

Static online grocery portal built with HTML, CSS, and Vanilla JavaScript, automated with GitHub Actions and GitHub Pages.

## Live Links
- **GitHub Repository:** https://github.com/Fardeen-004/greenbasket-shopping-portal.git
- **Live Website (GitHub Pages):** https://fardeen-004.github.io/greenbasket-shopping-portal/

## Features
- **Product Catalogue:** Browse fresh grocery items with custom quantity selection.
- **Interactive Shopping Cart:** Add, remove, and clear items with persistent browser `localStorage`.
- **Automated Pricing & Discount:** Calculates line-item amounts, cart subtotal, and automatically applies a **10% discount** when the subtotal is **Rs. 500 or more**.
- **CI/CD Automation:** Uses GitHub Actions to validate required files, check JavaScript syntax, run Node.js unit tests, and deploy to GitHub Pages on every successful push to `main`.

## Project Structure
- `index.html` – Home landing page
- `products.html` – Grocery catalogue and "Add to Cart" interface
- `cart.html` – Shopping cart summary, discount breakdown, and item controls
- `style.css` – Responsive layout and styling
- `business-logic.js` – Pure functions for line totals, cart subtotal, and 10% discount calculation
- `script.js` – DOM manipulation and `localStorage` cart management
- `tests/shopping.test.js` – Automated unit test suite (`TC-01` to `TC-04`)
- `.github/workflows/cicd.yml` – GitHub Actions CI/CD workflow configuration
- `project.md` – Complete team development handbook

## Team Responsibilities

| Member | Role | Feature Branch |
|---|---|---|
| Member 1 | Repository setup and CI/CD pipeline | `feature/devops-pipeline` |
| Member 2 | HTML and CSS frontend interface | `feature/frontend-ui` |
| Member 3 | Shopping-cart and discount logic | `feature/cart-logic` |
| Member 4 | Automated unit tests and QA | `feature/qa-tests` |
| Member 5 | Documentation, PR coordination, and release verification | `feature/docs-release` |

## Running Automated Tests Locally
Make sure Node.js (v20+) is installed, then run:
```bash
npm test
```
*(or `node --test`)*
