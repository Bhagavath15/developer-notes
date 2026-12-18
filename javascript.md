# JavaScript Reference Guide (Roadmap Order)

## Table of Contents

- [Phase 1: JavaScript Fundamentals](#phase-1-javascript-fundamentals)
- [Phase 2: Variables and Data Types](#phase-2-variables-and-data-types)
- [Phase 3: Operators and Control Flow](#phase-3-operators-and-control-flow)
- [Phase 4: Functions — Complete Coverage](#phase-4-functions-complete-coverage)
- [Phase 5: Execution Context and JavaScript Internals](#phase-5-execution-context-and-javascript-internals)
- [Phase 6: Asynchronous JavaScript](#phase-6-asynchronous-javascript)
- [Phase 7: Objects and Object-Oriented JavaScript](#phase-7-objects-and-object-oriented-javascript)
- [Phase 8: Arrays and Array Methods](#phase-8-arrays-and-array-methods)
- [Phase 9: Strings and String Methods](#phase-9-strings-and-string-methods)
- [Phase 10: Advanced Data Structures](#phase-10-advanced-data-structures)
- [Phase 11: Advanced JavaScript Concepts](#phase-11-advanced-javascript-concepts)
- [Phase 12: DOM and Browser Concepts](#phase-12-dom-and-browser-concepts)
- [Phase 13: Browser Storage and Networking](#phase-13-browser-storage-and-networking)
- [Phase 14: JavaScript Security](#phase-14-javascript-security)
- [Phase 15: JavaScript Performance Optimization](#phase-15-javascript-performance-optimization)
- [Design Patterns and Interview Polyfills](#design-patterns-and-interview-polyfills)
- [Tricky Output-Based Questions](#tricky-output-based-questions)
- [Real-World Production Scenarios](#real-world-production-scenarios)
- [Coding Interview Tasks](#coding-interview-tasks)

---

# Phase 1: JavaScript Fundamentals

## What is JavaScript?

JavaScript is a high-level, single-threaded, dynamically typed programming language used to build interactive web applications. Created by Brendan Eich in 1995 in 10 days (originally named Mocha, then LiveScript, then JavaScript), it evolved from a simple browser scripting language into a full-stack ecosystem powered by annual ECMAScript releases (starting with ES6 / ES2015).

### Major Features & Execution Models

#### 1. Dynamic Typing vs Static Typing

##### Dynamic Typing

In JavaScript, variable types are determined at runtime. You do not need to explicitly declare the data type when creating a variable, and the same variable can hold different types of values during execution.

```javascript
let value = 10;
console.log(typeof value); // "number"

value = "Hello";
console.log(typeof value); // "string"

value = true;
console.log(typeof value); // "boolean"
```

##### Static Typing

In statically typed languages, variable types are explicitly declared or inferred during compilation and generally cannot be changed to another type.

```typescript
// Example (TypeScript)
let age: number = 25;

age = 30;      // Valid
// age = "Hello"; // Type error
```

| Dynamic Typing | Static Typing |
| :--- | :--- |
| Type checked at runtime | Type checked before execution, typically during compilation |
| Types can change during execution | Variable types are restricted by the type system |
| JavaScript | TypeScript, Java, C++ |

> **Interview Point:** JavaScript is dynamically typed because types are associated with values rather than permanently assigned to variables.

#### 2. Weak Typing vs Strong Typing

##### Weak Typing

JavaScript is commonly described as a weakly typed language because it allows implicit type conversion (type coercion) when performing operations between different data types.

```javascript
let result = "5" - 2;
console.log(result);        // 3
console.log(typeof result); // "number"

console.log("5" + 2); // "52" (+ performs string concatenation)
console.log("5" - 2); // 3
console.log("5" * 2); // 10
```

Here, `"5"` is a string and `2` is a number; for `-` and `*`, JavaScript automatically converts `"5"` into the number `5`, whereas `+` performs string concatenation when either operand is a string.

##### Strong Typing

Strongly typed languages generally enforce stricter type rules and require explicit conversions.

```typescript
// Example (TypeScript)
let age: number = 25;
// let result = age + "5"; // Type error in strict type systems
```

| Weak Typing | Strong Typing |
| :--- | :--- |
| Allows more implicit type conversions | Generally enforces stricter type compatibility |
| Can produce unexpected coercion results | Helps prevent certain type-related mistakes |
| JavaScript | Python is commonly considered strongly typed |

> **Interview Point:** JavaScript allows implicit type coercion, which is why `"5" - 2` produces `3` instead of throwing an error. *(Note: Weak vs strong typing is a broad classification rather than a formally defined binary distinction.)*

#### 3. Single-Threaded vs Multi-Threaded

##### Single-Threaded

JavaScript traditionally executes application code on a single main thread using one Call Stack—meaning it executes one JavaScript operation at a time on that thread.

```javascript
console.log("First");
console.log("Second");
console.log("Third");
// Output: "First", "Second", "Third" (executed in order)
```

##### Multi-Threaded

Multi-threaded programming allows multiple threads to execute work independently. JavaScript supports background threads through **Web Workers** (Browser) and **Worker Threads** (Node.js).

```javascript
// Main thread
const worker = new Worker("worker.js");
worker.postMessage("Start task");

worker.onmessage = (event) => {
    console.log(event.data);
};
```

The worker performs work independently without blocking the main JavaScript thread.

| Single-Threaded | Multi-Threaded |
| :--- | :--- |
| One main execution thread | Multiple execution threads |
| One Call Stack per thread | Each thread has its own execution context |
| Normal JavaScript execution | Web Workers / Worker Threads |

> **Interview Point:** JavaScript is single-threaded in its main execution model, but it supports parallel execution through Web Workers and Worker Threads.

#### 4. Blocking vs Non-Blocking

These concepts describe whether an operation prevents the current thread from doing other work while waiting.

##### Blocking

When an operation blocks the thread, the thread cannot continue executing other tasks until that operation finishes.

```javascript
console.log("Start");

const start = Date.now();
while (Date.now() - start < 3000) {
    // Blocks the main thread for approximately 3 seconds
}

console.log("End");
// Output: "Start", (3s pause), "End"
```

##### Non-Blocking

An operation is non-blocking when the current thread can continue doing other work instead of waiting for the operation to complete.

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timer completed");
}, 2000);

console.log("End");
// Output: "Start", "End", "Timer completed"
```

Here, `setTimeout()` schedules a callback, JavaScript continues executing the next statement, and the callback runs later when eligible.

| Blocking | Non-Blocking |
| :--- | :--- |
| Prevents the current thread from continuing | Allows the thread to continue other work |
| Can make applications unresponsive | Helps maintain application responsiveness |
| Synchronous file reading | Asynchronous file reading |

> **Interview Point:** Blocking operations stop the current thread from doing other work. Non-blocking operations allow it to continue while waiting for an operation to complete.

#### 5. Synchronous vs Asynchronous

These concepts describe how operations are executed and how completion is handled.

##### Synchronous

Synchronous code executes sequentially—the next operation waits until the current operation completes.

```javascript
console.log("Start");

function getData() {
    console.log("Fetching data");
}

getData();
console.log("End");
// Output: "Start", "Fetching data", "End"
```

##### Asynchronous

Asynchronous operations allow JavaScript to continue executing other code while waiting for an operation to complete. Common asynchronous mechanisms include **Callbacks**, **Promises**, **`async/await`**, **Timers**, and **Network requests**.

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Fetching data");
}, 2000);

console.log("End");
// Output: "Start", "End", "Fetching data"
```

| Synchronous | Asynchronous |
| :--- | :--- |
| Executes in sequence | Completion can happen later |
| Current operation completes before the next proceeds | Other work can proceed while waiting |
| Easier to follow in simple cases | Useful for I/O and time-consuming operations |
| Can block the thread | Often non-blocking |

> **Interview Point:** Synchronous execution waits for the current operation to finish. Asynchronous execution allows other work to proceed while an operation is pending. *(Synchronous/Asynchronous and Blocking/Non-blocking are related, but not identical.)*

#### 6. Concurrency vs Parallelism

These concepts explain how multiple tasks make progress.

##### Concurrency

Concurrency means managing multiple tasks during overlapping periods where tasks take turns executing on a single thread. JavaScript achieves concurrency using the Event Loop and asynchronous operations.

```javascript
console.log("Task 1");
setTimeout(() => console.log("Task 2"), 1000);
console.log("Task 3");
// Output: "Task 1", "Task 3", "Task 2"
```

##### Parallelism

Parallelism means executing multiple tasks at the exact same time using multiple processing resources (such as CPU cores). JavaScript achieves this using **Web Workers** or **Node.js Worker Threads**.

```javascript
// Main JavaScript thread
const worker = new Worker("worker.js");
worker.postMessage("Perform background calculation");
```

| Concurrency | Parallelism |
| :--- | :--- |
| Multiple tasks make progress over overlapping periods | Multiple tasks execute simultaneously |
| Can happen on a single thread | Requires multiple execution resources |
| Event Loop and asynchronous operations | Web Workers / Worker Threads |
| Task coordination | Simultaneous execution |

> **Interview Point:** Concurrency is about handling multiple tasks over overlapping periods, whereas parallelism is about executing multiple tasks simultaneously.

#### 7. Declarative vs Imperative Programming

These concepts describe two different approaches to writing code.

##### Imperative Programming

Imperative programming focuses on explaining **how** to perform a task step by step.

```javascript
const numbers = [1, 2, 3, 4, 5];
const result = [];

for (let i = 0; i < numbers.length; i++) {
    if (numbers[i] > 2) {
        result.push(numbers[i]);
    }
}

console.log(result); // [3, 4, 5]
```

##### Declarative Programming

Declarative programming focuses on explaining **what** result you want rather than describing every control-flow step.

```javascript
const numbers = [1, 2, 3, 4, 5];
const result = numbers.filter((num) => num > 2);

console.log(result); // [3, 4, 5]
```

| Imperative | Declarative |
| :--- | :--- |
| Describes **how** to perform a task | Describes **what** result is required |
| Step-by-step instructions | Expresses the desired outcome |
| `for`, `while` loops | `filter()`, `map()`, `reduce()` |
| More control over execution | Often more readable and concise |

> **Interview Point:** Imperative programming focuses on *how* to achieve a result, whereas declarative programming focuses on *what* result is needed.

### JavaScript Engine vs Runtime Environment

- **JavaScript Engine (V8, SpiderMonkey, JavaScriptCore):** Executes core ECMAScript code. It includes the **Memory Heap**, **Call Stack**, **Parser**, **Interpreter** (V8's *Ignition* produces bytecode), and **JIT (Just-In-Time) Compiler** (V8's *TurboFan* compiles hot functions to optimized machine code).
- **Runtime Environment (Browser vs Node.js):** Wraps the engine with host APIs and an Event Loop.
  - **Browser Runtime:** Provides `window`, `document` (DOM), `fetch`, `localStorage`, `setTimeout`.
  - **Node.js Runtime:** Provides `global`, `fs`, `http`, `process`, `Buffer`, and `libuv` for OS/file/network I/O.

### JavaScript vs ECMAScript vs TypeScript vs Java

- **ECMAScript (ES):** The standardized specification (TC39). **JavaScript** is the implementation of ECMAScript + host APIs.
- **TypeScript:** A statically typed superset of JavaScript that compiles down to plain JavaScript, catching type errors at compile time.
- **Java:** A statically typed, class-based, multi-threaded compiled language (JVM); unrelated to JavaScript beyond historical naming.

---

## Script Loading in HTML: Normal, `async`, and `defer`

| Attribute | Fetching | Execution Timing | Order Guaranteed? | Blocks HTML Parsing? |
| :--- | :--- | :--- | :--- | :--- |
| `<script>` (normal) | Pauses HTML parsing | Immediately after fetch | Yes | Yes |
| `<script async>` | Parallel with HTML | Immediately when downloaded | No | Yes (during execution) |
| `<script defer>` | Parallel with HTML | After HTML parsed, before `DOMContentLoaded` | Yes (document order) | No |

`<script type="module">` behaves like `defer` by default.

---

# Phase 2: Variables and Data Types

## Variables: `var`, `let`, and `const`

- **Declaration:** Creating a variable binding (`let x;`).
- **Initialization:** Assigning its initial value (`x = 10;` or `let x = 10;`).
- **Assignment:** Updating an existing variable (`x = 20;`).

| Feature | `var` | `let` | `const` |
| :--- | :--- | :--- | :--- |
| **Scope** | Function or Global | Block | Block |
| **Hoisting** | Hoisted, initialized to `undefined` | Hoisted, uninitialized (TDZ) | Hoisted, uninitialized (TDZ) |
| **Redeclaration** | Allowed in same scope | `SyntaxError` | `SyntaxError` |
| **Reassignment** | Allowed | Allowed | `TypeError` |
| **Attaches to `window`** | Yes (global non-module) | No | No |

---

## Scope

Scope determines the accessibility and visibility of variables within different parts of your code. JavaScript has global scope, function scope, block scope, and lexical scope.

### Global Scope

Variables or functions declared outside any function or block are in the global scope and are accessible throughout your code.

```javascript
const appName = "Amazon";

function showAppName() {
    console.log(appName); // Output: "Amazon"
}

showAppName();
console.log(appName); // Output: "Amazon"
```

### Function Scope

Variables declared inside a function are local to that function body and cannot be accessed externally.

```javascript
function calculateTotal() {
    const price = 200;
    const quantity = 3;
    console.log(price * quantity); // Output: 600
}

calculateTotal();
// console.log(price); // Throws ReferenceError: price is not defined
```

### Block Scope

A block is code enclosed in curly braces `{ }`, such as inside an `if` statement or a loop. Variables declared with `let` and `const` are block-scoped, whereas `var` is function-scoped or globally scoped.

```javascript
if (true) {
    var a = 10;   // Function-scoped / Global
    let b = 20;   // Block-scoped
    const c = 30; // Block-scoped
}

console.log(a); // Output: 10
// console.log(b); // ReferenceError: b is not defined
// console.log(c); // ReferenceError: c is not defined
```

### Lexical Scope

Lexical scope means that where a function is physically written in the source code determines which surrounding variables that function can access. Inner functions have access to variables in their parent lexical environments.

```javascript
const name = "Peter";

function outer() {
    const place = "Chennai";

    function inner() {
        const age = 25;
        console.log(name);  // Output: "Peter"
        console.log(place); // Output: "Chennai"
        console.log(age);   // Output: 25
    }

    inner();
}

outer();
```

---

## Temporal Dead Zone (TDZ)

The Temporal Dead Zone (TDZ) is the period between entering a scope and the point where a variable declared with `let` or `const` is initialized. Accessing a variable during TDZ throws a `ReferenceError`.

```javascript
// console.log(price); // ReferenceError: Cannot access 'price' before initialization

let price = 200;

console.log(c); // Output: undefined (var is hoisted and initialized to undefined)
var c = 30;
```

---

## Hoisting

Hoisting is JavaScript's default behavior of moving variable and function declarations to the top of their containing scope during compilation. Variable declarations initialized with `var` are hoisted with a value of `undefined`.

```javascript
console.log(hoisting); // Output: undefined
var hoisting = 'hello';
```

Function declarations are fully hoisted with their definitions available:

```javascript
greet(); // Output: "Hello"

function greet() {
    console.log("Hello");
}
```

---

## Shadowing

Variable shadowing occurs when a variable declared within an inner scope (such as a block or function) shares the same name as a variable in an outer scope, temporarily overriding access to the outer variable within that block.

```javascript
let name = "John";

{
    let name = "David"; // Shadows the outer 'name' variable inside this block
    console.log(name);  // Output: "David"
}

console.log(name);      // Output: "John"
```

---

## Loops and Asynchronous Execution

Variable declarations inside loops affect how asynchronously scheduled tasks (like `setTimeout`) capture values across iterations.

### Using `var`

Because `var` is function-scoped and not block-scoped, a single shared variable `i` is mutated across loop iterations. By the time the callbacks execute, the loop has completed.

```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i); // Output: 3, 3, 3
    }, 1000);
}
```

### Using `let`

Because `let` is block-scoped, a new binding for `i` is created for every loop iteration, preserving the expected value in each callback closure.

```javascript
for (let i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i); // Output: 0, 1, 2
    }, 1000);
}
```

---

## Primitive and Reference Types

### Primitive Types

Primitive data types represent immutable, single values stored directly in memory. JavaScript has 7 primitive types:

1. `string`
2. `number`
3. `bigint`
4. `boolean`
5. `undefined`
6. `null`
7. `symbol`

```javascript
const name = "John";     // string
const age = 25;          // number
const price = 100.5;     // number
const isActive = true;   // boolean
const value = undefined; // undefined
const data = null;       // null
const big = 123n;        // bigint
const id = Symbol("id"); // symbol
```

### Primitive Assignment

When copying a primitive value, JavaScript copies the actual value itself (copy-by-value). Modifying one variable does not affect another.

```javascript
let a = 10;
let b = a;

b = 20;

console.log(a); // Output: 10
console.log(b); // Output: 20
```

- Changing `b` does not affect `a`.
- The primitive value was copied independently.

---

## Reference / Object Types

A variable assigned to a reference type holds a memory address (reference) pointing to the object, not the object itself.

1. `Objects`
2. `Arrays`
3. `Functions`
4. `Dates`
5. `Maps`
6. `Sets`

```javascript
const user1 = {
    name: "John",
    age: 25
};
const user2 = user1; // 'user2' copies the memory reference of 'user1'

user2.name = 'peter';

console.log(user1.name); // Output: "peter"
console.log(user2.name); // Output: "peter"
```

- Both variables reference the exact same object in memory.
- JavaScript passes argument values as values, but for objects, that value is the reference itself.

```javascript
const greet = function () {
    console.log("Hello");
};
const map = new Map();
const set = new Set();
const date = new Date();
```

### Difference Between Primitive and Reference Types

- **Primitives:** Assigned and copied by value.
- **Reference Types:** Assigned and copied by reference pointer.

### Reference Equality

```javascript
const a = { name: "John" };
const b = { name: "John" };
const c = a;

console.log(a === b); // Output: false (two distinct memory references)
console.log(a === c); // Output: true  (points to the exact same reference)
```

---

## Equality Comparison: `==` vs `===`

Strict equality checks ensure both value and reference identity.

```javascript
console.log(10 === 10); // Output: true
```

- Primitive values match both type and value.

```javascript
console.log({} === {}); // Output: false
```

- Two distinct object literal references are never strictly equal, even if their structure is identical.

```javascript
const user1 = {
    name: "John",
    age: 25
};
const user2 = user1;

console.log(user1 === user2); // Output: true
```

- Evaluates to `true` because both variables point to the exact same reference location.

> **Note:** `null` is a primitive type, but `typeof null` returns `"object"` due to a historical JavaScript bug.

### `Object.is()`

`Object.is(a, b)` behaves like `===` with two key differences: `Object.is(NaN, NaN)` is `true`, and `Object.is(+0, -0)` is `false`.

```javascript
console.log(NaN === NaN);          // false
console.log(Object.is(NaN, NaN));  // true
console.log(+0 === -0);            // true
console.log(Object.is(+0, -0));    // false
```

### `null` vs `undefined`

| Feature | `undefined` | `null` |
| :--- | :--- | :--- |
| **Meaning** | Declared but not assigned (engine default) | Intentional absence of any object value |
| **`typeof`** | `"undefined"` | `"object"` (legacy quirk) |
| **Numeric coercion** | `NaN` | `0` |
| **`==` vs `===`** | `null == undefined` is `true` | `null === undefined` is `false` |

### `NaN` and `Infinity`

- **`NaN` (Not-a-Number):** Result of invalid math (`"abc" * 2`). Use `Number.isNaN(val)` (does not coerce) instead of global `isNaN(val)` (coerces).
- **`Infinity` / `-Infinity`:** Result of division by zero (`1 / 0`) or numeric overflow. Checked with `Number.isFinite()`.

### Mutable vs Immutable Values

- **Immutable (Primitives):** Strings, numbers, booleans, etc. cannot be altered in place; operations return new values (`str.toUpperCase()` leaves `str` unchanged).
- **Mutable (Objects/Arrays):** Can be modified in place via references unless frozen (`Object.freeze()`).

---

## Type Coercion

Type coercion is the automatic or manual conversion of values from one data type to another.

### Implicit Coercion

JavaScript automatically converts values behind the scenes based on context:

```javascript
console.log("5" + 2);    // Output: "52" (String concatenation)
console.log("5" - 2);    // Output: 3    (Numeric subtraction)
console.log("5" * 2);    // Output: 10   (Numeric multiplication)
console.log("5" / 2);    // Output: 2.5  (Numeric division)
console.log(5 + "2");    // Output: "52" (String concatenation)
console.log(5 - "2");    // Output: 3    (Numeric subtraction)
console.log(true + 1);   // Output: 2    (true becomes 1)
console.log(false + 1);  // Output: 1    (false becomes 0)
```

### Explicit Coercion

Explicit coercion occurs when type conversions are written manually using built-in constructors or functions:

```javascript
// String coercion
console.log(String(123));      // "123"
console.log(String(true));     // "true"
// Number coercion
console.log(Number("123"));    // 123
console.log(Number("10.5"));   // 10.5
console.log(Number("hello"));  // NaN
// Boolean coercion
console.log(Boolean(1));       // true
console.log(Boolean(0));       // false
console.log(Boolean("hello")); // true
console.log(Boolean(""));      // false
```

---

## Abstract Equality (`==`) vs Strict Equality (`===`)

- `==` (Loose Equality): Performs implicit type coercion before comparing values.
- `===` (Strict Equality): Compares both value and data type without performing coercion.

```javascript
console.log(10 == "10");     // Output: true  (coerces string "10" to number 10)
console.log(10 === "10");    // Output: false (compares number vs string)

console.log(true == 1);      // Output: true  (coerces true to 1)
console.log(true === 1);     // Output: false (boolean vs number)

console.log(false == 0);     // Output: true  (coerces false to 0)
console.log(false === 0);    // Output: false (boolean vs number)

console.log(null == undefined);  // Output: true  (special rule in JS specification)
console.log(null === undefined); // Output: false (null vs undefined)

console.log(null == 0);      // Output: false
console.log(null === 0);     // Output: false

console.log("" == false);    // Output: true  (coerces "" and false to 0)
console.log("" === false);   // Output: false (string vs boolean)

const userId = "100";
const selectedId = 100;
console.log(userId == selectedId);  // Output: true
console.log(userId === selectedId); // Output: false

console.log([] == false);    // Output: true  ([] converts to "" then to 0)
console.log([] === false);   // Output: false (object/array vs boolean)

console.log([1] == 1);       // Output: true  ([1] converts to "1" then 1)
console.log([1] === 1);      // Output: false (object/array vs number)

console.log("0" == false);   // Output: true  ("0" converts to 0)
console.log("0" === false);  // Output: false (string vs boolean)

console.log(" " == 0);       // Output: true  (" " converts to 0)
console.log(" " === 0);      // Output: false (string vs number)
```

---

## Truthy and Falsy Values

### Falsy Values

Values that evaluate to `false` when converted to a boolean:

- `false`
- `0`
- `-0`
- `0n`
- `""` (empty string)
- `null`
- `undefined`
- `NaN`

```javascript
console.log(Boolean(0));         // Output: false
console.log(Boolean("0"));       // Output: true
console.log(Boolean(""));        // Output: false
console.log(Boolean(" "));       // Output: true
console.log(Boolean(null));      // Output: false
console.log(Boolean(undefined)); // Output: false
console.log(Boolean([]));        // Output: true
console.log(Boolean({}));        // Output: true
console.log(Boolean(NaN));       // Output: false
```

### Logical NOT Operator (`!`)

Converts a value to its opposite boolean equivalent.

```javascript
console.log(!"hello"); // Output: false
console.log(!0);       // Output: true
console.log(!null);    // Output: true
console.log(![]);      // Output: false
```

### Double NOT Operator (`!!`)

Converts a value explicitly to its corresponding boolean evaluation.

```javascript
console.log(!!"hello"); // Output: true
console.log(!!0);       // Output: false
console.log(!![]);      // Output: true
console.log(!!null);    // Output: false
```

---

## Logical Short-Circuit Operators and Nullish Coalescing

### Logical OR (`||`)

Evaluates operands from left to right and returns the first **truthy** operand. If all are falsy, returns the last operand.

```javascript
const name = "";
const result = name || "Guest";
console.log(result); // Output: "Guest"
```

```javascript
const count = 0;
const result = count || 10;
console.log(result); // Output: 10 (because 0 is falsy)
```

### Nullish Coalescing (`??`)

Evaluates operands from left to right and returns the right-hand operand only if the left-hand operand is `null` or `undefined`.

```javascript
const count = 0;
console.log(count ?? 10); // Output: 0
```

### Logical OR (`||`) vs Nullish Coalescing (`??`)

- `||`: Checks for truthiness (rejects `0`, `""`, `false`, `null`, `undefined`, `NaN`).
- `??`: Checks specifically for `null` or `undefined`.

### Logical AND (`&&`)

Evaluates operands from left to right and returns the first **falsy** operand. If all operands are truthy, returns the last operand.

```javascript
const user = true;
user && console.log("Logged in"); // Output: "Logged in"
```

#### Behavior Summary

- `truthyValue && operand` $\rightarrow$ `operand`
- `falsyValue && operand` $\rightarrow$ `falsyValue`

```javascript
console.log(true && "Hello");  // Output: "Hello"
console.log(false && "Hello"); // Output: false
```

---

## Destructuring

Destructuring syntax extracts values from arrays or properties from objects into distinct variables.

### Object Destructuring

Object properties are matched by key name; variable order does not matter.

```javascript
const user = {
    name: "John",
    age: 25,
    city: "Chennai"
};

const { age = 18, city, name } = user;

console.log(city); // Output: "Chennai"
console.log(name); // Output: "John"

// Renaming variables during destructuring
const { name: userName, age: userAge } = user;

console.log(userName); // Output: "John"
console.log(userAge);  // Output: 25
```

- Destructuring extracts properties into independent variables without mutating or cloning the original object.
- **Renaming Syntax:** `const { keyName: newVariableName } = object;`

### Nested Object Destructuring

```javascript
const user = {
    name: "John",
    address: {
        city: "Chennai",
        country: "India"
    }
};

const { name, address: { city, country } } = user;

console.log(name);    // Output: "John"
console.log(city);    // Output: "Chennai"
console.log(country); // Output: "India"
```

### Rest Property in Destructuring

Collects remaining unextracted object properties into a separate target object.

```javascript
const user = {
    name: "John",
    age: 25,
    city: "Chennai",
    country: "India"
};

const { name, ...rest } = user;

console.log(name); // Output: "John"
console.log(rest); // Output: { age: 25, city: "Chennai", country: "India" }
```

### Array Destructuring

Array items are assigned by index position.

```javascript
const fruits = ["apple", "banana", "orange"];
const [first, second, third] = fruits;

console.log(first);  // Output: "apple"
console.log(second); // Output: "banana"
console.log(third);  // Output: "orange"

// Skipping values using commas and supplying default values
const [a, , b, c = 20] = fruits;

console.log(a); // Output: "apple"
console.log(b); // Output: "orange"
console.log(c); // Output: 20

// Rest elements in array destructuring
const [d, ...rest] = fruits;
console.log(d);    // Output: "apple"
console.log(rest); // Output: ["banana", "orange"]
```

#### Swapping Variables Without Temporary Storage

```javascript
let a = 10;
let b = 20;

[a, b] = [b, a];

console.log(a); // Output: 20
console.log(b); // Output: 10
```

### Function Parameters Destructuring

```javascript
function displayUser({ name, age }) {
    console.log(name);
    console.log(age);
}

displayUser({
    name: "John",
    age: 25
});
```

```javascript
function printNumbers([first, second]) {
    console.log(first);
    console.log(second);
}

printNumbers([10, 20]);
```

---

## Spread Operator

The spread operator (`...`) unpacks elements of an array or properties of an object into individual components.

```javascript
const fruits = ['apple', 'banana'];
const newFruits = [...fruits]; // Shallow copy of array
console.log(newFruits);

const user = {
    name: "John",
    age: 25
};

const copy = { ...user }; // Shallow copy of object
console.log(copy);
```

- When spreading objects with duplicate keys, subsequent keys override earlier values.

---

## Rest Operator

The rest parameter syntax (`...`) collects multiple loose arguments or elements into a single array structure. It must always be placed last in a parameter list or pattern.

```javascript
const numbers = [10, 20, 30, 40];
const [first, ...rest] = numbers;

const user = {
    name: "John",
    age: 25,
    city: "Chennai"
};

const { name, ...details } = user;

console.log(name);    // Output: "John"
console.log(details); // Output: { age: 25, city: "Chennai" }
```

```javascript
function sum(...numbers) {
    return numbers.reduce((total, number) => total + number, 0);
}

console.log(sum(10, 20, 30)); // Output: 60
```

```javascript
function display(first, second, ...rest) {
    console.log(first);  // Output: 10
    console.log(second); // Output: 20
    console.log(rest);   // Output: [30, 40, 50]
}

display(10, 20, 30, 40, 50);
```

## What if we put another parameter after rest?

```javascript
function calculate(...numbers, value) {
    console.log(numbers, value);
}
// SyntaxError
```

### Why?

- Because JavaScript doesn't know how to separate the remaining arguments between numbers and value.

- Rest parameters must be last.

---

## Spread vs Rest

- **Spread:** Expands elements or properties out of an iterable/object.
- **Rest:** Bundles multiple individual elements or parameters together into a single structure.

### Spread Example

```javascript
const numbers = [10, 20, 30];
console.log(...numbers); // Output: 10 20 30
```

### Rest Example

```javascript
const [first, ...rest] = numbers; // 'rest' becomes [20, 30]
```

---

## Template Literals

Template literals are string literals delimited by backtick (`` ` ``) characters, providing support for string interpolation and embedded multiline expressions.

**Syntax:** `` `Hello ${variable}` ``

### Tagged Template Literals

A tag function parses a template literal, receiving an array of static string parts followed by interpolated values (used in `styled-components`, `graphql`, sanitization).

```javascript
function highlight(strings, ...values) {
    return strings.reduce((acc, str, i) => `${acc}${str}${values[i] ? `[${values[i]}]` : ""}`, "");
}

const lang = "JS";
console.log(highlight`Learning ${lang} today!`); // "Learning [JS] today!"
```

---

# Phase 3: Operators and Control Flow

## Operators

### Arithmetic Operators

Used to perform mathematical calculations: `+`, `-`, `*`, `/`, `%`, `**`.

#### Postfix Increment / Decrement

Returns the original value before performing the increment or decrement operation.

```javascript
let a = 10;
console.log(a++); // Output: 10
console.log(a);   // Output: 11

let b = 10;
console.log(b--); // Output: 10
console.log(b);   // Output: 9
```

#### Prefix Increment / Decrement

Increments or decrements the variable value first, then returns the updated value.

```javascript
let a = 10;
console.log(++a); // Output: 11
console.log(a);   // Output: 11

let b = 10;
console.log(--b); // Output: 9
console.log(b);   // Output: 9
```

### Assignment & Compound Assignment Operators

Assign values to variables (`=`) or perform an arithmetic operation and assignment simultaneously (`+=`, `-=`, `*=`, `/=`).

```javascript
let score = 10;
score += 5; // Equivalent to: score = score + 5
console.log(score); // Output: 15
```

### Comparison Operators

Used to evaluate relationships: `<`, `>`, `<=`, `>=`.

### Equality Operators

Used to check value and type conditions: `==`, `===`.

### Logical Operators

Used to combine logical expressions: `&&`, `||`, `!`.

### Ternary Operator

A shorthand conditional expression.

**Syntax:** `condition ? valueIfTrue : valueIfFalse`

### `typeof` Operator

Returns a string indicating the evaluation type of an operand (`typeof [] === "object"`, `typeof fn === "function"`, `typeof null === "object"`).

### `instanceof` Operator

Checks whether a constructor's `prototype` appears anywhere in an object's prototype chain (`[] instanceof Array // true`).

### `in` Operator

Checks whether a property key exists in an object or its prototype chain.

```javascript
const user = {
    name: "John",
    age: 25
};

console.log("name" in user);  // Output: true
console.log("email" in user); // Output: false
```

### `delete` Operator

Removes a property key and its value from an object.

```javascript
const user = {
    name: "John",
    age: 25
};

delete user.age;

console.log(user); // Output: { name: "John" }
```

### Optional Chaining (`?.`)

Reads nested properties safely without causing an error if an intermediate reference is `null` or `undefined`.

```javascript
const user = {
    profile: {
        name: "John"
    }
};

console.log(user.profile?.name); // Output: "John"
console.log(user.profile?.age);  // Output: undefined
```

### Operator Precedence

Simplified order of operations (highest priority to lowest):

1. Grouping: `()`
2. Exponentiation: `**`
3. Multiplication / Division / Modulo: `*`, `/`, `%`
4. Addition / Subtraction: `+`, `-`
5. Relational Comparisons: `<`, `<=`, `>`, `>=`
6. Logical Operators: `&&`, `||`, `??`
7. Conditional Operator: `?:`
8. Assignment: `=`

### Bitwise Operators

Operate on 32-bit signed integers: `&` (AND), `|` (OR), `^` (XOR), `~` (NOT), `<<` (left shift), `>>` (sign-propagating right shift), `>>>` (unsigned right shift).

### `new` Operator Internals

When calling `new Constructor(args)`, JavaScript performs 4 steps:

1. Creates a new empty object `{}`.
2. Links the object's `[[Prototype]]` to `Constructor.prototype`.
3. Binds `this` to the new object and executes `Constructor`.
4. Returns `this` automatically (unless the constructor explicitly returns a non-primitive object).

---

## Control Flow & Loops

### Conditionals (`if / else` and `switch`)

- `if / else if / else` evaluates boolean conditions sequentially.
- `switch` compares an expression against `case` values using **strict equality (`===`)**. Remember `break` to prevent fall-through.

### Loops (`for`, `while`, `do...while`, `for...in`, `for...of`)

- **`for`:** Standard counter loop (`for (let i = 0; i < n; i++)`).
- **`while`:** Checks condition *before* each iteration.
- **`do...while`:** Executes body at least once *before* checking the condition.
- **`break` / `continue`:** `break` exits the loop immediately; `continue` skips to the next iteration.

| Loop | Iterates Over | Works On | Includes Inherited Enumerable Keys? |
| :--- | :--- | :--- | :--- |
| `for...in` | **Enumerable property keys** (strings) | Objects (and arrays, though discouraged) | Yes (use `Object.hasOwn` to filter) |
| `for...of` | **Values** via `[Symbol.iterator]` | Iterables (Arrays, Strings, `Map`, `Set`) | No (throws `TypeError` on plain objects) |

---

# Phase 4: Functions (Complete Coverage)

## Functions

### Function Declarations

A function declaration defines a reusable block of code that performs specific tasks.

```javascript
// Function Definition
function greet() {
    console.log('Hello World!');
}

// Function Execution
greet(); // Output: "Hello World!"
```

### Parameters and Arguments

- **Parameter:** The named variable defined inside the function declaration signature.
- **Argument:** The concrete value passed to the function when invoked.

```javascript
function greet(name) { // 'name' is the parameter
    console.log(name);
}

greet("John"); // "John" is the argument
```

### Return Statement

```javascript
function add(a, b) {
    return a + b;
}

const result = add(10, 20);
console.log(result); // Output: 30
```

- Calculates and passes the result back to the calling context.
- Execution terminates immediately once JavaScript encounters a `return` statement.

```javascript
function test() {
    console.log("A");
    return;
    console.log("B"); // Unreachable code
}

test(); 
// Output: "A"
```

### Default Parameters

Assigns fallback values to function parameters if arguments are omitted or passed as `undefined`.

```javascript
function greet(name = "Guest") {
    return `Hello ${name}`;
}

console.log(greet("John"));    // Output: "Hello John"
console.log(greet());          // Output: "Hello Guest"
console.log(greet(undefined)); // Output: "Hello Guest"
console.log(greet(null));      // Output: "Hello null" (null is treated as an explicit value)
```

### Outer Scope Access

Functions have access to variables declared in their parent or outer lexical scopes.

```javascript
const name = 'John';

function greet() {
    return `Hello ${name}`;
}

console.log(greet()); // Output: "Hello John"
```

Locally declared variables shadow identically named variables in the outer scope:

```javascript
const name = "John";

function greet() {
    const name = "David";
    console.log(name);
}

greet(); // Output: "David"
```

### Functions Returning Functions

In JavaScript, functions are first-class values and can be returned from other functions.

```javascript
function greet() {
    return function () {
        console.log("Hello World!");
    };
}

const greetUser = greet();
greetUser(); // Output: "Hello World!"
```

### First-Class Functions

Functions can be assigned to variables, passed as arguments, or returned from other functions.

```javascript
function greet() {
    console.log("Hello World!");
}

const greetFn = greet;
greetFn(); // Output: "Hello World!"
```

---

## Function Expressions

A function expression creates a function assigned directly to a variable. Variable declarations with expressions are hoisted, but their assignment values are not initialized until evaluation.

```javascript
const greet = function () {
    console.log("Hello");
};

greet(); // Output: "Hello"
```

### Function Expression as a Callback

```javascript
const numbers = [1, 2, 3];

const doubled = numbers.map(function (number) {
    return number * 2;
});
```

---

## Arrow Functions

Arrow functions provide a concise syntax for writing function expressions introduced in ES6.

```javascript
// Explicit Return
const add = (a, b) => {
    return a + b;
};

// Implicit Return
const addImplicit = (a, b) => a + b;

// Implicit Return of Object Literal
const getUser = () => ({
    name: "John"
});
```

### Lexical `this` Binding in Arrow Functions

Arrow functions do not define their own `this` context. Instead, they inherit `this` lexically from their enclosing parent execution context.

```javascript
const user = {
    name: "peter",
    greet: function () {
        return `Hello ${this.name}`;
    }
};

console.log(user.greet()); // Output: "Hello peter"
```

- In regular function methods, `this` refers to the invoking object context (`user`).

```javascript
const user = {
    name: "John",
    greet: () => {
        console.log(this.name);
    }
};

user.greet(); // Output: undefined
```

- Arrow functions do not bind their own `this` to `user`; they look up `this` in the outer lexical scope (e.g., global object or module context), where `name` is undefined.

```javascript
const user = {
  name: "John",

  greet: function () {
    setTimeout(() => {
      console.log(this.name);
    }, 1000);
  }
};

user.greet(); // Output after 1 second: "John"
```

``` javascript
user.greet()
     │
     ▼
greet()  ← normal function
     │
     │ this = user
     │
     ▼
arrow function
     │
     │ inherits this
     ▼
this = user
```

---

## Normal Functions vs Arrow Functions & Tail Call Optimization

| Feature | Normal Function | Arrow Function |
| :--- | :--- | :--- |
| **`this` binding** | Dynamic (determined by call site) | Lexical (inherited from enclosing scope) |
| **`arguments` object** | Available | Not available (use rest `...args`) |
| **Constructor (`new`)** | Can be called with `new` | Throws `TypeError` |
| **Hoisting** | Declarations are hoisted | Not hoisted (depends on `var`/`let`/`const`) |

### Tail Call Optimization (TCO)

When a function's final action is returning the result of another function call (`return factorial(n - 1, n * acc)`), TCO allows reusing the current stack frame instead of growing the Call Stack. Note: ES6 specifies TCO in strict mode, though in practice only Safari/JavaScriptCore implements it (V8 does not).

---

## Callback Functions

A callback function is a function passed as an argument into another function, intended to be executed at a later point in time.

```javascript
const greet = () => console.log('hello');

function execute(callback) {
    callback();
}

execute(greet); // Output: "hello"
```

- When `greet` is defined, it is a standard function.
- When `greet` is passed into `execute`, it acts as a callback.
- `execute` is a Higher-Order Function because it accepts a function as an argument.

```text
execute  → Higher-Order Function (accepts callback)
callback → Parameter receiving the passed function
greet    → Callback function passed into execute
```

### Passing Arguments to Callbacks

```javascript
function processUser(name, callback) {
    callback(name);
}

function greet(name) {
    console.log(`Hello ${name}`);
}

processUser("David", greet); // Output: "Hello David"
```

> **Important:** Do not invoke the function with parentheses `()` when passing it as an argument (pass `greet`, not `greet()`). Adding `()` invokes the function immediately and passes its return value instead of the function reference.

---

## Higher-Order Functions

A Higher-Order Function (HOF) is a function that does at least one of the following:

1. Accepts one or more functions as arguments (e.g., accepting callbacks).
2. Returns a function as its result.

### Accepting a Function as an Argument

```javascript
function execute(callback) {
    callback();
}
```

### Returning a Function

```javascript
function createGreeting() {
    return function () {
        console.log("Hello!");
    };
}

const greet = createGreeting();
greet(); // Output: "Hello!"
```

### Callback vs Higher-Order Function

```text
Callback Function
   ↓
A function passed into another function as an argument

Higher-Order Function
   ↓
A function that accepts another function as an argument, or returns a function
```

---

## Pure and Impure Functions

### Pure Functions

A pure function is a function that satisfies two conditions:

1. **Deterministic:** Always returns the same output for the identical set of inputs.
2. **No Side Effects:** Does not read or modify any state or variables outside its scope (no external mutations, no I/O side effects).

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(10, 20)); // Output: 30
console.log(add(10, 20)); // Output: 30
console.log(add(10, 20)); // Output: 30
```

### Impure Functions

An impure function depends on external state outside its parameters or modifies variables and data structures outside its own scope. Its return value can change even with identical inputs.

```javascript
let tax = 0.18;

function calculatePrice(price) {
    return price + (price * tax);
}

console.log(calculatePrice(100)); // Output: 118

// If the external state changes:
tax = 0.20;
console.log(calculatePrice(100)); // Output: 120
```

### Pure vs Impure Functions Comparison

| Pure Functions | Impure Functions |
| :--- | :--- |
| Same input always produces the same output | Output can vary for the same inputs |
| Depends exclusively on its parameter arguments | Depends on external state / variables |
| Causes no external mutations or side effects | Can modify external state / variables |
| Predictable and deterministic | Less predictable |
| Easy to unit test and reason about | Harder to test due to external dependencies |
| Easy to reuse and cache (memoization) | Can have hidden coupling and dependencies |

---

## Closures

A closure is created when an inner function retains access to variables from its outer (enclosing) lexical scope, even after that outer function has finished executing and was removed from the call stack.

```javascript
function outer() {
    const message = "Hello";
    
    function inner() {
        console.log(message);
    }
    
    return inner;
}

const res = outer(); // 'outer' completes its execution
res(); // Output: "Hello" ('inner' retains access to 'message')
```

### Function Factory Using Closures

```javascript
const calculate = (mul) => {
    return (val) => val * mul;
};

const triple = calculate(3);
console.log(triple(12)); // Output: 36
```

---

## IIFE (Immediately Invoked Function Expressions)

An IIFE is a function that is executed immediately upon its definition.

### Syntax

Wrapping the function inside parentheses `(...)` turns it into an expression, and appending `()` executes it immediately:

```javascript
(function () {
    console.log("Hello");
})();

// Alternative valid syntax:
(function () {
    console.log("Hello");
}());
```

### IIFE with Parameters

```javascript
(function (name) {
    console.log(`Hello ${name}`);
})("John"); // Output: "Hello John"
```

### Returning Values from an IIFE

```javascript
const result = (function () {
    return 10 + 20;
})();

console.log(result); // Output: 30

const res = (function (a) {
    return a * a;
}(3));

console.log(res); // Output: 9
```

### Preventing Scope Pollution

Variables declared inside an IIFE remain contained within its scope and do not pollute or collide with the global namespace:

```javascript
var name = 'Peter';

(function () {
    var name = 'John';
    console.log(name); // Output: "John"
})();

console.log(name); // Output: "Peter"
```

### Arrow Function IIFE

```javascript
var name = 'Peter';

(() => {
    var name = 'John';
    console.log(name); // Output: "John"
})();

console.log(name); // Output: "Peter"
```

---

## Recursion

Recursion is a programming technique where a function calls itself to break down a complex problem into smaller, self-similar sub-problems until reaching a termination condition known as the **base case**.

### Key Components of Recursion

1. **Base Case:** The condition under which the function stops calling itself and returns a result directly. Without a base case, recursion continues indefinitely, causing a `RangeError: Maximum call stack size exceeded` (stack overflow).
2. **Recursive Step:** The part where the function calls itself with modified input, progressing closer to the base case.

### Example

```javascript
function count(num) {
    // Base case: Stop when num exceeds 5
    if (num > 5) {
        return;
    }

    console.log(num);

    // Recursive call with incremented value
    count(num + 1);
}

count(1);
// Output:
// 1
// 2
// 3
// 4
// 5
```

### Recursion vs Iteration

- **Recursion** can make complex nested structures (like tree traversal, nested objects, and divide-and-conquer algorithms) cleaner and easier to read.
- **Iteration** (loops) is typically more memory-efficient in JavaScript because each recursive call creates a new execution stack frame.

---

## The `this` Keyword

The `this` keyword refers to the execution context in which the current function is executed. How `this` is evaluated depends on how the function is invoked, not where it is defined (with the exception of arrow functions).

### Method Invocation

When a regular function is invoked as a method of an object, `this` refers to the object preceding the dot:

```javascript
const user = {
    name: "John",
    greet() {
        console.log(this.name);
    }
};

user.greet(); // Output: "John"
```

Sharing functions across multiple objects binds `this` to the object currently calling the function:

```javascript
function greet() {
    console.log(this.name);
}

const user1 = { name: "John", greet };
const user2 = { name: "Sam", greet };

user1.greet(); // Output: "John"
user2.greet(); // Output: "Sam"
```

### `this` in Regular Functions

For a plain, standalone function call (`greet()`), `this` depends on the execution mode:

- **Non-Strict Mode (Classic script):** `this` defaults to the global object (`window` in browsers, `global` in Node.js).
- **Strict Mode (`"use strict"`):** `this` remains `undefined`.
- **ES Modules:** Modules run in strict mode by default, so `this` is `undefined`.

```javascript
function showThis() {
    console.log(this);
}

showThis(); // Output: window (non-strict browser) or undefined (strict mode / ES modules)
```

#### Losing `this` Context (Detached Methods)

Extracting an object method and calling it as a standalone function disconnects `this` from the original object:

```javascript
const user = {
    name: "John",
    greet() {
        console.log(this.name);
    }
};

const greetFunction = user.greet;

// greetFunction();
// In strict mode: TypeError: Cannot read properties of undefined (reading 'name')
// In non-strict mode: undefined (looks up window.name)
```

### `this` in Arrow Functions

Arrow functions do **not** have their own `this` binding. Instead, they capture `this` lexically from their surrounding enclosing scope at definition time.

#### Arrow Function on Object Literal

```javascript
const user = {
    name: "John",
    greet: () => {
        console.log(this.name);
    }
};

user.greet(); // Output: undefined (inherits this from surrounding global/module scope)
```

#### Arrow Function Inside a Regular Method

When nested inside a method or callback, an arrow function retains the outer method's `this`:

```javascript
const user = {
    name: "John",
    greet() {
        const sayName = () => {
            console.log(this.name);
        };
        sayName();
    }
};

user.greet(); // Output: "John"
```

#### Arrow Function in Asynchronous Callbacks

```javascript
const user = {
    name: "John",
    greetLater() {
        setTimeout(() => {
            console.log(this.name);
        }, 100);
    }
};

user.greetLater(); // Output: "John" (after 100ms)
```

### `this` in Constructor Functions

When invoking a function with the `new` keyword, JavaScript automatically creates a fresh blank object and binds `this` to that new instance:

```javascript
function User(name) {
    this.name = name;
}

const user1 = new User("John");
console.log(user1.name); // Output: "John"
```

---

## Explicit Binding: `call()`, `apply()`, and `bind()`

JavaScript provides explicit binding methods on `Function.prototype` to control what `this` refers to during function execution.

### `call()`

Calls a function immediately with a specified `this` value and arguments provided individually (comma-separated).

**Syntax:**

```javascript
func.call(thisArg, arg1, arg2, /* ..., */ argN);
```

```javascript
function introduce(city, role) {
    console.log(`${this.name} is from ${city} and works as ${role}`);
}

const user = {
    name: "John"
};

introduce.call(user, "Bangalore", "Developer");
// Output: "John is from Bangalore and works as Developer"
```

#### Reusing Methods Across Objects

```javascript
function greet() {
    console.log(`Hello, ${this.name}`);
}

const user1 = { name: "John" };
const user2 = { name: "Sam" };

greet.call(user1); // Output: "Hello, John"
greet.call(user2); // Output: "Hello, Sam"
```

#### Calling Prototype Methods Explicitly

```javascript
function User(name) {
    this.name = name;
}

User.prototype.greet = function () {
    console.log(`Hello, ${this.name}`);
};

const user1 = new User("John");
const user2 = new User("Sam");

User.prototype.greet.call(user1); // Output: "Hello, John"
User.prototype.greet.call(user2); // Output: "Hello, Sam"
```

### `apply()`

Calls a function immediately with a specified `this` value, but accepts arguments as a single array (or array-like object).

**Syntax:**

```javascript
func.apply(thisArg, [argsArray]);
```

```javascript
function introduce(city, role) {
    console.log(`${this.name} is from ${city} and works as ${role}`);
}

const user = {
    name: "John"
};

introduce.apply(user, ["Bangalore", "Developer"]);
// Output: "John is from Bangalore and works as Developer"
```

### `bind()`

Does **not** execute the function immediately. Instead, it returns a **new function** with its `this` context permanently bound to the provided object, along with optional preset arguments.

**Syntax:**

```javascript
const boundFunc = func.bind(thisArg, arg1, /* ..., */ argN);
```

```javascript
const user = {
    name: "Alex",
    greet() {
        console.log(`Hello, ${this.name}`);
    }
};

const greetFn = user.greet;
// greetFn(); // Throws TypeError in strict mode because 'this' is lost

// Permanently binding 'user' as 'this'
const boundGreet = user.greet.bind(user);
boundGreet(); // Output: "Hello, Alex"
```

#### Partial Application with `bind()`

You can preset initial arguments when binding:

```javascript
function introduce(city, role) {
    console.log(`${this.name} - ${city} - ${role}`);
}

const user = { name: "Sam" };

// Preset city as "Chennai"
const introduceSam = introduce.bind(user, "Chennai");

// Supply remaining argument later
introduceSam("Developer"); // Output: "Sam - Chennai - Developer"
```

### Comparison: `call()` vs `apply()` vs `bind()`

| Method | Execution | Argument Passing | Return Value |
| :--- | :--- | :--- | :--- |
| `call()` | Executes immediately | Comma-separated list (`arg1, arg2`) | Result of the function call |
| `apply()` | Executes immediately | Array or array-like (`[arg1, arg2]`) | Result of the function call |
| `bind()` | Does not execute immediately | Comma-separated list (preset or subsequent) | A new function with bound `this` |

---

## Currying

Currying is a functional programming technique where a function that takes multiple arguments is transformed into a sequence of nested functions, each accepting a single argument.

```javascript
function add(a) {
    return (b) => {
        return (c) => a + b + c;
    };
}

console.log(add(1)(2)(3)); // Output: 6
```

### Infinite Currying & Partial Application

```javascript
function sum(a) {
    return (b) => (b !== undefined ? sum(a + b) : a);
}
console.log(sum(1)(2)(3)(4)()); // Output: 10
```

- **Currying** transforms `f(a, b, c)` into `f(a)(b)(c)`.
- **Partial Application** fixes a few arguments now and returns a function taking the remaining arguments (`fn.bind(null, arg1)`).

---

## Function Composition (`pipe` & `compose`)

- **`pipe`:** Executes functions left-to-right.
- **`compose`:** Executes functions right-to-left.

```javascript
const pipe = (...fns) => (val) => fns.reduce((acc, fn) => fn(acc), val);
const compose = (...fns) => (val) => fns.reduceRight((acc, fn) => fn(acc), val);

const add5 = (x) => x + 5;
const double = (x) => x * 2;
console.log(pipe(add5, double)(10));    // 30
console.log(compose(add5, double)(10)); // 25
```

---

## Memoization

Memoization caches the return value of a pure function based on its arguments so repeated calls return immediately without recomputing.

```javascript
function memoize(fn) {
    const cache = new Map();
    return function (...args) {
        const key = JSON.stringify(args);
        if (cache.has(key)) return cache.get(key);
        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}
```

---

# Phase 5: Execution Context and JavaScript Internals

## Execution Context

An Execution Context is an environment created by JavaScript to transform and execute code. It keeps track of variables, functions, outer scope references, and `this` binding.

### Types of Execution Contexts

1. **Global Execution Context (GEC):** Created by default for executing top-level script code.
2. **Function Execution Context (FEC):** Created every time a function is invoked.
3. **Eval Execution Context:** Created when code runs inside `eval()` (avoid in production due to security/performance issues).

### Lexical Environment vs Variable Environment

- **Lexical Environment:** Holds `let`, `const`, and function bindings for block/function scopes, plus a reference to the outer lexical environment (forming the **Scope Chain**).
- **Variable Environment:** Specifically tracks `var` declarations within the function/global scope.

### V8 Engine Internals & Optimization

1. **Parser:** Converts source code into an Abstract Syntax Tree (AST).
2. **Ignition (Interpreter):** Compiles AST into bytecode and starts executing immediately.
3. **TurboFan (JIT Compiler):** Profiles "hot" functions and compiles them into optimized machine code.
4. **Hidden Classes (Shapes) & Inline Caching:** V8 assigns internal shapes to objects with identical property layouts to optimize property lookups.
5. **Deoptimization:** If a function later receives unexpected types/shapes, TurboFan bails out back to Ignition bytecode.

### Garbage Collection Algorithms

- **Mark-and-Sweep (Modern JS):** Starts from roots (`window`/`global`, active Call Stack), marks all reachable objects, and sweeps unreachable ones. Handles circular references cleanly.
- **Reference Counting (Legacy):** Tracks reference counts per object; fails on circular references (causes memory leaks).

### Phases of Execution Context

Each context passes through two phases:

1. **Creation Phase:** Memory space is set up for variables and functions (hoisting occurs; `var` variables are set to `undefined`).
2. **Execution Phase:** Code is executed line by line, assigning values and invoking functions.

---

## Call Stack and Stack Overflow

### Call Stack

The Call Stack is a LIFO (Last-In, First-Out) data structure used by JavaScript to track the execution contexts created by function calls.

```javascript
function first() {
    console.log("First start");
    second();
    console.log("First end");
}

function second() {
    console.log("Second");
}

first();

// Output:
// First start
// Second
// First end
```

### Stack Overflow

Occurs when the call stack exceeds its maximum stack size limit, typically caused by unhandled infinite recursion.

```javascript
function repeat() {
    repeat(); // Throws RangeError: Maximum call stack size exceeded
}

repeat();
```

---

## Memory Management and Garbage Collection

JavaScript automatically manages memory allocation, usage, and deallocation through runtime memory mechanisms and garbage collection.

### Memory Lifecycle

1. **Allocation:** JavaScript allocates system memory when values, objects, or variables are declared.
2. **Usage:** The application reads, writes, and operates on values in memory.
3. **Release:** Memory that is no longer needed or reachable is released back to the operating system.

```javascript
let username = "John"; // Allocates memory for string
username = "David";    // Allocates memory for new string; previous string becomes candidate for GC
```

> [!NOTE]
> Reassigning a variable does not instantly purge the old value from memory; it simply removes that specific reference.

### Memory Architecture: Stack vs Heap

- **Call Stack:** Stores function execution frames, local execution contexts, and primitive values or object memory addresses (references). Managed via LIFO.
- **Memory Heap:** Unstructured pool of memory where objects, arrays, and functions are dynamically allocated.

### Garbage Collection (GC)

Garbage collection is an automatic runtime background process that identifies and reclaims memory allocated to objects that are no longer **reachable** by the application.

- **Reachable Objects:** Values accessible directly from root references (global variables, local variables in the current call stack) or indirectly through other reachable objects.
- **Unreachable Objects:** Objects that cannot be reached through any active reference chain from root references. These are safely reclaimed by the garbage collector.

```javascript
let user = { name: "John" };
let anotherUser = user;

user = null; // Removes reference from 'user'
```

- Both `user` and `anotherUser` initially referenced the same object in the heap.
- Setting `user = null` removes only one reference.
- Because `anotherUser` still references the object, it remains **reachable** and is **not** garbage collected.

### Memory Leaks

A **memory leak** occurs when an application retains references to memory that is no longer needed, preventing the garbage collector from reclaiming it.

#### Common Causes of Memory Leaks

1. **Unbounded Data Accumulation (Global Caches/Arrays):**

   ```javascript
   const data = [];

   function storeData() {
       data.push(new Array(10000).fill("Hello"));
   }

   storeData();
   storeData();
   storeData();
   ```

2. **Forgotten Event Listeners:**

   ```javascript
   function setup() {
       const user = { name: "John" };

       // If listener is never removed, 'user' remains retained in memory through the callback closure
       window.addEventListener("resize", function () {
           console.log(user.name);
       });
   }
   ```

3. **Uncleared Timers and Intervals:** Unstopped `setInterval()` or `setTimeout()` callbacks holding closures over outer variables.

#### Preventing Memory Leaks

- **Remove Event Listeners:** Call `removeEventListener()` when components unmount or event listeners are no longer needed.
- **Clear Timers:** Always cancel timers using `clearTimeout()` or `clearInterval()`.
- **Avoid Global Scope Pollution:** Scope variables locally and avoid unneeded long-lived collections.
- **Nullify Obsolete References:** Clean up entries from caches, arrays, maps, and subscriptions when done.

---

# Phase 6: Asynchronous JavaScript

## Asynchronous JavaScript

### Callback Hell

Callback Hell occurs when multiple nested asynchronous callbacks make code hard to read, maintain, and debug.

```javascript
function stepOne(callback) {
    setTimeout(() => {
        console.log("Step 1");
        callback();
    }, 1000);
}

function stepTwo(callback) {
    setTimeout(() => {
        console.log("Step 2");
        callback();
    }, 1000);
}

// Nested call structure (Pyramid of Doom)
stepOne(() => {
    stepTwo(() => {
        console.log("All steps finished");
    });
});
```

---

## Promises

A `Promise` is an object representing the eventual completion or failure of an asynchronous operation.

### Promise States

1. **Pending:** Initial state; operation in progress.
2. **Fulfilled:** Operation completed successfully (`resolve()`).
3. **Rejected:** Operation failed (`reject()`).

```javascript
const paymentPromise = new Promise((resolve, reject) => {
    const paymentSuccess = true;
    if (paymentSuccess) {
        resolve("Payment completed");
    } else {
        reject("Payment failed");
    }
});

paymentPromise
    .then((data) => {
        console.log(data); // Output: "Payment completed"
    })
    .catch((err) => {
        console.error(err);
    })
    .finally(() => {
        console.log("Payment process finished."); // Executes regardless of outcome
    });
```

### Promise Chaining

Promise chaining allows sequential execution of asynchronous operations while avoiding nested callbacks. Each `.then()` returns a new Promise.

```javascript
Promise.resolve(10)
    .then((price) => {
        console.log(price); // Output: 10
        return price * 2;
    })
    .then((result) => {
        console.log(result); // Output: 20
        return result + 5;
    })
    .then((finalResult) => {
        console.log(finalResult); // Output: 25
    })
    .catch((error) => {
        console.error("Error occurred:", error.message);
    });
```

---

## Async / Await

`async/await` is modern ES8 syntax built on top of Promises that allows asynchronous code to be written in a cleaner, synchronous style.

- Marking a function with `async` ensures it always returns a Promise.
- The `await` keyword pauses execution inside an `async` function until the Promise settles (resolves or rejects).

```javascript
function processPayment() {
    return Promise.resolve("Payment processed");
}

async function getOrder() {
    const result = await processPayment();
    console.log(result); // Output: "Payment processed"
}

getOrder();
```

### Error Handling with `async/await`

```javascript
function processPayment() {
    return Promise.reject(new Error("Payment declined"));
}

async function checkout() {
    try {
        const result = await processPayment();
        console.log(result);
    } catch (error) {
        console.error(error.message); // Output: "Payment declined"
    }
}

checkout();
```

### Sequential vs Parallel Execution

- **Sequential Execution:** Calls operations step-by-step using consecutive `await` statements.
- **Parallel Execution:** Initiates multiple operations simultaneously using combinators like `Promise.all()`.

---

## Promise Combinators

Promise combinators allow concurrent handling of multiple Promises simultaneously.

### `Promise.all()`

Waits for **all** input Promises to fulfill. Returns an array of resolved values preserving input order.

- **Short-circuiting:** Rejects immediately if **any** input Promise rejects.

```javascript
const orderStatus = Promise.resolve("Order Placed");
const paymentStatus = Promise.resolve("Payment Completed");
const deliveryStatus = Promise.resolve("Order Delivered");

Promise.all([orderStatus, paymentStatus, deliveryStatus])
    .then((data) => console.log(data));
// Output: ['Order Placed', 'Payment Completed', 'Order Delivered']
```

### `Promise.allSettled()`

Waits until **all** Promises settle (either fulfilled or rejected). Never short-circuits.

- **Return Value:** Returns an array of outcome objects with `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }`.

```javascript
const restaurant = Promise.resolve("Restaurant loaded");
const menu = Promise.reject(new Error("Menu loading failed"));
const coupons = Promise.resolve("Coupons loaded");

Promise.allSettled([restaurant, menu, coupons])
    .then((results) => console.log(results));
```

### `Promise.race()`

Returns a Promise that settles as soon as the **first** Promise settles (whether fulfilled or rejected).

```javascript
const taskA = new Promise((resolve) => setTimeout(() => resolve("A completed"), 300));
const taskB = new Promise((resolve) => setTimeout(() => resolve("B completed"), 100));

Promise.race([taskA, taskB])
    .then((result) => console.log(result)); // Output: "B completed"
```

### `Promise.any()`

Returns a Promise that resolves as soon as the **first successful** (fulfilled) Promise resolves.

- Ignores rejections unless **all** input Promises reject, in which case it throws an `AggregateError`.

```javascript
const taskA = Promise.reject(new Error("Failed"));
const taskB = new Promise((resolve) => setTimeout(() => resolve("Success B"), 200));

Promise.any([taskA, taskB])
    .then((result) => console.log(result)); // Output: "Success B"
```

### Promise Combinators Summary

| Method | Settles When... | Fulfills When... | Rejects When... |
| :--- | :--- | :--- | :--- |
| `Promise.all()` | All fulfill OR any rejects | All promises fulfill | Any promise rejects |
| `Promise.allSettled()` | All promises settle | All promises settle | Never rejects |
| `Promise.race()` | First promise settles | First promise fulfills | First promise rejects |
| `Promise.any()` | First fulfills OR all reject | First promise fulfills | All promises reject (`AggregateError`) |

---

## Error Handling

Error handling prevents runtime failures from crashing applications using standard `try...catch...finally` blocks or throwing custom errors.

### Common Standard JavaScript Error Types

- **`ReferenceError`:** Occurs when referencing an undeclared variable.
- **`TypeError`:** Occurs when executing an invalid operation on an incompatible type.
- **`SyntaxError`:** Occurs when writing invalid syntax.
- **`RangeError`:** Occurs when a value falls outside allowable numeric limits.

### `try...catch` and Throwing Errors

```javascript
const checkAge = (age) => {
    if (age < 18) {
        throw new Error("You must be at least 18");
    }
    return "Access granted";
};

try {
    console.log(checkAge(16));
} catch (error) {
    console.error(error.message); // Output: "You must be at least 18"
} finally {
    console.log("Age verification completed."); // Always executes
}
```

### Custom Error Classes & Error `cause`

```javascript
class HttpError extends Error {
    constructor(message, statusCode, options) {
        super(message, options); // Supports { cause } (ES2022)
        this.name = "HttpError";
        this.statusCode = statusCode;
    }
}
```

---

## Event Loop and Concurrency Model

JavaScript executes code in a single-threaded runtime using an Event Loop mechanism to handle non-blocking asynchronous operations.

### Key Components

1. **Call Stack:** Executes synchronous functions sequentially (LIFO).
2. **Web/Node APIs:** Environment features handling background tasks like timers (`setTimeout`), HTTP requests (`fetch`), and DOM events.
3. **Task Queue (Macrotask Queue):** Holds ready callbacks from timers (`setTimeout`, `setInterval`), I/O, and UI events (FIFO).
4. **Microtask Queue:** Holds high-priority callbacks like Promise reactions (`.then()`, `.catch()`, `.finally()`), `queueMicrotask()`, and `async/await` continuations.

### Execution Priority & Browser Rendering

1. Synchronous code in the Call Stack executes to completion.
2. The Event Loop drains **all items in the Microtask Queue** completely (including microtasks queued by other microtasks).
3. If a frame is due (~16.6ms at 60Hz), the browser runs **`requestAnimationFrame`** callbacks and performs **Layout & Paint**.
4. The Event Loop picks the oldest task from the Macrotask Queue (`setTimeout`, `setInterval`, I/O, UI events) and pushes it onto the Call Stack.

```javascript
console.log("Start");
setTimeout(() => console.log("Timer (Macrotask)"), 0);
requestAnimationFrame(() => console.log("rAF (Before Paint)"));
queueMicrotask(() => console.log("queueMicrotask (Microtask)"));
Promise.resolve().then(() => console.log("Promise (Microtask)"));
console.log("End");
```

### Browser Event Loop vs Node.js Event Loop

- **Browser:** Macrotask Queue + Microtask Queue + Rendering (`requestAnimationFrame`).
- **Node.js (`libuv`):** Multi-phase loop (**Timers** → **Pending Callbacks** → **Idle/Prepare** → **Poll** → **Check (`setImmediate`)** → **Close Callbacks**). `process.nextTick()` runs *before* the Promise microtask queue after each phase.

### Timers & Callback Risks

- **`setTimeout` / `setInterval`:** Minimum delay is not guaranteed (depends on Call Stack/event loop availability); `setInterval` can overlap if callbacks take longer than the interval.
- **Inversion of Control:** Passing a callback to third-party code surrenders control over *when* and *how many times* it is called (solved by Promises).

---

## Advanced Async Patterns & Workers

### `fetch()`, `AbortController`, and Race Conditions

`fetch()` only rejects on network failures, **not** on HTTP `404`/`500` responses. Always check `response.ok`, and use `AbortController` to cancel stale requests and avoid **race conditions** (e.g., fast typing in a search input).

```javascript
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 5000);

async function fetchUser(id) {
    try {
        const res = await fetch(`/api/users/${id}`, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return await res.json();
    } finally {
        clearTimeout(timeoutId);
    }
}
```

### Retry with Exponential Backoff & Concurrency Pool

```javascript
async function retryWithBackoff(fn, retries = 3, delay = 300) {
    try {
        return await fn();
    } catch (err) {
        if (retries <= 0) throw err;
        await new Promise((r) => setTimeout(r, delay));
        return retryWithBackoff(fn, retries - 1, delay * 2);
    }
}

async function promisePool(tasks, limit = 2) {
    const results = [];
    const executing = new Set();
    for (const task of tasks) {
        const p = Promise.resolve().then(() => task());
        results.push(p);
        executing.add(p);
        const clean = () => executing.delete(p);
        p.then(clean, clean);
        if (executing.size >= limit) await Promise.race(executing);
    }
    return Promise.all(results);
}
```

### Web Workers, Service Workers, and Shared Workers

- **Web Worker:** Runs CPU-heavy JS in a separate background thread (`postMessage`), with **no DOM access**.
- **Service Worker:** Acts as a network proxy between the browser and network (offline caching, push notifications, PWA).
- **Shared Worker:** Background worker shared across multiple browser tabs/windows from the same origin.

---

# Phase 7: Objects and Object-Oriented JavaScript

## Object Methods

A function stored as a property of an object is called a method. When called as an object method, the `this` keyword refers to the object itself.

```javascript
const user = {
    name: 'Peter',
    greet: function () {
        return `Hi ${this.name}!`;
    }
};

console.log(user.greet()); // Output: "Hi Peter!"
```

### ES6 Method Shorthand Syntax

```javascript
const calculator = {
    // Shorthand method syntax
    add(a, b) {
        return a + b;
    },

    multiply(a, b) {
        return a * b;
    }
};

console.log(calculator.add(10, 20));      // Output: 30
console.log(calculator.multiply(10, 20)); // Output: 200
```

### Method Chaining

Methods can return `this` (the object reference), enabling consecutive method calls to be chained together in a single statement.

```javascript
const user = {
    name: 'Peter',
    age: 30,
    greet: function () {
        return `Hi ${this.name}!`;
    },
    setName(name) {
        this.name = name;
        return this; // Return object instance for chaining
    },
    setAge(age) {
        this.age = age;
        return this; // Return object instance for chaining
    }
};

user.setName("John").setAge(25);
console.log(user); // Output: { name: 'John', age: 25, greet: [Function: greet], setName: [Function: setName], setAge: [Function: setAge] }
```

---

## Copying Objects

### Reference Assignment

```javascript
const user = {
    name: "John",
    address: {
        city: "Chennai"
    }
};

const copy = user;
```

- Modifying `copy` mutates `user` because no duplicate object was created.

### Shallow Copy

A shallow copy duplicates top-level properties. However, nested object properties remain shared references. Shallow copies can be created using `{ ...obj }`, `Object.assign()`, `[...arr]`, or `slice()`.

```javascript
const user = {
    name: "John",
    address: {
        city: "Chennai"
    }
};

const copy = { ...user };
copy.name = "David";

console.log(user.name); // Output: "John"
```

#### Nested Object Behavior in Shallow Copy

```javascript
const user = {
    name: "John",
    address: {
        city: "Chennai"
    }
};

const copy = { ...user };

copy.address.city = "Bangalore";
console.log(user.address.city); // Output: "Bangalore"
```

- Spread operator (`...`) creates a shallow duplicate. Top-level primitive properties are separated, but nested levels remain linked by reference.

### Deep Copy

A deep copy recursively duplicates every level of an object structure, breaking all shared memory references.

```javascript
const user = {
    name: "John",
    address: {
        city: "Chennai"
    }
};

const copy = structuredClone(user);
copy.address.city = "Bangalore";

console.log(user.address.city); // Output: "Chennai"
```

---

## Object Internals, Descriptors, and Immutability

### Object Inspection & Conversion

- `Object.keys(obj)` / `Object.values(obj)` / `Object.entries(obj)`: Own enumerable string-keyed properties.
- `Object.fromEntries(entries)`: Converts key-value pairs back into an object.
- `Object.assign(target, ...sources)`: Shallow-copies own enumerable properties.
- `Object.hasOwn(obj, prop)` (ES2022): Safer replacement for `hasOwnProperty` (works on `Object.create(null)`).

### Property Descriptors (`Object.defineProperty`) & Immutability

Every property has `value`, `writable`, `enumerable`, and `configurable` attributes.

| Method | Add Props? | Delete Props? | Modify Values? | Scope |
| :--- | :--- | :--- | :--- | :--- |
| `Object.preventExtensions()` | No | Yes | Yes | Shallow |
| `Object.seal()` | No | No | Yes | Shallow |
| `Object.freeze()` | No | No | No | Shallow (nested objects remain mutable) |

---

## JSON Serialization & Edge Cases

- **Omitted in objects (becomes `null` in arrays):** `undefined`, functions, `Symbol`.
- **Throws `TypeError`:** Circular references and `BigInt`.
- **`Date`:** Serialized via `.toJSON()` to an ISO string.
- **`replacer` / `reviver`:** Optional 2nd argument to `JSON.stringify()` / `JSON.parse()` for custom filtering/transforming.

---

## Prototypes

A prototype is an object from which other objects inherit properties and methods. In JavaScript, every object has an internal link to another object called its prototype.

If an object does not possess a requested property or method directly on itself, JavaScript searches for it on the object's prototype.

### Own Properties vs Prototype Properties

```javascript
const user = {
    name: "John"
};

console.log(user.name);       // Output: "John" (Own property)
console.log(user.toString()); // Output: "[object Object]" (Inherited from Object.prototype)
```

In the example above:

- `name` is an **own property** defined directly on the `user` object.
- `toString()` is not defined directly on `user`, so JavaScript looks up the prototype link to `Object.prototype` where `toString()` exists.

### Prototype Link Chain Representation

```text
user object
  └── Own property: name: "John"
        │
        ▼ (prototype link)
Object.prototype
  └── Methods: toString(), valueOf(), hasOwnProperty(), ...
        │
        ▼ (prototype link)
null (End of the prototype chain)
```

### Inspecting Prototypes

You can inspect an object's prototype using `Object.getPrototypeOf()` (recommended) or the legacy `__proto__` accessor property:

```javascript
const user = {
    name: "John"
};

console.log(Object.getPrototypeOf(user) === Object.prototype); // Output: true
console.log(user.__proto__ === Object.prototype);              // Output: true
```

---

## Prototypal Inheritance

Prototypal inheritance allows an object to inherit properties and methods directly from another object. You can explicitly set the prototype of an object using `Object.setPrototypeOf()` or `Object.create()`.

```javascript
const person = {
    greet() {
        return "Hello Everyone!";
    }
};

const user = {
    name: "Peter"
};

// Set person as the prototype of user
Object.setPrototypeOf(user, person);

console.log(user.name);    // Output: "Peter"
console.log(user.greet()); // Output: "Hello Everyone!"

console.log(user.hasOwnProperty("name"));  // Output: true (own property)
console.log(user.hasOwnProperty("greet")); // Output: false (inherited property)
console.log("greet" in user);              // Output: true (exists on object or prototype chain)
```

### Property Existence Checks

| Check | Meaning | Description |
| :--- | :--- | :--- |
| `user.hasOwnProperty("name")` | Own Property | Checks if the property belongs directly to `user`. Returns `false` for inherited properties. |
| `user.hasOwnProperty("greet")` | Not an Own Property | Returns `false` because `greet` resides on `person`, not directly on `user`. |
| `"greet" in user` | Prototype Chain Search | Returns `true` if `greet` exists directly on `user` or anywhere up its prototype chain. |

---

## Prototypes in Constructor Functions

When defining constructor functions, methods are typically attached to the function's `.prototype` property. This ensures all instances share a single copy of the method in memory rather than creating a separate function copy for each instance.

```javascript
function User(name) {
    this.name = name;
}

// Add a shared method to the prototype
User.prototype.greet = function () {
    return "Hello " + this.name;
};

const user1 = new User("John");
const user2 = new User("Peter");

console.log(user1.greet()); // Output: "Hello John"
console.log(user2.greet()); // Output: "Hello Peter"
```

### Dynamic Prototype Updates

Because instances share the same prototype object reference, updating or adding methods to `User.prototype` immediately reflects across all existing and future instances:

```javascript
function User(name) {
    this.name = name;
}

User.prototype.greet = function () {
    return "Hello " + this.name;
};

const user1 = new User("John");
console.log(user1.greet()); // Output: "Hello John"

// Updating the prototype method dynamically
User.prototype.greet = function () {
    return "Welcome " + this.name;
};

console.log(user1.greet()); // Output: "Welcome John"
```

---

## Prototype Chain

The **prototype chain** is the series of linked prototype objects JavaScript traverses when resolving a property or method that does not exist directly on the target object.

JavaScript inspects the object itself first. If the property is not found, it traverses upward to the object's prototype, then that prototype's prototype, and so on until the property is found or `null` is reached (which evaluates to `undefined`).

```javascript
const animal = {
    eat() {
        return "Eating";
    }
};

// Create dog inheriting from animal
const dog = Object.create(animal);

dog.bark = function () {
    return "Barking";
};

console.log(dog.bark());     // Output: "Barking" (Found on dog)
console.log(dog.eat());      // Output: "Eating" (Found on animal)
console.log(dog.toString()); // Output: "[object Object]" (Found on Object.prototype)
console.log(dog.wings);      // Output: undefined (Not found anywhere in chain)

// Verifying the prototype hierarchy:
console.log(Object.getPrototypeOf(dog) === animal); // Output: true
console.log(Object.getPrototypeOf(Object.getPrototypeOf(dog)) === Object.prototype); // Output: true
console.log(Object.getPrototypeOf(Object.getPrototypeOf(Object.getPrototypeOf(dog)))); // Output: null
```

---

## Classes

Introduced in ES6, classes provide clean, declarative syntax for creating object blueprints and implementing prototypal inheritance under the hood.

### Basic Class Syntax

```javascript
class User {
    constructor(name, role) {
        this.name = name;
        this.role = role;
    }

    greet() {
        console.log(`Hello, I'm ${this.name}`);
    }
}

const user1 = new User("David", "React Developer");
const user2 = new User("Peter", "PHP Developer");

user1.greet(); // Output: "Hello, I'm David"
user2.greet(); // Output: "Hello, I'm Peter"
```

- **`class User`**: Declares the class template.
- **`constructor()`**: Special initialization method called automatically when creating an instance with `new`.
- **`this.name = name`**: Attaches instance properties directly to the newly created instance.
- **`greet()`**: Method defined on `User.prototype`, shared across all instances.

### Class Method Binding

Like regular methods, class methods can lose their `this` context if extracted without binding:

```javascript
class User {
    constructor(name) {
        this.name = name;
    }

    greet() {
        console.log(this.name);
    }
}

const user = new User("Alex");
user.greet(); // Output: "Alex"

const detachedGreet = user.greet;
// detachedGreet(); // Throws TypeError: Cannot read properties of undefined (reading 'name')

const boundGreet = user.greet.bind(user);
boundGreet(); // Output: "Alex"
```

### Classes vs Constructor Functions

| Feature | Constructor Function | Class |
| :--- | :--- | :--- |
| **Declaration** | Standard `function User(name) { ... }` | `class User { ... }` |
| **Methods** | Attached manually via `User.prototype.method` | Declared directly within the class body |
| **Invocation** | Can be invoked without `new` (may pollute global scope) | Must be invoked with `new` (throws `TypeError` otherwise) |
| **Strict Mode** | Follows ambient script strictness | Class body always executes in strict mode |
| **Hoisting** | Function declarations are hoisted | Classes are not hoisted (subject to TDZ) |

### Class Inheritance: `extends` and `super`

The `extends` keyword establishes a prototype link between parent and child classes. The `super` keyword calls the parent constructor or invokes parent methods.

```javascript
class User {
    constructor(name) {
        this.name = name;
    }

    greet() {
        console.log(`Hello ${this.name}`);
    }
}

class Admin extends User {
    constructor(name, permission) {
        super(name); // Invokes the parent constructor (must be called before accessing 'this')
        this.permission = permission;
    }

    showPermission() {
        console.log(this.permission);
    }
}

const admin = new Admin("Peter", "Manage users");

admin.greet();          // Output: "Hello Peter" (Inherited from User)
admin.showPermission(); // Output: "Manage users" (Own method on Admin)
```

#### Calling Parent Methods with `super`

```javascript
class User {
    greet() {
        console.log("Hello from User");
    }
}

class Admin extends User {
    greet() {
        console.log("Hello from Admin");
        super.greet(); // Calls User.prototype.greet()
    }
}

const admin = new Admin();
admin.greet();
// Output: "Hello from Admin"
// Output: "Hello from User"
```

## Object-Oriented Programming (OOP) in JavaScript

Object-Oriented Programming (OOP) is a programming paradigm that organizes code around objects, which contain data (properties) and behavior (methods). Instead of writing all logic in separate functions, OOP allows creating reusable structures using classes and objects.

### Why Do We Use OOP?

- **Code Reusability:** Reuse existing code instead of writing it repeatedly.
- **Maintainability:** Organize code into smaller, manageable units.
- **Scalability:** Make applications easier to extend.
- **Encapsulation:** Protect data from direct or unwanted modification.
- **Flexibility:** Allow different objects to implement the same behavior differently.

JavaScript supports four major pillars of OOP: **Encapsulation**, **Abstraction**, **Inheritance**, and **Polymorphism**.

### 1. Encapsulation

**Definition:** Encapsulation means wrapping data (properties) and methods together inside a single unit (class) and controlling how that data can be accessed or modified. It helps protect data from unwanted direct access.

```javascript
class BankAccount {
    #balance = 0;

    constructor(initialBalance) {
        this.#balance = initialBalance;
    }

    deposit(amount) {
        if (amount > 0) {
            this.#balance += amount;
        }
    }

    getBalance() {
        return this.#balance;
    }
}

const account = new BankAccount(1000);
account.deposit(500);
console.log(account.getBalance()); // 1500
// console.log(account.#balance);  // SyntaxError: Private field cannot be accessed
```

- `#balance`: Private property that cannot be accessed directly outside the class.
- `deposit()`: Controls how money is added.
- `getBalance()`: Provides controlled access to the balance.

**Real-world example:** A banking application doesn't allow users to directly change their account balance; they must use valid deposit or withdrawal operations.

> **Interview Point:** Encapsulation is achieved using private fields (`#`), closures, and controlled access through methods or getters/setters.

### 2. Abstraction

**Definition:** Abstraction means hiding internal implementation details and exposing only the necessary functionality to the user. The user knows *what* an operation does, without needing to know *how* it works internally.

```javascript
class Car {
    start() {
        this.#checkEngine();
        this.#injectFuel();
        console.log("Car started");
    }

    #checkEngine() {
        console.log("Checking engine...");
    }

    #injectFuel() {
        console.log("Injecting fuel...");
    }
}

const car = new Car();
car.start();
// Output:
// Checking engine...
// Injecting fuel...
// Car started
```

- `start()` is the public method available to users; `#checkEngine()` and `#injectFuel()` are private implementation details.

**Real-world example:** When you use an ATM, you select Withdraw and enter an amount without needing to know how the ATM communicates with the bank server or validates the transaction internally.

> **Interview Point:** Abstraction focuses on hiding implementation complexity, whereas encapsulation focuses on bundling data and methods and controlling access.

### 3. Inheritance

**Definition:** Inheritance allows one class to acquire properties and methods from another class, promoting code reusability and reducing duplication.

```javascript
class Employee {
    constructor(name, salary) {
        this.name = name;
        this.salary = salary;
    }

    getDetails() {
        console.log(`${this.name} earns ${this.salary}`);
    }
}

class Developer extends Employee {
    constructor(name, salary, technology) {
        super(name, salary);
        this.technology = technology;
    }

    showTechnology() {
        console.log(`${this.name} works with ${this.technology}`);
    }
}

const developer = new Developer("David", 50000, "React Native");
developer.getDetails();     // "David earns 50000"
developer.showTechnology(); // "David works with React Native"
```

- `Employee` is the parent class; `Developer` is the child class.
- `extends` establishes inheritance; `super()` calls the parent constructor.

**Real-world example:** An employee management application can have a common `Employee` class and specialized `Developer`, `Designer`, and `Tester` classes.

#### Types of Inheritance

| Type | Explanation |
| :--- | :--- |
| **Single** | One child inherits from one parent. |
| **Multilevel** | A child inherits from another child class. |
| **Hierarchical** | Multiple child classes inherit from one parent. |
| **Multiple** | One class inherits from multiple parents. |

> **Interview Point:** JavaScript classes support **single** class inheritance. Multiple inheritance of classes isn't directly supported, but similar behavior can be achieved through **composition and mixins**.

### 4. Polymorphism

**Definition:** Polymorphism means one interface or method name can have different implementations depending on the object—the same method behaves differently for different objects.

```javascript
class Animal {
    makeSound() {
        console.log("Animal makes a sound");
    }
}

class Dog extends Animal {
    makeSound() {
        console.log("Dog barks");
    }
}

class Cat extends Animal {
    makeSound() {
        console.log("Cat meows");
    }
}

const dog = new Dog();
const cat = new Cat();
dog.makeSound(); // Dog barks
cat.makeSound(); // Cat meows
```

**Real-world example:** In a payment application, different payment methods implement `pay()` differently:

```javascript
class Payment {
    pay() {
        console.log("Processing payment");
    }
}

class CreditCard extends Payment {
    pay() {
        console.log("Payment using Credit Card");
    }
}

class UPI extends Payment {
    pay() {
        console.log("Payment using UPI");
    }
}

function processPayment(paymentMethod) {
    paymentMethod.pay();
}

processPayment(new CreditCard()); // "Payment using Credit Card"
processPayment(new UPI());        // "Payment using UPI"
```

> **Interview Point:** JavaScript supports polymorphism through **method overriding** and **duck typing**. It does not support traditional method overloading based on different parameter signatures.

### OOP Pillars — Quick Comparison

| Pillar | Main Purpose | JavaScript Feature |
| :--- | :--- | :--- |
| **Encapsulation** | Protect and control data | `#private`, getters, setters |
| **Abstraction** | Hide implementation details | Public/private methods |
| **Inheritance** | Reuse existing functionality | `extends`, `super` |
| **Polymorphism** | Same interface, different behavior | Method overriding |

### Additional OOP Concepts

#### 1. Composition vs Inheritance

- **Inheritance:** Represents an **"is-a"** relationship.
- **Composition:** Represents a **"has-a"** relationship. Instead of inheriting from another class, an object uses reusable functionality from other objects.

```javascript
const canWalk = {
    walk() { console.log("Walking..."); }
};

const canEat = {
    eat() { console.log("Eating..."); }
};

class Human {
    constructor(name) {
        this.name = name;
    }
}

Object.assign(Human.prototype, canWalk, canEat);

const person = new Human("David");
person.walk(); // "Walking..."
person.eat();  // "Eating..."
```

> **Interview Point:** Composition is often preferred over deep inheritance because it makes code more flexible and easier to maintain.

#### 2. Constructor

A `constructor` is a special method that executes automatically when an object is created using `new`.

```javascript
class User {
    constructor(name) {
        this.name = name;
    }
}

const user = new User("David");
console.log(user.name); // "David"
```

#### 3. Static Methods

`static` methods belong to the class itself rather than individual instances—called using the class name, not an instance.

```javascript
class MathOperations {
    static add(a, b) {
        return a + b;
    }
}

console.log(MathOperations.add(10, 20)); // 30
```

#### 4. Getters and Setters

`get` reads a property, and `set` updates a property with optional validation.

```javascript
class User {
    constructor(name) {
        this._name = name;
    }

    get name() {
        return this._name;
    }

    set name(value) {
        if (!value) throw new Error("Name is required");
        this._name = value;
    }
}

const user = new User("David");
console.log(user.name); // "David"
user.name = "Peter";
console.log(user.name); // "Peter"
```

---

# Phase 8: Arrays and Array Methods

## Array Iteration Methods

### `Array.prototype.forEach()`

`forEach()` executes a provided callback function once for each element in an array.

- **Purpose:** Used for side effects (e.g., printing items, updating external state).
- **Return Value:** Returns `undefined`.
- **Note:** It ignores any return values inside its callback and does not return a new array.

```javascript
const numbers = [10, 20, 30, 40];

numbers.forEach((num) => {
    console.log(num);
});

const result = numbers.forEach((num) => num * 2);
console.log(result); // Output: undefined
```

---

### `Array.prototype.map()`

`map()` creates a new array populated with the results of calling a provided callback function on every element in the calling array.

- **Higher-Order Function:** Takes a callback function as an argument.
- **Pure / Non-mutating:** Does not alter the original array; returns a new array.
- **Preserves Length:** The resulting array will always have the exact same length as the original array.

```javascript
const numbers = [1, 2, 3, 4, 5];
const updated = numbers.map((num) => num * 2);

console.log(updated); // Output: [2, 4, 6, 8, 10]
```

#### `map()` vs `forEach()`

- `map()` returns a newly created array containing transformed elements.
- `forEach()` executes a callback for each element without returning anything (`undefined`), ignoring any values returned by the callback.

---

### `Array.prototype.filter()`

`filter()` creates a new array containing all elements that pass the test implemented by the provided callback function (evaluating to a truthy value).

- **Higher-Order Function:** Accepts a condition-checking callback function.
- **Pure / Non-mutating:** Does not modify the original array; returns a new array.
- **Variable Length:** The output array may have the same length or fewer elements than the original array.

```javascript
const numbers = [1, 2, 3, 4, 5];

const evenNumbers = numbers.filter((num) => {
    return num % 2 === 0;
});

console.log(evenNumbers); // Output: [2, 4]
```

---

### `Array.prototype.reduce()`

`reduce()` executes a user-supplied reducer callback function on each element of the array, in order, passing in the return value from the calculation on the preceding element. The final result is a single accumulated value.

- **Higher-Order Function:** Accepts a reducer callback and an optional initial value.
- **Accumulator:** A variable carrying the aggregated result across each iteration.

```javascript
const numbers = [1, 2, 3, 4, 5];

const total = numbers.reduce((accumulator, currentValue) => {
    return accumulator + currentValue;
}, 0); // 0 is the initial value

console.log(total); // Output: 15
```

---

### `Array.prototype.find()`

`find()` returns the **first element** in the array that satisfies the provided testing condition. If no values satisfy the condition, it returns `undefined`.

- **Short-circuiting:** Iterates sequentially and stops immediately once a match is found; it does not evaluate remaining elements.
- **Returns Element or `undefined`:** Does not return an array.

```javascript
const numbers = [1, 2, 3, 4, 5];

const result = numbers.find((num) => num > 3);

console.log(result); // Output: 4
```

---

### `Array.prototype.some()`

`some()` tests whether **at least one** element in the array passes the condition implemented by the provided callback function.

- Returns a boolean (`true` or `false`).
- **Short-circuiting:** Stops iterating immediately as soon as a single matching element is found.

```javascript
const numbers = [1, 3, 5, 8, 9];

const result = numbers.some((num) => num % 2 === 0);

console.log(result); // Output: true
```

---

### `Array.prototype.every()`

`every()` tests whether **all elements** in the array pass the condition implemented by the provided callback function.

- Returns `true` if every element passes, otherwise `false`.
- **Short-circuiting:** Stops iterating immediately upon encountering the first element that fails the condition.

```javascript
const numbers = [2, 4, 6, 8];

const result = numbers.every((num) => num % 2 === 0);

console.log(result); // Output: true
```

#### Empty Array Behavior with `some()` and `every()`

```javascript
[].some((num) => num > 0);  // Output: false
[].every((num) => num > 0); // Output: true
```

---

### `Array.prototype.flat()`

`flat()` creates a new array with all sub-array elements concatenated into it recursively up to the specified depth.

- **Non-mutating:** Does not alter the original array; returns a new flattened array.
- **Default depth:** 1 level.

```javascript
const numbers = [1, 2, [3, 4], 5];
console.log(numbers.flat()); // Output: [1, 2, 3, 4, 5]

const nested = [1, 2, [3, 4, [5, 6]]];
console.log(nested.flat(2));        // Output: [1, 2, 3, 4, 5, 6]
console.log(nested.flat(Infinity)); // Output: [1, 2, 3, 4, 5, 6] (Flattens all nested levels)
```

---

### `Array.prototype.flatMap()`

`flatMap()` combines `map()` and `flat()` (depth 1) into a single method call. It maps each element using a mapping function, then flattens the result into a new array.

- **Higher-Order Function:** Accepts a callback function.
- **Flattens 1 level only:** Cannot flatten deeper than 1 level.

```javascript
const numbers = [1, 2, 3];

const result = numbers.flatMap((num) => [num, num * 2]);

console.log(result); // Output: [1, 2, 2, 4, 3, 6]
```

---

### `Array.prototype.sort()`

`sort()` sorts the elements of an array in place and returns the reference to the same array (it mutates the original array).

```javascript
const numbers = [3, 6, 7, 567, 32, 654, 90, 1, 354, 54];

// Ascending Order
numbers.sort((a, b) => a - b);
console.log(numbers); // Output: [1, 3, 6, 7, 32, 54, 90, 354, 567, 654]

// Descending Order
numbers.sort((a, b) => b - a);
console.log(numbers); // Output: [654, 567, 354, 90, 54, 32, 7, 6, 3, 1]
```

---

### Array Methods Comparison Cheatsheet

| Method | Purpose | Return Value | Mutates Original? |
| :--- | :--- | :--- | :--- |
| `forEach()` | Executes side effects per item | `undefined` | No |
| `map()` | Transforms every item | New array | No |
| `filter()` | Selects matching items | New array | No |
| `reduce()` | Aggregates items into single output | Any value | No |
| `find()` | Finds first matching item | Element / `undefined` | No |
| `some()` | Checks if at least one item matches | `true` or `false` | No |
| `every()` | Checks if all items match | `true` or `false` | No |
| `flat()` | Flattens nested arrays | New array | No |
| `flatMap()` | Transforms then flattens 1 level | New array | No |
| `sort()` | Reorders array elements in place | Array reference | **Yes** |

### Additional Array Methods & ES2023 Immutable Methods

- **Stack/Queue (Mutating):** `push()` (add end), `pop()` (remove end), `unshift()` (add start, $O(n)$), `shift()` (remove start, $O(n)$).
- **Search:** `includes(val)` (handles `NaN`), `indexOf(val)`, `findIndex(fn)`, `findLast(fn)` (searches from end).
- **Copy/Extract vs Mutate (`slice` vs `splice`):**
  - `slice(start, end)` returns a **shallow copy** without mutating.
  - `splice(start, deleteCount, ...items)` **mutates** the original array and returns removed items.
- **ES2023 Immutable Alternatives:** `toSorted()`, `toReversed()`, `toSpliced()`, `with(index, val)` return new arrays instead of mutating in place.
- **Static & Utility Methods:** `Array.isArray(val)`, `Array.from(iterable, mapFn)`, `Array.of(...items)`, `concat()`, `join(sep)`, `fill(val, start, end)`, `copyWithin(target, start, end)`, `entries()`, `keys()`, `values()`.

---

# Phase 9: Strings and String Methods

## Strings and Regular Expressions (`RegExp`)

Strings in JavaScript are **immutable primitives**. Creating a string with `new String("abc")` produces a String object wrapper (avoid it).

### Essential String Methods

- **Accessing:** `charAt(i)` (returns `""` if out of bounds), `at(i)` (supports negative indices like `str.at(-1)`).
- **Extracting:** `slice(start, end)` (supports negative indices) vs `substring(start, end)` (swaps if `start > end`, treats negatives as `0`). `substr()` is **deprecated**.
- **Searching & Checking:** `includes()`, `indexOf()`, `startsWith()`, `endsWith()`.
- **Transforming:** `split(sep)`, `replace(pattern, repl)`, `replaceAll(pattern, repl)`, `trim()`, `trimStart()`, `trimEnd()`, `padStart(len, char)`, `padEnd(len, char)`, `repeat(n)`.
- **Pattern Matching:** `match(regex)` and `matchAll(regex)` (returns an iterator of all matches with capture groups).

### Regular Expressions (`RegExp`)

```javascript
const emailRegex = /^[\w.-]+@([\w-]+\.)+[\w-]{2,}$/i;
console.log(emailRegex.test("user@example.com")); // true

// Flags: g (global), i (case-insensitive), m (multiline), s (dotAll), u (unicode)
const matches = [..."cat bat rat".matchAll(/([cbr])at/g)];
console.log(matches.map((m) => m[1])); // ["c", "b", "r"]
```

---

# Phase 10: Advanced Data Structures

## Map

A `Map` is a built-in collection of keyed data items, similar to an `Object`. However, the main difference is that `Map` allows keys of any data type, including primitive types, objects, and functions. In addition, a `Map` preserves the insertion order of its elements.

```javascript
const scores = new Map();

scores.set("John", 90);
scores.set("David", 75);

console.log(scores.get("John"));   // Output: 90
console.log(scores.size);          // Output: 2
console.log(scores.has("David"));  // Output: true
```

### Map Methods and Properties

- **`set(key, value)`**: Adds or updates an entry with a specified key and value.
- **`get(key)`**: Retrieves the value associated with the specified key, or `undefined` if the key does not exist.
- **`has(key)`**: Returns a boolean indicating whether the specified key exists in the map.
- **`delete(key)`**: Removes the entry associated with the key.
- **`clear()`**: Removes all entries from the map.
- **`size`**: Property that returns the total count of key-value pairs.

### Using Objects as Map Keys

In plain JavaScript objects, keys are automatically converted to strings or symbols. In a `Map`, objects can be used directly as keys without being converted into strings.

```javascript
const user = { id: 1 };
const data = new Map();

data.set(user, "Admin");

console.log(data.get(user)); // Output: "Admin"
```

---

## Set

A `Set` is a built-in collection of unique values. A value in a `Set` may only occur once; duplicate entries are automatically discarded.

```javascript
const numbers = new Set([10, 20, 10, 30, 20]);

console.log(numbers);      // Output: Set(3) { 10, 20, 30 }
console.log(numbers.size); // Output: 3
```

### Removing Duplicates from an Array

A common use case for `Set` is eliminating duplicate items from an array by combining `Set` with the spread operator (`...`):

```javascript
const values = [1, 2, 2, 3, 3, 4];
const uniqueValues = [...new Set(values)];

console.log(uniqueValues); // Output: [1, 2, 3, 4]
```

---

## WeakMap

A `WeakMap` is a collection of key-value pairs where the keys **must be objects** (or non-registered symbols). Primitive types are not permitted as keys.

The primary distinction of a `WeakMap` is that references to key objects are held **weakly**. If there are no other references to a key object elsewhere in memory, JavaScript can garbage collect that object, and its corresponding entry in the `WeakMap` is automatically cleaned up.

```javascript
let user = { name: "John" };

const privateData = new WeakMap();
privateData.set(user, { passwordAttempts: 2 });

console.log(privateData.get(user)); // Output: { passwordAttempts: 2 }

// When 'user' is nullified, the object can be garbage collected
user = null;
```

### Characteristics of WeakMap

- **Weak References:** Does not prevent key objects from being garbage collected.
- **Non-Iterable:** Cannot be iterated using `for..of` or methods like `.keys()`, `.values()`, or `.entries()`.
- **No `size` Property:** Does not provide a `.size` property because elements can be collected unpredictably by garbage collection.
- **Use Case:** Associating private data, caches, or metadata with DOM elements or objects without causing memory leaks.

---

## WeakSet

A `WeakSet` is a special type of `Set` that can only store objects (or non-registered symbols). Like `WeakMap`, objects inside a `WeakSet` are held **weakly**.

If an object stored in a `WeakSet` has no other active references, it becomes eligible for garbage collection.

```javascript
let user = { name: "John" };

const activeUsers = new WeakSet();

activeUsers.add(user);
console.log(activeUsers.has(user)); // Output: true

activeUsers.delete(user);
console.log(activeUsers.has(user)); // Output: false
```

### Characteristics of WeakSet

- **Object-Only:** Can only store objects, not primitive values.
- **Weak References:** Members do not prevent garbage collection.
- **Non-Iterable:** Has no `.size` property and cannot be looped over.
- **Use Case:** Tracking object state or tags (e.g., verifying whether an object has already been processed or logged in) without keeping it alive in memory.

---

## Comparison: Map, Set, WeakMap, and WeakSet

| Feature | Map | Set | WeakMap | WeakSet |
| :--- | :--- | :--- | :--- | :--- |
| **Stores** | Key-value pairs | Unique values | Key-value pairs | Unique objects |
| **Keys / Members** | Any data type | Any data type | Objects or non-registered symbols | Objects or non-registered symbols |
| **`.size` Property** | Yes | Yes | No | No |
| **Iterable** | Yes (`for..of`, `forEach`) | Yes (`for..of`, `forEach`) | No | No |
| **Garbage Collection** | Strong references | Strong references | Weak references for keys | Weak references for members |

---

## Symbol

`Symbol` is a primitive data type introduced in ES6 that represents a completely unique and immutable value. Symbols are commonly used as property keys on objects to prevent key collisions.

```javascript
const a = Symbol("id");
const b = Symbol("id");

console.log(a === b); // Output: false
```

Even though both symbols were created with the identical description `"id"`, every call to `Symbol()` produces a new, unique symbol. The string passed to `Symbol()` is purely a description used for debugging.

### Using Symbols as Object Keys

Symbols can be used as computed property keys on objects:

```javascript
const id = Symbol("id");

const user = {
    name: "John",
    [id]: 101
};

console.log(user.name); // Output: "John"
console.log(user[id]);  // Output: 101
```

Because symbols are distinct from string keys, a symbol key does not overwrite a string property with the same name:

```javascript
const id = Symbol("id");

const user = {
    id: 100,
    [id]: 200
};

console.log(user.id);  // Output: 100
console.log(user[id]); // Output: 200
```

### Symbol Enumeration Behavior

Symbol keys are hidden from standard object property enumeration loops and serialization methods:

- Ignored by `for...in` loops.
- Ignored by `Object.keys()` and `Object.values()`.
- Ignored by `JSON.stringify()`.

```javascript
const secret = Symbol("secret");

const user = {
    name: "John",
    [secret]: "hidden value"
};

console.log(Object.keys(user));       // Output: ["name"]
console.log(Object.values(user));     // Output: ["John"]
console.log(JSON.stringify(user));    // Output: {"name":"John"}

// Retrieving symbol properties
console.log(Object.getOwnPropertySymbols(user)); // Output: [Symbol(secret)]
console.log(Reflect.ownKeys(user));              // Output: ["name", Symbol(secret)]
```

### Global Symbol Registry

JavaScript provides a global symbol registry that allows symbols to be shared across different files or codebases using `Symbol.for()` and `Symbol.keyFor()`.

- **`Symbol.for(key)`**: Looks up a symbol in the global registry with the specified key. If found, it returns the existing symbol; otherwise, it creates and registers a new one.
- **`Symbol.keyFor(sym)`**: Retrieves the shared key string from the global registry for a given symbol.

```javascript
const a = Symbol.for("user");
const b = Symbol.for("user");

console.log(a === b); // Output: true (references the same registered symbol)

const id = Symbol.for("userId");
console.log(Symbol.keyFor(id)); // Output: "userId"
```

---

## Iterators and Iterables

The iteration protocol defines a standard way to produce and consume sequences of values in JavaScript.

### Iterable

An **iterable** is any data structure that provides an iterator method accessible via the well-known symbol `Symbol.iterator`. Built-in iterables include `Array`, `String`, `Map`, `Set`, and `TypedArray`.

### Iterator

An **iterator** is an object with a `.next()` method that produces iteration results in the format `{ value: any, done: boolean }`.

```javascript
const numbers = [10, 20, 30];

// Obtain the iterator from the iterable array
const iterator = numbers[Symbol.iterator]();

console.log(iterator.next()); // Output: { value: 10, done: false }
console.log(iterator.next()); // Output: { value: 20, done: false }
console.log(iterator.next()); // Output: { value: 30, done: false }
console.log(iterator.next()); // Output: { value: undefined, done: true }
```

### Iterable vs Iterator

| Term | Definition | Built-in Examples |
| :--- | :--- | :--- |
| **Iterable** | An object implementing `[Symbol.iterator]()` that produces an iterator. | `Array`, `String`, `Map`, `Set`, `NodeList` |
| **Iterator** | An object containing a `.next()` method that yields consecutive sequence values. | The object returned by `iterable[Symbol.iterator]()` |

```javascript
const fruits = ["Apple", "Banana", "Mango"];

// Check method types
console.log(typeof fruits[Symbol.iterator]); // Output: "function"

// Get iterator and step through
const iterator = fruits[Symbol.iterator]();
console.log(iterator.next()); // Output: { value: "Apple", done: false }
console.log(iterator.next()); // Output: { value: "Banana", done: false }
console.log(iterator.next()); // Output: { value: "Mango", done: false }
console.log(iterator.next()); // Output: { value: undefined, done: true }
```

---

## Generator Functions

Generators are special functions that can pause execution midway and resume later, maintaining their internal execution state between invocations.

- Declared using the `function*` syntax.
- Pauses execution and emits a value using the `yield` keyword.
- Resumes execution by calling the `.next()` method on the generator object.

```javascript
function* generateNumbers() {
    console.log("First");
    yield 1;

    console.log("Second");
    yield 2;

    console.log("Third");
    yield 3;
}

const generator = generateNumbers();

console.log(generator.next()); // Output: First -> { value: 1, done: false }
console.log(generator.next()); // Output: Second -> { value: 2, done: false }
console.log(generator.next()); // Output: Third -> { value: 3, done: false }
console.log(generator.next()); // Output: { value: undefined, done: true }
```

### Generator Iterator Result Object

Every call to `.next()` returns an object with two properties:

- **`value`**: The yielded value (or the value returned by `return`).
- **`done`**: A boolean flag (`false` if more values remain, `true` when execution is complete).

### Generator Operations

- **`function*`**: Declares a generator function.
- **Calling generator**: Returns a generator object without executing the body immediately.
- **`yield`**: Produces a value and suspends execution.
- **`.next()`**: Resumes execution until the next `yield` or `return`.
- **`.next(value)`**: Resumes execution and passes a value back into the generator where it was paused.
- **`return(value)`**: Immediately finishes the generator, setting `done: true`.

---

# Phase 11: Advanced JavaScript Concepts

## Strict Mode (`"use strict"`)

Opts into a restricted variant of JavaScript that turns silent failures into thrown errors (e.g., undeclared globals throw `ReferenceError`, writing to non-writable properties throws `TypeError`, standalone `this` is `undefined`). ES Modules and `class` bodies are automatically in strict mode.

---

## ES Modules (ESM)

ES Modules organize code into discrete, reusable files with strict scope boundaries. Modules export features using `export` and import them in other files using `import`.

### Named Exports

A module can export multiple variables, functions, or classes by name.

```javascript
// math.js
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
```

```javascript
// app.js
import { add, subtract } from "./math.js";

console.log(add(10, 5));      // Output: 15
console.log(subtract(10, 5)); // Output: 5
```

#### Aliasing Named Imports

You can rename imports using the `as` keyword:

```javascript
// user.js
export const username = "John";
export function greet() {
    return `Hello, ${username}`;
}

// app.js
import { username as name, greet } from "./user.js";

console.log(name);    // Output: "John"
console.log(greet()); // Output: "Hello, John"
```

### Default Exports

A module can designate a single primary export using `export default`. Default exports can be imported without curly braces and under any custom name.

```javascript
// greet.js
export default function greet() {
    return "Hello!";
}
```

```javascript
// app.js
import greetUser from "./greet.js";

console.log(greetUser()); // Output: "Hello!"
```

### Named Exports vs Default Exports

| Feature | Named Export | Default Export |
| :--- | :--- | :--- |
| **Quantity per module** | Multiple allowed | Only one default export per module |
| **Import Syntax** | Imported with curly braces: `import { name }` | Imported without curly braces: `import customName` |
| **Naming Restrictions** | Must match export name (unless aliased with `as`) | Can be given any identifier name by importer |

### Benefits of Modular JavaScript

1. **Code Reusability:** Write shared logic once and import it across multiple modules.
2. **Namespace Isolation:** Declarations are file-scoped, preventing global scope pollution.
3. **Explicit Dependencies:** Import statements clearly declare the external dependencies of each file.
4. **Maintainability:** Isolates code into focused, manageable units.

### CommonJS (`require`) vs ES Modules (`import`)

| Feature | CommonJS (CJS) | ES Modules (ESM) |
| :--- | :--- | :--- |
| **Loading** | Synchronous, dynamic (runtime) | Asynchronous, static (parse-time) |
| **Bindings** | Value copy at import time | Live read-only bindings |
| **Tree-Shaking** | Difficult | Supported (static analysis) |
| **Circular Dependencies** | Returns partially executed `exports` | Live bindings resolve references dynamically |

### Dynamic `import()` & Top-Level `await`

```javascript
async function loadChart() {
    const { renderChart } = await import("./chart.js"); // Code splitting / lazy loading
    renderChart();
}
```

### Well-Known Symbols & Async Iterators

- **Well-Known Symbols:** Built-in symbols that customize language behavior (`Symbol.iterator` for `for...of`, `Symbol.toStringTag`, `Symbol.asyncIterator`).
- **Async Iterators (`for await...of`):** Consume `async function*` generators or streams sequentially.

```javascript
async function* fetchPages() {
    for (let p = 1; p <= 2; p++) yield await Promise.resolve(`Page ${p}`);
}
// for await (const page of fetchPages()) console.log(page);
```

---

## `Proxy` and `Reflect`

`Proxy` intercepts object operations (`get`, `set`, `has`, `deleteProperty`); `Reflect` provides matching default forwarding methods.

```javascript
const user = new Proxy({ age: 25 }, {
    set(target, prop, value, receiver) {
        if (prop === "age" && value < 0) throw new TypeError("Invalid age");
        return Reflect.set(target, prop, value, receiver);
    }
});
```

---

# Phase 12: DOM and Browser Concepts

## Document Object Model (DOM)

The Document Object Model (DOM) is a programming interface and hierarchical tree representation of an HTML document created by the browser upon loading a web page. JavaScript can interact with the DOM tree to inspect, manipulate, create, or delete HTML elements, attributes, and styles dynamically.

- **DOM vs BOM:** The **DOM** represents the document (`document`), while the **BOM (Browser Object Model)** provides browser-level objects like `window`, `location`, `history`, `navigator`, and `screen`.

### Creating, Removing, and Updating Elements

- **`textContent` vs `innerHTML`:** Prefer `textContent` for plain text; `innerHTML` parses HTML and risks **XSS** if given unsanitized input.
- **`DocumentFragment`:** Batches multiple DOM insertions off-screen to avoid repeated reflows.
- **`classList` & `dataset`:** Toggle classes (`el.classList.toggle("active")`) and access `data-*` attributes (`el.dataset.id`).
- **`CustomEvent`:** Dispatch custom events (`el.dispatchEvent(new CustomEvent("saved", { detail: { id: 1 } }))`).

### Browser Observers

- **`IntersectionObserver`:** Detects when elements enter/exit the viewport (lazy loading, infinite scroll).
- **`MutationObserver`:** Watches DOM tree changes (added/removed nodes, attribute mutations).
- **`ResizeObserver`:** Fires when an element's dimensions change.

### Browser Rendering Process (Critical Rendering Path)

1. Parse HTML → **DOM**; Parse CSS → **CSSOM**; Combine into **Render Tree**.
2. **Layout (Reflow):** Calculates exact geometry/positions (expensive if triggered repeatedly by reading layout properties like `offsetHeight` after writing styles — "layout thrashing").
3. **Paint (Repaint):** Fills pixels (colors, shadows, text).
4. **Composite:** Combines layers on GPU (`transform` and `opacity` skip Layout and Paint).

### Selecting DOM Elements

The browser provides several methods on `document` to query and select elements:

| Method | Purpose | Return Value |
| :--- | :--- | :--- |
| `getElementById()` | Selects an element by its unique `id` attribute. | Single element or `null` |
| `querySelector()` | Selects the first element that matches a specified CSS selector. | Single element or `null` |
| `querySelectorAll()` | Selects all elements matching a specified CSS selector. | Static `NodeList` |
| `getElementsByClassName()` | Selects elements matching a given CSS class name. | Live `HTMLCollection` |
| `getElementsByTagName()` | Selects elements matching a specified HTML tag name. | Live `HTMLCollection` |

#### Example

```html
<h1 id="title">Hello</h1>
<p class="message">Welcome!</p>
<p class="message">Learn JavaScript</p>
<button>Click me</button>
```

```javascript
// Select one element by ID
const title = document.getElementById("title");

// Select the first matching CSS selector
const message = document.querySelector(".message");

// Select all matching CSS selectors
const messages = document.querySelectorAll(".message");

console.log(title.textContent);   // Output: "Hello"
console.log(message.textContent); // Output: "Welcome!"
console.log(messages.length);     // Output: 2
```

---

## Event Listeners

An **event** represents an action or occurrence that takes place in the browser—such as a user click, keypress, form submission, or mouse hover.

An **event listener** is a procedure that waits for a specified event to occur on a target element and executes a callback function in response.

### Adding and Removing Event Listeners

- **`addEventListener(event, handler)`**: Registers an event handler for a specified event type.
- **`removeEventListener(event, handler)`**: Detaches an event handler. It requires a reference to the exact same function that was registered.

```html
<button id="clickBtn">Click me</button>
```

```javascript
const button = document.getElementById("clickBtn");

// Using an anonymous function
button.addEventListener("click", function () {
    console.log("Button clicked!");
});

// Using a named function reference (enables removal)
function handleClick() {
    console.log("Button clicked!");
}

button.addEventListener("click", handleClick);    // Registers the event
button.removeEventListener("click", handleClick); // Unregisters the event
```

---

## Event Propagation

Event propagation is the process by which an event travels through the DOM hierarchy when an interaction occurs on an element (such as clicking a nested button).

Event propagation occurs in three distinct phases:

1. **Capturing Phase (Trickling):** The event travels downward from `window` and ancestor elements toward the target element.
2. **Target Phase:** The event reaches the target element where the user initiated the interaction.
3. **Bubbling Phase:** The event bubbles back upward through ancestor elements toward `document` and `window`.

```
         [ Capturing Phase: Top -> Down ]
      Window -> Document -> Body -> Parent
                       |
                  [ Target Phase ]
                   <button> (Child)
                       |
         [ Bubbling Phase: Down -> Top ]
      Parent -> Body -> Document -> Window
```

### Event Bubbling

In the bubbling phase, the event begins at the innermost target element that was interacted with and travels upward through its parent elements. This is the default handling mode for `addEventListener()`.

```html
<div id="grandparent">
    Grandparent
    <div id="parent">
        Parent
        <button id="child">Click me</button>
    </div>
</div>
```

```javascript
const grandparent = document.getElementById("grandparent");
const parent = document.getElementById("parent");
const child = document.getElementById("child");

grandparent.addEventListener("click", () => {
    console.log("Grandparent clicked");
});

parent.addEventListener("click", () => {
    console.log("Parent clicked");
});

child.addEventListener("click", () => {
    console.log("Child clicked");
});

// Clicking #child outputs:
// "Child clicked"
// "Parent clicked"
// "Grandparent clicked"
```

### `event.stopPropagation()`

`event.stopPropagation()` prevents an event from propagating further up or down the DOM hierarchy during the capture or bubble phases.

```javascript
child.addEventListener("click", (event) => {
    console.log("Child clicked");
    event.stopPropagation(); // Halts propagation to parent elements
});

parent.addEventListener("click", () => {
    console.log("Parent clicked");
});

// Clicking #child outputs:
// "Child clicked" (Parent listener does not run)
```

> [!NOTE]
>
> - `event.stopPropagation()` stops the event from reaching further listeners along the propagation chain.
> - It does not prevent other listeners on the current element from executing (use `event.stopImmediatePropagation()` for that).
> - It does **not** cancel default browser actions. To cancel browser default behavior, use `event.preventDefault()`.

### Event Capturing

In the capturing phase, the event travels from the outermost ancestor downward toward the target element before bubbling begins. To execute a handler during the capturing phase, pass `true` or `{ capture: true }` as the third parameter to `addEventListener()`:

```javascript
parent.addEventListener(
    "click",
    () => {
        console.log("Parent (Capturing)");
    },
    true // Enables capturing mode
);

// Alternative options object syntax:
parent.addEventListener(
    "click",
    () => {
        console.log("Parent (Capturing)");
    },
    { capture: true }
);
```

### `event.preventDefault()`

`event.preventDefault()` cancels the browser's default native action associated with an event, provided the event is cancelable.

Common examples:

- Preventing an anchor tag (`<a>`) from navigating to another URL.
- Preventing a form submit button (`<form>`) from refreshing or submitting the page.
- Preventing a checkbox from toggling its checked state.

```html
<a href="https://example.com" id="myLink">Visit website</a>
```

```javascript
const link = document.getElementById("myLink");

link.addEventListener("click", (event) => {
    event.preventDefault(); // Prevents page navigation
    console.log("Link clicked");
});

// Clicking the link outputs "Link clicked", but the browser does not navigate to example.com.
```

---

## Event Delegation

Event delegation is a design pattern where a single event listener is attached to a parent element rather than attaching individual listeners to multiple child elements. It takes advantage of **event bubbling**, allowing events triggered on child elements to bubble up to the parent handler.

```html
<div id="parent">
    <button>Apple</button>
    <button>Orange</button>
    <button>Mango</button>
</div>
```

```javascript
const parent = document.getElementById("parent");

parent.addEventListener("click", (event) => {
    console.log(event.target.textContent);
});

// Clicking "Orange" outputs: "Orange"
```

### `event.target` vs `event.currentTarget`

- **`event.target`**: The actual element that initiated the event (the innermost element clicked).
- **`event.currentTarget`**: The element to which the event handler is currently attached (the parent listener element).

```html
<div id="parent">
    <button id="child">Click me</button>
</div>
```

```javascript
const parent = document.getElementById("parent");

parent.addEventListener("click", (event) => {
    console.log("Target:", event.target.id);                 // Output: "Target: child"
    console.log("Current target:", event.currentTarget.id); // Output: "Current target: parent"
});
```

### Handling Nested Elements with `event.target.closest()`

When child elements contain nested tags (such as `<span>` or `<i>` inside a `<button>`), `event.target` may refer to the inner `<span>` instead of the button itself. Using `event.target.closest()` finds the nearest ancestor matching the desired selector:

```html
<div id="parent">
    <button data-fruit="apple">
        <span>Apple</span>
    </button>
</div>
```

```javascript
const parent = document.getElementById("parent");

parent.addEventListener("click", (event) => {
    const button = event.target.closest("button");

    if (button && parent.contains(button)) {
        console.log(button.dataset.fruit); // Output: "apple"
    }
});
```

### When to Use Event Delegation

- **Large collections:** Handling lists or grids with dozens or hundreds of items without registering individual listeners.
- **Dynamic elements:** Elements added to the DOM after the initial page load automatically trigger the parent listener without needing new event bindings.
- **Memory efficiency:** Significantly reduces memory consumption by keeping the number of active event listeners low.

---

# Phase 13: Browser Storage and Networking

## Browser Storage & Networking

### Storage Comparison

| Feature | `localStorage` | `sessionStorage` | Cookies | `IndexedDB` |
| :--- | :--- | :--- | :--- | :--- |
| **Capacity** | ~5–10 MB | ~5 MB | ~4 KB | Hundreds of MBs+ |
| **Lifespan** | Persists until cleared | Tab/window session | Configured (`Expires`/`Max-Age`) | Persists until cleared |
| **Sent with HTTP?** | No | No | Yes (every matching request) | No |
| **API** | Sync (strings) | Sync (strings) | Sync (`document.cookie`) | Async (structured objects/blobs) |

- **Cache Storage API:** Used with Service Workers to store HTTP `Request`/`Response` pairs for offline PWAs.

### Networking: `fetch()` vs `XMLHttpRequest` vs `Axios`, and CORS

- **`fetch()` vs `XHR` vs `Axios`:** `fetch()` is modern, Promise-based, and built-in (requires manual `!res.ok` check and `AbortController` for timeouts). `XMLHttpRequest` is legacy callback-based (supports upload progress natively). `Axios` wraps XHR/http with automatic JSON parsing, interceptors, and timeout/error handling.
- **Same-Origin Policy (SOP) & CORS:** Browsers block cross-origin responses unless the server explicitly sends `Access-Control-Allow-Origin` headers. Non-simple requests (e.g., custom headers, `PUT`/`DELETE`, `application/json`) trigger a **Preflight `OPTIONS`** request first.
- **Auth Tokens:** Short-lived **Access Tokens** + longer-lived **Refresh Tokens** (ideally stored in `HttpOnly`, `Secure`, `SameSite` cookies).

---

# Phase 14: JavaScript Security

## JavaScript Security

- **XSS (Cross-Site Scripting):** Injecting malicious scripts into pages. Prevent via `textContent` (not `innerHTML`), output encoding, sanitizers (DOMPurify), and **Content Security Policy (CSP)** headers.
- **CSRF (Cross-Site Request Forgery):** Tricking an authenticated user's browser into sending unwanted requests. Prevent via **`SameSite=Lax/Strict`** cookies and CSRF tokens.
- **Prototype Pollution:** Unsafe merging of untrusted JSON into `Object.prototype` via `__proto__` or `constructor.prototype`. Prevent using `Object.create(null)`, `Map`, or `Object.hasOwn()` checks.

---

# Phase 15: JavaScript Performance Optimization

## Debouncing

Debouncing is an optimization technique that delays the execution of a function until a specified period of inactivity has elapsed since the last time the event was triggered. If the event fires again before the timer expires, the previous timer is reset.

### Implementation

```javascript
function debounce(callback, delay) {
    let timer;

    return function (...args) {
        clearTimeout(timer);
        timer = setTimeout(() => {
            callback.apply(this, args);
        }, delay);
    };
}

const searchQuery = (query) => {
    console.log("Searching for query:", query);
};

const debounceSearched = debounce(searchQuery, 500);

// Rapid keystrokes within 500ms
debounceSearched("j");
debounceSearched("ja");
debounceSearched("jav");
debounceSearched("java");

// Only the last call executes after 500ms of inactivity:
// Output: "Searching for query: java"
```

### Common Use Cases

- Search input suggestions (waiting for the user to pause typing before sending an API request).
- Window resizing adjustments (recalculating layouts once resizing stops).
- Form auto-saving (saving draft state after the user finishes input).

---

## Throttling

Throttling is an optimization technique that limits the execution rate of a function to at most once per specified time interval, regardless of how frequently the event is triggered.

While debouncing resets the timer on each invocation, throttling guarantees regular execution at defined intervals.

### Implementation

```javascript
function throttle(callback, delay) {
    let last = 0;

    return function (...args) {
        const now = Date.now();
        if (now - last >= delay) {
            last = now;
            callback.apply(this, args);
        }
    };
}

function handleScroll() {
    console.log("Handling scroll event");
}

const throttledScroll = throttle(handleScroll, 500);

throttledScroll(); // Executes immediately
throttledScroll(); // Ignored (within 500ms window)
throttledScroll(); // Ignored (within 500ms window)
```

### Common Use Cases

- Scroll listeners (e.g., calculating page read progress or infinite scroll triggers).
- Mouse movement and drag operations (`mousemove`, `drag`).
- Preventing multiple rapid clicks on action or submission buttons.

---

## JavaScript Performance Optimization

- **Code Splitting & Lazy Loading:** Load routes/components on demand with dynamic `import()`.
- **Tree Shaking:** Eliminating dead/unused exports during bundling (requires static ES Modules).
- **CPU-bound vs I/O-bound:** Heavy loops/parsing block the main thread (offload to **Web Workers**); I/O-bound tasks (network/disk) are non-blocking via the Event Loop.

---

# Design Patterns and Interview Polyfills

## JavaScript Design Patterns

### Observer / Pub-Sub (`EventEmitter`)

```javascript
class EventEmitter {
    #events = new Map();
    on(event, fn) {
        if (!this.#events.has(event)) this.#events.set(event, new Set());
        this.#events.get(event).add(fn);
        return () => this.off(event, fn);
    }
    off(event, fn) { this.#events.get(event)?.delete(fn); }
    emit(event, ...args) { this.#events.get(event)?.forEach((fn) => fn(...args)); }
}
```

### Singleton, Factory, Strategy, and LRU Cache

- **Singleton:** Ensures only one shared instance exists.
- **Factory:** Encapsulates object creation (`createUser(role)`).
- **Strategy:** Swaps interchangeable algorithms via a lookup map instead of `if/else` chains.
- **LRU Cache:** Uses a `Map` (which preserves insertion order) to evict the least-recently-used key in $O(1)$ time.

---

## Common Interview Polyfills & Implementations

### `call`, `apply`, and `bind` Polyfills

```javascript
Function.prototype.myCall = function (ctx = globalThis, ...args) {
    const key = Symbol();
    ctx[key] = this;
    const res = ctx[key](...args);
    delete ctx[key];
    return res;
};

Function.prototype.myApply = function (ctx = globalThis, args = []) {
    const key = Symbol();
    ctx[key] = this;
    const res = ctx[key](...args);
    delete ctx[key];
    return res;
};

Function.prototype.myBind = function (ctx = globalThis, ...preset) {
    const fn = this;
    return function (...later) {
        return fn.apply(ctx, [...preset, ...later]);
    };
};
```

### Array Polyfills (`map`, `filter`, `reduce`, `flat`)

```javascript
Array.prototype.myMap = function (cb, thisArg) {
    const out = [];
    for (let i = 0; i < this.length; i++) {
        if (i in this) out.push(cb.call(thisArg, this[i], i, this));
    }
    return out;
};

Array.prototype.myFilter = function (cb, thisArg) {
    const out = [];
    for (let i = 0; i < this.length; i++) {
        if (i in this && cb.call(thisArg, this[i], i, this)) out.push(this[i]);
    }
    return out;
};

Array.prototype.myReduce = function (cb, init) {
    let hasInit = arguments.length > 1;
    if (!hasInit && this.length === 0) throw new TypeError("Empty array with no initial value");
    let acc = hasInit ? init : this[0];
    for (let i = hasInit ? 0 : 1; i < this.length; i++) {
        if (i in this) acc = cb(acc, this[i], i, this);
    }
    return acc;
};

Array.prototype.myFlat = function (depth = 1) {
    const out = [];
    for (const item of this) {
        if (Array.isArray(item) && depth > 0) out.push(...item.myFlat(depth - 1));
        else out.push(item);
    }
    return out;
};
```

### `Promise.all`, `Promise.allSettled`, and `Promise.race` Polyfills

```javascript
function promiseAll(iterable) {
    return new Promise((resolve, reject) => {
        const items = Array.from(iterable);
        if (!items.length) return resolve([]);
        const results = new Array(items.length);
        let done = 0;
        items.forEach((item, i) => {
            Promise.resolve(item).then((val) => {
                results[i] = val;
                if (++done === items.length) resolve(results);
            }, reject);
        });
    });
}

function promiseAllSettled(iterable) {
    return new Promise((resolve) => {
        const items = Array.from(iterable);
        if (!items.length) return resolve([]);
        const results = new Array(items.length);
        let settled = 0;
        items.forEach((item, i) => {
            Promise.resolve(item)
                .then((value) => { results[i] = { status: "fulfilled", value }; })
                .catch((reason) => { results[i] = { status: "rejected", reason }; })
                .finally(() => { if (++settled === items.length) resolve(results); });
        });
    });
}

function promiseRace(iterable) {
    return new Promise((resolve, reject) => {
        for (const item of iterable) Promise.resolve(item).then(resolve, reject);
    });
}
```

### Custom Deep Clone & Deep Equality

```javascript
function deepClone(val, seen = new WeakMap()) {
    if (val === null || typeof val !== "object") return val;
    if (seen.has(val)) return seen.get(val);
    if (val instanceof Date) return new Date(val);
    if (val instanceof RegExp) return new RegExp(val);

    const clone = Array.isArray(val) ? [] : {};
    seen.set(val, clone);
    for (const key of Reflect.ownKeys(val)) {
        clone[key] = deepClone(val[key], seen);
    }
    return clone;
}

function deepEqual(a, b) {
    if (Object.is(a, b)) return true;
    if (a === null || b === null || typeof a !== "object" || typeof b !== "object") return false;
    const keysA = Reflect.ownKeys(a);
    const keysB = Reflect.ownKeys(b);
    if (keysA.length !== keysB.length) return false;
    return keysA.every((k) => keysB.includes(k) && deepEqual(a[k], b[k]));
}
```

---

# Tricky Output-Based Questions

> Try predicting the output **before** expanding each `<details>` answer!

## Easy (Fundamentals, Hoisting, Coercion)

### Q1. `var` vs `let` in Loops

```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log("var:", i), 0);
}
for (let j = 0; j < 3; j++) {
    setTimeout(() => console.log("let:", j), 0);
}
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
var: 3
var: 3
var: 3
let: 0
let: 1
let: 2
```

**Why:** `var` is function/global-scoped, so all 3 callbacks close over the **same** `i`, which is `3` by the time the timers run. `let` is block-scoped and creates a **new lexical binding** per iteration.
</details>

---

### Q2. Type Coercion & Equality Traps

```javascript
console.log([] == ![]);
console.log([] + {});
console.log({} + []);
console.log(null == undefined);
console.log(null >= 0);
console.log(null > 0);
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
true
"[object Object]"
"[object Object]" (or 0 in some non-console statement contexts)
true
true
false
```

**Why:**

- `[] == ![]`: `![]` is `false` (arrays are truthy). `[] == false` → `"" == 0` → `0 == 0` → `true`.
- `[] + {}`: `"" + "[object Object]"` → `"[object Object]"`.
- Inside `console.log({} + [])`, `{}` is parsed as an object literal (expression), so `"[object Object]" + ""` → `"[object Object]"`. (As a standalone statement `{} + []`, `{}` can be parsed as an empty block, leaving `+[]` → `0`).
- `null == undefined` is `true` by spec.
- Relational operators (`>=`, `>`) convert `null` to `0`: `0 >= 0` is `true`, `0 > 0` is `false`.

</details>

---

### Q3. Hoisting: Function Declaration vs `var`

```javascript
console.log(foo);
var foo = 10;
function foo() { return 20; }
console.log(foo);
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
[Function: foo]
10
```

**Why:** During the Creation Phase, **function declarations are hoisted above `var` declarations** (and `var foo` does not overwrite an existing binding). During the Execution Phase, `foo = 10` reassigns `foo` to `10`.
</details>

---

### Q4. `typeof` & TDZ Trap

```javascript
console.log(typeof undeclaredVar);
console.log(typeof tdZVar);
let tdZVar = 5;
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
"undefined"
ReferenceError: Cannot access 'tdZVar' before initialization
```

**Why:** `typeof` is safe on truly undeclared variables (`"undefined"`), **not** on variables in the Temporal Dead Zone (TDZ).
</details>

---

## Medium (`this`, Closures, Objects, Prototypes)

### Q5. `this` in Regular vs Arrow Methods

```javascript
const user = {
    name: "Alex",
    greet() {
        return `Hi ${this.name}`;
    },
    farewell: () => `Bye ${this.name}`
};

console.log(user.greet());
console.log(user.farewell());

const detached = user.greet;
console.log(detached());
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
"Hi Alex"
"Bye undefined"
TypeError (in strict mode) or "Hi undefined" (in sloppy mode)
```

**Why:**

- `user.greet()` binds `this` to `user`.
- `farewell` is an arrow function defined in the outer (global/module) scope, so its `this` is not `user`.
- `detached()` loses `user` as its call-site context; in strict mode `this` is `undefined`.

</details>

---

### Q6. `bind` Chaining

```javascript
function sayHi() {
    console.log(this.name);
}
const bound = sayHi.bind({ name: "First" }).bind({ name: "Second" });
bound();
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
"First"
```

**Why:** Once a function is bound with `.bind()`, its `this` is permanently locked. Subsequent `.bind()` calls cannot override the first bound `this`.
</details>

---

### Q7. Object Keys Coercion

```javascript
const a = {};
const b = { key: "b" };
const c = { key: "c" };

a[b] = 123;
a[c] = 456;

console.log(a[b]);
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
456
```

**Why:** Plain object keys are converted to strings. Both `b.toString()` and `c.toString()` evaluate to `"[object Object]"`, so `a[c] = 456` overwrites `a["[object Object]"]`. (Use a `Map` to key by object identity.)
</details>

---

### Q8. Closure Counter & Shadowing

```javascript
let count = 0;
(function immediate() {
    if (count === 0) {
        let count = 1;
        console.log(count);
    }
    console.log(count);
})();
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
1
0
```

**Why:** Inside the `if` block, `let count = 1` shadows the outer `count`. Outside the `if` block, `count` still refers to the outer `0`.
</details>

---

## Hard (Event Loop, Promises, `async/await`)

### Q9. Event Loop: `setTimeout`, `Promise`, `async/await`

```javascript
console.log("1");

setTimeout(() => console.log("2"), 0);

async function asyncFn() {
    console.log("3");
    await Promise.resolve();
    console.log("4");
}

asyncFn();

Promise.resolve().then(() => console.log("5"));

console.log("6");
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
1
3
6
4
5
2
```

**Why:**

1. `"1"` logs synchronously.
2. `setTimeout` queues `"2"` in the **Macrotask** queue.
3. `asyncFn()` runs synchronously up to `await`, logging `"3"`. The continuation (`"4"`) is queued in the **Microtask** queue.
4. `.then()` queues `"5"` in the **Microtask** queue.
5. `"6"` logs synchronously.
6. Microtasks drain in FIFO order: `"4"`, then `"5"`.
7. Macrotask runs: `"2"`.

</details>

---

### Q10. Nested Promises & `.then` Chaining

```javascript
Promise.resolve(1)
    .then((x) => x + 1)
    .then((x) => { throw new Error("Boom"); })
    .catch((err) => {
        console.log("Caught:", err.message);
        return 10;
    })
    .then((x) => console.log("Final:", x));
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
Caught: Boom
Final: 10
```

**Why:** `.catch()` handles the rejection and returns `10`, which resolves the promise chain and passes `10` to the next `.then()`.
</details>

---

### Q11. `Promise` Constructor Executor Timing

```javascript
const p = new Promise((resolve) => {
    console.log("A");
    resolve("B");
    console.log("C");
});

p.then((val) => console.log(val));
console.log("D");
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
A
C
D
B
```

**Why:** The Promise executor runs **synchronously** (`A`, then `resolve("B")`, then `C`). `.then()` callbacks always run asynchronously as microtasks after synchronous code (`D`) finishes.
</details>

---

## Very Hard (Combined Internals & Edge Cases)

### Q12. `await` on Non-Promise + Microtask Ordering

```javascript
async function f1() {
    console.log(1);
    await 2;
    console.log(3);
}

async function f2() {
    console.log(4);
    await Promise.resolve();
    console.log(5);
}

f1();
f2();
Promise.resolve().then(() => console.log(6));
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
1
4
3
5
6
```

**Why:** `await 2` wraps `2` in `Promise.resolve(2)` and suspends `f1` (queueing `3` as a microtask). `f2` runs synchronously (`4`) and queues `5`. Then `.then()` queues `6`. Microtasks drain in order: `3`, `5`, `6`.
</details>

---

### Q13. Prototype Mutation After Instantiation

```javascript
function Person(name) {
    this.name = name;
}
Person.prototype.sayHi = () => "Hi";

const p1 = new Person("Alice");
Person.prototype = {
    sayHi() { return "Hello"; }
};
const p2 = new Person("Bob");

console.log(p1.sayHi());
console.log(p2.sayHi());
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
"Hi"
"Hello"
```

**Why:** `p1.[[Prototype]]` still points to the **original** prototype object. Reassigning `Person.prototype` to a brand-new object only affects future instances (`p2`).
</details>

---

### Q14. Array Sparse Elements & `map`

```javascript
const arr = [1, , 3];
console.log(arr.length);
console.log(arr.map((x) => x * 2));
console.log(1 in arr);
```

<details>
<summary>Answer & Explanation</summary>

**Output:**

```
3
[2, <1 empty item>, 6]
false
```

**Why:** `[1, , 3]` creates a sparse array with an empty slot at index `1` (`1 in arr === false`). `map` skips empty slots and preserves them in the output array.
</details>

---

# Real-World Production Scenarios

### S1. Prevent Multiple API Calls & Race Conditions in Search Input

- **Problem:** Typing `"react"` fires 5 requests (`"r"`, `"re"`, `"rea"`, `"reac"`, `"react"`). An older slower response (`"re"`) might resolve *after* `"react"` and overwrite the UI with stale data.
- **Solution:** Combine **Debouncing** (delay firing until user pauses typing) + **`AbortController`** (cancel any in-flight request before starting a new one).
- **Trade-offs:** Debounce adds slight perceived latency (e.g., 300ms); `AbortController` requires handling `AbortError` cleanly without showing error toasts.

### S2. Token Refresh Queue (401 Handling for Concurrent Requests)

- **Problem:** 4 API calls fire simultaneously when the access token expires. All 4 get `401 Unauthorized`. Calling `/refresh` 4 times in parallel can invalidate refresh tokens (rotation).
- **Solution:** Maintain a single `isRefreshing` flag and a `refreshPromise` (or subscriber queue). The first `401` triggers `/refresh`; the other 3 `await` that same `refreshPromise` and then retry with the new token.

### S3. Request Deduplication (In-Flight Cache)

- **Problem:** Multiple UI widgets request `/api/user/me` at the exact same time on page load.
- **Solution:** Store active `Promise` objects in a `Map<string, Promise>` keyed by request URL/params. If a matching key is already in-flight, return the existing `Promise` instead of firing a duplicate `fetch()`. Clean up (or keep with TTL) once settled.

### S4. Prevent Duplicate Form Submissions

- **Problem:** User double-clicks "Pay Now" on a slow network.
- **Solution:** Disable button / track `isSubmitting` ref immediately on click, use an **idempotency key** header on the backend request, or wrap the handler with a leading-edge lock (`inFlight` guard).

### S5. Processing 100,000+ Records Without Freezing the UI

- **Problem:** Heavy synchronous computation or rendering freezes the main thread (dropped frames, unresponsive clicks).
- **Solution:**
  - **CPU-heavy math/parsing:** Offload to a **Web Worker**.
  - **Large list rendering:** Use **virtualization / windowing** (render only visible rows) + `IntersectionObserver` for infinite scroll.
  - **Chunked work:** Split into batches via `requestAnimationFrame` or `setTimeout(0)` to yield to the browser between chunks.

### S6. Detecting & Fixing Memory Leaks in Production

- **Common Causes:** Forgotten `setInterval` / `addEventListener` on unmounted components, detached DOM nodes referenced in closures/caches, unbounded global caches.
- **Debugging:** Use Chrome DevTools **Memory → Heap Snapshot** (compare snapshots before/after navigation, filter by `Detached` DOM nodes) and **Performance** tab memory timeline.

---

# Coding Interview Tasks

## Beginner Tasks

1. **Reverse a String** without `.reverse()`.
   - *Input:* `"hello"` → *Output:* `"olleh"`
2. **Check Palindrome** (ignoring case & non-alphanumeric chars).
   - *Input:* `"A man, a plan, a canal: Panama"` → *Output:* `true`
3. **Remove Duplicates from Array** (using `Set` and without `Set`).
   - *Input:* `[1, 2, 2, 3, 1]` → *Output:* `[1, 2, 3]`
4. **Count Character Frequency** in a string.
   - *Input:* `"banana"` → *Output:* `{ b: 1, a: 3, n: 2 }`
5. **Find Second Largest Number** in a single pass ($O(n)$ time, $O(1)$ space).
   - *Input:* `[10, 5, 20, 8, 20]` → *Output:* `10`

---

## Intermediate Tasks

### T1. Flatten a Nested Array (Custom Depth)

*Input:* `flatten([1, [2, [3, [4]]]], 2)` → *Output:* `[1, 2, 3, [4]]`
<details>
<summary>Hint & Solution (Time: O(n), Space: O(d))</summary>

```javascript
function flatten(arr, depth = 1) {
    const result = [];
    for (const item of arr) {
        if (Array.isArray(item) && depth > 0) {
            result.push(...flatten(item, depth - 1));
        } else {
            result.push(item);
        }
    }
    return result;
}
```

</details>

### T2. Group Array of Objects by Property

*Input:* `groupBy([{ role: "dev", name: "A" }, { role: "qa", name: "B" }, { role: "dev", name: "C" }], "role")`
<details>
<summary>Hint & Solution (Time: O(n), Space: O(n))</summary>

```javascript
function groupBy(arr, key) {
    return arr.reduce((acc, item) => {
        const groupKey = item[key];
        (acc[groupKey] ??= []).push(item);
        return acc;
    }, {});
}
```

</details>

### T3. Two Sum (Find Pairs Adding to Target)

*Input:* `twoSum([2, 7, 11, 15], 9)` → *Output:* `[0, 1]`
<details>
<summary>Hint & Solution (Time: O(n), Space: O(n))</summary>

```javascript
function twoSum(nums, target) {
    const seen = new Map();
    for (let i = 0; i < nums.length; i++) {
        const complement = target - nums[i];
        if (seen.has(complement)) return [seen.get(complement), i];
        seen.set(nums[i], i);
    }
    return [];
}
```

</details>

### T4. Debounce with Cancel & Immediate Support

Implement `debounce(fn, delay)` that delays execution until `delay` ms have elapsed since the last call.
<details>
<summary>Hint & Solution</summary>

```javascript
function debounce(fn, delay) {
    let timerId;
    const debounced = function (...args) {
        clearTimeout(timerId);
        timerId = setTimeout(() => fn.apply(this, args), delay);
    };
    debounced.cancel = () => clearTimeout(timerId);
    return debounced;
}
```

</details>

---

## Advanced Tasks

### T5. Implement an LRU Cache (`get` and `put` in $O(1)$)

Design an `LRUCache(capacity)` supporting `get(key)` and `put(key, value)` in $O(1)$ time.
<details>
<summary>Hint & Solution (Map preserves insertion order)</summary>

```javascript
class LRUCache {
    #capacity;
    #cache = new Map();

    constructor(capacity) {
        this.#capacity = capacity;
    }

    get(key) {
        if (!this.#cache.has(key)) return -1;
        const val = this.#cache.get(key);
        this.#cache.delete(key);
        this.#cache.set(key, val); // Move to most-recently-used
        return val;
    }

    put(key, value) {
        if (this.#cache.has(key)) this.#cache.delete(key);
        this.#cache.set(key, value);
        if (this.#cache.size > this.#capacity) {
            const oldestKey = this.#cache.keys().next().value;
            this.#cache.delete(oldestKey);
        }
    }
}
```

</details>

### T6. Implement a Rate Limiter / Async Task Queue with Concurrency Limit

Run an array of async task factories with at most `limit` tasks running concurrently, preserving result order.
<details>
<summary>Hint & Solution</summary>

```javascript
async function runWithLimit(tasks, limit = 3) {
    const results = new Array(tasks.length);
    let nextIndex = 0;

    async function worker() {
        while (nextIndex < tasks.length) {
            const current = nextIndex++;
            results[current] = await tasks[current]();
        }
    }

    const workers = Array.from({ length: Math.min(limit, tasks.length) }, worker);
    await Promise.all(workers);
    return results;
}
```

</details>

### T7. Request Deduplication Utility

Ensure concurrent calls with the same key share a single in-flight promise.
<details>
<summary>Hint & Solution</summary>

```javascript
function createDeduper() {
    const inFlight = new Map();

    return function dedupe(key, asyncFn) {
        if (inFlight.has(key)) return inFlight.get(key);
        const promise = Promise.resolve()
            .then(asyncFn)
            .finally(() => inFlight.delete(key));
        inFlight.set(key, promise);
        return promise;
    };
}
```

</details>
