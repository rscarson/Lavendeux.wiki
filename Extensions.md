Extensions will shortly be able to used in order to add functions and decorators to Lavendeux:

Extensions will be written in python and be placed in the extensions directory

### Functions
Here is a simple example, that could be placed in a module named *add.py*:
```Python
    from lavendeux import Types, Errors

    def call(args):
            # Check number of arguments
            if len(args) != 2:
                return (Types.ERROR, Errors.INVALID_ARGS)

            # Return answer
	    return (Types.FLOAT, args[0] + args[1])
    
    def help():
        return "Help message"
```
You can then use the *add(x, y)* function inside of Lavendeux expressions, as well as help('add') to get information about the function.

The lavendeux module contains Definitions required to communicate with Lavendeux.

Functions must define a call() method, taking in one argument - a list.

call() must return a tuple (type, value)

If type is Types.ERRROR, then value must be set to A value defined in lavendeux.Error

### Decorators
Extensions can also add decorators, that can be used at the end of the an expression with @\<name\>

```Python
    from lavendeux import Types, Errors

    def decorate(value):
            return "String"
```

Decorator extensions take in one value and return a string.

Types
-----

| Type | Description |
| ----- | ------------ |
| Types.Error | An error, see the table below |
| Types.INT | An integer value (C long long int) |
| Types.FLOAT | A float value (C long double) |
| Types.STRING | A string of up to 4095 characters. Additional characters are discarded |

Errors
------

| Error | Usage |
| ----- | ----- |
| Error.UNKNOWN | Cause of error is not known |
| Error.NONE | No error has occured... Probably don't use this |
| Error.INVALID_ARGS | Arguments were invalid, or wrong number of arguments |
| Error.INVALID_NAME | A function/decorator/variable name was not recognized |
| Error.SYNTAX_ERROR | Error in syntax |
| Error.ALLOCATION | Error allocating memory |
| Error.TYPE | Wrong argument type |
| Error.BAD_EXTENSION | Error executing or loading an extension |

Unicode support
---------------

Arguments are all unicode strings, and unicode strings are supported for the STRING type.

help() messages are not unicode, however.