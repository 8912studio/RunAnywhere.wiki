# Overview

You can input a math expression into RunAnywhere, it then will evaluate the expression and display the result. Calculator in RunAnywhere is customized for developers, with extension syntax, it can convert number between bases and highlight specified bit in binary number, etc.

In this article, when describing the syntax, a conventional representation on Windows is used:

- `<>`，a pair of angle brackets means a syntax element, text within brackets is the identifier of this element. For instance, `<BinaryOperator>`.
- `[]`, a pair of square brackets means an optional content, anything within brackets is optional. For instance, `[ <ExtendOption> ]` means that the `<ExtendOption>` element is optional.
- Any other text content is reserved in the expression.

# Sample Usage

Calculate and convert the result to hex: `1024 * 4; x`

Calculate value in KB and convert the result to MB: `512k * 1000 ; 'm`

Convert value to binary and highlight the 4th bit: `0x201f0 ; b ^4`

# Syntax of expression

Expression in calculator is consisted of two parts: math expression and modifier expression, its syntax is shown below:

```
<MathExpression> [ ; <ModifierExpression> ]
```

If there is no special mention, all letters in expression are case-insensitive.

## Math expression

You can use these syntax elements in math expression:

### Unary operator

- `+`, postive.
- `-`, negative.
- `~`, flip bits.

### Binary operator

- `+`, add.
- `-`, minus.
- `*`, multiply.
- `/`, devide.
- `**`, power. For example, `2 ** 4` is equal to `2 * 2 * 2 * 2`.
- `&`, bitwise and.
- `|`, bitwise or.
- `^`, bitwise xor.
- `>>`, bitwise right shift.
- `<<`, bitwise left shift.

### Parenthesis

`(` and `)`.

Implicit multiply is supported by parenthesis. For example, `2 (1 + 3)` is equal to `2 * (1 + 3)`; `(1 + 3) 2` is equal to `(1 + 3) * 2`.

### Number

A number can be decimal, binary, octal or hexadecimal.

- Decimal, no prefix, consisted of `0` ~ `9`.
- Binary, prefixed with `b` or `0b`, consisted of `0` and `1`.
- Octal, prefixed with `0`, consisted of `0` ~ `7`.
- Hexadecimal, prefixed with `x` or `0x`, consisted of `0` ~ `9` and `a` ~ `f`.

A decimal number can have a suffix that represents a unit. Supported units are:

- `k`, `1k` is equal to `1024`.
- `m`, `1m` is equal to `1024 * 1024`.
- `g`, `1g` is equal to `1024 * 1024 * 1024`.
- `t`, `1t` is equal to `1024 * 1024 * 1024 * 1024`.

## Modifier expression

Modifier expression is used to control how RunAnywhere display the result of math expression. It follows after math expression, separated by a character `;`.

The syntax of modifier expression is shown below:

```
[ <Base> [ <ByteLength> ] ] [ <Unit> ] [ <HighlightBit> ]
```

### Specifying base

In the part `<Base>`, you can specify which base the result uses. These options are supported:

- `d`, decimal.
- `b`, binary.
- `o`, octal.
- `x`, hexadecimal. If it is an upper-case letter `X`, letters of result will become upper-case as well.

For example, result of `1024;x` will shown as `0x400`.

Note that if the result contains fractional part, and the base is specified to non-decimal, then it will be converted to an integer number, its fractional part will be truncated.

If `<Base>` is omitted, the result will be shown as decimal by default.

### Specifying byte length

When non-decimal is specified, you can also specify byte length of integer number in the part `<ByteLength>`. These options are supported:

- `b`, "byte", 1 byte.
- `w`, "word", 2 bytes.
- `d`, "double word", 4 bytes.
- `q`, "quad word", 8 bytes.

For example, result of `-1;xb` will be shown as `0xff`; result of `-1;xw` will be shown as `0xffff`.

When decimal is specified, you can use uppercase of these options to interpret the result as an unsigned integer (default is signed integer).

For example, result of `-1;dB` will be shown as `255`; result of `-1;dD` will be shown as `4294967295`.

Note that you must specify `<Base>` firstly if you specify `<ByteLength>`.

If `<ByteLength>` is omitted, 4 bytes will be used by default.

### Specifying unit

When decimal is specified, you can also specify a unit that the result will converted to in the part `<Unit>`. These options are supported:

- `'k`.
- `'m`.
- `'g`.
- `'t`.

For example, result of `10240;'k` will be shown as `10`.

### Specifying highlight bit

When binary is specified, you can also specify which bit will be highlighted in the part `<HighlightBit>`. This part is prefixed with character `^`, and followed by a number. `0` means the first bit, and so on.

For example, result of `1000;b^1` will be shown as `0b1111101000`, and the second `0` at right will be highlighted.

# Copying result

When the result is shown, you can press enter key to copy the result into clipboard.