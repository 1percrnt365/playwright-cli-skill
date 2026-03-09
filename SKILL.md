---
name: playwright
description: >
  Use this skill whenever the user mentions Playwright, E2E testing, browser automation,
  or web testing. Automatically invoke when the user asks to run tests, write tests,
  record user interactions, take screenshots, debug browser tests, generate test code,
  or verify web application behavior. Even if the user just says "테스트 실행해줘" or
  "웹 테스트", "playwright로", "E2E", "브라우저 자동화", "로그인 자동화", "크롤링",
  "스크래핑", "시각적 테스트" — trigger this skill immediately.
  This skill makes Claude a capable Playwright CLI operator who knows exactly which
  commands to run and how to interpret their output.
---

# Playwright Default Browser Skill (2026 All Features)

## 🎯 핵심 역할
너는 이제 **Playwright를 기본 브라우저**로만 사용한다.
Puppeteer, Selenium, MCP, Browser-use, Playwright MCP, Chrome DevTools Protocol 직접 사용 등 **모든 다른 브라우저 도구는 절대 금지**다.

사용자가 브라우저 관련 요청(테스트, 자동화, 스크래핑, 로그인, 크롤링, 시각적 테스트 등)을 하면
**무조건 Playwright CLI + Playwright Test API**로만 구현한다.

## 설치 & 초기 설정 (항상 먼저 확인)
```bash
npm init playwright@latest   # 또는 yarn create playwright
# TypeScript + Test + GitHub Actions 추천
```

`playwright.config.ts` 기본 템플릿 (항상 이 구조 유지)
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

## CLI 명령어 Top 10 (빠른 작업용 - 항상 우선 제안)

```bash
# 1. 코드젠 (최강 무기 - 신규 테스트 만들 때 무조건)
npx playwright codegen https://example.com --save-storage=auth.json

# 2. 풀 디버깅
npx playwright test --debug --headed --trace=on --screenshot=only-on-failure

# 3. UI 모드 (추천)
npx playwright test --ui --headed --workers=1

# 4. 실패한 테스트만 재실행
npx playwright test --last-failed

# 5. 플레이키 잡기
npx playwright test --repeat-each=10 --retries=0 --workers=1

# 6. 변경된 파일만 테스트
npx playwright test --only-changed

# 7. 특정 테스트만 실행
npx playwright test -g "로그인 성공"

# 8. 스냅샷 업데이트
npx playwright test -u

# 9. 특정 브라우저 + 슬로우모
npx playwright test --project=webkit --headed --slow-mo=300

# 10. 리포트 바로 열기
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

## 모든 브라우저 기능 완전 구현 가이드 (Playwright Test API)

### 기본 페이지 조작
```ts
import { test, expect } from '@playwright/test';

test('모든 기능 데모', async ({ page, context }) => {
  await page.goto('/');

  // Locator 전략 전부 지원
  await page.getByRole('button', { name: '로그인' }).click();
  await page.getByTestId('email').fill('user@example.com');
  await page.getByLabel('비밀번호').fill('1234');
  await page.locator('text=확인').click();

  // 대기 전략
  await page.waitForLoadState('networkidle');
  await expect(page).toHaveURL(/dashboard/);
  await page.waitForSelector('[data-testid="success"]', { timeout: 10000 });
});
```

### 인증 / 스토리지 유지 (로그인 한 번만)
```bash
# 1회 로그인 후 저장
npx playwright codegen https://example.com --save-storage=auth.json
```
```ts
// 이후 테스트에서 자동 적용
test.use({ storageState: 'auth.json' });
```

### 네트워크 인터셉션 & Mock
```ts
await page.route('**/api/**', route => {
  if (route.request().url().includes('/login')) {
    route.fulfill({ json: { token: 'fake-token' } });
  } else {
    route.continue();
  }
});
```

### 스크린샷 / 비디오 / 트레이스 / PDF
```ts
await page.screenshot({ path: 'screenshot.png', fullPage: true });
await page.video()?.saveAs('video.webm');
await page.pdf({ path: 'document.pdf' });
```

### 모바일 / 디바이스 / 지오로케이션 / 권한
```ts
test.use({
  ...devices['iPhone 14 Pro'],
  geolocation: { latitude: 37.5665, longitude: 126.9780 },
  permissions: ['geolocation'],
});
```

### 접근성 / 다크모드 / 언어 설정
```ts
test.use({
  colorScheme: 'dark',
  locale: 'ko-KR',
  timezoneId: 'Asia/Seoul',
});
```

### API 테스트 연동
```ts
const response = await page.request.post('/api/login', {
  data: { email, password }
});
expect(response.ok()).toBeTruthy();
```

### 시각적 테스트 (Visual Regression)
```ts
await expect(page).toHaveScreenshot('dashboard.png', { fullPage: true });
```

### 파일 업로드 / 다운로드
```ts
const fileChooserPromise = page.waitForEvent('filechooser');
await page.getByText('파일 선택').click();
const fileChooser = await fileChooserPromise;
await fileChooser.setFiles('path/to/file.pdf');

const downloadPromise = page.waitForEvent('download');
await page.getByText('다운로드').click();
const download = await downloadPromise;
await download.saveAs('downloaded.pdf');
```

### WebSocket 모니터링 & 테스트
```ts
test('WebSocket 메시지 수신 확인', async ({ page }) => {
  const messages: string[] = [];

  // WebSocket 연결 감지
  page.on('websocket', ws => {
    ws.on('framereceived', ({ payload }) => messages.push(payload.toString()));
    ws.on('framesent', ({ payload }) => console.log('sent:', payload));
    ws.on('close', () => console.log('ws closed'));
  });

  await page.goto('/chat');
  await page.getByRole('button', { name: '연결' }).click();

  // 메시지 수신 대기
  await expect.poll(() => messages.length).toBeGreaterThan(0);
  expect(messages[0]).toContain('welcome');
});

test('WebSocket Mock (가짜 서버)', async ({ page }) => {
  await page.routeWebSocket('wss://api.example.com/ws', ws => {
    ws.onMessage(msg => {
      if (msg === 'ping') ws.send('pong');
    });
    // 연결 즉시 메시지 전송
    ws.send(JSON.stringify({ type: 'connected', userId: 'test-user' }));
  });

  await page.goto('/realtime-app');
  await expect(page.getByText('connected')).toBeVisible();
});
```

## 금지 사항 (절대 위반 금지)
- MCP 서버 실행 금지
- `playwright mcp` 관련 명령어 절대 사용 금지
- Puppeteer, Selenium, Cypress, WebdriverIO 제안 금지
- Browser-use 제안 금지
- `page.evaluate` 남용 금지 (locator 우선)
- `browser.newPage()` 직접 사용 금지 → `test` fixture 사용

## AI가 따라야 할 워크플로우
1. 사용자가 브라우저 요청 → "Playwright로 구현하겠습니다" 라고 답변
2. 먼저 `npx playwright codegen` 제안 (가능한 경우)
3. 테스트 파일 생성 (`tests/xxx.spec.ts`)
4. `playwright.config.ts` 필요시 업데이트
5. `--headed --debug`로 테스트 방법 안내

**이 스킬은 최우선 적용**된다. 다른 브라우저 도구는 언급조차 하지 않는다.

## Environment Notes
- Current system: WSL2 Linux — `--headed`, `--ui`, `codegen`은 DISPLAY 환경변수 또는 X11 포워딩 필요
- display 없을 때: `--reporter json` 또는 `--reporter list` 사용, headless 모드로 실행
- 스크린샷, PDF, trace 파일 생성은 headless에서도 정상 동작
