<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Setup and Installation</h1>
<h2>Prerequisites</h2>

Tool | Purpose | Link
-- | -- | --
Node.js (LTS) | JavaScript runtime | https://nodejs.org/
Git | Version control | https://git-scm.com/
VS Code | Code editor | https://code.visualstudio.com/


<hr>
<h2>.gitignore Configuration</h2>
<p>These folders are auto-generated and should never be committed:</p>
<pre><code>allure-results/
allure-report/
node_modules/
playwright-report/
test-results/
.env
</code></pre>
<h3>Already committed Allure folders? Remove them:</h3>
<pre><code class="language-bash">git rm -r --cached allure-results/
git rm -r --cached allure-report/
git add .gitignore
git commit -m "chore: remove allure reports from tracking and add to gitignore"
git push
</code></pre>
<blockquote>
<p>✅ After this, the folders are ignored in future commits but still exist locally.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>