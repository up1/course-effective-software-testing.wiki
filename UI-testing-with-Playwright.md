# UI testing with Playwright
* https://playwright.dev/

## 1. Create project
```
npm init playwright@latest 
```

## 2. Run test
```
npx playwright test
```

## 3. Run test in UI mode
```
npx playwright test --ui
```

## 4. Intercept network

File=demo5.spec.ts
```
import { test, expect } from '@playwright/test';

test('Mock API response', async ({ page }) => {
  // Intercept network requests
  await page.route('https://demo-backend-nodejs.vercel.app/**', route => {
    // Respond with a mock response
    route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify({ message: 'ABC' })
    });
  });

  await page.goto('https://demo-frontend-reactjs.vercel.app/');
  await page.waitForSelector('[data-testid="hello_text"]');
  const hello_text = await page.getByTestId('hello_text').textContent();
  expect(hello_text).toBe('ABC');
});
```