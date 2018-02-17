## Screen(width, height, symbol='#', border=True)
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/drawer.py)

The screen object is necessary to init if you want to output data to the screen.

### Init

[RJCB: assume user can do that]

```python
from clge import Screen

scr = Screen(20, 20, "$", True)
```

### Functions

[RJCB: move to doc generation tool, e.g. Doxygen, as maintance by you may become too much of a burden]

* render(): Renders the screen
* clear_screen(): Clears the screen
* add_object(x, y, symbol=default_symbol, color=default_color): Adds an object to the screen
* add_polygon(width, height, x, y, symbol=default_symbol, color=default_color): Adds a polygon to the screen
* add_string(x, y, text, color=default_color): Adds a string to the screen
* clear_objects_list(): Remove all objects from the screen (Not necessary if auto_clear_objects_list option is enabled)
* do_timeout(): Do the timeout (Not necessary if auto_timeout option is enabled)
* set_console_size(width, height): Sets console size to given arguments
* auto_clear_objects_list_setter(value): Sets the value to the setting
* auto_timeout_setter(value): Sets the value to the setting
* color_setter(value): Sets the value to the setting
* console_change_setter(value): Sets the value to the setting
###### Notice: To change the border option just do ``scr.border = False/True``

### Example

[RJCB: Keep this]

This:
```python
from clge import Screen

scr = Screen(20, 20, "$", True)
scr.auto_clear_objects_list_setter(True)

scr.add_object(10, 10, "@", 15)

scr.render()
```
Will result in:
```
$$$$$$$$$$$$$$$$$$$$$
$                   $
$                   $
$                   $
$                   $
$                   $
$                   $
$                   $
$                   $
$                   $
$                   $
$          @        $
$                   $
$                   $
$                   $
$                   $
$                   $
$                   $
$                   $
$                   $
$$$$$$$$$$$$$$$$$$$$$
```