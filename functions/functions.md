# 🧠 JavaScript Functions

A **function** in JavaScript is a **block of code** designed to **perform a specific task**.  
It helps you **reuse code**, make it **organized**, and **easier to manage**.

---

## **Function Syntax**

```jsx
function functionName(parameter1, parameter2, ...) {
  // Code to be executed
}
```

* **functionName** → The name of the function.
* **parameters** → Values you pass into the function (optional).
* **return** → Sends a value back when the function is done.

---

## **Example 1: Basic Function**

```jsx
function greet() {
  console.log("Hello, World!");
}

greet(); // Output: Hello, World!
```

Explanation:

* The function `greet()` prints a message when called.
* Functions run **only when called**.

---

## **Example 2: Function with Parameters**

```jsx
function greet(name) {
  console.log("Hello, " + name + "!");
}

greet("Sharath"); // Output: Hello, Sharath!
```
Explanation:

* `name` is a **parameter** that accepts a value.
* `"Sharath"` is an **argument** passed when calling the function.

---

## **Example 3: Function with Return Value**

```jsx
function add(a, b) {
  return a + b;
}

let result = add(5, 10);
console.log(result); // Output: 15
```

Explanation:

* The function `add()` **returns** a value.
* You can store the result in a variable.

---

## **Example 4: Function Expression**

```jsx
const multiply = function (x, y) {
  return x * y;
};

console.log(multiply(4, 5)); // Output: 20
```

Explanation:

* Function expressions are **stored in variables**.
* You call them just like regular functions.

---

## **Example 5: Arrow Function (ES6)**

```jsx
const divide = (a, b) => a / b;
console.log(divide(10, 2)); // Output: 5
```

Explanation:

* Arrow functions are **shorter** and **cleaner**.
* Automatically return values (if written in one line).

---

## **Example 6: Default Parameters**

```jsx
function greet(name = "Guest") {
  console.log("Welcome, " + name + "!");
}

greet(); // Output: Welcome, Guest!
greet("Sharath"); // Output: Welcome, Sharath!
```

Explanation:

* If no argument is passed, the default value `"Guest"` is used.

---

## **Example 7: Function Scope**

```jsx
let message = "Global";

function showMessage() {
  let message = "Local";
  console.log(message);
}

showMessage(); // Output: Local
console.log(message); // Output: Global
```

Explanation:

* Variables declared **inside** a function are **local** (only accessible inside it).
* Outer variables are **global**.

---

## **Summary**

| Concept                  | Description                     |
| :----------------------- | :------------------------------ |
| **Function Declaration** | `function greet() {}`           |
| **Function Expression**  | `const greet = function() {};`  |
| **Arrow Function**       | `const greet = () => {};`       |
| **Return Statement**     | Sends a value back              |
| **Parameters**           | Input values for a function     |
| **Scope**                | Where variables can be accessed |

---

## 💡 **Tips**

* Use **functions** to avoid repeating code.
* Keep functions **short** and focused on a single task.
* Use **meaningful names** (e.g., `calculateTotal()`, `showMessage()`).
