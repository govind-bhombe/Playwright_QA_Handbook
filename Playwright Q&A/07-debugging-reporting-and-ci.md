# 7. Debugging, Reporting, and CI/CD

### Q117. How do you debug a failing Playwright test locally?
**Answer:** Reproduce the failure with the same project and test data, inspect the error and trace, and use headed mode or the Inspector to examine the exact state. Check locator matches, network responses, console errors, and timing. Fix the underlying selector, synchronization, data, or environment issue rather than adding a sleep.

### Q118. What is the Playwright Inspector, and how do you open it?
**Answer:** The Inspector is an interactive debugging tool that shows the page, test source, and locator actions. Run with `npx playwright test --debug` or set `PWDEBUG=1` in the environment. It is useful for stepping through actions and inspecting locators, but it does not replace assertions or CI diagnostics.

### Q119. What is Playwright Codegen, and what are its limitations?
**Answer:** Codegen records browser interactions and proposes locators and test code; run it with `npx playwright codegen <url>`. It accelerates exploration but does not design good assertions, test data, isolation, or maintainable page objects. Generated code is a starting point and should be reviewed and refactored.

### Q120. What is Trace Viewer, and what information does it provide?
**Answer:** Trace Viewer is a tool for inspecting a recorded test execution. It can show action timelines, snapshots of the DOM, source, network activity, console output, and attachments. It is particularly valuable for CI-only failures because it provides evidence around the exact failing action.

### Q121. How do you generate and open the HTML report?
**Answer:** Configure the `html` reporter or run `npx playwright test --reporter=html`, then open the generated report with `npx playwright show-report [path]`. In CI, publish the report directory as an artifact so it can be inspected after the job ends.

### Q122. How do you integrate Allure reporting with Playwright?
**Answer:** Install and configure the maintained `allure-playwright` reporter in `playwright.config.ts`, write results to a results directory, and use the Allure CLI to generate and open a report. Publish the result/report artifacts in CI. Keep setup consistent with the Allure version and avoid storing secrets in attachments.

### Q123. How do you attach screenshots, videos and logs to a test report?
**Answer:** Configure Playwright's screenshot, video, and trace policies so the runner attaches artifacts to test results. For custom diagnostics, use `testInfo.attach()` with a name, path or body, and content type. Restrict sensitive data and avoid attaching huge logs to every passing test.

### Q124. What is the difference between trace modes `off`, `on`, `retain-on-failure` and `on-first-retry`?
**Answer:** `off` records no trace; `on` records for every test; `retain-on-failure` records then discards traces for passes; `on-first-retry` records on the first retry. The latter two balance failure diagnostics with storage and runtime overhead. Choose according to CI cost and how often the suite is debugged.

### Q125. How do you troubleshoot a test that passes locally but fails in CI?
**Answer:** Compare browser/runtime versions, OS dependencies, viewport, locale/timezone, environment variables, network access, and test data. Inspect CI traces, screenshots, logs, and failed requests. Reproduce in a clean container or CI-like environment, then fix the environmental assumption or test race. Do not mask it with broad retries.

### Q126. How do you run Playwright tests in Jenkins?
**Answer:** Use a pipeline stage to check out the repository, install the pinned Node version, run `npm ci`, install Playwright browsers and OS dependencies, then run the test script. Archive reports and failure artifacts even when tests fail, and configure credentials/environment securely. Parallelize with Jenkins stages or Playwright sharding where infrastructure supports it.

### Q127. How do you configure Playwright in GitHub Actions or Bitbucket Pipelines?
**Answer:** Pin the Node version, install dependencies with the lockfile (`npm ci`), install the required Playwright browsers, run the suite, and upload the HTML report and test artifacts with an always-run artifact step. Set concurrency/resources and secrets explicitly. Use official Playwright container images only when their version matches the installed Playwright package.

### Q128. What should a CI pipeline do before and after running tests?
**Answer:** Before tests: check out code, select a supported runtime, install locked dependencies and browser binaries, validate required config/secrets, and prepare isolated test data/environment. After: preserve exit status, publish reports and failure traces, clean ephemeral resources, and report actionable failures to the team.

### Q129. How do you publish test reports and retain artifacts in CI?
**Answer:** Direct reports and artifacts into a known output directory, configure the CI artifact action to upload it even after a failure, and set a retention policy consistent with debugging and security needs. Avoid publishing secrets, auth-state files, or unredacted personal data in artifacts.

### Q130. What is test sharding, and how is it different from workers?
**Answer:** Workers are parallel processes within one Playwright invocation. Sharding divides the suite into separate subsets, often run by multiple CI jobs; each shard may itself use workers. Sharding scales across agents, while workers parallelize on one agent. Both need isolated test data and sufficient environment capacity.

### Q131. How would you reduce the execution time of a large regression suite?
**Answer:** Measure duration by test/project and identify bottlenecks before changing architecture. Remove unnecessary fixed waits, reuse safe setup, seed data efficiently, parallelize independent tests, shard across CI agents, and reduce redundant scenarios. Preserve a balanced mix of fast component/API checks and a smaller number of true end-to-end flows.
