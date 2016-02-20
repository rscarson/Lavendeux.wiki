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
```
You can then use the *add(x, y)* function inside of Lavendeux expressions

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