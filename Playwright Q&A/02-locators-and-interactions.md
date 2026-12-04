# 2. Locators, Elements, and User Interactions

### Q22. What is a Locator in Playwright?
**Answer:** A `Locator` is a lazy, retryable query for one or more elements. It resolves against the current DOM when an action or assertion runs, so it handles re-rendering better than storing an element handle. Locators also apply strictness and actionability checks.

### Q23. What is the difference between `locator()` and the `getBy*` locator methods?
**Answer:** `locator()` accepts selectors such as CSS or XPath and is useful for structural or application-specific queries. Methods such as `getByRole()`, `getByLabel()`, and `getByTestId()` express user-facing semantics or explicit test contracts. Prefer semantic locators when they identify the intended control clearly.

### Q24. Explain `getByRole()` and when you would use it.
**Answer:** `getByRole(role, { name })` finds an element by its accessible role and accessible name, for example `getByRole('button', { name: 'Save' })`. I prefer it for interactive controls because it reflects how assistive technology and users perceive the interface and encourages accessible markup.

### Q25. What is the difference between `getByText()` and `getByRole()`?
**Answer:** `getByText()` finds elements by rendered text and is useful for static content or text without a suitable role. `getByRole()` targets an accessible role and can also match its accessible name. For buttons, links, and form controls, role-based locators are usually more specific and accessibility-oriented.

### Q26. When would you use `getByLabel()` or `getByPlaceholder()`?
**Answer:** Use `getByLabel()` for a form control associated with a visible label, which is generally the stronger semantic contract. Use `getByPlaceholder()` when placeholder text is the only stable user-facing identifier, but do not treat placeholder text as a substitute for an accessible label.

### Q27. What is `getByTestId()`, and when is it preferable?
**Answer:** `getByTestId()` queries an explicit test attribute, `data-testid` by default. It is useful when the UI has no stable accessible name or a semantic locator would be ambiguous. Keep test IDs intentional and stable; don't use them to paper over missing labels on user-facing controls.

### Q28. What is the difference between CSS, XPath and user-facing locators?
**Answer:** CSS and XPath describe DOM structure and can be brittle when markup changes. User-facing locators describe roles, labels, or text and are closer to user behavior. I start with semantic locators, use a test ID when needed, and reserve CSS/XPath for cases where structure is genuinely the contract.

### Q29. What is locator chaining, and how do you use it?
**Answer:** Chaining narrows a query step by step, often by locating a container and then a child control: `page.getByRole('dialog').getByRole('button', { name: 'Save' })`. This scopes repeated labels to the relevant region and improves readability.

### Q30. How do you locate an element when multiple elements match the same locator?
**Answer:** First make the locator more meaningful: scope it to a dialog, row, form, or accessible name. Then verify uniqueness with an assertion such as `toHaveCount(1)`. Use `first()`, `last()`, or `nth()` only when order is an explicit requirement, not as a workaround for ambiguity.

### Q31. What is a strict mode violation in Playwright?
**Answer:** An action requiring one target, such as `click()`, throws a strictness error if the locator matches multiple elements. That is a useful signal to make the locator more specific. I inspect the DOM and scope or refine the query rather than suppressing the error by selecting an arbitrary match.

### Q32. When should you use `first()`, `last()` or `nth()`?
**Answer:** Use them only when position is meaningful and stable, such as selecting the first item in a deliberately ordered list. If the intended item has a unique name, role, or row context, express that instead. Positional selection can silently act on the wrong element after a UI change.

### Q33. How do you filter locators using `hasText()` or `has()`?
**Answer:** `filter({ hasText: 'Active' })` narrows a locator by descendant text; `filter({ has: childLocator })` narrows it to containers containing a matching descendant. The inner locator is evaluated relative to each candidate container. For example, filter table rows by a cell or text, then find that row's action button.

### Q34. How do you locate a row in a table using its text and then select an action in that row?
**Answer:** Scope to the row containing a unique cell value, then locate the action within that row:
```ts
const row = page.getByRole('row').filter({ hasText: 'ORD-1042' });
await expect(row).toHaveCount(1);
await row.getByRole('button', { name: 'Edit' }).click();
```
For large tables, use a specific cell locator to avoid accidental substring matches.

### Q35. How do you handle dynamic IDs and dynamic web elements?
**Answer:** Avoid selectors built from volatile IDs. Identify the element by role, label, stable text, test ID, or a stable parent-child relationship. Let locators resolve at action time and use web-first assertions for changing state. If the app has no reliable contract, agree on a stable test attribute with developers.

### Q36. How do you check whether an element is visible, enabled, checked or editable?
**Answer:** Use assertions such as `await expect(locator).toBeVisible()`, `toBeEnabled()`, `toBeChecked()`, and `toBeEditable()`. These are retrying assertions and wait for the expected state. Use `isVisible()` or similar query methods when a one-time boolean decision is actually needed.

### Q37. What is the difference between `isVisible()` and `expect(locator).toBeVisible()`?
**Answer:** `isVisible()` returns the current visibility state immediately; it does not wait for the element to become visible. `expect(locator).toBeVisible()` retries until the state matches or the assertion timeout expires. Use the assertion for synchronization and the boolean query only for immediate branching.

### Q38. How do you handle dropdowns in Playwright?
**Answer:** For a native `<select>`, use `selectOption()` by value, label, or index, then assert the selected value. For a custom dropdown, interact with its button or combobox using accessible locators and select the visible option. Don't assume every visual dropdown is a native select.

### Q39. How do you select multiple options in a multi-select dropdown?
**Answer:** For a native multi-select, call `selectOption()` with an array of values or labels, then assert the selected options. A custom multi-select is an interactive widget, so open it, select each relevant option by role/name, and assert the resulting selected state or displayed values.

### Q40. How do you handle checkboxes and radio buttons?
**Answer:** Use `check()` and `uncheck()` for checkboxes and `check()` for radio buttons, then assert `toBeChecked()`. These methods are idempotent with respect to the desired checked state. For custom controls, use their semantic role and state rather than blindly clicking.

### Q41. How do you perform hover, double-click and right-click actions?
**Answer:** Use locator actions: `hover()`, `dblclick()`, and `click({ button: 'right' })`. They perform actionability checks and wait as needed. Assert the resulting menu, tooltip, or application state rather than treating successful dispatch of the input event as proof of the behavior.

### Q42. How do you handle keyboard actions and keyboard shortcuts?
**Answer:** Use `locator.press('Enter')` for a focused control, or `page.keyboard.press('Control+A')` for page-level keyboard input (use `Meta` where appropriate on macOS). `locator.fill()` is usually better than typing into a text field because it sets the value reliably; test actual key behavior when that behavior matters.

### Q43. How do you scroll to an element?
**Answer:** Locator actions such as `click()` automatically scroll an element into view. If scrolling itself is under test, use `locator.scrollIntoViewIfNeeded()` or wheel input and assert the expected viewport or lazy-loaded content. Avoid fixed pixel scrolling just to make a normal action work.

### Q44. How do you interact with Shadow DOM elements?
**Answer:** Playwright's standard locators pierce open shadow roots by default, so semantic locators generally work without special syntax. XPath does not pierce shadow roots. Closed shadow roots are not directly accessible; test through the component's public UI behavior or an agreed test interface.

### Q45. How do you work with iframes and `frameLocator()`?
**Answer:** Use `page.frameLocator('iframe-selector')` and then locate within the frame, for example `frameLocator('#payment').getByLabel('Card number')`. This keeps the query scoped and retryable. If the frame is cross-origin, the browser still permits normal user-level frame interaction through Playwright.

### Q46. How do you handle content that appears only after an AJAX request?
**Answer:** Trigger the UI action, then assert on the expected locator or wait for a specific response if the network event is part of the requirement. Web-first assertions retry until the content appears. Avoid arbitrary sleeps and avoid relying on `networkidle` for applications with ongoing requests.
