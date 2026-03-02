# 🤖 Claude Code — VS Code Setup Guide

A step-by-step guide to integrating Claude Code into Visual Studio Code.

---

## Prerequisites

| Requirement | Detail |
|-------------|--------|
| VS Code | Version `1.98.0` or newer |
| Anthropic account | Claude Pro, Max, Team, or Enterprise subscription |
| Node.js | Installed on your machine |

---

## Step 1: Install the Extension

Open Extensions view:

| Platform | Shortcut |
|----------|----------|
| Windows / Linux | `Ctrl+Shift+X` |
| Mac | `Cmd+Shift+X` |

Search for **"Claude Code"** and install the extension by **Anthropic**.

> ⚠️ Make sure it is published by **Anthropic** — there are unofficial extensions with similar names.

🔗 [Claude Code – VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)

---

## Step 2: Sign In

1. Click the **Spark icon (⚡)** in the VS Code Activity Bar
2. Sign in with your Anthropic account in the browser
3. Return to VS Code after authentication

---

## Step 3: Start Using Claude Code

Open a new Claude conversation:

| Platform | Shortcut |
|----------|----------|
| Windows / Linux | `Ctrl+N` |
| Mac | `Cmd+N` |

Or use the integrated terminal:

```bash
claude
```

---

## Step 4: Key Features

### 🔍 Inline Diffs
Claude shows proposed changes as inline diffs — accept or reject each change without leaving the file.

### 📋 Plan Mode
Claude presents a plan for review before making any changes. You approve before execution begins.

### 📁 @-mention Files
Reference specific files directly in prompts:
```
@src/tests/login.spec.ts refactor this test using the Page Object Model
```

### 💾 Checkpoints
Claude saves your code state before each change. Rewind options:
- **Fork conversation from here** — branch conversation, keep code changes
- **Rewind code to here** — revert file changes, keep conversation
- **Fork conversation and rewind code** — branch conversation AND revert code

### 🔌 MCP Support
Connect Claude to external tools via MCP servers:
```bash
claude mcp add <server-name>
```

---

## Step 5: CLI Integration

```bash
# Start a new session
claude

# Resume a previous conversation
claude --resume

# Connect an external terminal to VS Code
/ide
```

---

## Step 6: Terminal Setup

For multi-line prompt support using `Shift+Enter`:
```bash
/terminal-setup
```

---

## Keyboard Shortcuts

| Action | Windows / Linux | Mac |
|--------|----------------|-----|
| Open Extensions | `Ctrl+Shift+X` | `Cmd+Shift+X` |
| Open terminal | `Ctrl+`` ` | `Cmd+`` ` |
| New Claude conversation | `Ctrl+N` | `Cmd+N` |
| Insert file reference | `Alt+Ctrl+K` | `Cmd+Option+K` |

---

## Useful Prompts for Playwright + TypeScript

```bash
# Generate a test
"Write a Playwright TypeScript test for the login page at @src/pages/LoginPage.ts"

# Debug a failing test
"Fix the failing test at @src/tests/checkout.spec.ts — error output: @terminal:test-output"

# Refactor to POM
"Refactor @src/tests/search.spec.ts to use the Page Object Model pattern"

# Data-driven test
"Create a data-driven test using @src/fixtures/users.json for the registration form"
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Extension not appearing | Ensure you installed the **Anthropic** extension |
| Command not found | Restart VS Code after installation |
| Sidebar disappears on restart | Command palette → `Claude Code: Open in sidebar` |
| VS Code version too old | Upgrade to version `1.98.0` or newer |

---

## Resources

- 📖 [Official Claude Code Docs](https://code.claude.com/docs/en/vs-code)
- 🛒 [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)
- 💬 [Anthropic Support](https://support.claude.com)
