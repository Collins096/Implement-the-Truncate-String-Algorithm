# ✂️ Truncate a String (JavaScript)

## 📌 Description

This project implements a simple JavaScript function that truncates a string to a specified length and appends `"..."` if the string exceeds that length.

It is a beginner-friendly exercise focused on string manipulation and conditional logic.

---

## 🚀 How It Works

The function follows these rules:

* If the string length is **greater than the given number**, it is truncated to that length and `"..."` is added at the end.
* If the string length is **less than or equal to the given number**, it is returned unchanged.

---

## 💻 Code

```javascript id="trunc-code"
function truncateString(str, num) {
  if (str.length > num) {
    return str.slice(0, num) + "...";
  } else {
    return str;
  }
}
```

---

## 📊 Example Outputs

| Input                            | Output   |
| -------------------------------- | -------- |
| truncateString("Hello World", 5) | Hello... |
| truncateString("A-", 1)          | A...     |
| truncateString("Short", 10)      | Short    |
| truncateString("JavaScript", 4)  | Java...  |

---

## 🧠 Key Concepts Learned

* String length (`.length`)
* String slicing (`.slice()`)
* Conditional statements (`if...else`)
* Basic algorithm design

---

## ⚠️ Notes

* The function assumes valid string and number inputs
* Uses simple truncation logic (no word preservation)

---

## 📈 Future Improvements

* Avoid cutting words in half (word-safe truncation)
* Add UI version (web app)
* Add user input validation

---

## 👨‍💻 Author

Collins Mwangi

---

## 📜 License

This project is open-source and free to use.
