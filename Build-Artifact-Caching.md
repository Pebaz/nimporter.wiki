### Caching

When a Nim module is found on the Python path, Nimporter first checks to see if there is an existing build (`.pyd` or `.so`) that it can import before compiling.

If one is found, it is subsequently imported after [checking the Nim module's hash](https://github.com/Pebaz/nimporter/wiki/Nim-Module-Hashing).

If one is not found, the module is built and the artifact is stored in the `__pycache__` directory along with the other compiled Python files (`.pyc`).