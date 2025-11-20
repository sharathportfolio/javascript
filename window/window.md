# JavaScript `alert()` Function

The **`alert()`** function is used to display a **popup message box** to the user.

It is commonly used for:
- Showing information
- Giving warnings
- Debugging (for checking values quickly)

---

## **Syntax**

```jsx
alert(message);
```

* **message** → The text or value you want to show in the popup.

---

## **Example 1: Simple Message**

```jsx
alert("Hello, World!");
```

Output: A popup box appears with the message → **"Hello, World!"**

---

## **Example 2: Using Variables**

```jsx
let name = "Salat";
alert("Welcome, " + name + "!");
```

Output: **"Welcome, Salat!"**

---

## **Example 3: Showing Numbers or Expressions**

```jsx
let a = 5;
let b = 10;
alert("Sum is: " + (a + b));
```

Output: **"Sum is: 15"**

---


# JavaScript `prompt()` Function

The **`prompt()`** function is used to **ask the user for input** using a popup dialog box.

It allows the user to **enter a value**, which your program can then **store and use**.

---

## **Syntax**

```jsx
prompt(text, defaultText);
```

* **text** → The message to display to the user.
* **defaultText** *(optional)* → A pre-filled default value in the input field.

---

## **Example 1: Basic Usage**

```jsx
let name = prompt("What is your name?");
alert("Hello, " + name + "!");
```

Popup → asks: **“What is your name?”**
If user types `Sharath`, output will be an alert saying:
**"Hello, Sharath!"**

---

## **Example 2: With Default Value**

```jsx
let city = prompt("Enter your city:", "New York");
alert("You live in " + city);
```

Popup → Input box shows default value **"New York"**.
If user types `London`, alert shows → **"You live in London"**

---

## **Example 3: Handling Cancel or Empty Input**

```jsx
let age = prompt("Enter your age:");

if (age === null) {
  alert("You canceled the input.");
} else if (age === "") {
  alert("You didn’t enter anything.");
} else {
  alert("You entered: " + age);
}
```
* If user clicks **Cancel** → Message: “You canceled the input.”
* If user leaves it empty → Message: “You didn’t enter anything.”
* Otherwise → Message: “You entered: 25” (or whatever number they typed)

---

## ⚠️ **Important Notes**

* The `prompt()` dialog **pauses code execution** until the user responds.
* The input value is always returned as a **string**, even if the user types a number.
  You can convert it using `Number()` or `parseInt()` if needed.

```jsx
let num = Number(prompt("Enter a number:"));
alert(num + 10); // Adds 10 to the entered number
```

---

## 💡 **Tip**

Use `prompt()` only for **simple input** during testing or demos.
For real-world applications, use **HTML forms or custom modal dialogs** instead.

