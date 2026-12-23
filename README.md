
# 🛡️ ShopSentinel – Playwright E2E Automation

![Playwright](https://img.shields.io/badge/Playwright-Automation-45ba4b?logo=playwright)
![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue?logo=typescript)
![Testing](https://img.shields.io/badge/Testing-E2E-orange)
![License](https://img.shields.io/badge/License-MIT-green)

**ShopSentinel** is a scalable End-to-End (E2E) test automation
framework built with Playwright and TypeScript to validate
critical e-commerce application workflows.

The project focuses on improving application quality,
reliability, and user experience through automated UI testing,
cross-browser validation, and reusable test architecture.

---

## 🌐 Application Under Test

- **Application:** Sauce Demo
- **Platform:** Shopify Demo Store
- **URL:** https://sauce-demo.myshopify.com/

---

## 🎯 Project Objectives

- Automate critical e-commerce user journeys.
- Validate functional requirements.
- Identify UI and workflow defects.
- Ensure cross-browser compatibility.
- Build maintainable and reusable automation scripts.
- Integrate automated testing into CI/CD pipelines.

---

## 🧪 Test Coverage

| Module | Test Scenarios |
|---|---|
| Authentication | Login, Registration, Logout |
| Products | Product listing, Product details |
| Search | Product search, Search results |
| Shopping Cart | Add, Remove, Update quantity |
| Wishlist | Add and remove wishlist items |
| Checkout | Checkout workflow, Order validation |
| Navigation | Menu, Catalog, Page navigation |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Playwright | Browser automation |
| TypeScript | Programming language |
| Node.js | Runtime environment |
| npm | Package management |
| Git & GitHub | Version control |
| GitHub Actions | CI/CD |
| HTML Reporter | Test reporting |

---

## 📁 Project Structure

```text
shopsentinel-playwright-e2e/
│
├── .github/
│   └── workflows/
│       └── playwright.yml
│
├── config/
│   └── test-data.ts
│
├── tests/
│   ├── auth/
│   ├── products/
│   ├── cart/
│   ├── checkout/
│   └── navigation/
│
├── pages/
│   ├── BasePage.ts
│   ├── LoginPage.ts
│   ├── HomePage.ts
│   ├── ProductPage.ts
│   ├── CartPage.ts
│   └── CheckoutPage.ts
│
├── fixtures/
│   └── test-fixtures.ts
│
├── utils/
│   ├── helpers.ts
│   └── test-data-generator.ts
│
├── playwright.config.ts
├── package.json
├── tsconfig.json
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Node.js
- npm
- Git
- VS Code (recommended)

### 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/shopsentinel-playwright-e2e.git

cd shopsentinel-playwright-e2e
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Install Playwright Browsers

```bash
npx playwright install
```

### 4. Execute Tests

Run all tests:

```bash
npm test
```

Run tests with browser UI:

```bash
npm run test:headed
```

Run tests in UI mode:

```bash
npm run test:ui
```

Run Chromium tests:

```bash
npm run test:chrome
```

Generate HTML report:

```bash
npm run report
```

---

## 🌍 Cross-Browser Testing

ShopSentinel supports testing across:

- Chromium
- Firefox
- WebKit

Execute tests independently or across configured browsers.

---

## 📊 Test Reporting

Playwright reporting provides:

- Test execution status
- Passed and failed test cases
- Execution duration
- Failure screenshots
- Video recordings
- Execution traces

---

## 🔄 CI/CD Integration

GitHub Actions integration is planned to automate:

- Test execution on every push.
- Pull request validation.
- Cross-browser test execution.
- Test report generation.
- Failure artifact collection.

---

## 🚀 Future Enhancements

- [ ] Page Object Model (POM)
- [ ] Custom Playwright fixtures
- [ ] Data-driven testing
- [ ] API testing
- [ ] Authentication state management
- [ ] Cross-browser automation
- [ ] Advanced test reporting
- [ ] GitHub Actions CI/CD
- [ ] Accessibility testing
- [ ] Performance validation

---

## 👨‍💻 Author

**DAS MITUL**

QA Automation Engineer | SQA Engineer

GitHub: https://github.com/mituldas1999

---

## 📄 License

This project is licensed under the MIT License.
