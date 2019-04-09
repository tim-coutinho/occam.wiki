
### Classes ###
* Use CapWords convention for class names
* Class methods are all lowercase with underscore separators (obj.do_something())
* Private attributes should start with "_"
* Class internal methods should start with "_"
* Don't use "super", instead use ParentClass()
* Use @classmethod instead of @staticmethod, when needed

### Functions ###
* Names are lowercase, separated by underscores (ex. do_fit())
* Use named parameters when calling a function with 2 or more arguments (ex. do_fit(arg1=blah, arg2=foo))
* Include docstrings describing what the function does, parameters, return value, and any error raised
* Always use type hints for parameters and return values

### Exceptions ###
* Exceptions are a good thing. When there is a problem, it is generally a better solution to raise an exception rather than return "None"
* When needed, create a new specific Error type (ex. FileNotFoundError). This will provide the caller with a better handling options
* New error exceptions should end in "Error"
* New error exceptions must be inherited from Exception