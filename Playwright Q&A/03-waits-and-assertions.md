# 3. Waits, Assertions, and Synchronization

### Q47. What is auto-waiting in Playwright?
**Answer:** Before an action, Playwright waits for the locator to resolve and for the target to satisfy the action's required actionability conditions. Locator assertions also retry until their condition passes or times out. This removes many manual waits, but it does not wait for every business process or server-side condition automatically.

### Q48. Which actionability checks does Playwright perform before an action such as `click()`?
**Answer:** For a click, Playwright checks that the locator resolves to one element and that it is visible, stable, enabled, and receives pointer events. Other actions have their own relevant checks. If an action times out, inspect which condition is failing rather than immediately forcing the click.

### Q49. What is the difference between auto-waiting and an explicit wait?
**Answer:** Auto-waiting is built into locator actions and web-first assertions for their relevant conditions. An explicit wait names an additional event or state, such as a particular response, URL, or load state. Use explicit waits to synchronize with a meaningful application event, not to duplicate locator waiting.

### Q50. What is `waitForTimeout()`, and why should it generally be avoided?
**Answer:** `waitForTimeout(ms)` pauses for a fixed duration regardless of whether the application is ready. It slows fast runs and still fails when a slow run exceeds the delay. Prefer waiting for the actual UI state, URL, response, or other observable condition; keep fixed sleeps only for rare, justified diagnostics.

### Q51. What is the difference between `waitFor()`, `waitForSelector()` and `waitForLoadState()`?
**Answer:** Locator `waitFor()` waits for that locator to reach a state such as visible, hidden, attached, or detached. `page.waitForSelector()` is the older page-level selector API and is generally less expressive than locator-based code. `waitForLoadState()` waits for a document lifecycle state, not for a specific application element.

### Q52. What are the available load states in Playwright?
**Answer:** The main states are `commit` (response received and document started loading), `domcontentloaded`, `load`, and `networkidle`. `networkidle` means no network connections for a short interval, but it can be unsuitable for apps with polling, analytics, or streaming. Prefer a state tied to the user-visible requirement.

### Q53. When would you use `waitForLoadState('networkidle')`, and what are its limitations?
**Answer:** I use it sparingly for pages where network quiescence is meaningful and the app does not maintain background requests. It is not a universal signal that rendering or business logic is complete, and polling or long-lived connections can prevent it from occurring. Waiting for the specific UI state or API response is usually more robust.

### Q54. What is a web-first assertion?
**Answer:** A web-first assertion acts on a locator and retries its condition until it passes or the configured assertion timeout expires, for example `await expect(page.getByRole('heading')).toHaveText('Orders')`. It synchronizes with eventual UI updates and produces useful failure diagnostics.

### Q55. What is the difference between `expect(locator).toBeVisible()` and a normal boolean check?
**Answer:** `toBeVisible()` retries and fails with an assertion error if visibility is not reached in time. A normal check such as `if (await locator.isVisible())` samples the current state once and can race with rendering. Use an assertion when visibility is part of the expected outcome.

### Q56. What is the difference between hard assertions and soft assertions?
**Answer:** A hard assertion fails immediately and stops the current test at that point. A soft assertion records a failure but lets the test continue, and the test still fails when the soft assertion errors are reported. Use soft assertions for independent checks where collecting multiple failures is useful, not for dependent steps.

### Q57. How do you configure assertion timeouts?
**Answer:** Set a project-wide default with `expect: { timeout: ... }` in `playwright.config.ts`, or pass a per-expect timeout: `await expect(locator).toBeVisible({ timeout: 10_000 })`. Keep it targeted: increasing timeouts globally can hide slow behavior and make feedback unnecessarily slow.

### Q58. How do you wait for a URL to change?
**Answer:** Use `await expect(page).toHaveURL(/\/orders/)` or `await page.waitForURL('**/orders')`. Prefer the assertion when verifying the destination because it retries and reports a clear expectation failure. Register a URL wait before the action if the action and navigation could otherwise race.

### Q59. How do you wait for a response from a specific network request?
**Answer:** Register `waitForResponse()` before triggering the action and match the request URL, method, and possibly status:
```ts
const responsePromise = page.waitForResponse(r =>
  r.url().includes('/api/orders') && r.request().method() === 'POST'
);
await page.getByRole('button', { name: 'Submit' }).click();
const response = await responsePromise;
expect(response.ok()).toBeTruthy();
```

### Q60. How do you handle an element that becomes visible after an animation?
**Answer:** A normal locator action waits for visibility and stability, so I first use the natural action and a web-first assertion. If the animation is not part of the behavior under test, a controlled test environment can disable animations. Avoid `force: true` unless the test intentionally needs to bypass normal user actionability.

### Q61. How would you investigate a test that intermittently fails due to timing?
**Answer:** Identify the failing step and failure type, inspect trace/screenshots/video and CI logs, and determine whether the race is in the UI, data, network, or test. Replace sleeps with a specific observable condition, check locator uniqueness and app readiness, and reproduce under realistic parallel/CI conditions. Track recurrence; don't treat retries as the fix.
