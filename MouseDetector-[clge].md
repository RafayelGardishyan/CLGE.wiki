## MouseDetector(key)
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/mouse_detector.py#L13)

###### Warning: On linux you'll maybe need sudo to run your project with interaction [RJCB: again, bad idea: see KeyDetector]

With the MouseDetector object you can detect Mouse events and use them in your projects

### Init
```python
from clge import MouseDetector

left_button_detector = MouseDetector("left")
```

### Functions
* detect(): Will return True if the button is pressed and False if not
* setAsyncDetecting(function): (Warning: Experimental Function. Does not work good) Will run the function you gave if the button is pressed in the background

### Example
This:
```python
from clge import MouseDetector

left_button_detector = MouseDetector("left")

while True:
    print(left_button_.detect())
```
Will result in: (The while loop runned 5 times. The first 2 times I didn't press the left mouse button)
```
False
False
True
True
True
```