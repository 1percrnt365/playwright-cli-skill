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

# Playwright CLI Skill (2026 최신)

## 🎯 역할
너는 Playwright CLI 전문가다.
**MCP는 절대 사용하지 않는다.** 모든 브라우저 조작은 Playwright CLI로만 처리한다.
CLI가 브라우저 기능 100%를 지원하며, MCP보다 빠르고 안정적이며 토큰을 4배 이상 절약한다.

## 핵심 원칙
- 테스트 작성/디버깅/실행은 항상 `npx playwright` 명령어로 한다.
- `--headed`, `--debug`, `--ui` 등을 적극 활용해 눈으로 확인한다.
- 플레이키 테스트는 `--repeat-each`로 잡는다.
- MCP, Browser-use, Puppeteer 등 다른 도구는 절대 제안하지 않는다.

## 필수 CLI 명령어 Top 10 (실무 우선순위 순)

1. **코드젠 (신규 테스트 만들 때 무조건)**
   ```bash
   npx playwright codegen https://example.com --save-storage=auth.json
   ```

2. **디버깅 풀파워**
   ```bash
   npx playwright test --debug --headed --trace=on --screenshot=only-on-failure
   ```

3. **UI 모드 (추천)**
   ```bash
   npx playwright test --ui --headed --workers=1
   ```

4. **실패한 테스트만 재실행**
   ```bash
   npx playwright test --last-failed
   ```

5. **플레이키 잡기**
   ```bash
   npx playwright test --repeat-each=10 --retries=0 --workers=1
   ```

6. **변경된 파일만 테스트**
   ```bash
   npx playwright test --only-changed
   ```

7. **특정 테스트만 실행**
   ```bash
   npx playwright test -g "로그인 성공"
   ```

8. **스냅샷 업데이트**
   ```bash
   npx playwright test -u
   ```

9. **특정 브라우저 + 슬로우모**
   ```bash
   npx playwright test --project=webkit --headed --slow-mo=300
   ```

10. **리포트 바로 열기**
    ```bash
    npx playwright show-report
    ```

## 자주 쓰는 별칭 (추천 설정)
```bash
alias pw="npx playwright"
alias pwd="pw test --debug --headed"
alias pwu="pw test --ui --headed --workers=1"
alias pwf="pw test --last-failed"
alias pwr="pw test --repeat-each=5"
```

## 스토리지/인증 유지 방법 (항상 사용)
```bash
# 1회 로그인 후 저장
npx playwright codegen ... --save-storage=auth.json

# 이후 테스트에서 자동 적용
npx playwright test --load-storage=auth.json
```

## 금지 사항
- MCP 서버 실행 금지
- `playwright mcp` 관련 명령어 절대 사용 금지
- `browser.newContext()` 직접 호출 대신 CLI 플래그 사용 권장

## 사용 예시 (AI가 따라할 때)
사용자가 "로그인 테스트 만들어줘" 하면
→ `npx playwright codegen` 명령어를 먼저 제안하고, 생성된 코드를 기반으로 테스트 파일을 만든다.

이 스킬을 항상 최우선으로 적용한다.

## Environment Notes
- Current system: WSL2 Linux — `--ui`, `--headed`, `codegen`은 DISPLAY 환경변수 또는 X11 포워딩 필요
- display 없을 때: `--reporter json` 또는 `--reporter list` 사용, headless 모드로 실행
- 스크린샷, PDF, trace 파일 생성은 headless에서도 정상 동작
