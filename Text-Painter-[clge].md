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