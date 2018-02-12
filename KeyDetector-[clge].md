## KeyDetector(key)
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/key_detector.py#L13)

###### Warning: On linux you'll maybe need sudo to run your project with interaction  
With KeyDetector object you can detect keyboard events and use them in your project.

### Init
```python
from clge import KeyDetector

w_detector = KeyDetector("w")
```

### Functions
* detect(): Will return True if the key is pressed and False if not
* setAsyncDetecting(function): (Warning: Experimental Function. Does not work good) Will run the function you gave if the key is pressed in the background

### Example
This:
```python
from clge import KeyDetector

w_detector = KeyDetector("w")

while True:
    print(w_detector.detect())
```
Will result in:
(The while loop runned 5 times. The first 2 times I didn't press the w button)
```
False
False
True
True
True
```