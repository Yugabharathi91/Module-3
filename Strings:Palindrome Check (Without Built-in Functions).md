# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.
a
## 🧾 Program

```python
a = "google"
b = ""

for i in range(len(a) - 1, -1, -1):
    b = b + a[i]

if a == b:
    print("Palindrome")
else:
    print("Not a Palindrome")
```

## Output
![alt text](image-3.png)
