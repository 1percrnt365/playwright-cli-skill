# Playwright CLI Skill for Claude Code

A [Claude Code](https://claude.ai/claude-code) skill that turns Claude into a capable Playwright CLI operator — running, writing, recording, debugging browser tests, and full browser automation without MCP.

## What This Skill Does

When invoked, Claude:

- Controls browsers via `--headed`, `--debug`, `--ui` CLI flags — no MCP needed
- Records interactions and generates test code with `codegen`
- Runs, filters, and debugs tests with the right CLI flags
- Persists auth/session state with `--save-storage` / `--load-storage`
- Sets up new projects from scratch

## CLI-Only Approach

**MCP is not used.** All browser control is handled by Playwright CLI flags.

| Why CLI over MCP | |
|---|---|
| No setup required | Works immediately after `npm install` |
| 4x token savings | No MCP tool call overhead |
| Faster & stable | Direct CLI execution |
| Full feature parity | `--headed` covers all browser use cases |

## Auto-Trigger Keywords

This skill activates automatically when you mention:

- `playwright`, `E2E`, `browser automation`, `web testing`
- `테스트 실행해줘`, `브라우저 자동화`, `웹 테스트`
- `run tests`, `write tests`, `record interactions`

## Installation

Copy `SKILL.md` into your Claude Code skills directory:

```bash
# User-level (applies to all projects)
cp SKILL.md ~/.claude/skills/playwright/SKILL.md

# Project-level (applies to current project only)
cp SKILL.md .claude/skills/playwright/SKILL.md
```

## Browser Automation

### Top 10 CLI Commands

| Priority | Purpose | Command |
|---|---|---|
| 1 | Record interactions → generate test | `npx playwright codegen URL --save-storage=auth.json` |
| 2 | Full debug with trace | `npx playwright test --debug --headed --trace=on` |
| 3 | Visual UI mode | `npx playwright test --ui --headed --workers=1` |
| 4 | Re-run only failures | `npx playwright test --last-failed` |
| 5 | Catch flaky tests | `npx playwright test --repeat-each=10 --retries=0 --workers=1` |
| 6 | Test only changed files | `npx playwright test --only-changed` |
| 7 | Run by name pattern | `npx playwright test -g "login"` |
| 8 | Update snapshots | `npx playwright test -u` |
| 9 | Specific browser + slow motion | `npx playwright test --project=webkit --headed --slow-mo=300` |
| 10 | Open HTML report | `npx playwright show-report` |

### Shell Aliases (Recommended)

```bash
alias pw="npx playwright"
alias pwd="pw test --debug --headed"
alias pwu="pw test --ui --headed --workers=1"
alias pwf="pw test --last-failed"
alias pwr="pw test --repeat-each=5"
```

### Auth / Session Persistence

```bash
# Save login state once
npx playwright codegen https://example.com --save-storage=auth.json

# Reuse in all subsequent tests
npx playwright test --load-storage=auth.json
```

## Skill Coverage

### Commands Covered

| Category | Commands |
|---|---|
| Browser Control | `--headed`, `--debug`, `--ui`, `--slow-mo` |
| Code Generation | `codegen`, `codegen --save-storage` |
| Test Execution | `test`, `test -g`, `test --last-failed`, `test --only-changed` |
| Flaky Detection | `--repeat-each`, `--retries` |
| Snapshots | `test -u` |
| Reports & Traces | `show-report`, `show-trace`, `--trace on-first-retry` |
| Browser Management | `install`, `install-deps` |

### Best Practices Enforced

- Prefer `getByRole()`, `getByText()`, `getByLabel()` over CSS/XPath selectors
- Use `baseURL` in config to avoid URL repetition
- Enable `trace: 'on-first-retry'` for CI debugging
- MCP, Browser-use, Puppeteer are never suggested

## Environment Notes

- **WSL2**: `--headed`, `--ui`, `codegen` require a display (`DISPLAY` env var or X11 forwarding)
- **Headless fallback**: Use `--reporter json` or `--reporter list` when no display is available
- Screenshots, PDFs, and trace files work fine in headless mode

## Example Interactions

```
User: 로그인 테스트 만들어줘

Claude: [invokes playwright skill]
        → npx playwright codegen https://your-app.com --save-storage=auth.json
        → Creates tests/login.spec.ts from recorded actions
```

```
User: 테스트가 가끔 실패해, 플레이키 잡아줘

Claude: [invokes playwright skill]
        → npx playwright test --repeat-each=10 --retries=0 --workers=1
```

```
User: 디버그 모드로 실행해줘

Claude: [invokes playwright skill]
        → npx playwright test --debug --headed --trace=on
```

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
