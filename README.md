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
