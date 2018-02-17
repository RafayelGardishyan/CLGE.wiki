## KeymapGenerator()
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/key_detector.py#L49)

This is a class to simplify generate_keymap functions

### Init
```python
from clge import KeymapGenerator

kg = KeymapGenerator()
```

### Functions
* add(name, key): Adds a key to the keys list
* generate(): Return a keymap with keys added before

### Example
```python
from clge import KeymapGenerator

kg = KeymapGenerator()
kg.add("up", "w")
kg.add("down", "s")
keys = kg.generate()
```

[RJCB: let example show how user would use it. Demonstrate the problem it solves]