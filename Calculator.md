## Overview

You can input a math expression into RunAnywhere, it then will evaluate the expression and display the result. Calculator in RunAnywhere is customized for developers, with extension syntax, it can convert number between bases and highlight specified bit in binary number, etc.

In this article, when describing the syntax, a conventional representation on Windows is used:
* `<>`，a pair of angle brackets means a syntax element, text within brackets is the identifier of this element. For instance, `<BinaryOperator>`.
* `[]`, a pair of square brackets means an optional content, anything within brackets is optional. For instance, `[ <ExtendOption> ]` means that the `<ExtendOption>` element is optional.
* Any other text content is reserved in the expression.

## Syntax of expression

Expression in calculator is consisted of two parts: math expression and modifier expression, its syntax is shown below:
```
<MathExpression> [ ; <ModifierExpression> ]
```

If there is no special mention, all letters in expression are case-insensitive.

### Math expression

You can use these syntax elements in math expression:

#### Unary operator
* `+`, postive.
* `-`, negative.
* `~`, flip bits.

#### Binary operator
* `+`, add.
* `-`, minus.
* `*`, multiply.
* `/`, devide.
* `**`, power. For example, `2 ** 4` is equal to `2 * 2 * 2 * 2`.

#### Parenthesis
`(` and `)`.

Implicit multiply is supported by parenthesis. For example, `2 (1 + 3)` is equal to `2 * (1 + 3)`; `(1 + 3) 2` is equal to `(1 + 3) * 2`.

#### Number

A number can be decimal, binary, octal or hexadecimal.

* Decimal, no prefix, consisted of `0` ~ `9`.
* Binary, prefixed with `b` or `0b`, consisted of `0` and `1`.
* Octal, prefixed with `0`, consisted of `0` ~ `7`.
* Hexadecimal, prefixed with `x` or `0x`, consisted of `0` ~ `9` and `a` ~ `f`.

A decimal number can have a suffix that represents a unit. Supported units are:

* `k`, `1k` is equal to `1024`.
* `m`, `1m` is equal to `1024 * 1024`.
* `g`, `1g` is equal to `1024 * 1024 * 1024`.
* `t`, `1t` is equal to `1024 * 1024 * 1024 * 1024`.

To be continued...