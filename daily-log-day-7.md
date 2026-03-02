<html>
<body>
<!--StartFragment--><html><head></head><body><h1>✅ Day 7 — Fixtures &amp; Radio Buttons</h1>
<h2>🎯 Topics Covered</h2>
<ul>
<li>Playwright Fixtures — what they are and why to use them</li>
<li>Custom fixtures for test data loading</li>
<li>Radio Button testing — selecting options and verifying output</li>
</ul>
<hr>
<h2>🛠️ What I Did</h2>
<h3>Fixtures</h3>
<ul>
<li>Added <code>verifyOutput()</code> method in <code>TextBoxPage.ts</code> — all assertions in one method instead of repeated in test files</li>
<li>Created a custom fixture <code>textBoxTestDataFixture.ts</code> to load JSON data and provide it to tests</li>
<li>Updated test to use fixture data instead of importing JSON directly — cleaner and more reusable</li>
</ul>
<h3>Radio Buttons</h3>
<ul>
<li>Created <code>RadioButtonPage.ts</code> with locators and methods for radio button interactions</li>
<li>Added <code>RadioButtonTests.spec.ts</code> to verify that selecting each radio button shows the correct output text</li>
</ul>
<hr>
<h2>📂 Files Created</h2>

File | Description
-- | --
fixtures/textBoxTestDataFixture.ts | Custom fixture that loads textBoxTestData.json
tests/basic-scripts/text-box/CustomFixtureTextBoxTests.spec.ts | Test using custom fixture
pageobjects/RadioButtonPage.ts | Radio Button page — locators and selection methods
tests/basic-scripts/radio-button/RadioButtonTests.spec.ts | Radio button selection + output verification

</body></html><!--EndFragment-->
</body>
</html>