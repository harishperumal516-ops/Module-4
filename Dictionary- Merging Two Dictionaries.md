## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}

def merge():
    dict3 = {**dict1, **dict2}
    return dict3

print(merge())
```


## Output
<img width="297" height="26" alt="image" src="https://github.com/user-attachments/assets/c6d9f572-23e9-4560-9fb3-820187c63389" />

## Result
Successfully Wrote To write a Python program that merges **two dictionaries** and combines their key-value pairs.
