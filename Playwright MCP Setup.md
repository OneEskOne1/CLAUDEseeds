# Playwright MCP Setup for Claude Code

> **Instructions for Claude**: Follow these steps exactly to install and configure Playwright MCP in this project. This gives you browser tools (navigate, screenshot, click, evaluate) for visual verification of UI work and web scraping.

---

## Step 1: Install Chromium Browser

Run this in the project directory:

```bash
npx playwright install chromium
```

This installs the Chromium binary that Playwright needs. You do NOT need to `npm install` the `@playwright/mcp` package — the `.mcp.json` config uses `npx` to fetch it at runtime.

## Step 2: Create `.mcp.json`

Create `.mcp.json` in the **project root** with this exact content:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx.cmd",
      "args": ["@playwright/mcp@latest", "--browser", "chromium"]
    }
  }
}
```

**IMPORTANT — Windows requires `npx.cmd`**: Using plain `npx` will fail silently. The MCP server won't spawn and you'll get no browser tools. Always use `npx.cmd` on Windows.

## Step 3: Restart Claude Code

Claude Code only reads `.mcp.json` on startup. After creating the file, tell the user:

> "Playwright MCP is configured. Please restart Claude Code for the browser tools to become available."

## Step 4: Verify (After Restart)

Once Claude Code is restarted, verify the tools work:

1. Navigate to a test page: `browser_navigate` to `https://example.com`
2. Take a screenshot: `browser_take_screenshot`
3. You should see a rendered screenshot of the Example Domain page

If it works, the following tools are available:
- `browser_navigate` — go to a URL
- `browser_take_screenshot` — capture the viewport or an element
- `browser_snapshot` — get the accessibility tree (for clicking/interacting)
- `browser_click` — click an element
- `browser_fill_form` — fill form fields
- `browser_evaluate` — run JavaScript on the page
- `browser_resize` — resize the viewport
- `browser_wait_for` — wait for text or a timeout
- `browser_press_key` — press keyboard keys
- `browser_console_messages` — read console output

## Step 5: Add Usage Guidelines to CLAUDE.md

Add this section to the project's `CLAUDE.md`:

```markdown
## Playwright MCP (Visual Verification)
- Playwright MCP is installed and configured in `.mcp.json`
- When building or debugging any scraping tool, ALWAYS navigate to the target site and screenshot before writing selectors
- When building or modifying UI components, screenshot after every visual change — do not assume CSS changes are correct
- When scraping tools return unexpected data, screenshot the source page to inspect the actual DOM before modifying extraction logic
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| MCP server fails to spawn | Ensure `.mcp.json` uses `npx.cmd` not `npx` |
| "Browser not found" errors | Run `npx playwright install chromium` again |
| Tools not showing up after creating `.mcp.json` | Restart Claude Code — it only reads config on startup |
| Screenshots blank or empty | Page may not have loaded yet; use `browser_wait_for` with a few seconds delay |
| Navigation timeout | Close and reopen the browser with `browser_close`, then `browser_navigate` again |
| `npx` not found | Ensure Node.js is installed and `npx` is on your PATH |
