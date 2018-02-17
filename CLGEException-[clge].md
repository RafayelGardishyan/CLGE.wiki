## CLGEException(message)
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/exceptions.py)

The CLGEExceptions class is a custom Exception class

### Init

[RJCB: remove]

```python
from clge import CLGEException

raise CLGEException("Example Exception")
```

### Functions

[RJCB: remove]

There are no functions

### Exmaple

[RJCB: No need to show an example how to trigger an exception :-) ]

This:
```python
from clge import CLGEException

raise CLGEException("Example Exception") 
print("No exception")
```
Will end the program with this output:
```
Example Exception
```