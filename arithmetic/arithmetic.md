
# JavaScript Increment and Decrement Operators

## **1. Increment Operator (`++`)**

The **increment operator** increases the value of a variable by **1**.

There are two types:

###  **a) Pre-Increment (`++x`)**
- Increases the value **before** using it.

```jsx
let x = 5;
let y = ++x; // x becomes 6 first, then y = 6
console.log(x, y); // Output: 6 6
```

### **b) Post-Increment (`x++`)**

* Uses the value **first**, then increases it.

```jsx
let x = 5;
let y = x++; // y = 5 first, then x becomes 6
console.log(x, y); // Output: 6 5
```

---

## **2. Decrement Operator (`--`)**

The **decrement operator** decreases the value of a variable by **1**.

There are two types:

### **a) Pre-Decrement (`--x`)**

* Decreases the value **before** using it.

```jsx
let x = 5;
let y = --x; // x becomes 4 first, then y = 4
console.log(x, y); // Output: 4 4
```

### **b) Post-Decrement (`x--`)**

* Uses the value **first**, then decreases it.

```jsx
let x = 5;
let y = x--; // y = 5 first, then x becomes 4
console.log(x, y); // Output: 4 5
```

---

## **Summary Table**

| Operator | Type           | Description                      | Example   | Result   |
| -------- | -------------- | -------------------------------- | --------- | -------- |
| ++x      | Pre-Increment  | Increment before using the value | x=5 → ++x | 6        |
| x++      | Post-Increment | Increment after using the value  | x=5 → x++ | 5 then 6 |
| --x      | Pre-Decrement  | Decrement before using the value | x=5 → --x | 4        |
| x--      | Post-Decrement | Decrement after using the value  | x=5 → x-- | 5 then 4 |

---

### 💡 **Note:**

* Works only with **numbers**.
* Often used in **loops** and **counters**.

```jsx
for (let i = 0; i < 3; i++) {
  console.log(i);
}
// Output: 0 1 2
```
