When Nimporter finds an already built version of the Nim module, it does not blindly import that file.

When the artifact was first created, an MD5 hash of the Nim source module is placed into a file within the `__pycache__` directory with the name: `<mod-name>.nim.hash`.

This file is used to determine if the current hash of the file at import time matches the previous hash of the file at build time.

If they match, the existing build is imported. If not, the module is rebuilt and the hash file updated.

This can make it extremely easy to use Nimporter with existing Python code because compilation only needs to happen once. Subsequent imports will simply use the cached version after a quick hash of the Nim file.

### Caveats

This can have subtle consequences. If you are currently coding in the following files:

* `car.nim`
* `engine.nim`
* `tesla.py`

And you have the following situation:

1. The `car.nim` file imports the `engine.nim` file
2. The `tesla.py` imports the `car.nim` file

Here is what will happen when you run or import the `tesla.py` file for the **first** time:

1. `tesla.py` will try to import `car.nim`, causing an initial compilation
2. During compilation, `car.nim` will import `engine.nim`
3. A build artifact will be produced and Python will import it

Before running or importing `tesla.py` again, you decide to change `engine.nim`.

On the **second** run/import of the `tesla.py`, the following things will happen:

1. `tesla.py` will try to import `car.nim` and will check that the stored hash matches the current hash
2. The stored `car.nim.hash` will match the current hash since `car.nim` did not change.
3. The stored (out of date) build artifact will be reused and Python will import it
4. The changes to `engine.nim` will not be reflected in the build.

How to go about fixing this?

### Development Solution

When distributing your app, you most likely do not want to insist that the end user install Python and Nim before using your application or library. However, on the off-chance that you do, this will not be an issue since the distributed Nim code is not expected to change, so the stale build will not have any adverse affects.

However, during development, when the Nim code is actively changing between runs, there must be a way of invalidating or ignoring the cached build.

To do this, simply change the way you import the module in Python from this:

```python
import nimporter
import car  # car.nim
```

To this:
```python
import nimporter
car = nimporter.Nimporter.import_nim_module('car')
```

Here are a couple more example usages:

```python
# Before
import nimporter
from foo.bar.baz import car

# After
import nimporter
car = nimporter.Nimporter.import_nim_module('foo.bar.baz.car')
```