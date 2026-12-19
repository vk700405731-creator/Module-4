# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
~~~python
# Original dictionary
my_dict = {'banana': 3, 'apple': 4, 'cherry': 2, 'date': 5}
# Sorting by values alphabetically
sorted_dict = dict(sorted(my_dict.items(), key=lambda item: item[1]))
print(sorted_dict)
~~~

## Sample Output
<img width="592" height="192" alt="image" src="https://github.com/user-attachments/assets/745c260f-500d-48a6-951d-a0b6fac2417d" />

## Result
 a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

