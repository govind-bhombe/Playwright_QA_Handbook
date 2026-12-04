# 1. Playwright Fundamentals and Architecture

### Q1. What is Playwright, and what problems does it solve in test automation?
**Answer:** Playwright is an open-source browser automation framework for end-to-end testing and browser control. It drives Chromium, Firefox, and WebKit through a consistent API, with auto-waiting, isolated browser contexts, network controls, and trace tooling. Those features reduce timing-related flakiness and make cross-browser UI workflows practical.

### Q2. Which browsers does Playwright support?
**Answer:** Playwright supports Chromium, Firefox, and WebKit. Its bundled browser builds are the most predictable choice because they are tested against the Playwright version in use. Chromium projects can also target branded Chrome or Edge channels when validating those distributions is important.

### Q3. Which programming languages can be used with Playwright?
**Answer:** Official Playwright libraries are available for JavaScript/TypeScript, Python, Java, and .NET. Playwright Test, the integrated test runner with fixtures, projects, retries, and reporting, is the JavaScript/TypeScript runner; other languages use their ecosystem's test runners.

### Q4. What is the difference between Playwright and Playwright Test?
**Answer:** Playwright is the browser automation library: it provides APIs for browsers, contexts, pages, locators, and network operations. Playwright Test is the JavaScript/TypeScript test runner built around that library; it adds `test` and `expect`, fixtures, configuration, parallel workers, projects, retries, and reporters.

### Q5. Explain the main components of Playwright: Browser, BrowserContext, Page, Locator and Frame.
**Answer:** A `Browser` is a launched browser process. A `BrowserContext` is an isolated browser session with its own cookies and storage. A `Page` represents a tab or popup in a context. A `Locator` describes how to find an element and resolves it when used. A `Frame` is a browsing context embedded in a page; `frameLocator()` provides scoped locators for it.

### Q6. Explain the difference between Browser, BrowserContext and Page.
**Answer:** The browser is the process, the context is an isolated session inside that process, and the page is a tab inside a context. A single browser can host multiple contexts, and each context can host multiple pages. Creating contexts is cheaper than starting separate browser processes and gives test-level state isolation.

### Q7. What is a BrowserContext, and why is it important?
**Answer:** A `BrowserContext` is an incognito-like, isolated session with independent cookies, local storage, permissions, and pages. Playwright Test normally creates a fresh context per test, preventing one test's login or browser state from leaking into another. Separate contexts also model different users.

### Q8. How does Playwright provide test isolation?
**Answer:** The built-in `page` fixture is backed by a fresh `BrowserContext` for each test, so cookies and storage are isolated by default. Tests still need unique or reset server-side data: browser isolation does not isolate a shared database, account, queue, or external service.

### Q9. What is the difference between a headed and a headless browser?
**Answer:** Headed mode displays a browser window and is useful for observing or debugging a test. Headless mode runs without a visible window, usually making CI execution easier and more resource-efficient. Both should exercise the same browser engine, but CI differences such as fonts, display size, and dependencies can still affect results.

### Q10. How is Playwright different from Selenium WebDriver?
**Answer:** Both automate browsers, but Playwright provides integrated auto-waiting, browser contexts, network interception, tracing, and a first-party test runner. Selenium's WebDriver ecosystem supports a broad range of browsers, grids, and language bindings. I choose based on the team's ecosystem and browser/grid needs, not on a claim that one is universally better.

### Q11. What are the key advantages and limitations of Playwright?
**Answer:** Strengths include reliable locator-based auto-waiting, fast isolated contexts, cross-browser support, API/network tools, and strong debugging traces. Trade-offs include requiring compatible browser binaries and CI dependencies, a smaller legacy ecosystem than Selenium in some organizations, and the need to keep browser versions aligned. It does not replace good test data or application observability.

### Q12. What is the role of the Playwright driver?
**Answer:** The driver is the communication layer used by the language client to control browser processes and receive events. It handles protocol-level commands and browser lifecycle coordination. In normal test code, I use the Playwright APIs rather than interacting with the driver directly.

### Q13. What is the difference between `page.goto()` and `page.reload()`?
**Answer:** `page.goto(url)` navigates to a specified URL. `page.reload()` reloads the current URL. Both return a response for a document navigation when one is available; client-side navigation or certain schemes may not produce one. Await the operation and assert the resulting URL or page state rather than assuming a response always exists.

### Q14. What is the difference between `page.close()`, `context.close()` and `browser.close()`?
**Answer:** `page.close()` closes one tab, `context.close()` closes every page and releases the session's resources, and `browser.close()` closes the browser process and all its contexts. Test fixtures normally handle cleanup automatically; in manually managed automation, close at the same scope where the resource was created.

### Q15. What is the difference between a new page and a new browser context?
**Answer:** `context.newPage()` creates another tab sharing the same cookies and storage. `browser.newContext()` creates a separate session with independent browser state, then `context.newPage()` adds a tab to it. Use a new page for another tab in one user session and a new context for another user or isolated session.

### Q16. How do you launch Chromium, Firefox or WebKit?
**Answer:** With the library API, import `chromium`, `firefox`, or `webkit` from `playwright`, then call `launch()` and `newPage()` (or create a context first). In Playwright Test, configure projects with `use: { browserName: 'chromium' }`, `'firefox'`, or `'webkit'` and let the runner manage lifecycle.

### Q17. What is the purpose of the Playwright Test runner?
**Answer:** It executes tests and manages fixtures, workers, retries, projects, timeouts, annotations, reporters, and artifacts. Using the runner avoids hand-written browser lifecycle and parallelization code and gives consistent setup and cleanup.

### Q18. What is the difference between a test runner and an automation library?
**Answer:** An automation library exposes browser-control APIs. A test runner discovers and executes test cases and supplies assertions, lifecycle hooks, fixtures, reporting, and execution policies. Playwright Test combines the runner role with Playwright's browser library, while the library can also be used from another runner.

### Q19. How do you install Playwright in a TypeScript project?
**Answer:** For the recommended runner, use `npm init playwright@latest` and choose TypeScript, or install `@playwright/test` and run `npx playwright install`. In CI, install only required browser binaries and operating-system dependencies as appropriate. Commit the lockfile so package versions remain reproducible.

### Q20. What is the purpose of `package.json` and `package-lock.json`?
**Answer:** `package.json` declares project metadata, scripts, and dependency ranges. `package-lock.json` records the resolved dependency tree and integrity data so `npm ci` can reproduce installs in CI. I commit both for an npm application or test project and avoid hand-editing the lockfile.

### Q21. What is the difference between npm, npx and npm scripts?
**Answer:** `npm` manages packages and runs project scripts. `npx` executes a package binary, usually from the local project dependencies, without requiring a global install. An npm script such as `npm test` provides a stable, documented project command and should be preferred for common team workflows.
