### Scenario
You want to create a new function functionName (getModel, printList, etc.), attached to class className (VBMManager, Report, etc.), so that you can do the following in python:
```python
import occam
obj = occam.className()
val = obj.functionName()
```
### Procedure
1. Add the hook in pyoccam.cpp, looking at similar functions to figure out what should go inside:
```python
DefinePyFunction(className, functionName) {
    ...
}
```

You'll likely return a `Py_BuildValue` if returning a primitive (`int`, `double`, etc.), `Py_None` if returning None, or a `PyObject` created using `PyString_FromString`, `PyList_New`, or something similar.

2. Add an entry to the `className_methods[]` struct in `pyoccam.cpp` to include your function:
```python
PyMethodDef(className, functionName)
```
3. Throw some documentation in there, would you.

Disclaimer: I barely know what the hell I'm talking about.

More info: https://medium.com/practo-engineering/execute-python-code-at-the-speed-of-c-extending-python-93e081b53f04