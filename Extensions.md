For a list of extensions built-in to Lavendeux, click [here](http://rscarson.github.io/Lavendeux/extensions)

Function extensions take in a list of arguments, and return a tuple of (Type, value).
Decorator extensions take in one value and return a string.

Below is a list of Types and Errors function extensions can return. They are defined in the lavendeux module.

If you return a value of type ERROR, then value must be one of the define Error.* values (see below).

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