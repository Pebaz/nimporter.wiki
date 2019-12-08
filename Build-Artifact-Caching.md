### Caching

When a Nim module is found on the Python path, Nimporter first checks to see if there is an existing build (`.pyd` or `.so`) that it can import before compiling.

If one is found, it is subsequently imported.

If one is not found, the module is built and the artifact is stored in the `__pycache__` directory along with the other compiled Python files (`.pyc`).

### Hashing

When Nimporter finds an already built version of the Nim module, it does not blindly import that file.

When the artifact was first created, an MD5 hash of the Nim source module is placed into a file within the `__pycache__` directory with the name: `<mod-name>.nim.hash`.

This file is used to determine if the current hash of the file at import time matches the previous hash of the file at build time.

If they match, the existing build is imported. If not, the module is rebuilt and the hash file updated.

This can make it extremely easy to use Nimporter with existing Python code because compilation only needs to happen once. Subsequent imports will simply use the cached version after a quick hash of the Nim file.