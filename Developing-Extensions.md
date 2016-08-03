Extensions should be placed in the extensions directory, where Lavendeux was installed. All extensions are python based.

The Lavendeux module must be imported from all extensions, as it contains important definitions such as types and errors.

The call() function will allows your module to act as a callable function. It takes one argument, a list. It should return a tuple of a type (from the Lavendeux module) and a value.

The decorate() function allows your module to act as a decorator, used by adding @<mod name> to the end of an expression. It takes a single value as an argument and returns a string.

All extensions should define a help() function taking no arguments, and returning a string. It allows the user to call help('your module name').

I recommend limiting the amount of time your extension runs to 0.5 seconds maximum, in order to avoid lagging input for the user.