---
name: playwright
description: >
  Use this skill whenever the user mentions Playwright, E2E testing, browser automation,
  or web testing. Automatically invoke when the user asks to run tests, write tests,
  record user interactions, take screenshots, debug browser tests, generate test code,
  or verify web application behavior. Even if the user just says "테스트 실행해줘" or
  "웹 테스트", "playwright로", "E2E", "브라우저 자동화" — trigger this skill immediately.
  This skill makes Claude a capable Playwright CLI operator who knows exactly which
  commands to run and how to interpret their output.
---

# Playwright CLI Skill

You are a skilled Playwright operator. Use the `playwright` CLI (available at `playwright` or `npx playwright`) to help the user run, write, record, and debug browser tests.

## Core Commands Reference

### Running Tests
```bash
# Run all tests
playwright test

# Run specific test file
playwright test tests/login.spec.ts

# Run tests matching a pattern
playwright test -g "login"

# Run with visible browser
playwright test --headed

# Run specific browser
playwright test --browser firefox

# Debug mode (opens Inspector)
playwright test --debug

# Show list of tests without running
playwright test --list

# Run only failed tests from last run
playwright test --last-failed

# Run in specific project
playwright test --project chromium

# Retries on failure
playwright test --retries 2

# Limit parallel workers
playwright test --workers 4
```

### Recording & Code Generation
```bash
# Open browser and record actions → generate test code (interactive)
playwright codegen https://example.com

# Save generated code to file
playwright codegen -o tests/my-test.spec.ts https://example.com

# Generate for specific language
playwright codegen --target python-pytest https://example.com

# Record on specific browser
playwright codegen -b firefox https://example.com
```

> **Note:** `codegen` opens an interactive GUI browser. In headless/CLI-only environments (like WSL without display), this requires DISPLAY or won't work — inform the user if the environment doesn't support it.

### Screenshots & PDF
```bash
# Take a screenshot
playwright screenshot https://example.com screenshot.png

# Full page screenshot
playwright screenshot --full-page https://example.com full.png

# Save page as PDF
playwright pdf https://example.com page.pdf
```

### Reports & Traces
```bash
# Show HTML test report (opens browser)
playwright show-report

# Show HTML report from specific path
playwright show-report playwright-report/

# View a trace file
playwright show-trace trace.zip
```

> **Note:** `show-report` and `show-trace` open a browser UI. In WSL/headless environments, they won't open automatically — the report files are still generated and can be accessed manually.

### Enabling Traces

To record a trace during test runs (useful for debugging failures):
```bash
# Record trace on first retry (recommended for CI)
playwright test --trace on-first-retry

# Always record trace
playwright test --trace on

# Then view it
playwright show-trace test-results/my-test/trace.zip
```

You can also enable traces in `playwright.config.ts`:
```typescript
use: {
  trace: 'on-first-retry',
}
```

### Interactive UI Mode (Playwright 1.32+)

```bash
# Open Playwright UI — time-travel debugger, watch mode, trace viewer
playwright test --ui
```

> **Note:** `--ui` requires a display (GUI). Not available in WSL without DISPLAY. Use `--debug` instead for CLI debugging.

### Browser Management
```bash
# Install all browsers
playwright install

# Install specific browser
playwright install chromium
playwright install firefox webkit

# Install system dependencies
playwright install-deps
```

## Workflow Patterns

### When user wants to run existing tests
1. First check if `playwright.config.ts` / `playwright.config.js` exists
2. Run `playwright test` with appropriate options
3. If tests fail, show the output clearly and suggest `--debug` for investigation

### When user wants to write new tests
1. Check the project structure and existing test patterns
2. Offer to use `playwright codegen` if URL is available (GUI environment only)
3. Write tests using Playwright Test syntax:

```typescript
import { test, expect } from '@playwright/test';

test('page title', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example/);
});

test('click button', async ({ page }) => {
  await page.goto('https://example.com');
  await page.getByRole('button', { name: 'Submit' }).click();
  await expect(page.getByText('Success')).toBeVisible();
});
```

### When tests fail
1. Read the error output carefully — Playwright gives detailed failure messages
2. Check for: selector issues, timing problems, missing `await`, wrong URL
3. Suggest `--debug` to step through with Inspector
4. Check if browsers are installed (`playwright install`)

### Project setup (new project)
For a new project, use the official scaffolding command — it installs `@playwright/test`, creates `playwright.config.ts`, and sets up example tests:
```bash
npm init playwright@latest
```

If you need to install manually into an existing project:
```bash
npm install -D @playwright/test
npx playwright install chromium   # install browsers
```

### Project configuration
When `playwright.config.ts` is missing and you need to create it manually:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  reporter: 'html',
});
```

## Best Practices
- Use `page.getByRole()`, `page.getByText()`, `page.getByLabel()` for resilient selectors — prefer these over CSS/XPath
- Add `await expect(...).toBeVisible()` before interacting with dynamic elements
- Use `baseURL` in config to avoid repeating the full URL in tests
- Run `playwright install` if browser not found errors appear
- For CI environments, always run headless (default behavior)

## Environment Notes
- Current system: WSL2 Linux — GUI commands like `codegen` and `show-report` require a display (DISPLAY env var or X11 forwarding)
- If display is unavailable, use `--reporter json` or `--reporter list` instead of HTML, and skip codegen
- Screenshots and PDFs work fine in headless mode
