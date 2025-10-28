# JavaScript Data Types

In JavaScript, **data types** define the kind of value a variable can hold.
There are **two main types** of data: **Primitive** and **Non-Primitive (Reference)**.

---

## 1. Primitive Data Types

Primitive data types are **basic** — they hold **only one value** at a time.

| Data Type     | Description                                              | Example                                  |
| ------------- | -------------------------------------------------------- | ---------------------------------------- |
| **String**    | Text values (words or sentences).                        | `"Hello"`, `'World'`, `` `Hi ${name}` `` |
| **Number**    | Any number (integer or decimal).                         | `10`, `3.14`, `-5`                       |
| **Boolean**   | Only two values — `true` or `false`.                     | `true`, `false`                          |
| **Undefined** | A variable that has been declared but not given a value. | `let a; // a is undefined`               |
| **Null**      | A variable with no value on purpose.                     | `let b = null;`                          |
| **Symbol**    | A unique and special value, often used as object keys.   | `const id = Symbol("id");`               |
| **BigInt**    | Used for very large numbers.                             | `const big = 12345678901234567890n;`     |

---

### Example

```js
let name = "Alice";     // String
let age = 25;           // Number
let isStudent = true;   // Boolean
let city;               // Undefined
let car = null;         // Null
let id = Symbol("id");  // Symbol
let bigNum = 12345678901234567890n; // BigInt

console.log(typeof name); // "string"
console.log(typeof age);  // "number"
```

---

## 2. Non-Primitive (Reference) Data Types

These are **complex data types** — they can store **multiple values** or **collections** of data.

| Data Type    | Description                                | Example                                    |
| ------------ | ------------------------------------------ | ------------------------------------------ |
| **Object**   | Stores data in key–value pairs.            | `{ name: "Alice", age: 25 }`               |
| **Array**    | Stores multiple values in an ordered list. | `["Apple", "Banana", "Cherry"]`            |
| **Function** | A block of code that performs a task.      | `function greet() { console.log("Hi!"); }` |

---

### Example

```js
// Object
const person = { name: "Bob", age: 30 };

// Array
const colors = ["Red", "Green", "Blue"];

// Function
function greet() {
  console.log("Hello World!");
}

console.log(person.name); // Bob
console.log(colors[1]);   // Green
greet();                  // Hello World!
```

---

## Summary

| Category          | Types                                                    |
| ----------------- | -------------------------------------------------------- |
| **Primitive**     | String, Number, Boolean, Undefined, Null, Symbol, BigInt |
| **Non-Primitive** | Object, Array, Function                                  |

---

> 💡 **Tip:**
> You can check the data type of any value using the `typeof` operator:
>
> ```js
> console.log(typeof "Hello"); // "string"
> console.log(typeof 42);      // "number"
> console.log(typeof null);    // "object" (this is a known JavaScript quirk!)
> ```

---
