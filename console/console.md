# JavaScript Console Methods

JavaScript provides various `console` methods to help developers **log**, **debug**, and **analyze** their code efficiently.
Below are the most commonly used console methods with syntax and examples.

---

## `console.log()`

The most commonly used method — logs messages, variables, or objects to the console.

### Syntax

```js
console.log(message, ...optionalParams);
```
* **`message`**: The main message to log, typically a string.
* **`optionalParams`** *(optional)*: Additional values, variables, or objects to be logged alongside the message.
### Example

```js
// Basic Usage:
console.log("Hello, World!");

// Logging Variables:
const user = { name: "Alice", age: 25 };
console.log("User data:", user);

// Logging Multiple Values:
const a = 10, b = 20;
console.log("The sum of", a, "and", b, "is", a + b);

// Logging Arrays or Objects:
const numbers = [1, 2, 3, 4];
console.log("Numbers array:", numbers);

// Logging a Function Execution:
function add(a, b) {
  return a + b;
}
console.log("Result of add(5, 3):", add(5, 3));

```

**Output:**

```
// Basic Usage:
Hello, World!

// Logging Variables:
User data: { name: "Alice", age: 25 }

// Logging Multiple Values:
The sum of 10 and 20 is 30

// Logging Arrays or Objects:
Numbers array: [1, 2, 3, 4]

// Logging a Function Execution:
Result of add(5, 3): 8
```
---

## `console.table()`

Displays data in a **tabular format** in the browser console.
It’s useful for visualizing arrays or objects in a readable way.

### Syntax

```js
console.table(data, columns);
```

* **`data`**: The data to be displayed (array or object).
* **`columns`** *(optional)*: An array specifying which properties to include in the table.

### Examples

```js
const users = [
  { id: 1, name: "Alice", age: 25 },
  { id: 2, name: "Bob", age: 30 },
  { id: 3, name: "Charlie", age: 35 },
];

// Displaying an array of objects:
console.table(users);

// Selecting specific columns:
console.table(users, ["name", "age"]);

// Displaying an object:
const inventory = {
  apples: 10,
  bananas: 5,
  oranges: 8,
};
console.table(inventory);
```

---

## `console.time()` & `console.timeEnd()`

Used to measure how long a block of code takes to execute.

### Syntax

```js
console.time(label);
console.timeEnd(label);
```

### Example

```js
function calculateFactorial(n) {
  if (n <= 1) return 1;
  return n * calculateFactorial(n - 1);
}

console.time("factorialCalculation");
let result = calculateFactorial(10);
console.timeEnd("factorialCalculation");

console.log("Factorial of 10:", result);
```

**Output:**

```
factorialCalculation: 0.123ms
Factorial of 10: 3628800
```

**Key Points**

* Useful for performance testing.
* Use unique labels to avoid timer conflicts.

---

## `console.trace()`

Displays a **stack trace** showing the sequence of function calls that led to the current point.

### Syntax

```js
console.trace(label);
```

### Example

```js
function functionA() {
  functionB();
}

function functionB() {
  functionC();
}

function functionC() {
  console.trace("Stack Trace Example");
}

functionA();
```

**Output:**

```
Stack Trace Example
    at functionC (...)
    at functionB (...)
    at functionA (...)
```

**Use Case**

* Debugging call chains.
* Identifying unexpected function calls.

---

## `console.assert()`

Logs an error message if an expression evaluates to **false**.

### Syntax

```js
console.assert(condition, message, ...optionalParams);
```
- **`condition`**: A boolean expression. If `false`, the assertion fails, and the `message` is logged.
- **`message`**: A string or object to describe the assertion failure.
- **`optionalParams`**: Additional parameters to be logged (optional).
### Example

```js
const age = 15;
console.assert(age >= 18, "Age is less than 18");
```

**Output:**

```
Assertion failed: Age is less than 18
```

**Key Points**

* Does nothing if the condition is true.
* Doesn’t throw an exception.
* Useful for validating assumptions during development.

---

## 🧼 `console.clear()`

Clears the console output.

### Syntax

```js
console.clear();
```

### Example

```js
console.log("Message");
console.warn("Warning");
console.error("Error");

console.clear();
```

**Use Case**

* Keep the console clean during debugging sessions.

---

## `console.count()` & `console.countReset()`

Counts how many times it has been called with a specific label.

### Syntax

```js
console.count(label);
console.countReset(label);
```

### Example

```js
function greet(name) {
  console.count("greet");
  console.log(`Hello, ${name}!`);
}

greet("Alice");
greet("Bob");
greet("Charlie");
```

**Output:**

```
greet: 1
greet: 2
greet: 3
```

**Key Points**

* Labels are case-sensitive.
* Use `console.countReset(label)` to reset a counter.

---

## `console.error()`

Logs **error messages** to the console, typically in red text.

### Syntax

```js
console.error(message, ...optionalParams);
```
- **`message`**: A string or object describing the error.
- **`optionalParams`**: Additional values (e.g., objects, arrays) to log with the error.
### Example

```js
// Basic Usage:
console.error("An error occurred!");

// Logging Variables:
const user = { id: 1, name: "Alice" };
console.error("Error with user data:", user);

// Using in a Try-Catch Block:
try {
  throw new Error("Something went wrong!");
} catch (err) {
  console.error("Caught an error:", err.message);
}
```

**Output:**

```
// Basic Usage:
An error occurred!

// Logging Variables:
Error with user data: { id: 1, name: "Alice" }

// Using in a Try-Catch Block:
Caught an error: Something went wrong!
```

**Use Case**

* Report runtime or logical errors.

---

## `console.group()` / `console.groupCollapsed()` / `console.groupEnd()`

Groups related console messages together for better organization.

### Syntax

```js
console.group(label);
console.groupCollapsed(label);
console.groupEnd();
```

### Example

```js
console.group("User Details");
console.log("Name: Alice");
console.log("Age: 25");
console.log("Location: Wonderland");
console.groupEnd();
```

**Collapsed Group Example:**

```js
console.groupCollapsed("Collapsed Group");
console.log("Hidden details...");
console.groupEnd();
```

**Output:**

```
▼ User Details
   Name: Alice
   Age: 25
   Location: Wonderland
```

**Use Case**

* Organize logs into hierarchical structures.

---

## `console.info()`

Logs **informational messages** (often displayed with an info icon).

### Syntax

```js
console.info(message, ...optionalParams);
```
- **`message`**: The main informational message or string to log.
- **`optionalParams`**: Additional objects, arrays, or values that you may want to log along with the message.
### Example

```js
// Basic Usage:
console.info("This is an informational message.");

// Logging Objects or Variables:
const user = { id: 1, name: "Alice" };
console.info("User details:", user);

// Usage in a Function:
console.info("Fetching data from the server...");
setTimeout(() => {
  console.info("Data fetched successfully.");
}, 2000);
```

**Output:**

```
// Basic Usage:
Info: This is an informational message.

// Logging Objects or Variables:
Info: User details: { id: 1, name: "Alice" }

// Usage in a Function:
Info: Fetching data from the server...
Info: Data fetched successfully.
```

**Use Case**

* Display important but non-critical information.

---

## `console.warn()`

Logs **warning messages** to the console, usually in yellow.

### Syntax

```js
console.warn(message, ...optionalParams);
```

### Example

```js
console.warn("This is a warning!");
```
- **`message`**: The main warning message to log, typically a string.
- **`optionalParams`**: Additional values, variables, or objects to log alongside the warning message.

**Output:**

```
Warning: This is a warning!
```

**Use Case**

* Highlight potential issues or deprecated code.

---

## Summary

| Method                                                                | Purpose                                  |
| :-------------------------------------------------------------------- | :--------------------------------------- |
| `console.log()`                                                       | General logging                          |
| `console.info()`                                                      | Informational messages                   |
| `console.warn()`                                                      | Warnings                                 |
| `console.error()`                                                     | Errors                                   |
| `console.table()`                                                     | Display data in table format             |
| `console.time()` / `console.timeEnd()`                                | Measure execution time                   |
| `console.trace()`                                                     | Show stack trace                         |
| `console.assert()`                                                    | Conditional logging on failed assertions |
| `console.count()` / `console.countReset()`                            | Count occurrences                        |
| `console.clear()`                                                     | Clear console output                     |
| `console.group()` / `console.groupCollapsed()` / `console.groupEnd()` | Group related logs                       |

---

> 💡 **Tip:** Avoid leaving `console.*` statements in production code to prevent cluttered logs and performance issues.

---

