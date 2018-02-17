## paint_text(text, foreground=2, background=5, reset=True)
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/painter.py)

The Text Painter is a utility to color the text you want to print.

### Init and Example
This:
```python
from clge import paint_text

print(paint_text("Hello World", 2, 5, True))
```
Will result in:
```
Hello World
```
(White text, Black background)

[RJCB: using color codes is IMHO a bit outdated, rewrite code to use enums. Also the meaning of the True is not obvious, suggest to replace it by another enum to make meaning clear:

print(paint_text("Hello World", white, black, enum_name_no_idea_what_it_does))

]