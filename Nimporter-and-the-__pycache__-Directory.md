Nimporter makes use of the `__pycache__` directory to store the following items:

* `.pyd` or `.so` build artifact ready to be imported by Python
* `<mod-name>.nim.hash` MD5 hash of the Nim module. Note that this is **only** the hash of the imported Nim file.
* `.exp` and `.lib` compilation output files.

One of each item is stored for every individual Nim module that is imported.

Note that if `foo.nim` imports `bar.nim` only `foo.pyd` will be stored in `__pycache__` because `bar.nim` was linked as part of the build artifact.