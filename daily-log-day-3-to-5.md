# ✅ Day 3, 4 & 5 — Page Object Model + Claude Code Setup

---

## ✅ Day 3 — Page Object Model Basics

### 🎯 Topics Covered
- Page Objects — reusable page classes to encapsulate locators and actions
- Page Object Model (POM) — structuring tests for better maintainability
- Page Object Manager — centralizing page object instances

### 🛠️ What I Did
- Created `pageobjects/` folder
- Added `HomePage.ts`, `ElementsPage.ts`, and `PageObjectManager.ts`
- Set `baseURL` in `playwright.config.ts` to avoid hardcoding URLs in tests

### 📂 Files Created

| File | Description |
|------|-------------|
| `pageobjects/HomePage.ts` | Home page locators and navigation methods |
| `pageobjects/ElementsPage.ts` | Elements page locators and navigation |
| `pageobjects/PageObjectManager.ts` | Central entry point for all page objects |

---

## ✅ Day 4 — POM with JSON Test Data

### 🎯 Topics Covered
- Using JSON files as test data sources
- Importing JSON into TypeScript tests
- Using `poManager` to navigate and interact across pages

### 🛠️ What I Did
- Created `TextBoxPage.ts` with locators and form methods
- Updated `PageObjectManager.ts` to include `TextBoxPage` with a getter
- Created test script that reads data from JSON and verifies output
- Added `"resolveJsonModule": true` to `tsconfig.json` to allow JSON imports
- Used `beforeEach` hook for page navigation via page objects

### 📂 Files Created

| File | Description |
|------|-------------|
| `pageobjects/TextBoxPage.ts` | Text Box page — locators + form fill + submit methods |
| `tests/basic-scripts/text-box/ImportJSONintoPlaywrightTypeScripttests.spec.ts` | Test using JSON data |
| `utils/textBoxTestData.json` | JSON test data for the text box form |

### 💡 Key Learnings
- Always navigate via `poManager` — never access page objects directly in tests
- `"resolveJsonModule": true` in `tsconfig.json` is required to import JSON files
- `beforeEach` keeps navigation logic out of individual tests

---

## ✅ Day 5 — Claude Code + CLAUDE.md Setup

### 🎯 Topics Covered
- What is Claude Code and how it helps in test automation
- Creating `CLAUDE.md` — the project instruction file for Claude Code

### 🛠️ What I Did
- Added `CLAUDE.md` at the root of the project
- Documented commands, architecture, POM conventions, test structure, and reporters

### 📂 Files Created

| File | Description |
|------|-------------|
| `CLAUDE.md` | Project instructions for Claude Code AI assistant |

### What Goes in CLAUDE.md?

| Section | Content |
|---------|---------|
| Commands | `npm install`, `npx playwright test`, report commands |
| Architecture | POM pattern, `baseURL` in config, folder structure |
| Page Object Model | POManager is the entry point — locators are `readonly`, actions are `async` |
| Test Data | JSON files in `utils/`, accessed by index (`testData[0]`) |
| Reporters | HTML, Line, Allure |
| Allure Convention | Always use `import * as allure from 'allure-js-commons'` |
| CI/CD | GitHub Actions on every push/PR to main |

> ✅ **Key insight:** The better your `CLAUDE.md`, the better Claude Code understands your project — like an onboarding document for a new team member.

### See Also
- [[Claude-Code-VSCode-Guide]] — full step-by-step setup guide
- [[Daily-Log-Day-6]] — Claude Code used end-to-end to generate, test, commit and raise a PR
