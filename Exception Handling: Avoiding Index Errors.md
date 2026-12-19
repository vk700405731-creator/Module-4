# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
~~~python
# Python program to handle IndexError when accessing list elements

# Define a list with some integer elements
list1 = [10, 20, 30, 40]

try:
    # Attempt to access an index that is out of range
    print("Accessing element at index 5...")
    element = list1[5]  # This will raise IndexError
    print(f"Element found: {element}")

except IndexError:
    # Handle the IndexError
    print("You're out of list range")

# Program continues normally after handling the exception
print("Program completed successfully.")
~~~

## Output
<img width="452" height="196" alt="image" src="https://github.com/user-attachments/assets/1b3ce7e8-61c3-4c56-8a71-3b748ce9c6f0" />

## Result
 a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.
