# ⚙️ Setup and Installation

## Prerequisites
- [Node.js](https://nodejs.org/) (LTS version)
- [Git](https://git-scm.com/)
- [VS Code](https://code.visualstudio.com/)

## Clone & Install
```bash
git clone https://github.com/YOUR_USERNAME/playwright-practice.git
cd playwright-practice
npm install
npx playwright install
```

## Run Tests
```bash
# Run all tests
npx playwright test

# Run with UI mode
npx playwright test --ui

# Run a specific file
npx playwright test tests/basics/login.spec.ts

# Show HTML report
npx playwright show-report
```

## .gitignore Configuration

Always exclude these auto-generated folders:
```
allure-results/
allure-report/
node_modules/
playwright-report/
test-results/
```

### Already committed Allure files? Remove them:
```bash
git rm -r --cached allure-results/
git rm -r --cached allure-report/
git add .gitignore
git commit -m "chore: remove allure reports from tracking"
git push
```