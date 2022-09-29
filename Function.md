A function is identified by its unique name. Every function may have any number of non-negative inputs and a numeric output. The inputs and outputs may be either a `float` type, an `int` type or a `number` type (which is `int|float`).

## Function Definition
A function may be registered for a given parser statically (before expressions are parsed). This can be done by invoking `FunctionRegistry::register()`.
```php
$registry = $parser->getFunctionRegistry();
$registry->register("intp1", static fn(int $x) : int => $x + 1);
$registry->register("num2", static fn(float $x) : float => $x * 2);
$registry->register("dist2d", static fn(float $x1, float $y1, float $x2, float $y2) : float => sqrt($x * $x + $y * $y));

$parser->parse("int(2)")->evaluate(); // 3
$parser->parse("num2(num2(2))")->evaluate(); // 8
$parser->parse("dist2d(2, 3, 4, 5)")->evaluate(); // 1032
```

A function may be registered as _deterministic_ so that it is expected to return the same result for the same set of inputs (the meaning of _deterministic_ here is the same as it's meaning in the context of SQL). To register a deterministic function, the `deterministic` parameter must be set to `true` at the time of registration.
```php
$registry->register("sum", static fn(int|float $x, int|float $y) : int|float => $x + $y, true /* register this function as deterministic */);
```
A deterministic function leaves an easy optimization path — deterministic functions with deterministic inputs can be computed during the _parsing_ stage rather than the _evaluation_ stage. Some of the example instances of this optimization are listed below:
- The expression `max(sum(2, 3), sum(4, 5))` is pre-computed as `9`. The functions `max()` and `sum()` are invoked only during the parsing stage and no function call occurs during evaluation.
- The expression `max(sum(x, 3), sum(4, 5))` is pre-computed as `max(sum(x, 3), 9)`. The function call `sum(4, 5)` is resolved during the parsing stage, while the other function calls are resolved during evaluation.
- No optimization transformation occurs on the expression `max(sum(x, y), sum(z, w))`.

## Function Call Syntax
A function call is made by mentioning the function name followed by an open and a close curve bracket containing the function arguments. Function arguments must be separated by a comma, such as `fn()`, `fn(x)`, `fn(x, y)`, etc. If no argument is supplied following a comma, the function's default value for the parameter is used.

For example, for the given function `fn(int $x = 1, int $y = 2) : int => $x + $y`:
- The function call `fn()` resolves to `3`.
- The function call `fn(2)` resolves to `4`.
- The function call `fn(2, 3)` resolves to `5`.
- The function call `fn(2, )` resolves to `4`.
- The function call `fn(,)` resolves to `3`.
- The function call `fn(, 1)` resolves to `2`.

For the given function `fn(int $x = 1, int $y) : int => $x + $y`:
- The function call `fn()` throws a `ParseException` as the parameter `$y` does not have a default value.
- The function call `fn(1)` throws a `ParseException` as the parameter `$y` does not have a default value.
- The function call `fn(1,)` throws a `ParseException` as the parameter `$y` does not have a default value.
- The function call `fn(, 1)` resolves to `2`.

## List of available functions
Below is a list of functions provided by `arithmexp` out-of-the-box. These functions are directly ported from [PHP's list of math functions](https://www.php.net/manual/en/ref.math.php) and behave the same way.
- [`abs(number num) : number`](https://www.php.net/manual/en/function.abs.php) — Absolute value
- [`acos(float num) : float`](https://www.php.net/manual/en/function.acos.php) — Arc cosine
- [`acosh(float num) : float`](https://www.php.net/manual/en/function.acosh.php) — Inverse hyperbolic cosine
- [`asin(float num) : float`](https://www.php.net/manual/en/function.asin.php) — Arc sine
- [`asinh(float num) : float`](https://www.php.net/manual/en/function.asinh.php) — Inverse hyperbolic sine
- [`atan2(float y, float x) : float`](https://www.php.net/manual/en/function.atan2.php) — Arc tangent of two variables
- [`atan(float num) : float`](https://www.php.net/manual/en/function.atan.php) — Arc tangent
- [`atanh(float num) : float`](https://www.php.net/manual/en/function.atanh.php) — Inverse hyperbolic tangent
- [`ceil(number num) : float`](https://www.php.net/manual/en/function.ceil.php) — Round fractions up
- [`cos(float num) : float`](https://www.php.net/manual/en/function.cos.php) — Cosine
- [`cosh(float num) : float`](https://www.php.net/manual/en/function.cosh.php) — Hyperbolic cosine
- [`deg2rad(float num) : float`](https://www.php.net/manual/en/function.deg2rad.php) — Converts the number in degrees to the radian equivalent
- [`exp(float num) : float`](https://www.php.net/manual/en/function.exp.php) — Calculates the exponent of e
- [`expm1(float num) : float`](https://www.php.net/manual/en/function.expm1.php) — Returns exp(number) - 1, computed in a way that is accurate even when the value of number is close to zero
- [`fdiv(float num1, float num2) : float`](https://www.php.net/manual/en/function.fdiv.php) — Divides two numbers, according to IEEE 754
- [`floor(number num) : float`](https://www.php.net/manual/en/function.floor.php) — Round fractions down
- [`fmod(float num1, float num2) : float`](https://www.php.net/manual/en/function.fmod.php) — Returns the floating point remainder (modulo) of the division of the arguments
- [`getrandmax() : int`](https://www.php.net/manual/en/function.getrandmax.php) — Show largest possible random value
- [`hypot(float x, float y) : float`](https://www.php.net/manual/en/function.hypot.php) — Calculate the length of the hypotenuse of a right-angle triangle
- [`intdiv(int num1, int num2) : int`](https://www.php.net/manual/en/function.intdiv.php) — Integer division
- [`lcg_value() : float`](https://www.php.net/manual/en/function.lcg-value.php) — Combined linear congruential generator
- [`log10(float num) : float`](https://www.php.net/manual/en/function.log10.php) — Base-10 logarithm
- [`log1p(float num) : float`](https://www.php.net/manual/en/function.log1p.php) — Returns log(1 + number), computed in a way that is accurate even when the value of number is close to zero
- [`log(float num, float base = M_E) : float`](https://www.php.net/manual/en/function.log.php) — Natural logarithm
- [`max(number ...values) : number`](https://www.php.net/manual/en/function.max.php) — Find highest value
- [`min(number ...values) : number`](https://www.php.net/manual/en/function.min.php) — Find lowest value
- [`mt_getrandmax() : int`](https://www.php.net/manual/en/function.mt-getrandmax.php) — Show largest possible random value
- [`mt_rand(int min, int max) : int`](https://www.php.net/manual/en/function.mt-rand.php) — Generate a random value via the Mersenne Twister Random Number Generator
- [`mt_srand(int seed = 0, int mode = MT_RAND_MT19937) : void`](https://www.php.net/manual/en/function.mt-srand.php) — Seeds the Mersenne Twister Random Number Generator
- [`pi() : float`](https://www.php.net/manual/en/function.pi.php) — Get value of pi
- [`pow(number num, number exponent) : number`](https://www.php.net/manual/en/function.pow.php) — Exponential expression
- [`rad2deg(float num) : float`](https://www.php.net/manual/en/function.rad2deg.php) — Converts the radian number to the equivalent number in degrees
- [`rand(int min, int max) : int`](https://www.php.net/manual/en/function.rand.php) — Generate a random integer
- [`round(number num, int precision = 0, int mode = PHP_ROUND_HALF_UP) : float`](https://www.php.net/manual/en/function.round.php) — Rounds a float
- [`sin(float num) : float`](https://www.php.net/manual/en/function.sin.php) — Sine
- [`sinh(float num) : float`](https://www.php.net/manual/en/function.sinh.php) — Hyperbolic sine
- [`sqrt(float num) : float`](https://www.php.net/manual/en/function.sqrt.php) — Square root
- [`tan(float num) : float`](https://www.php.net/manual/en/function.tan.php) — Tangent
- [`tanh(float num) : float`](https://www.php.net/manual/en/function.tanh.php) — Hyperbolic tangent