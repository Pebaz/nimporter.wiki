### Caching

When a Nim module is found on the Python path, Nimporter first checks to see if there is an existing build (`.pyd` or `.so`) that it can import before compiling.

If one is found, it is subsequently imported after [checking the Nim module's hash](https://github.com/Pebaz/nimporter/wiki/Nim-Module-Hashing).

If one is not found, the module is built and the artifact is stored in the `__pycache__` directory along with the other compiled Python files (`.pyc`).

You can also set Nimporter to [force recompilation](https://github.com/Pebaz/nimporter/wiki/Always-Build-(Ignore-Cached-Build-Artifacts)) for all Nim modules you want to import.

### Benefits

One of the benefits of storing the build artifacts in the `__pycache__` directory is that Git already ignores it (if a Python-specific `.gitignore` file exists).

Another benefit is that the project's file system is not cluttered up with build artifacts. This helps to maintain the illusion during development that the Nim file can be directly imported just like Python files are directly imported.