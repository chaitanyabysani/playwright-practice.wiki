<html>
<body>
<!--StartFragment--><html><head></head><body><h1>✅ Day 6 — Claude Code End-to-End Workflow</h1>
<blockquote>
<p>Using Claude Code to generate, test, commit and raise a PR — without writing a single line of code manually.</p>
</blockquote>
<hr>
<h2>🎯 Topics Covered</h2>
<ul>
<li>Using Claude Code to generate a complete Playwright test from a plain English prompt</li>
<li>Data-Driven Testing (Parameterized Tests) using <code>for...of</code> loop</li>
<li>Full workflow: <code>CLAUDE.md → Prompt → Plan → Generate → Test → Commit → Push → PR</code></li>
<li>Removing Allure folders from git tracking</li>
</ul>
<hr>
<h2>📘 Step 1: The CLAUDE.md Foundation</h2>
<p>Claude Code automatically reads <code>CLAUDE.md</code> at repo root on every session.</p>

Section | What It Tells Claude Code
-- | --
Commands | How to install, run tests, generate reports
Architecture | POM pattern, baseURL in config
Page Object Model | POManager is the only entry point
Test Data | JSON in utils/, accessed by index
Conventions | Commit message format, Allure import style

</body></html><!--EndFragment-->
</body>
</html>