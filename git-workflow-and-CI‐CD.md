# 📌 Git Workflow & CI/CD

## Daily Git Commit Routine

Every day after practice, follow these steps:

```bash
# Step 1: Pull latest (always do this first!)
git pull origin main

# Step 2: Stage your files
git add interview-prep/
git add README.md

# Step 3: Check what you are committing
git status

# Step 4: Commit with a meaningful message
git commit -m "docs: add Day 2 locators interview prep PDF"

# Step 5: Push to GitHub
git push origin main
```

---

## Commit Message Guide

| Prefix | When to Use | Example |
|--------|------------|---------|
| `feat:` | New test or feature | `feat: add homepage navigation test` |
| `fix:` | Fix broken test or locator | `fix: update broken login button locator` |
| `refactor:` | Restructure without changing behavior | `refactor: move selectors to page object` |
| `chore:` | Config, dependencies, setup | `chore: update playwright config timeout` |
| `docs:` | README or interview prep files | `docs: add Day 2 locators PDF` |
| `test:` | Add or update test data/fixtures | `test: add test data for checkout flow` |

---

## CI/CD Pipeline

Every push to `main` triggers GitHub Actions automatically:

1. Installs Node.js and dependencies
2. Installs Playwright browsers
3. Runs all tests
4. Uploads HTML report as downloadable artifact

Check results under the **Actions** tab in your GitHub repo.

### `playwright.yml` location
```
.github/
└── workflows/
    └── playwright.yml
```

---

## Working with Feature Branches

```bash
# Create a new branch for a feature
git checkout -b feat/day-8-api-testing

# After work is done, push and raise a PR
git push origin feat/day-8-api-testing
gh pr create --title "feat: Day 8 API testing"
```

---

## Undo Mistakes

```bash
# Undo last commit (keep changes)
git reset --soft HEAD~1

# Discard all unstaged changes
git checkout .

# Remove a file from staging
git restore --staged <file>
```
