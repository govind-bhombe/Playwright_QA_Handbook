# 6. Authentication, Network, and API Testing

### Q102. What is `storageState` in Playwright?
**Answer:** `storageState` captures browser storage such as cookies and local storage, and can be saved to a file or supplied when creating a context. It lets tests start authenticated without repeating UI login. Treat saved state as a credential: restrict access, keep it out of Git, and use short-lived test accounts.

### Q103. How do you log in once and reuse authentication across tests?
**Answer:** Create a setup project that logs in and saves `context.storageState({ path })`, then configure dependent projects with that file as `use.storageState`. Keep the file in a gitignored test output location and generate it in CI. Shared state must be read-only or otherwise safe for concurrent tests.

### Q104. What is the purpose of an authentication setup project?
**Answer:** It models authentication as an explicit prerequisite project that runs before dependent test projects. It creates storage state once per configured setup and makes dependencies visible in the test graph. Use separate state files/accounts for roles that require different permissions.

### Q105. What are the security risks of committing `storageState` files?
**Answer:** They may contain live session cookies or tokens that grant account access, even if passwords are absent. An attacker could replay them until they expire or are revoked. Ignore these files, avoid uploading them as broadly accessible artifacts, use test-only accounts, and rotate/revoke exposed credentials immediately.

### Q106. How do you test multiple users with different roles?
**Answer:** Create separate authenticated states or contexts for each role and keep each user's browser storage isolated. Give tests unique data and avoid changing shared role/account settings concurrently. Test permissions at both UI and API boundaries where relevant, and never rely on hiding a button as the only authorization check.

### Q107. What is `APIRequestContext`?
**Answer:** `APIRequestContext` sends HTTP requests and exposes status, headers, and body without driving a page. Playwright provides a test-scoped `request` fixture and APIs to create standalone contexts. It is useful for API tests, setup, cleanup, and validating network-backed workflows.

### Q108. How do you send GET, POST, PUT, PATCH and DELETE requests using Playwright?
**Answer:** Call the corresponding request-context methods, for example `request.get(url)`, `request.post(url, { data })`, `request.put()`, `request.patch()`, and `request.delete()`. Configure base URL, headers, and authentication deliberately. Check response status and body; a completed HTTP request does not mean the operation succeeded.

### Q109. How do you validate an API response status, headers and body?
**Answer:** Assert `response.status()` or `response.ok()`, inspect headers with `response.headers()`/`headerValue()`, and parse the body using `response.json()` or `text()`. Validate the contract and business-relevant fields, not just status 200. For retries, be cautious with non-idempotent operations.

### Q110. How do you use an API request to create test data before a UI test?
**Answer:** Use an API helper or fixture to create a uniquely identified record, return its ID/data to the test, then exercise the UI against it. Clean up in fixture teardown or a reliable cleanup process. Keep API setup assertions explicit so setup failures are not mistaken for UI failures.

### Q111. How do you mock or intercept a network request using `page.route()`?
**Answer:** Register a route matching the desired URL before navigation/action and fulfill it with a controlled status, headers, and body. For example:
```ts
await page.route('**/api/profile', route =>
  route.fulfill({ json: { name: 'Test User' } })
);
```
Mock only the dependency or scenario under test; retain a smaller number of real end-to-end checks.

### Q112. What is the difference between `route.fulfill()`, `route.continue()` and `route.abort()`?
**Answer:** `fulfill()` responds with a test-controlled response, `continue()` sends the request to its destination (optionally modified), and `abort()` cancels the request. Use fulfillment for deterministic mock scenarios, continuation for observation/pass-through or controlled request mutation, and abort to simulate a network failure.

### Q113. How do you wait for a request or response while performing a UI action?
**Answer:** Register the relevant wait promise before the action, then await both in order:
```ts
const responsePromise = page.waitForResponse('**/api/items');
await page.getByRole('button', { name: 'Refresh' }).click();
const response = await responsePromise;
```
Match a precise endpoint/method so unrelated traffic cannot satisfy the wait.

### Q114. How do you validate that a UI action triggered the expected API request?
**Answer:** Listen for or wait on the request/response before the action, then assert its URL, method, and relevant payload or response fields. Assert the UI outcome separately. That checks both the integration contract and what the user sees, without coupling every UI test to incidental network details.

### Q115. How do you test an application when a dependent service is unavailable?
**Answer:** For a deterministic UI behavior test, route the dependency and simulate its error, timeout, or degraded response, then assert the application's recovery behavior. Keep the failure controlled and scoped. Maintain separate integration or contract coverage against the real service so mocks do not conceal incompatibilities.

### Q116. How do you manage API tokens and secrets safely in a test framework?
**Answer:** Store secrets in CI's secret manager or an approved local secret store and inject them through environment variables. Never commit tokens, print them in logs, or include them in test artifacts. Use least-privilege, test-only credentials with rotation/expiry, and fail clearly when a required secret is missing.
