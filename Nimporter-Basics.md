For a fantastic to-the-point tutorial on how to use [Nimpy](https://github.com/yglukhov/nimpy) with Nimporter, check out the Nimpy library's [`tests`](https://github.com/yglukhov/nimpy/tree/master/tests) folder. It has lots of files that will help you integrate your Python codebase with extensions written in Nim.

To see basic Python types being passed, processed, and returned in using Nim, check [this](https://github.com/yglukhov/nimpy/blob/master/tests/nimfrompy.nim) out.

Nimpy `tests` Folder Link: https://github.com/yglukhov/nimpy/tree/master/tests

In that directory, you can expect to find these examples:

* Passing/Returning None, booleans, integers, floats, strings, lists, tuples, dictionaries, JSON, and objects.
* Defining/Raising Python exceptions from Nim.
* Yielding values back to Python using iterators in Nim.
* Exposing Nim functions with custom names.
* Exposing Nim extension modules with customized names and docstrings.
* Using Python builtin functions in Nim.
* Using passed Python objects and accessing methods and fields.
* Passing keyword arguments to a Python function.
