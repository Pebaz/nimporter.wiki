# Passing Basic Python Types to Nim Functions

In this section, we will explore how to pass these data types to Nim functions:

* `int`
* `str`
* `list`
* `dict`
* `tuple`

It is assumed that the `nimporter` library is imported before importing the Nim module and that the Nim module imports the `nimpy` library. Imports will not be shown after the initial example for purposes of brevity.

### Integers

```python
import nimporter  # Allow the import of Nim modules
import test_int

print(add_nums(1024, 2048))  # Prints 3072
```

```nim
# test_int.nim
import nimpy

proc add_nums(a: int, b: int): int {.exportpy.} =
    return a + b
```
