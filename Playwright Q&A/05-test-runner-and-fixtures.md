# 5. Playwright Test Runner, Fixtures, and Configuration

### Q77. What is a fixture in Playwright Test?
**Answer:** A fixture is a managed dependency supplied to a test or hook. Playwright Test sets it up when requested and tears it down at the right scope. Built-ins such as `page` provide ready-to-use resources; custom fixtures can compose application-specific setup such as page objects or seeded data.

### Q78. What are the built-in fixtures such as `page`, `context`, `browser` and `request`?
**Answer:** `page` is a tab for the test, `context` is its isolated browser session, and `browser` is the worker's browser process. `request` is an `APIRequestContext` for API calls, with configuration and lifecycle managed by the runner. Prefer fixtures over manually launching and closing browsers in each test.

### Q79. What is the difference between `test.beforeEach()` and `test.beforeAll()`?
**Answer:** `beforeEach` runs before every test and is appropriate for test-specific setup. `beforeAll` runs once per worker for the describe scope and is appropriate only for setup safely shared in that worker. It does not imply a single global execution across all parallel workers.

### Q80. What is the difference between `test.afterEach()` and `test.afterAll()`?
**Answer:** `afterEach` runs after each test and is suitable for per-test cleanup or diagnostics. `afterAll` runs once per worker after the scope's tests and can release worker-scoped resources. Use fixtures with teardown when resource ownership should be explicit and reliable.

### Q81. What is the scope of a test-scoped fixture versus a worker-scoped fixture?
**Answer:** A test-scoped fixture is created and disposed for each test, supporting isolation. A worker-scoped fixture is shared by tests executed in one worker process, so it can reduce expensive setup but must be safe to reuse and must not contain mutable per-test state. Different workers have separate instances.

### Q82. How do you create a custom fixture?
**Answer:** Extend the base test with `test.extend()`, define the fixture value and setup/teardown around `await use(value)`, then export the extended test for specs to import. Type the fixture in the extension so consumers receive compile-time-safe dependencies.

### Q83. How do you extend the base test using `test.extend()`?
**Answer:** Define a fixture interface and extend Playwright's `test`:
```ts
type Fixtures = { greeting: string };
export const test = base.extend<Fixtures>({
  greeting: async ({}, use) => { await use('hello'); }
});
export { expect } from '@playwright/test';
```
Real fixtures often construct a page object from the built-in `page` and call `use()` with it.

### Q84. How do you pass data into a fixture?
**Answer:** Use fixture options configured in `playwright.config.ts` or a typed option fixture, which can be overridden per project or test. For a test-specific input, a helper or direct test data is often simpler than making the fixture dynamic. Keep fixture dependencies explicit and avoid hidden global mutable configuration.

### Q85. What is the difference between a fixture and a utility/helper function?
**Answer:** A fixture participates in the runner's dependency graph and lifecycle, so it can set up and clean up resources at test or worker scope. A helper is an ordinary function called explicitly by test code. Use fixtures for managed dependencies and helpers for stateless reusable operations.

### Q86. What is `playwright.config.ts` used for?
**Answer:** It centralizes test discovery, projects, browser/device settings, base URL, timeouts, retries, worker limits, reporters, output directories, global setup, and artifact policies. Keep environment-specific values injectable rather than committing secrets or hardcoding deployment-specific credentials.

### Q87. How do you configure `baseURL`, timeout, retries and workers?
**Answer:** Configure options in `defineConfig()`:
```ts
export default defineConfig({
  use: { baseURL: process.env.BASE_URL },
  timeout: 30_000,
  expect: { timeout: 5_000 },
  retries: process.env.CI ? 1 : 0,
  workers: process.env.CI ? 2 : undefined
});
```
Tune limits from observed runtime and CI capacity.

### Q88. How do you configure screenshots, videos and traces?
**Answer:** Set `use: { screenshot: 'only-on-failure', video: 'retain-on-failure', trace: 'on-first-retry' }` (or the team's chosen policy). Prefer retaining diagnostic artifacts for failures/retries rather than every passing test, and ensure the CI pipeline uploads the test output directory.

### Q89. What is the difference between test timeout and expect timeout?
**Answer:** The test timeout limits the entire test, including fixture setup and test body. The expect timeout limits an individual retrying assertion. An assertion timeout must fit within the remaining test budget; raising the test timeout does not automatically make a specific assertion wait longer.

### Q90. How do you configure projects for Chromium, Firefox and WebKit?
**Answer:** Define named projects in `projects` with `use: { ...devices['Desktop Chrome'] }` or an explicit `browserName`. Use distinct projects for browser engines and any materially different configuration, then run all or select with `--project`. Avoid duplicating project settings unnecessarily.

### Q91. How do you run tests on different devices or browser projects?
**Answer:** Add projects using Playwright's device descriptors, such as a mobile browser profile, or define the relevant viewport, user agent, and touch settings. Run with `npx playwright test --project="project-name"`. Device descriptors emulate browser settings; they do not replace testing on physical devices when hardware behavior matters.

### Q92. What are annotations such as `skip()`, `fixme()`, `fail()` and `slow()`?
**Answer:** `skip()` excludes a test, optionally conditionally; `fixme()` marks a known issue so it is not run as a normal passing test; `fail()` declares that a test is expected to fail, making unexpected success visible; `slow()` triples the test timeout. Use each transparently with an owner/reason and remove temporary annotations promptly.

### Q93. What are tags, and how do you run tests by tag?
**Answer:** Tags are labels such as `@smoke` attached to tests or describe groups. Playwright Test can filter with `--grep` and exclude with `--grep-invert`, for example `npx playwright test --grep @smoke`. Use a consistent tagging scheme to express suite selection, not as a substitute for meaningful test organization.

### Q94. How do you group tests using `test.describe()`?
**Answer:** Wrap related tests in `test.describe('Orders', () => { ... })`. A describe block can define scoped hooks, annotations, or execution mode. Keep groups cohesive and avoid large nested suites that make setup dependencies or test ownership difficult to understand.

### Q95. What is the difference between serial and parallel execution?
**Answer:** Parallel tests can run independently across workers and finish faster, but require isolated data and state. Serial mode runs tests in a group sequentially and can be useful for a truly dependent workflow, but increases coupling and failure blast radius. Prefer independent tests rather than making a suite serial by default.

### Q96. How do you control the number of workers?
**Answer:** Set `workers` in configuration or use `--workers=N` on the CLI. Choose a value based on CI CPU/memory, environment capacity, and test-data isolation; more workers can cause contention and make a suite slower or less stable.

### Q97. How do you run a single test, a file, a folder or a grep-matched test?
**Answer:** Run a file or directory as a positional argument, use `-g`/`--grep` for a title pattern, and append `--project` to target a project. For a single test, use its file and a sufficiently specific grep expression. Standardize common commands as package scripts for the team.

### Q98. How do you rerun only failed tests?
**Answer:** Use `npx playwright test --last-failed` to rerun tests recorded as failed in the prior run's state, or use CI's retry workflow for a new run. The available last-failed data depends on the local test runner output. Reruns are diagnostic, not proof that the original failure was harmless.

### Q99. How do retries work, and why should retries not hide flaky tests?
**Answer:** A retry reruns a failed test up to the configured count, generally in a worker retry flow with a fresh test fixture lifecycle. Retries can provide diagnostic evidence and mitigate transient infrastructure noise, but a test that passes only on retry is still flaky. Report and track flaky results and fix the root cause.

### Q100. How do you configure global setup and global teardown?
**Answer:** Point `globalSetup` and optionally `globalTeardown` in the configuration to modules that perform suite-wide work such as acquiring a test environment or generating authentication state. Keep setup idempotent and cleanup reliable. Prefer fixtures for resources whose scope is a test or worker.

### Q101. How do you use environment variables for different environments?
**Answer:** Read environment variables through `process.env`, validate required settings at startup, and provide non-secret defaults only where safe. CI should inject secrets from its secret store. Keep URLs, credentials, and feature flags out of committed test code, and clearly separate environment configuration from test behavior.
