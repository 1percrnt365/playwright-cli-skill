# Playwright CLI Skill for Claude Code

A [Claude Code](https://claude.ai/claude-code) skill that turns Claude into a capable Playwright CLI operator — capable of running, writing, recording, and debugging browser tests.

## What This Skill Does

When invoked, Claude understands how to:

- Run E2E tests with the right CLI flags
- Write Playwright Test code with resilient selectors
- Record user interactions via `codegen`
- Debug failures using Inspector and trace viewer
- Take screenshots and generate PDFs
- Set up new projects from scratch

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

## Skill Coverage

### Commands Covered

| Category | Commands |
|---|---|
| Running Tests | `test`, `test -g`, `test --headed`, `test --debug`, `test --last-failed` |
| Code Generation | `codegen`, `codegen -o`, `codegen --target` |
| Screenshots & PDF | `screenshot`, `screenshot --full-page`, `pdf` |
| Reports & Traces | `show-report`, `show-trace`, `--trace on-first-retry` |
| UI Mode | `test --ui` (Playwright 1.32+) |
| Browser Management | `install`, `install-deps` |

### Workflow Patterns

- **Run existing tests** — checks config, runs with appropriate flags, suggests debug on failure
- **Write new tests** — follows project structure, uses semantic selectors
- **Fix failing tests** — analyzes error output, suggests Inspector debugging
- **New project setup** — scaffolds with `npm init playwright@latest`

### Best Practices Enforced

- Prefer `getByRole()`, `getByText()`, `getByLabel()` over CSS/XPath selectors
- Use `baseURL` in config to avoid URL repetition
- Enable `trace: 'on-first-retry'` for CI debugging
- Run headless by default in CI environments

## Environment Notes

- **WSL2**: GUI commands (`codegen`, `show-report`, `--ui`) require a display (`DISPLAY` env var or X11 forwarding)
- **Headless fallback**: Use `--reporter json` or `--reporter list` when no display is available
- Screenshots and PDFs work fine in headless mode

## Example Interaction

```
User: login 테스트 실행해줘

Claude: [invokes playwright skill]
        → playwright test -g "login" --headed
```

```
User: Write a test that checks the signup form

Claude: [invokes playwright skill]
        → Creates tests/signup.spec.ts with getByRole selectors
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
