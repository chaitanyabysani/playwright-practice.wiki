<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📁 Project Structure</h1>
<pre><code>playwright-practice/
├── .github/
│   └── workflows/
│       └── playwright.yml          # CI/CD — runs tests on every push
├── interview-prep/
│   ├── day-01-playwright-basics.pdf
│   ├── day-01-playwright-basics.docx
│   ├── day-02-allure-reports.pdf
│   └── ...                         # Add new files here daily
├── tests/
│   ├── basics/                     # Phase 1: Core Playwright tests
│   ├── intermediate/               # Phase 2: POM &amp; advanced features
│   ├── api/                        # API testing with Playwright
│   ├── ai-powered/                 # AI-generated &amp; AI-assisted tests
│   ├── allure-report-basics/       # Allure reporter practice scripts
│   ├── basic-scripts/
│   │   ├── text-box/               # Text Box page tests
│   │   └── radio-button/           # Radio Button tests
│   └── mcp/                        # MCP integration experiments
├── pageobjects/                    # Page Object Models
│   ├── HomePage.ts
│   ├── ElementsPage.ts
│   ├── TextBoxPage.ts
│   ├── RadioButtonPage.ts
│   └── POManager.ts                # Central entry point for all page objects
├── fixtures/                       # Custom fixtures &amp; test data providers
│   └── textBoxTestDataFixture.ts
├── utils/                          # Helper functions &amp; test data
│   └── textBoxTestData.json
├── .gitignore
├── CLAUDE.md                       # Instructions for Claude Code AI assistant
├── package.json
├── playwright.config.ts
└── README.md
</code></pre>
<hr>
<h2>Key Files Explained</h2>

File | Purpose
-- | --
playwright.config.ts | Main config — baseURL, browser, timeouts, reporters
CLAUDE.md | Tells Claude Code how the project works (AI instructions)
pageobjects/POManager.ts | Single entry point for all page objects — always use this
fixtures/textBoxTestDataFixture.ts | Custom fixture that loads JSON test data
utils/textBoxTestData.json | Test data for text box form tests
.github/workflows/playwright.yml | GitHub Actions CI/CD pipeline

</body></html><!--EndFragment-->
</body>
</html>