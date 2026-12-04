# 4. Browser Events, Tabs, Dialogs, and Files

### Q62. How do you handle a new tab or popup in Playwright?
**Answer:** Start waiting for the popup before the user action that opens it:
```ts
const popupPromise = page.waitForEvent('popup');
await page.getByRole('link', { name: 'Open receipt' }).click();
const popup = await popupPromise;
await expect(popup).toHaveURL(/receipt/);
```
This prevents a race between opening the tab and registering the listener.

### Q63. What is the difference between `page.waitForEvent('popup')` and `context.waitForEvent('page')`?
**Answer:** `page.waitForEvent('popup')` waits for a new page opened by that specific page, such as via `window.open()`. `context.waitForEvent('page')` listens for any new page created in the context, regardless of which page caused it. Use the narrower page event when the originating page is known.

### Q64. How do you switch between multiple pages or tabs?
**Answer:** Keep the `Page` object returned by the popup/page event and interact with it directly; Playwright does not require index-based window switching. `context.pages()` can enumerate existing pages when needed. Prefer retaining the specific page reference to avoid selecting the wrong tab.

### Q65. How do you handle JavaScript alert, confirm and prompt dialogs?
**Answer:** Register a `dialog` handler before the action that triggers the dialog. Call `dialog.accept()` to accept, `dialog.dismiss()` to cancel, and pass text to `accept()` for a prompt. Assert the resulting application state as well as handling the dialog.

### Q66. What happens if a dialog event is not handled?
**Answer:** An open JavaScript dialog blocks normal page interaction. Playwright normally dismisses dialogs automatically when no listener is registered; once a dialog listener is added, the handler must accept or dismiss it or the page can remain blocked. Register a narrowly scoped handler and always complete the dialog.

### Q67. How do you upload a single file?
**Answer:** For an `<input type="file">`, use `setInputFiles()` with the file path:
```ts
await page.getByLabel('Profile photo').setInputFiles('test-data/photo.png');
```
Assert the selected filename or the uploaded result. File paths in CI should be repository-relative or otherwise reliably resolved.

### Q68. How do you upload multiple files?
**Answer:** Pass an array of paths to `setInputFiles()`:
```ts
await page.getByLabel('Attachments').setInputFiles([
  'test-data/a.pdf',
  'test-data/b.png'
]);
```
Verify both files are reflected in the UI or in the resulting submission.

### Q69. How do you handle file chooser events?
**Answer:** Register `page.waitForEvent('filechooser')` before clicking the upload control, then call `setFiles()` on the returned chooser. This is helpful when the input is hidden or the application uses a custom upload button. Prefer `setInputFiles()` directly when the input is accessible.

### Q70. How do you download a file and verify that it was downloaded?
**Answer:** Set up the download wait before the triggering action:
```ts
const downloadPromise = page.waitForEvent('download');
await page.getByRole('button', { name: 'Export' }).click();
const download = await downloadPromise;
expect(download.suggestedFilename()).toMatch(/\.csv$/);
```
Playwright manages a temporary download location; use `saveAs()` when a stable path is needed.

### Q71. How do you verify the contents of a downloaded file?
**Answer:** Wait for the download, save it to a known temporary location with `download.saveAs(path)`, then read and validate its contents using Node.js APIs or a format-specific parser. Check for completion/error before reading and clean up only the test's own temporary file. For large files, validate key headers/records rather than loading everything into memory.

### Q72. How do you handle authentication popups or browser permissions?
**Answer:** For application login flows, automate the visible UI or use an approved setup/API flow and reuse a `storageState`. For HTTP authentication, configure the context's `httpCredentials`. For permissions, configure context permissions explicitly. Avoid embedding passwords in code or relying on OS-level popups that are outside the browser page.

### Q73. How do you grant permissions such as geolocation or notifications?
**Answer:** Configure the context with a supported permission, for example `await context.grantPermissions(['geolocation'])`, and set the relevant context options such as a test geolocation. Permissions are context-scoped; keep them limited to the test and assert the resulting app behavior.

### Q74. How do you capture a screenshot of a page or a specific element?
**Answer:** Use `await page.screenshot({ path: 'artifacts/page.png', fullPage: true })` for a page or `await locator.screenshot({ path: 'artifacts/element.png' })` for an element. In Playwright Test, prefer configured failure screenshots or `await expect(page).toHaveScreenshot()` for visual assertions.

### Q75. How do you record video for a test and where is it stored?
**Answer:** Configure `use: { video: 'retain-on-failure' }` (or another appropriate mode) in the Playwright Test config. The runner associates video with the test and stores it in the configured output directory, typically `test-results`; inspect the report or test result attachments to locate it. Videos consume disk and should be retained deliberately.

### Q76. How do you handle browser back, forward and refresh actions?
**Answer:** Use `page.goBack()`, `page.goForward()`, and `page.reload()`, then assert the URL or page state. History navigation can return `null` when no navigation occurs, so don't assume every call has a document response. For SPA behavior, assert the resulting route and content.
