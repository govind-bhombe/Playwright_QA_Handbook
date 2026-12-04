# 11. Real-World Scenarios and Senior SDET Questions

### Q212. A test passes locally but fails in CI. How would you investigate it step by step?
**Answer:** I first classify the failure: assertion, timeout, browser launch, environment, or test data. Then I inspect the CI trace, screenshot, logs, and failed request; compare runtime/browser versions, viewport, locale, configuration, secrets, and service health; and reproduce in a CI-like environment. I fix the evidenced cause and verify the test under CI-level parallelism.

### Q213. A locator matches two buttons. How would you fix it without blindly using `nth()`?
**Answer:** I inspect both matches and the UI intent, then scope the locator to a semantic container such as a dialog, form, or row and use an accessible name or distinguishing property. I assert uniqueness. If the UI itself lacks distinguishable accessible names, I raise that as a product accessibility/testability issue.

### Q214. A test suite has become slow. What would you measure and optimize first?
**Answer:** I measure per-test duration, setup/teardown, retries, browser startup, and CI queue/runtime, then identify the largest contributors. I remove fixed waits, reduce redundant end-to-end coverage, seed data efficiently, and parallelize only independent tests within resource limits. I track duration and flakiness together so speed does not trade away reliability.

### Q215. Your tests fail only when workers are greater than one. What could be the causes?
**Answer:** Common causes are shared mutable accounts/data, non-unique records, global files, rate limits, test-order assumptions, worker-resource contention, or unsafe worker-scoped fixtures. I reproduce with a small worker count, inspect collisions and backend state, then make data unique or isolate resources rather than serializing the entire suite.

### Q216. Two parallel tests update the same user record. How would you prevent test-data conflicts?
**Answer:** Prefer creating a separate user/record per test with unique identifiers and cleaning it up afterward. If the application has a constrained shared account, coordinate access through an explicit lock or assign isolated accounts per worker. Avoid order dependence and verify cleanup is safe when a test fails.

### Q217. Your application has a shared admin account. How would you design safe parallel execution?
**Answer:** Avoid concurrent mutation of that account. Use separate admin accounts or role-specific test identities if possible; otherwise, make admin tests read-only or run the small set of mutating scenarios with explicit serialization/locking. Keep ordinary tests on isolated users and use API setup where authorized.

### Q218. How would you decide which tests should run in parallel and which should run serially?
**Answer:** Parallelize tests that own independent browser and backend state and whose external dependencies tolerate the load. Serialize only genuinely shared or ordered workflows that cannot yet be isolated, document the reason, and treat serialization as a constraint to remove where practical. Do not rely on execution order for correctness.

### Q219. A test is flaky because a loading spinner appears for an unpredictable duration. How would you handle it?
**Answer:** Wait for the user-relevant state, such as the results becoming visible or the spinner becoming hidden, with a web-first assertion. If the spinner can reappear, assert the stable completion state rather than a brief transition. Investigate slow API/backend behavior separately; increasing a generic sleep is not a robust fix.

### Q220. An application uses dynamic tables with repeated action buttons. How would you automate them reliably?
**Answer:** Locate the row by a unique business key or cell value, assert the row is unique, then locate the named action within that row. For example, filter `getByRole('row')` by its record text and click that row's `Edit` button. Avoid a page-wide `nth()` index that depends on sort order.

### Q221. How would you automate a workflow that spans multiple users, browser contexts and tabs?
**Answer:** Create a separate `BrowserContext` per user to isolate authentication and storage. Keep page references for each tab and coordinate through observable application states or API events, not arbitrary delays. Make shared business data explicit and clean it up. Use a single test only when the multi-user collaboration is the behavior being tested.

### Q222. How would you test a UI when the backend API is unstable?
**Answer:** Separate concerns: use controlled route mocks to test UI loading, empty, error, and recovery states deterministically; use API/contract tests to validate backend behavior; and keep a limited set of end-to-end tests against the real service. Capture request/response evidence and classify infrastructure failures instead of silently retrying them.

### Q223. How would you validate a large data table efficiently?
**Answer:** Decide which contract matters: row count, sorting, filtering, pagination, or selected records. Assert targeted rows/cells and aggregates instead of retrieving and comparing every DOM node for every test. Use API or database checks for data integrity when authorized, and reserve UI assertions for visible behavior and representative records.

### Q224. How would you handle test data creation and cleanup?
**Answer:** Create data with deterministic APIs or factories, attach a unique test/run identifier, and return created IDs to the test. Clean up in fixture teardown or a reliable scheduled cleanup process, and make cleanup idempotent. Ensure cleanup does not delete data owned by another run and retain enough context to debug failures.

### Q225. How would you decide what should be automated and what should remain manual?
**Answer:** Automate stable, repeatable, high-value checks with clear expected outcomes, especially regression, critical paths, and data-heavy combinations. Keep exploratory, usability, rapidly changing, or difficult-to-observe behavior in human-led testing until its value and observability improve. Compare automation maintenance cost with risk reduction and feedback speed.

### Q226. How would you design smoke, sanity and regression suites?
**Answer:** A smoke suite is a small, fast check that the build and critical paths are basically healthy. A sanity suite validates a focused change or area. Regression covers broader supported behavior and combinations. Define ownership and run triggers, keep suites risk-based, and avoid using labels inconsistently across teams.

### Q227. How would you introduce automation into a project that has no framework?
**Answer:** Align on critical risks, supported browsers, environments, and CI first. Build a minimal Playwright Test setup with a stable representative flow, environment configuration, isolated data, clear assertions, and failure artifacts. Demonstrate value, document conventions, and expand incrementally based on defects and maintenance feedback.

### Q228. How would you measure automation effectiveness beyond the number of automated test cases?
**Answer:** Measure defect detection and escape trends, feedback time, flakiness, actionable failure rate, maintenance effort, critical-path coverage, and time to diagnose. Track runtime and infrastructure cost as well. Automation is effective when it reduces product risk and accelerates decisions, not simply when the test count grows.

### Q229. How would you handle flaky tests without simply increasing retries?
**Answer:** Quantify the flake and preserve trace/artifact evidence, then identify whether the cause is timing, data collision, environment, network, or product instability. Fix the specific cause, make setup isolated and waits state-based, and quarantine only when needed with an owner and expiry. Retries can expose flakes but do not resolve them.

### Q230. How would you mentor a team of QA engineers on framework standards and code reviews?
**Answer:** Agree on a small set of practical standards: semantic locators, isolated data, meaningful assertions, fixture ownership, and diagnostic artifacts. Provide examples, pairing, and constructive reviews focused on risk and maintainability. Measure recurring review feedback and update templates/training rather than relying on undocumented personal preferences.

### Q231. How would you explain a major automation challenge, your solution and the measurable outcome?
**Answer:** Use a concise STAR-style story: explain the business/testing impact, quantify the baseline, describe your diagnosis and the change you personally led, and give measurable outcomes such as reduced feedback time or flake rate. Be specific about trade-offs, collaboration, and how you verified the improvement; do not claim metrics you cannot substantiate.
