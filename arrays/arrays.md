# JavaScript Arrays: A Comprehensive Guide

##  What is an Array?

An **array** in JavaScript is a special type of variable that can store **multiple values** under a single name.
This makes it easier to organize and access related data using **indexes**.

**Example:**

```js
const fruits = ["Apple", "Banana", "Cherry"];
console.log(fruits[0]); // Output: Apple
```

---

## The `slice()` Method

The `slice()` method returns a **shallow copy** of a portion of an array into a **new array**, **without modifying** the original array.

### Key Points

* Extracts elements from `startIndex` up to (but **not including**) `endIndex`.
* The original array remains unchanged.
* If `endIndex` is omitted, slicing continues to the end of the array.

---

### Syntax

```js
array.slice(startIndex, endIndex);
```

| Parameter    | Description                                                                        |
| ------------ | ---------------------------------------------------------------------------------- |
| `startIndex` | Index where extraction begins (inclusive).                                         |
| `endIndex`   | Index where extraction ends (exclusive). Optional — if omitted, slices to the end. |

---

### 💡 Example

```js
const fruits = ["Apple", "Banana", "Cherry", "Date"];
const sliced = fruits.slice(1, 3);

console.log(sliced);  // Output: ["Banana", "Cherry"]
console.log(fruits);  // Original array remains unchanged
```

**Explanation:**

* Extraction starts at index `1` (`Banana`) and stops before index `3` (`Date`).
* The `fruits` array is **not modified**.

---




# JavaScript `length` Property

The **`length`** property in JavaScript is used to determine **the number of elements in an array**

---

## `length` for Arrays

The `length` property returns the **number of elements** in an array.  
It is **read/write**, meaning you can both **get** and **set** its value.

### Example 1: Getting Array Length

```js
const fruits = ["Apple", "Banana", "Cherry"];
console.log(fruits.length); // Output: 3
```

---

### Example 2: Using `length` to Add Elements Dynamically

You can use `array[array.length]` to **add a new element** at the end of an array.

```js
const fruits = ["Apple", "Banana"];
fruits[fruits.length] = "Cherry";
console.log(fruits); // Output: ["Apple", "Banana", "Cherry"]
```

This method adds a new element at the **next available index** (equal to the current length).

---

### Example 3: Changing Array Length Manually

If you **assign a smaller number** to `length`, it truncates the array.

```js
const numbers = [10, 20, 30, 40, 50];
numbers.length = 3;
console.log(numbers); // Output: [10, 20, 30]
```

If you **increase the length**, it adds **empty slots** (undefined).

```js
numbers.length = 6;
console.log(numbers); // Output: [10, 20, 30, <3 empty items>]
```

---

