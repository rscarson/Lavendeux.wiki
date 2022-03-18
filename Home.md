## How it works
Highlight an expression, and press control space; Lavendeux will replace it with the answer.

Expressions can be composed of integers, floats, strings, as well as numbers of various bases:
```rust
// Integer, floating point or scientific notation numbers
5 + 5.56 + .2e+3

// Scientific numbers can be represented a number of ways
5.6e+7 - .6E7 + .2e-3

// Integers can also be represented in base 2, 8 or 16
0xFFA & 0b110 & 0777

// Strings are also supported
"foo" + "bar"
```

Beyond the simpler operators, the following operations are supported:
```rust
5 ** 2 // Exponentiation
6 % 2 // Modulo
3! // Factorial

// Bitwise operators AND, OR, and XOR:
0xF & 0xA | 0x2 ^ 0xF

// Bitwise SHIFT, and NOT
0xF < 1
0x1 > 2
~0xA
```

You can also assign values to variables to be used later:
They are case sensitive, and can be composed of underscores or alphanumeric characters
```rust
// You can also assign values to variables to be used later
x = 0xFFA & 0xFF0
x - 55 // The result will be 200

// A few constants are also pre-defined
value = pi * e * tau
```

Decorators can be put at the end of a line to change the output format. Valid decorators include:
**@bin, @oct, @hex, @int, @float, or @sci**
```rust
255 @hex // The result will be 0xFF
8 @oct // The result will be 0o10
5 @float // The result will be 5.0
```

The following functions are supported by default:
```rust
// String functions
concat("s1", "s2", ...) | strlen("string") | substr("string", start, [length])

// Rounding functions
ceil(n) | floor(n) | round(n, precision)

// Trigonometric functions
tan(r), cos(r), sin(r), atan(r), acos(r), asin(r), tanh(r), cosh(r), sinh(r)

// Rounding functions
ln(n) | log10(n) | log(n, base)
sqrt(n) | root(n, base)

// RNG functions
choose("argument 1", 2, 3.0, ...) | rand() | rand(min, max)

// Networking functions
get(url, ["header-name=value", ...]) | post(url, ["header-name=value", ...]) | resolve(hostname)

// Misc. functions
to_radians(degree_value) | abs(n) | tail(filename, [lines]) | time()
```