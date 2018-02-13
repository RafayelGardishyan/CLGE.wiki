## CLGEException(message)
[[source]](https://github.com/RafayelGardishyan/CLGE/blob/master/clge/exceptions.py)

The CLGEExceptions class is a custom Exception class

### Init
```python
from clge import CLGEException

raise CLGEException("Example Exception")
```

### Functions
There are no functions

### Exmaple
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