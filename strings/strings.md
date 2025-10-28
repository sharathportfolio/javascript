
# JavaScript `length` Property

The **`length`** property in JavaScript is used to determine **the number of characters in a string**.

---

## `length` for Strings

The `length` property of a string returns the **total number of characters** in the string, including spaces and punctuation.

### Example:

```js
const message = "Hello, World!";
console.log(message.length); // Output: 13
```

Each character (including spaces and punctuation) counts toward the total length.

---

# JavaScript String Case Conversion

## **1. `toLowerCase()`**

The `toLowerCase()` method converts **all characters** in a string to **lowercase**.

### **Syntax:**
```jsx
string.toLowerCase();
```

### 💡 **Example:**

```jsx
const text = "Hello WORLD";
console.log(text.toLowerCase()); 
// Output: "hello world"
```

---

## **2. `toUpperCase()`**

The `toUpperCase()` method converts **all characters** in a string to **uppercase**.

### **Syntax:**

```jsx
string.toUpperCase();
```

### **Example:**

```jsx
const text = "Hello world";
console.log(text.toUpperCase()); 
// Output: "HELLO WORLD"
```

---

### **Tip:**

These methods **don’t change the original string** — they return a **new string**.

```jsx
let word = "JavaScript";
let lower = word.toLowerCase();
let upper = word.toUpperCase();

console.log(word);  // "JavaScript"
console.log(lower); // "javascript"
console.log(upper); // "JAVASCRIPT"
```