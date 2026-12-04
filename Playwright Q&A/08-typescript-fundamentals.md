# 8. TypeScript and JavaScript Fundamentals for Automation

### Q132. What is TypeScript, and why is it useful with Playwright?
**Answer:** TypeScript is JavaScript with a static type system that is checked during development and erased at runtime. It helps automation teams catch incorrect API usage, model test data, safely refactor page objects, and improve editor support. Types do not validate runtime API responses unless the code performs that validation.

### Q133. What is the difference between JavaScript and TypeScript?
**Answer:** JavaScript is the runtime language. TypeScript adds compile-time type annotations and checks, then compiles to JavaScript. TypeScript can improve maintainability in a larger suite, but its types do not exist at runtime and do not prevent invalid external data unless runtime guards/schema validation are used.

### Q134. What is the difference between `var`, `let` and `const`?
**Answer:** `var` is function-scoped and can be redeclared, which can create surprising behavior. `let` is block-scoped and can be reassigned. `const` is block-scoped and cannot be rebound, though an object assigned to a `const` can still be mutated. Prefer `const` by default and `let` when reassignment is needed.

### Q135. Explain global, function and block scope with examples.
**Answer:** Global scope is available across a module/program (subject to module boundaries); function scope is available within a function; block scope is limited to `{ ... }`, such as an `if` block. `var` is function-scoped, while `let` and `const` are block-scoped. Narrow scope reduces accidental state sharing between tests.

### Q136. What is hoisting?
**Answer:** Hoisting describes how declarations are processed before execution within their scope. Function declarations can generally be called before their source line. `var` is initialized to `undefined`; `let` and `const` are also known to the scope but cannot be accessed before initialization because of the temporal dead zone.

### Q137. What is the Temporal Dead Zone?
**Answer:** The temporal dead zone is the interval from entering a block until a `let` or `const` declaration is initialized. Accessing that binding earlier throws a `ReferenceError`. Declaring variables near their use and avoiding reliance on declaration hoisting makes test code easier to reason about.

### Q138. What is the difference between `==` and `===`?
**Answer:** `==` performs type coercion before comparison; `===` compares without coercing types. TypeScript/JavaScript code should normally use `===` and explicit conversions so a value such as `'0'` is not accidentally treated as numeric `0`.

### Q139. What is the difference between `null` and `undefined`?
**Answer:** `undefined` commonly means a value was not assigned or a property is absent; `null` is an explicit absence value. They are distinct under strict equality. In API/test data, handle both deliberately and use TypeScript types to express which absence values are allowed.

### Q140. What are primitive and non-primitive data types?
**Answer:** JavaScript primitives include string, number, bigint, boolean, symbol, `null`, and `undefined`; they are immutable values. Objects, arrays, and functions are reference types. Equality and mutation behave differently for references, so avoid sharing mutable test data across parallel tests.

### Q141. What is the difference between `any` and `unknown`?
**Answer:** `any` disables type checking for a value and allows arbitrary operations. `unknown` accepts any input but requires narrowing or validation before use. Prefer `unknown` for untrusted data such as parsed API responses, then validate the expected shape rather than spreading `any` through the framework.

### Q142. What is the `never` type in TypeScript?
**Answer:** `never` represents a value that cannot occur, such as a function that always throws or an impossible branch after exhaustive narrowing. It can make discriminated-union handling safer: assigning the remaining case to `never` causes a compile error when a new union member is unhandled.

### Q143. What is type inference?
**Answer:** Type inference is the compiler deriving a type from a value or expression, such as inferring a string for `const baseUrl = '...'`. It avoids redundant annotations while retaining checks. Add explicit types at API boundaries or when inference would be too broad or unclear.

### Q144. What is the difference between an interface and a type alias?
**Answer:** Both can describe object shapes. Interfaces support declaration merging and are commonly used for extensible object contracts; type aliases can also represent unions, intersections, primitives, tuples, and mapped types. Use the form that best expresses the model and follow the codebase's conventions.

### Q145. What are union and intersection types?
**Answer:** A union (`A | B`) means a value can be either type, so code must narrow before using type-specific members. An intersection (`A & B`) combines requirements from multiple types. Discriminated unions are useful for representing states such as success/error without ambiguous optional properties.

### Q146. What are optional properties and optional parameters?
**Answer:** A property or parameter marked with `?` may be omitted, for example `timeout?: number`. With `strictNullChecks`, code must account for possible `undefined`. Optionality should reflect a real supported case; don't make required framework inputs optional merely to silence type errors.

### Q147. What are literal types?
**Answer:** Literal types represent exact values, such as `'chromium' | 'firefox' | 'webkit'` or `true`. They constrain configuration to valid choices and are often inferred from `as const`. Use them for finite options and discriminants rather than broad strings where only known values are valid.

### Q148. What are enums, and when would you use them in test automation?
**Answer:** An enum defines a named set of values. It can make domain states or roles explicit, but TypeScript enums have runtime output and may be less flexible than string-literal unions. For simple test configuration, a literal union often provides type safety with less runtime machinery.

### Q149. What are generics, and where could they be useful in a framework?
**Answer:** Generics let a function, class, or type preserve a relationship between input and output types, such as `Promise<T>` or a typed API response wrapper. They are useful for reusable helpers that retain concrete data types, but overly abstract generics make tests harder to understand.

### Q150. What are access modifiers: `public`, `private` and `protected`?
**Answer:** `public` members are accessible everywhere (the default), `private` members are restricted to their declaring class, and `protected` members are available in that class and subclasses. Use visibility to protect implementation details, not to hide locators so thoroughly that page objects become difficult to use or test.

### Q151. What is the difference between `readonly` and `const`?
**Answer:** `const` prevents rebinding a variable; it does not make an object's fields immutable. `readonly` constrains reassignment of a property at the type level. Use `const` for local bindings and `readonly` for object/class properties that should not be reassigned after initialization.

### Q152. What is a class and how do you create an object from it?
**Answer:** A class defines a constructor and associated state/behavior; `new ClassName(...)` creates an instance. A page object can hold a `Page` and expose user-level operations. Keep the class focused on a page or component rather than making it a general container for all test logic.

### Q153. What is a constructor, and when is it called?
**Answer:** A constructor is a class method called automatically when an instance is created with `new`. It initializes required state, such as retaining a `Page` reference and defining locators. Avoid doing slow network or UI setup in a constructor; expose an async method or fixture for that work.

### Q154. What is inheritance, and how can it be used in a framework?
**Answer:** Inheritance lets a subclass extend or override behavior from a base class. It can share a small stable contract, but deep page-object inheritance often creates hidden coupling. Prefer composition for reusable components and helpers; use a base class only when the common behavior is genuinely shared.

### Q155. What is encapsulation, and why is it useful?
**Answer:** Encapsulation groups state and behavior behind a clear interface and limits direct access to implementation details. In a page object, tests call meaningful operations instead of duplicating low-level selector sequences. Good encapsulation still exposes enough behavior for tests to verify meaningful outcomes.

### Q156. What is polymorphism?
**Answer:** Polymorphism allows different implementations to be used through a common contract, such as different payment strategies implementing one interface. It can help when a framework supports genuinely different applications or environments. Avoid introducing abstraction when there is only one implementation and no clear variation point.

### Q157. What is the difference between an abstract class and an interface?
**Answer:** An interface describes a type contract and has no runtime implementation. An abstract class can define both a contract and shared implementation/state, and cannot be instantiated directly. Use interfaces for capability/shape and abstract classes only when shared behavior and inheritance are justified.

### Q158. What is the `this` keyword in JavaScript and TypeScript?
**Answer:** `this` refers to a value determined by how a function is called (with class methods typically called on their instance). Extracting a method can lose its expected receiver. Arrow functions capture lexical `this`; clear instance method usage and avoiding unnecessary method extraction prevent common bugs.

### Q159. What is the difference between an arrow function and a normal function?
**Answer:** Arrow functions have lexical `this`, do not have their own `arguments`, and cannot be constructors. Normal functions get `this` from the call site and can be constructors when used appropriately. Use arrows for callbacks and normal methods/functions when dynamic receiver semantics or a constructor is needed.

### Q160. What is a callback function?
**Answer:** A callback is a function passed to another function to be called later, such as a predicate passed to `filter()` or a route handler passed to `page.route()`. Keep callbacks small and handle their asynchronous return values correctly to avoid unawaited work.

### Q161. What is a closure? Give an automation-related example.
**Answer:** A closure is a function together with access to variables from its lexical scope. A route handler can close over test-specific fixture data to return a deterministic response. Avoid closures over mutable shared state because parallel tests can interfere with each other.
