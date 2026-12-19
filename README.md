# List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program

## numbers = [10, 20, 30, 40, 50]

## total = sum(numbers)

## print("Sum of list items:", total)

## Output
<img width="1008" height="322" alt="image" src="https://github.com/user-attachments/assets/546ee6d7-2606-4b31-80f2-66b7e0cb6119" />


## Result
Thus, the Python program to calculate the sum of all elements in a list was successfully executed.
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
## import re

## items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
## l1 = []

## for i in items:
##    if not re.search("e", i):
##        l1.append(i)

print(l1)
## Output
<img width="1022" height="163" alt="image" src="https://github.com/user-attachments/assets/dd29afac-6be0-47d8-80d5-8c56c11b1793" />

## Result
Thus, the Python program to filter words that do not contain the letter 'e' using regular expressions was successfully executed.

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
## def remove(a):
##    n = int(input("Enter index: "))
##    b = ""

##    for i in range(len(a)):
##        if i != n:
##            b = b + a[i]

##    return b

## s = input("Enter a string: ")
## print("Result:", remove(s))

## Output
<img width="1013" height="226" alt="image" src="https://github.com/user-attachments/assets/c550355a-e637-4b81-9b2f-b017384afef3" />

## Result
Thus, the Python program to remove the character at the specified index from a string was successfully executed.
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
## a = "google"
## b = ""

## for i in range(len(a) - 1, -1, -1):
##    b = b + a[i]

## if a == b:
##    print("Palindrome")
## else:
##    print("Not a Palindrome")

## Output
<img width="1006" height="197" alt="image" src="https://github.com/user-attachments/assets/8eeddc73-7f85-4795-868c-b9eef1a5a66f" />


## Result
Thus, the Python program to check whether the given string "google" is a palindrome or not without using built-in functions was successfully executed.
# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
## x = ('a', 'b', 'n', 5, 8, 10)

## print('n' in x)
## print(8 in x)

## Output

<img width="1012" height="221" alt="image" src="https://github.com/user-attachments/assets/960d4c7d-32c3-408c-93e6-8fac7cdc3063" />

## Result
Thus, the Python program to check whether the elements 'n' and 8 exist in the given tuple using the in operator was successfully executed

