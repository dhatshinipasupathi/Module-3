# List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program

numbers = [10, 20, 30, 40, 50]

total = sum(numbers)

print("Sum of list items:", total)

## Output
<img width="1122" height="361" alt="image" src="https://github.com/user-attachments/assets/7f0d4ebb-a754-460e-95ad-a7b011997973" />

## Result
Thus, the Python program to calculate the sum of all elements in a list using the built-in sum() function was successfully executed, and the output was verified as 150.

# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
import re

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
l1 = []

for i in items:
    if not re.search("e", i):
        l1.append(i)

print(l1)
## Output
<img width="1117" height="152" alt="image" src="https://github.com/user-attachments/assets/a4fa5ad2-e5dd-4241-930a-6d0c51718c29" />

## Result
Thus, the Python program to filter words that do not contain the letter 'e' using regular expressions (re module) was successfully executed, and the output was verified as ['goal', 'sit'].

# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
def remove(a):
    n = int(input("Enter index: "))
    b = ""

    for i in range(len(a)):
        if i != n:
            b = b + a[i]

    return b

s = input("Enter a string: ")
print("Result:", remove(s))

## Output
<img width="1115" height="252" alt="image" src="https://github.com/user-attachments/assets/207629bd-d2fc-45ec-94cd-cc82f4f3918b" />

## Result
Thus, the Python program to remove the character at the specified index from a given string using a user-defined function and a for loop was successfully executed, and the output was verified.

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

## 🧾 Program
a = "google"
b = ""

for i in range(len(a) - 1, -1, -1):
    b = b + a[i]

if a == b:
    print("Palindrome")
else:
    print("Not a Palindrome")

## Output
<img width="1127" height="232" alt="image" src="https://github.com/user-attachments/assets/63046998-a44c-44e7-920c-e638bcc88438" />

## Result
Thus, the Python program to check whether the string "google" is a palindrome without using built-in functions was successfully executed, and the output was verified as Not a Palindrome.

# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
x = ('a', 'b', 'n', 5, 8, 10)

print('n' in x)
print(8 in x)

## Output
<img width="1132" height="246" alt="image" src="https://github.com/user-attachments/assets/66cc85f3-7d78-4da7-8515-ab11da867cb6" />

## Result
Thus, the Python program to check the existence of the elements 'n' and 8 in a tuple using the in operator was successfully executed, and both elements were found to be present (True).
