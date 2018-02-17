## convert_to_code(char) and convert_to_char(code)
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/key_detector.py#L37)

This two converters help you to convert char (a letter in string format) to code (a number) and back

### Init and Example
This:
```python
from clge import convert_to_code, convert_to_char

print(convert_to_code("A"), "," ,convert_to_char(52))
```
Will result in:
```
65 , 4
```

[RJCB: looks like a private function to me, suggest to move doc and example to Doxygen]