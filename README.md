<p align="center">
  <a href="https://pythonbeginner.help">
    <img src="https://pythonbeginner.help/brand/logo-horizontal.png" alt="Python Beginner Help" width="440">
  </a>
</p>

# Python Error Fixes 🐍🔧

> A searchable index of the Python errors beginners hit most — what they mean, why they happen, and how to fix them.

Paste your error message into your editor's search (or use <kbd>Ctrl/Cmd</kbd>+<kbd>F</kbd> on this page) and jump to the fix. Each entry links to a full, step-by-step walkthrough on **[pythonbeginner.help](https://pythonbeginner.help)**.

## How to read a Python traceback

Python prints the *last* line of a traceback as the error type and message — read it bottom-up:

```text
Traceback (most recent call last):
  File "app.py", line 3, in <module>
    print(items[5])
          ~~~~~^^^
IndexError: list index out of range
```

The error **type** (`IndexError`) tells you the category; the **message** (`list index out of range`) tells you the specifics. Find your type below.

## Error index

| Error | Typical message | Common cause | Fix |
|-------|-----------------|--------------|-----|
| `AttributeError` | `'NoneType' object has no attribute 'x'` | Using the result of a function that returned `None` | [Fix →](https://pythonbeginner.help/errors/attributeerror-nonetype-object-has-no-attribute-fix/) |
| `AttributeError` | `'list' object has no attribute 'x'` | Calling a string/dict method on a list | [Fix →](https://pythonbeginner.help/errors/attributeerror-list-object-has-no-attribute-fix/) |
| `AttributeError` | `'str' object has no attribute 'x'` | Treating a string like a list or number | [Fix →](https://pythonbeginner.help/errors/attributeerror-str-object-has-no-attribute-fix/) |
| `IndexError` | `list index out of range` | Index ≥ length of the list | [Fix →](https://pythonbeginner.help/errors/indexerror-list-index-out-of-range-fix-explained/) |
| `IndexError` | `tuple index out of range` | Index past the end of a tuple | [Fix →](https://pythonbeginner.help/errors/indexerror-tuple-index-out-of-range-fix/) |
| `KeyError` | `'somekey'` | Reading a dict key that doesn't exist | [Fix →](https://pythonbeginner.help/errors/keyerror-when-accessing-dictionary-values-fix/) |
| `IndentationError` | `unexpected indent` | A line is indented when it shouldn't be | [Fix →](https://pythonbeginner.help/errors/indentationerror-unexpected-indent-fix/) |
| `IndentationError` | `expected an indented block` | A block (after `:`) is empty or not indented | [Fix →](https://pythonbeginner.help/errors/indentationerror-expected-an-indented-block-fix/) |
| `ImportError` | `No module named 'x'` | Package not installed or wrong name | [Fix →](https://pythonbeginner.help/errors/importerror-no-module-named-x-fix/) |
| `ImportError` | `cannot import name 'x'` | Name doesn't exist / circular import | [Fix →](https://pythonbeginner.help/errors/importerror-cannot-import-name-fix/) |
| `FileNotFoundError` | `[Errno 2] No such file or directory` | Wrong path or working directory | [Fix →](https://pythonbeginner.help/errors/filenotfounderror-errno-2-no-such-file-or-directory-fix/) |
| `AssertionError` | *(often blank)* | An `assert` condition was `False` | [Fix →](https://pythonbeginner.help/errors/assertionerror-in-python-causes-and-fixes/) |

## Quick fixes by example

### `IndexError: list index out of range`

```python
items = ["a", "b", "c"]
print(items[3])   # ✗ valid indexes are 0, 1, 2
```

```python
items = ["a", "b", "c"]
if len(items) > 3:
    print(items[3])   # ✓ check the length first
```

[Full explanation →](https://pythonbeginner.help/errors/indexerror-list-index-out-of-range-fix-explained/)

### `KeyError: 'name'`

```python
user = {"id": 1}
print(user["name"])        # ✗ key 'name' is missing
```

```python
user = {"id": 1}
print(user.get("name"))    # ✓ returns None instead of crashing
print(user.get("name", "Anonymous"))  # ✓ with a default
```

[Full explanation →](https://pythonbeginner.help/errors/keyerror-when-accessing-dictionary-values-fix/)

### `AttributeError: 'NoneType' object has no attribute ...`

```python
result = my_list.sort()   # sort() returns None, not the list
result.append(5)          # ✗ result is None
```

```python
my_list.sort()            # ✓ sorts in place
my_list.append(5)         # ✓ use the list itself
```

[Full explanation →](https://pythonbeginner.help/errors/attributeerror-nonetype-object-has-no-attribute-fix/)

## More

- 📚 Full error library: **[pythonbeginner.help/errors](https://pythonbeginner.help/errors/)**
- 🧠 New to tracebacks? Start with the [common errors beginner guide](https://pythonbeginner.help/errors/common-python-errors-explained-beginner-guide/).
- 🏋️ Practice: [python-beginner-exercises](https://github.com/python-beginner-help/python-beginner-exercises)

## License

Released under [CC0 1.0](LICENSE) by **pythonbeginner.help** — use it however you like.
