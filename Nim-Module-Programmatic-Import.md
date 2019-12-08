To import Nim modules from anywhere on the file system, you can use the `import_nim_module` of the Nimporter class.

### Examples

```python
from nimporter import Nimporter

foo = Nimporter.import_nim_module('foo', ['/some/random/dir/on/the/file/system'])

foo = Nimporter.import_nim_module('foo', [
    '/custom/search',
    '/paths/can/be',
    '/provided/if/the',
    '/module/location',
    '/is/unknown'
])
```