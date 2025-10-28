# JavaScript `Math.floor()` Method

The **`Math.floor()`** method in JavaScript **rounds a number down** to the **nearest integer**.

It always moves **toward negative infinity** (i.e., it rounds *down*).

---

## **Syntax**

```js
Math.floor(number);
```

| Parameter | Description                       |
| :-------- | :-------------------------------- |
| `number`  | The value you want to round down. |

---

## **Examples**

### Example 1: Basic Usage

```js
console.log(Math.floor(4.9));  // Output: 4
console.log(Math.floor(4.1));  // Output: 4
```

📝 **Explanation:**
No matter what the decimal part is, `Math.floor()` removes it and returns the **next lowest integer**.

---

### Example 2: With Negative Numbers

```js
console.log(Math.floor(-4.1)); // Output: -5
console.log(Math.floor(-4.9)); // Output: -5
```

📝 **Explanation:**
For **negative numbers**, it rounds down (toward smaller numbers), so `-4.1` becomes `-5`.

---

### Example 3: With Variables

```js
let num = 7.8;
let result = Math.floor(num);
console.log(result); // Output: 7
```

📝 **Explanation:**
You can use `Math.floor()` to round variable values in calculations.

---

### Example 4: With Division

```js
let result = Math.floor(10 / 3);
console.log(result); // Output: 3
```

📝 **Explanation:**
`10 / 3 = 3.333...`, and `Math.floor()` returns **3**.

---

## 💡 **Use Cases**

* Getting **integer values** from decimal numbers.
* Useful in **indexing**, **loops**, and **random number generation**.

---

### Example 5: With `Math.random()`

```js
let randomNum = Math.floor(Math.random() * 10);
console.log(randomNum); // Output: Any integer from 0 to 9
```

📝 **Explanation:**
`Math.random()` gives a random decimal, and `Math.floor()` makes it an **integer**.

---

## 🧾 **Summary**

| Feature                       | Description                                     |
| :---------------------------- | :---------------------------------------------- |
| **Purpose**                   | Rounds a number **down** to the nearest integer |
| **Return Type**               | Number                                          |
| **Affects Negative Numbers?** | Yes — rounds toward smaller value               |
| **Common Use**                | Random numbers, removing decimal parts          |

---

> 💡 **Tip:**
> Use `Math.floor()` when you need **whole numbers** but want to **always round down**, even for negative values.



# JavaScript Math Methods: `Math.pow()``

---

## `Math.pow()` — Exponentiation

The **`Math.pow()`** method returns the **result of raising a number to a power**.

---

### **Syntax**

```js
Math.pow(base, exponent);
```

| Parameter  | Description                     |
| :--------- | :------------------------------ |
| `base`     | The number to be raised.        |
| `exponent` | The power to raise the base to. |

---

### **Examples**

#### Example 1: Basic Usage

```js
console.log(Math.pow(2, 3)); // Output: 8
console.log(Math.pow(5, 2)); // Output: 25
```

📝 **Explanation:**
`2³ = 8` and `5² = 25`.

---

#### Example 2: Negative Exponent

```js
console.log(Math.pow(2, -2)); // Output: 0.25
```

📝 **Explanation:**
`2⁻²` = `1 / (2²)` = `1 / 4` = `0.25`.

---

#### Example 3: Zero and Negative Base

```js
console.log(Math.pow(0, 3));  // Output: 0
console.log(Math.pow(-3, 2)); // Output: 9
console.log(Math.pow(-3, 3)); // Output: -27
```

📝 **Explanation:**
`Math.pow()` works with both **positive and negative bases**.

---

### 💡 **Alternative (Modern JS)**

You can also use the **exponentiation operator (`**`)**:

```js
console.log(2 ** 3); // Output: 8
console.log(5 ** 2); // Output: 25
```

✅ **Same as:** `Math.pow(2, 3)`

---

### 🧾 **Summary**

| Feature                | Description                           |
| :--------------------- | :------------------------------------ |
| **Purpose**            | Raises a number to a specified power. |
| **Returns**            | Number                                |
| **Modern Alternative** | `**` operator                         |

---

## `Math.round()` — Rounding Numbers

The **`Math.round()`** method rounds a number **to the nearest integer**.

---

### **Syntax**

```js
Math.round(number);
```

| Parameter | Description                  |
| :-------- | :--------------------------- |
| `number`  | The value you want to round. |

---

### **Examples**

#### Example 1: Positive Numbers

```js
console.log(Math.round(4.4)); // Output: 4
console.log(Math.round(4.6)); // Output: 5
```

**Explanation:**

* If the decimal is **0.5 or higher**, it rounds **up**.
* If the decimal is **less than 0.5**, it rounds **down**.

---

#### Example 2: Negative Numbers

```js
console.log(Math.round(-4.4)); // Output: -4
console.log(Math.round(-4.6)); // Output: -5
```

**Explanation:**
For negative numbers, it rounds to the **nearest integer** as well — still following the same 0.5 rule.

---

#### Example 3: With Variables

```js
let price = 99.7;
let finalPrice = Math.round(price);
console.log(finalPrice); // Output: 100
```

---

### **Summary**

| Feature           | Description                                               |
| :---------------- | :-------------------------------------------------------- |
| **Purpose**       | Rounds to the nearest integer.                            |
| **Rounding Rule** | `.5` and above rounds **up**.                             |
| **Return Type**   | Number                                                    |
| **Common Use**    | Handling prices, scores, or user-friendly display values. |

---

> 💡 **Tip:**
> Use `Math.round()` for **standard rounding**,
> `Math.floor()` to **always round down**,
> and `Math.ceil()` to **always round up**.
