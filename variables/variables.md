# JavaScript Variables

##  What Are Variables?

Variables are **containers for storing data**.  
They allow you to save values like numbers, text, or objects — and reuse them throughout your code.

---

## 🧩 Ways to Declare Variables

JavaScript variables can be declared in **four ways**:

### 1. Automatically (❌ Not Recommended)

```js
x = 5;
y = 6;
z = x + y;
```
---
### 2. `var`

* Use `var` only if you need **compatibility with old browsers**.

```js
var price1 = 1;
```
---

### 3. `let`

* Use `let` when the value **needs to change**.

```js
let price1 = 2;
```

---

### 4. `const`

* Use `const` when the **value or type should not change**.

```js
const price1 = 3;

// Const Array → You cannot reassign an array, but you can modify its elements.
const cars = ["Toyota", "BMW"];
cars[0] = "Honda";
cars.push("Audi");
console.log(cars); // Output: ["Honda", "BMW", "Audi"]

// Const Object → You cannot reassign an object, but you can change its properties.
const car = { brand: "Fiat", color: "white" };
car.color = "red";
console.log(car); // Output: { brand: "Fiat", color: "red" }
```

---

## Differences Between `var`, `let`, and `const`

| Feature       | `var`                              | `let`                    | `const`                  |
| :------------ | :--------------------------------- | :----------------------- | :----------------------- |
| **Scope**     | Function                           | Block                    | Block                    |
| **Redeclare** | ✅ Yes                              | ❌ No                     | ❌ No                     |
| **Reassign**  | ✅ Yes                              | ✅ Yes                    | ❌ No                     |
| **Hoisted**   | ✅ Yes (initialized to `undefined`) | ⚠️ Yes (not initialized) | ⚠️ Yes (not initialized) |

---

## Identifiers

**Identifiers** are names used to identify variables, functions, or other entities in your code.

* `$` is often used in frameworks like **jQuery**.
* `_` is commonly used to indicate **private variables**.

### Rules for Identifiers

* Must begin with a **letter**, `$`, or `_`.
* Can contain **letters, numbers, `$`, and `_`.**
* Are **case-sensitive** (`y` and `Y` are different).
* Cannot use **reserved words** like `let`, `const`, or `if`.
* Cannot **start with a digit**.

### Examples

```js
let _name = "John";
let $price = 100;
let age1 = 25;

// Variable & Constant Names
let firstName = "Sharath";
const MAX_VALUE = 100;
var age = 25;

// Function Names
function sayHello() {}
const add = function (a, b) { return a + b; };
const multiply = (a, b) => a * b;

// Class Names
class User {
  constructor(name) {
    this.name = name;
  }
}

// Object Property Names
const person = {
  name: "Sharath",
  age: 25,
  greet: function () {
    console.log("hi");
  },
};

// Parameters in Functions
function sum(a, b) {
  return a + b;
}
```

---

## One Statement, Many Variables

You can declare **multiple variables** in a single statement.

```js
let name = "Alice", age = 30, city = "New York";
```

---

## Re-Declaring Variables

* Variables declared with `var` **can** be re-declared.
* Variables declared with `let` or `const` **cannot** be re-declared.

```js
// With var
var car = "Volvo";
var car; // ✅ No error

// With let
let bike = "Yamaha";
// let bike; // ❌ Error: Cannot redeclare 'bike'
```

---

## Scope of Variables

There are **two main types of scope** in JavaScript:

1. **Global Scope** → Variables declared with `var` are accessible everywhere.
2. **Block Scope** → Variables declared with `let` or `const` are accessible only within the block they are declared.

```js
{
  let x = 10; // Block-scoped
  var y = 20; // Global-scoped
}

// console.log(x); // ❌ Error: x is not defined
console.log(y); // ✅ Output: 20
```

---

## Shadowing

Shadowing happens when an **inner scope variable** has the **same name** as an **outer scope variable**, hiding the outer one.

```js
let x = 10; // outer variable

function demo() {
  let x = 20; // shadows outer x
  console.log(x); // Output: 20 (inner x is used)
}

demo();
console.log(x); // Output: 10 (outer x is still intact)
```

---

## 🧾 Summary

* Use `let` for variables that **can change**.
* Use `const` for values that **won’t change**.
* Avoid `var` in modern JavaScript.
* Follow identifier rules and understand variable scope to write **clean and bug-free code**.