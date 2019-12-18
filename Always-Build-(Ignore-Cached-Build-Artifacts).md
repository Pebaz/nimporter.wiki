If you need to know that you are getting the most recent build of any Nim module that is imported by your program, you can set the `IGNORE_CACHE` parameter on Nimporter to `True`.

While set, any Nim file that is imported will be recompiled to ensure that any changes that were made since last time (perhaps to a file that the Nim file imports) are reflected in the extension library loaded by the Python runtime.

To use the flag, simply:

```python3
import nimporter
nimporter.IGNORE_CACHE = True  # Rebuild all Nim files

import the_nim_file  # Ensures a rebuild
```