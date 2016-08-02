Extensions will shortly be able to used in order to add functions and decorators to Lavendeux:

Extensions will be written in python and be placed in the extensions directory

Here are all the extensions that come built-in

| Name | Arguments | Return Type | Returns / Result | Notes |
| ---- | --------- | ------- | ---- | --- |
| choose( ... ) | Any number, of any types | Mixed | Returns one of its arguments at random | Arguments do not have to all be of the same type
| complement(color_code) | An html color code, 0xFFFFFF for example | Integer | The complementary color | Best used with the @hex decorator
| echo(msg) | A string | None | Prints a message to the debug console |
| hostname(ip_address) | An IP address string | String | The hostname associated to an IP address | 500ms timeout
| ping(host) | A hostname or IP address | Integer | Number of milliseconds neeeded to ping specified host | Only works if Lavendeux is started as administrator |
| pokedex(pokemon) | A pokedex number or pokemon name | If argument is an integer, return the pokemon with that number. If it's a pokemon name, return its number |
| rand() or rand(min, max) | None, or a minimum and maximum integer defining a range | Integer or Float | Without arguments, returns a float between 0 and 1, or an integer in the specified range | Range is inclusive
| regex(regex, value) | A python regular expression, and a string | String | The first match for regex in value | Uses [Python regex syntax](https://docs.python.org/2/library/re.html)
| resolve(hostname) | A resolvable hostname | String | IP address associated to the hostname | 500ms timeout
| strlen(string) | A string | Integer | length of string
| tail(filename) or tail(filename, max_lines) | An absolute filename, and an optional number of lines to read | String | Up to max_lines from the end of the file, as many complete lines as possible up to 4095 characters
| unixtime() | None | Integer | A unix timestamp
| @unixtime | N/A | N/A | Formats a unix timestamp into human readable format
| urldecode(string) | A urlencoded string | String | Decodes entities in a URL component
| urlencode(string) | A string | String  | Escapes a string for use in a URL component
| wget(url) | A url | A string | Up to 4095 characters from a plaintext resource at url | Assumes HTTP if not specified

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