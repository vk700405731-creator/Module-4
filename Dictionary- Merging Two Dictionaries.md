## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~python
# Program to merge two dictionaries using the unpacking operator (**)

def merge(dict1, dict2):
    """
    Merge two dictionaries using the unpacking operator.
    Keys from dict2 overwrite keys from dict1 if duplicates exist.
    """
    if not isinstance(dict1, dict) or not isinstance(dict2, dict):
        raise TypeError("Both arguments must be dictionaries.")
    
    # Merge using dictionary unpacking
    merged_dict = {**dict1, **dict2}
    return merged_dict

def main():
    # Define two sample dictionaries
    dict1 = {"a": 1, "b": 2, "c": 3}
    dict2 = {"b": 4, "d": 5}

    # Merge and display result
    try:
        result = merge(dict1, dict2)
        print("Merged Dictionary:", result)
    except Exception as e:
        print("Error:", e)

if __name__ == "__main__":
    main()
~~~

## Output
<img width="613" height="166" alt="Screenshot 2026-12-19 213102" src="https://github.com/user-attachments/assets/a060f9fd-f964-4e0e-a97c-902f53e8b782" />


## Result
a Python program that merges **two dictionaries** and combines their key-value pairs.
