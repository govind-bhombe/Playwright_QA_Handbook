# 9. TypeScript: Arrays, Objects, Async Programming, and Advanced Concepts

### Q162. What is the difference between an array and a tuple?
**Answer:** An array generally contains a variable-length collection of values of a common type. A tuple has a defined position and type for each element, such as `[string, number]`. Use tuples for fixed structured pairs; use objects when named fields make the data clearer.

### Q163. What are the different ways to declare and type an array?
**Answer:** Common forms are `string[]` and `Array<string>`; both mean an array of strings. A typed declaration may be `const names: string[] = []`. Use tuples for fixed-length, position-specific values, and `readonly string[]` when mutation should be prohibited by the type system.

### Q164. What is the difference between `map()`, `filter()`, `find()` and `forEach()`?
**Answer:** `map()` transforms every item into a new array; `filter()` returns all items matching a predicate; `find()` returns the first matching item or `undefined`; `forEach()` runs a side-effecting callback and returns no useful array. Prefer transformations for data shaping and explicit loops when async control flow is needed.

### Q165. What is the difference between `map()` and `forEach()`?
**Answer:** `map()` returns a new array containing each callback result, so it is used for transformation. `forEach()` executes a callback for side effects and returns `undefined`. Do not use `map()` just to perform actions and discard the result.

### Q166. What does `reduce()` do, and when would you use it?
**Answer:** `reduce()` combines array elements into one accumulator value, such as a total or lookup map. Provide an explicit initial value and accumulator type. Use it when the reduction is clearer than a loop; avoid a dense reducer for simple transformations or validation.

### Q167. How does `sort()` work, and why can sorting numbers without a comparator be surprising?
**Answer:** `sort()` mutates the array and by default compares string representations, so numbers may sort lexicographically (for example, 100 before 20). Use a comparator such as `(a, b) => a - b` for ascending numeric order, and copy first if the original array must remain unchanged.

### Q168. What is object destructuring?
**Answer:** Destructuring extracts object properties into local variables, for example `const { status, body } = result`. It can improve readability when names remain clear. Renaming and defaults are supported, but avoid deeply nested destructuring that obscures where a value originates.

### Q169. What are array destructuring and default values?
**Answer:** Array destructuring assigns elements by position, for example `const [first, second] = values`. Defaults such as `const [host = 'localhost'] = config` apply when the element is `undefined`. Be careful: array positions are less self-documenting than object properties.

### Q170. What is the spread operator, and how is it different from the rest operator?
**Answer:** Spread (`...value`) expands iterable elements or object properties into a new array/object or function call. Rest (`...args`) collects remaining arguments or properties into an array/object. The syntax is similar, but the direction is opposite: expansion versus collection.

### Q171. What is optional chaining (`?.`)?
**Answer:** Optional chaining stops property access or a call and returns `undefined` if the value immediately to its left is `null` or `undefined`. It is useful for genuinely optional data, but it can hide an unexpected missing required field. Validate required API data instead of chaining through it silently.

### Q172. What is nullish coalescing (`??`), and how is it different from `||`?
**Answer:** `??` uses a fallback only for `null` or `undefined`; `||` also falls back for other falsy values such as `0`, `false`, and `''`. Use `??` when those values are valid inputs, such as a retry count of zero.

### Q173. What are template literals?
**Answer:** Template literals use backticks for string interpolation (`\`${name}\``) and multiline strings. They are useful for readable messages and URLs. For URL construction, use the URL APIs when encoding or query-string behavior matters.

### Q174. What is the difference between `for...of` and `for...in`?
**Answer:** `for...of` iterates values from an iterable such as an array; `for...in` iterates enumerable property keys, typically of an object. Use `for...of` for array items. For object properties, use typed `Object.entries()` or `Object.keys()` and handle the key type carefully.

### Q175. What is a Promise, and what are its possible states?
**Answer:** A Promise represents the eventual result of asynchronous work. It can be pending, fulfilled with a value, or rejected with a reason; settled means fulfilled or rejected. A promise settles only once. Playwright actions and many APIs return promises that should normally be awaited.

### Q176. What is the difference between `Promise.then()` and `async/await`?
**Answer:** Both compose promises. `.then()` chains callbacks, while `async/await` expresses the same flow in a sequential style and works naturally with `try/catch`. In test code, `await` is often easier to read; either way, return or await promises so failures propagate.

### Q177. Why do Playwright methods commonly need `await`?
**Answer:** Browser operations cross an asynchronous process/protocol boundary and complete later, so Playwright methods return promises. Awaiting ensures the test observes completion and propagates errors before the next dependent step. Assertions and event waits also return promises and should be awaited.

### Q178. What happens if you forget to await a Playwright action?
**Answer:** The test may continue or finish while the action is still running, causing races, unhandled rejections, misleading results, or browser cleanup before the action completes. TypeScript/ESLint rules such as `no-floating-promises` can catch many cases. Await each action unless intentionally coordinating promises.

### Q179. What is the difference between `Promise.all()` and `Promise.allSettled()`?
**Answer:** `Promise.all()` fulfills when all inputs fulfill and rejects as soon as one rejects, while the other operations may still be running. `Promise.allSettled()` waits for every input and returns each outcome. Use concurrency only for independent operations; don't run simultaneous UI actions on the same page without a clear reason.

### Q180. What is the JavaScript event loop?
**Answer:** The event loop coordinates synchronous execution with queued asynchronous work. JavaScript runs on a call stack, then processes microtasks and later tasks as the stack becomes available. Understanding it helps explain why promise callbacks run before timer callbacks and why unawaited operations can race.

### Q181. What are the call stack, microtask queue and task queue?
**Answer:** The call stack holds currently executing functions. The microtask queue holds promise reactions and similar high-priority jobs; the task queue holds callbacks such as timers and many event callbacks. After the current stack finishes, the runtime drains microtasks before taking the next task.

### Q182. How do you handle errors using `try/catch/finally`?
**Answer:** `try` contains operations that may throw, `catch` handles or translates an error, and `finally` runs cleanup regardless of success or failure. In tests, catch only when recovery or added context is meaningful; rethrow unexpected errors so the test cannot appear to pass. Prefer fixtures for routine resource cleanup.

### Q183. What is the difference between `throw` and `return`?
**Answer:** `return` completes a function normally with a value (or `undefined`). `throw` exits the current flow with an exception that propagates until caught. Use `throw` for exceptional failures, not ordinary control flow, and provide context without swallowing the original cause.

### Q184. What is type narrowing, and how does `typeof` help?
**Answer:** Type narrowing reduces a broad union to a more specific type based on runtime checks. `typeof value === 'string'` narrows a `string | number` value to `string` inside that branch. Other tools include `in`, `instanceof`, discriminants, and custom type guards.

### Q185. What are utility types such as `Partial`, `Pick`, `Omit` and `Record`?
**Answer:** `Partial<T>` makes properties optional; `Pick<T, K>` selects keys; `Omit<T, K>` removes keys; and `Record<K, V>` maps keys to a value type. They help derive related config or test-data shapes without duplication. They are compile-time constructs, not runtime validators.

### Q186. What is `tsconfig.json`, and why does strict mode matter?
**Answer:** `tsconfig.json` configures TypeScript compilation, module resolution, target, and type-checking options. `strict` enables checks such as `strictNullChecks` that surface unsafe assumptions early. A stricter configuration reduces classes of test-code defects; fix errors with accurate types and guards rather than broad casts.
