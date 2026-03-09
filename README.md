# Playwright CLI Skill for Claude Code

A [Claude Code](https://claude.ai/claude-code) skill that turns Claude into a full Playwright operator — **browser automation, E2E testing, visual regression, API testing, and more. All via CLI. No MCP needed.**

## What This Skill Does

When invoked, Claude:

- Uses **Playwright as the default browser** for all web-related tasks
- Controls browsers via `--headed`, `--debug`, `--ui` — no external tools needed
- Records interactions and generates test code with `codegen`
- Implements full browser automation: network mock, mobile, visual regression, file upload/download
- Persists auth/session state with `--save-storage` / `--load-storage`
- Never suggests Puppeteer, Selenium, MCP, Browser-use, or any other tool

## Auto-Trigger Keywords

Activates automatically when you mention:

- `playwright`, `E2E`, `browser automation`, `web testing`
- `테스트 실행해줘`, `브라우저 자동화`, `웹 테스트`
- `로그인 자동화`, `크롤링`, `스크래핑`, `시각적 테스트`
- `run tests`, `write tests`, `record interactions`

## Installation

```bash
# User-level (applies to all projects)
cp SKILL.md ~/.claude/skills/playwright/SKILL.md

# Project-level (applies to current project only)
cp SKILL.md .claude/skills/playwright/SKILL.md
```

Also works with: Cursor (`.cursor/rules/`), Cline, Windsurf, Aider — any AI agent that reads skill/rule files.

---

## CLI-Only Approach

**MCP is not used.** All browser control is handled by Playwright CLI.

| Why CLI over MCP | |
|---|---|
| No setup required | Works immediately after `npm install` |
| 4x token savings | No MCP tool call overhead |
| Faster & stable | Direct CLI execution |
| Full feature parity | `--headed` covers all browser use cases |

---

## Quick Start

```bash
npm init playwright@latest   # TypeScript + Test + GitHub Actions 추천
npx playwright install       # 브라우저 설치
```

**`playwright.config.ts` 기본 템플릿:**

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  timeout: 30_000,
  retries: 2,
  workers: process.env.CI ? 2 : undefined,
  reporter: [['html'], ['list']],
  use: {
    headless: true,
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    trace: 'on-first-retry',
    baseURL: 'https://example.com',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'mobile', use: { ...devices['Pixel 5'] } },
  ],
});
```

---

## CLI Commands (Top 10)

| Priority | Purpose | Command |
|---|---|---|
| 1 | Record & generate test | `npx playwright codegen URL --save-storage=auth.json` |
| 2 | Full debug | `npx playwright test --debug --headed --trace=on` |
| 3 | Visual UI mode | `npx playwright test --ui --headed --workers=1` |
| 4 | Re-run failures only | `npx playwright test --last-failed` |
| 5 | Catch flaky tests | `npx playwright test --repeat-each=10 --retries=0 --workers=1` |
| 6 | Changed files only | `npx playwright test --only-changed` |
| 7 | Filter by name | `npx playwright test -g "login"` |
| 8 | Update snapshots | `npx playwright test -u` |
| 9 | Specific browser + slowmo | `npx playwright test --project=webkit --headed --slow-mo=300` |
| 10 | Open HTML report | `npx playwright show-report` |

**Shell Aliases:**
```bash
alias pw="npx playwright"
alias pwd="pw test --debug --headed"
alias pwu="pw test --ui --headed --workers=1"
alias pwf="pw test --last-failed"
alias pwr="pw test --repeat-each=5"
```

---

## Feature Coverage

| Feature | API | Example |
|---|---|---|
| Page navigation | `page.goto()` | `await page.goto('/')` |
| Locators | `getByRole`, `getByLabel`, `getByTestId` | Resilient selectors |
| Auth persistence | `--save-storage` / `test.use({ storageState })` | Login once, reuse |
| Network mock | `page.route()` | Intercept & stub API |
| Screenshot | `page.screenshot({ fullPage })` | PNG capture |
| Video | `page.video()?.saveAs()` | Test recording |
| PDF | `page.pdf()` | Page to PDF |
| Visual regression | `toHaveScreenshot()` | Diff comparison |
| Mobile/device | `devices['iPhone 14 Pro']` | Device emulation |
| Geolocation | `permissions: ['geolocation']` | Location testing |
| Dark mode | `colorScheme: 'dark'` | Theme testing |
| Locale/timezone | `locale: 'ko-KR'` | i18n testing |
| API testing | `page.request.post()` | HTTP requests |
| File upload | `waitForEvent('filechooser')` | File input |
| File download | `waitForEvent('download')` | Download handling |
| WebSocket monitor | `page.on('websocket', ...)` | Message logging |
| WebSocket mock | `page.routeWebSocket()` | Fake WS server |

---

## Prohibited Tools

This skill **never** suggests:

- MCP server / `playwright mcp`
- Puppeteer, Selenium, Cypress, WebdriverIO
- Browser-use
- Chrome DevTools Protocol directly

---

## Example Interactions

```
User: 로그인 테스트 만들어줘
Claude: → npx playwright codegen https://app.com --save-storage=auth.json
        → Creates tests/login.spec.ts from recorded actions
```

```
User: 테스트가 가끔 실패해
Claude: → npx playwright test --repeat-each=10 --retries=0 --workers=1
```

```
User: 모바일에서도 테스트하고 싶어
Claude: → test.use({ ...devices['iPhone 14 Pro'] })
```

```
User: API 응답을 가짜로 바꿔서 테스트하고 싶어
Claude: → page.route('**/api/**', route => route.fulfill({ json: mockData }))
```

---

## Environment Notes

- **WSL2**: `--headed`, `--ui`, `codegen` require `DISPLAY` env var or X11 forwarding
- **Headless fallback**: Use `--reporter json` or `--reporter list` when no display available
- Screenshots, PDFs, traces work fine in headless mode

## File Structure

```
playwright/
├── SKILL.md          # Skill definition loaded by Claude Code
└── evals/
    └── evals.json    # Skill evaluation test cases
```

## Related

- [Playwright Docs](https://playwright.dev)
- [Claude Code Skills](https://docs.anthropic.com/claude-code)
