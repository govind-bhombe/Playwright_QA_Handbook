# 10. Page Object Model and Framework Architecture

### Q187. What is Page Object Model (POM), and why is it used?
**Answer:** POM represents a page or component as an object that owns its locators and exposes meaningful operations. It centralizes UI interaction details so tests describe workflows rather than repeat selectors. Use it to improve maintainability, not as a requirement to wrap every locator in a class.

### Q188. What problems does POM solve in a test automation framework?
**Answer:** POM reduces duplicated selectors and interaction sequences, gives UI behavior a clear place to change, and can make test intent more readable. It does not automatically solve flaky tests, poor assertions, or test-data coupling; those still require thoughtful synchronization, isolation, and design.

### Q189. How would you explain your Playwright framework architecture?
**Answer:** I would describe the test runner/configuration and project matrix, fixtures and lifecycle, page/component objects, API/data utilities, environment configuration, and reporting/CI. I would explain how state and data are isolated, how a representative test flows through these layers, and which trade-offs the design addresses.

### Q190. What folders would you create in a maintainable Playwright POM framework?
**Answer:** A pragmatic layout might have `tests/`, `pages/`, `components/`, `fixtures/`, `utils/` or `helpers/`, `test-data/`, and configuration at the root. Add folders only when they clarify ownership or boundaries; avoid mirroring every abstraction in a separate directory.

### Q191. What should a page class contain?
**Answer:** A page class should hold a `Page` reference, locators for that page, and cohesive methods that represent user operations or meaningful state. Keep methods focused and asynchronous where they interact with the browser. Do not mix environment setup, unrelated API clients, and broad test assertions into the page object.

### Q192. What should a test spec contain when using POM?
**Answer:** A spec should express the scenario, prepare or receive its data, call user-level page/component methods, and assert the behavior or outcome. Keep assertions close to the test's requirements so failures communicate intent. Avoid turning specs into thin scripts with all logic hidden in generic framework layers.

### Q193. How do you define and initialize locators inside a page class?
**Answer:** Store locators as readonly properties derived from the injected page, for example:
```ts
class LoginPage {
  readonly email: Locator;
  readonly submit: Locator;
  constructor(private readonly page: Page) {
    this.email = page.getByLabel('Email');
    this.submit = page.getByRole('button', { name: 'Sign in' });
  }
}
```
Locators are lazy, so defining them does not require the page to be loaded yet.

### Q194. Why do we pass `Page` into a page-object constructor?
**Answer:** Dependency injection gives the page object the exact test-owned tab to operate on, rather than launching a hidden browser or using global state. It preserves Playwright Test's isolation and lifecycle and makes the object usable with different contexts/pages.

### Q195. What is the purpose of `this.page` in a page class?
**Answer:** `this.page` retains the injected Playwright `Page` so methods can navigate, access page-level APIs, or create locators. Use it only where page-level operations are needed; a component object may instead retain a scoped `Locator` or `FrameLocator`.

### Q196. Should page objects contain assertions, or should assertions stay in tests?
**Answer:** Most requirement assertions belong in tests so the test clearly states expected behavior. Page objects can provide state queries or a small number of invariant checks when that improves reuse, but hiding scenario-specific expectations in page methods makes tests harder to understand and failures harder to diagnose.

### Q197. How do you design reusable page methods?
**Answer:** Model cohesive user actions with clear inputs and outcomes, such as `loginAs(user)` or `searchFor(term)`, and keep locators private or readonly as appropriate. Return useful objects/values when needed and avoid methods with many unrelated flags. Reuse should reflect stable behavior, not speculative generality.

### Q198. How do you handle common components such as headers, menus and sidebars?
**Answer:** Create component objects for UI regions reused across pages, scoped to a page or root locator. A page object composes the components it uses. This keeps shared UI behavior in one place without forcing unrelated pages into a large inheritance hierarchy.

### Q199. When would you create a `BasePage`, and what are its risks?
**Answer:** A `BasePage` can make sense for a small, genuinely universal set of page operations such as navigation or common shell behavior. Risks include an oversized class, vague methods, inheritance coupling, and duplicated wrappers around Playwright APIs. Prefer composition or direct Playwright APIs unless shared behavior is real.

### Q200. How do you avoid creating an oversized `BasePage` class?
**Answer:** Keep the base limited to stable cross-page behavior, move headers/dialogs into component objects, and leave page-specific actions in their page classes. Review methods for actual reuse, avoid generic selector/action frameworks, and delete abstractions that only add indirection.

### Q201. What is the difference between a page object and a component object?
**Answer:** A page object models a whole page or route and its major operations. A component object models a reusable region such as a navigation bar, dialog, or table and is usually scoped to a page or locator. Composition lets pages use multiple component objects.

### Q202. How do you use custom fixtures to inject page objects into tests?
**Answer:** Extend the base test with a typed fixture that constructs the page object from the built-in `page` fixture and yields it through `use()`. The runner then manages the page lifecycle and tests receive a ready-to-use object. Keep fixture setup lightweight and avoid a fixture for every trivial helper.

### Q203. How do you manage test data in a POM framework?
**Answer:** Keep data separate from page interactions and generate unique records when tests run in parallel. Use API fixtures or factories for setup and cleanup, and store static reusable examples as typed data. Avoid sharing mutable objects or using production-like accounts that tests can overwrite.

### Q204. How do you separate test data, test logic and page interactions?
**Answer:** Specs own scenario intent and assertions; page/component objects own UI locators and user-level operations; fixtures or data helpers own setup, data creation, and cleanup. Environment config owns URLs and secrets. Keep these boundaries pragmatic so the test can still be followed end-to-end.

### Q205. How do you manage environment-specific configuration?
**Answer:** Select a named configuration or validated environment variables for base URL, credentials references, and feature settings. Keep secrets in a managed secret store, not in source control. Fail fast with a clear message if required values are missing, and avoid sprinkling environment conditionals throughout tests.

### Q206. How do you implement reusable helpers without duplicating Playwright APIs?
**Answer:** Use Playwright's built-in locators, assertions, and actions directly unless a helper adds domain meaning, consistent policy, or valuable diagnostics. Avoid thin wrappers such as generic `clickElement(selector)` that hide native behavior and weaken types. Keep genuinely shared helpers small and typed.

### Q207. How do you manage authentication in a POM framework?
**Answer:** Prefer an auth setup project or fixture that creates role-specific `storageState`, then inject ordinary page objects into authenticated test pages. Keep auth setup separate from page-object UI responsibilities, protect state files, and use distinct accounts or state where parallel tests can mutate user data.

### Q208. How do you structure a framework for multiple applications or modules?
**Answer:** Define clear application/module boundaries with separate page/component namespaces and configuration where behavior genuinely differs. Share only stable cross-cutting infrastructure such as fixtures and reporting. Use projects or separate configurations for different base URLs and avoid a single generic page layer full of conditional branches.

### Q209. How do you make page objects safe for parallel execution?
**Answer:** Instantiate page objects per test from that test's `page` fixture; do not keep page objects, pages, or mutable test data in global singletons. Give tests isolated users/records and ensure worker-scoped resources are safe to share. Browser-context isolation alone does not isolate backend state.

### Q210. How do you review a POM framework for maintainability and scalability?
**Answer:** Check that tests communicate intent, locators are stable and accessible, objects have cohesive responsibilities, and fixtures own cleanup. Review isolation under parallel workers, data lifecycle, type safety, failure diagnostics, configuration, and CI duration. Look for duplication and unnecessary abstractions rather than counting classes or files.

### Q211. How would you migrate an existing non-POM suite into a POM framework?
**Answer:** Start with a representative high-value flow and identify repeated selectors and behaviors. Introduce a page/component object without changing test intent, then validate behavior and compare failure diagnostics. Migrate incrementally, keep the suite runnable throughout, and avoid a risky rewrite of every test at once.
