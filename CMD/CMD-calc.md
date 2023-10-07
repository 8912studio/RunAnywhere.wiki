<img src="https://github.com/Zplutor/RunAnywhere/assets/1822051/2369f270-6e42-4e6a-a7a0-bdbbdc986691" width="50%" height="50%" />

<br>

# Calculator

Calculates mathematical expression and display the result.

## Syntax

Syntax of the calculator is consisted of two parts: math expression and modifier expression, as shown below:

```
<expression> [ ; <modifier> ]
```

`expression` is the mathematical expression itself, and `modifier` is used to control how the result will be displayed.

### Expression

There can be following syntax elements in math expression:

#### Unary Operator

- `+`, postive.
- `-`, negative.
- `~`, flip bits.

#### Binary Operator

- `+`, add.
- `-`, minus.
- `*`, multiply.
- `/`, devide.
- `**`, power. For example, `2**4` is equal to `2*2*2*2`.
- `&`, bitwise and.
- `|`, bitwise or.
- `^`, bitwise xor.
- `>>`, bitwise right shift.
- `<<`, bitwise left shift.

#### Parenthesis

`(` and `)`.

Implicit multiply is supported by parenthesis. For example, `2(1+3)` is equal to `2*(1+3)`; `(1+3)2` is equal to `(1+3)*2`.

#### Number

A number can be decimal, binary, octal or hexadecimal.

- Decimal, no prefix, consisted of `0`~`9`.
- Binary, prefixed with `b` or `0b`, consisted of `0` and `1`.
- Octal, prefixed with `0`, consisted of `0`~`7`.
- Hexadecimal, prefixed with `x` or `0x`, consisted of `0`~`9` and `a`~`f`.

A decimal number can have a suffix that represents a unit. Supported units are:

- `k`, `1k` is equal to `1024`.
- `m`, `1m` is equal to `1024*1024`.
- `g`, `1g` is equal to `1024*1024*1024`.
- `t`, `1t` is equal to `1024*1024*1024*1024`.

### Modifier

The syntax of modifier is shown below:

```
[ <base> [<byte-length>] ] [<unit>] 
[<highlight-bit>]
```

#### Base

The part `base` is used to specify which base the result uses. Supported options are listed below:

- `d`, decimal.
- `b`, binary.
- `o`, octal.
- `x`, hexadecimal. If it is an upper-case `X`, letters of the result will become upper-case as well.

For example, result of `1024;x` will be shown as `0x400`.

Note that if the result contains fractional part, and the base is specified to non-decimal, it will be converted to an integer number, and the fractional part will be truncated.

If `base` is omitted, the result will be shown as decimal by default.

#### Byte Length

If non-decimal is specified, a byte length of integer number can also be specified in the part `<byte-length>`. Supported options are listed below:

- `b`, "byte", 1 byte.
- `w`, "word", 2 bytes.
- `d`, "double word", 4 bytes.
- `q`, "quad word", 8 bytes.

For example, result of `-1;xb` will be shown as `0xff`; result of `-1;xw` will be shown as `0xffff`.

If decimal is specified, upper-case form of these options can also be used to interpret the result as an unsigned integer, while the default is a signed integer.

For example, result of `-1;dB` will be shown as `255`; result of `-1;dD` will be shown as `4294967295`.

Note that `base` must present before `byte-length`.

If `byte-length` is omitted, 4 bytes will be used by default.

#### Unit

If decimal is specified, a unit the result will be converted to can also be specified in the part `unit`. Supported options are listed below:

- `'k`, `1k` is equal to `1024`.
- `'m`, `1m` is equal to `1024*1024`.
- `'g`, `1g` is equal to `1024*1024*1024`.
- `'t`, `1t` is equal to `1024*1024*1024*1024`.

Note that all options are prefixed by a single quotation mark `'`.

For example, result of `10240;'k` will be shown as `10`.

#### Highlight Bit

If binary is specified, a bit that will be hightlighted in the result can also be specify in the part `highlight-bit`. This part is a number prefixed by a character `^`. `0` means the first bit, and so on.

For example, result of `1000;b^1` will be shown as `0b1111101000`, and the second `0` at right will be highlighted.

## Example

Calculate and convert the result to hex:  
`1024 * 4; x`

Calculate value in KB and convert the result to MB:  
`512k * 1000 ; 'm`

Convert value to binary and highlight the bit at 4:  
`0x201f0 ; b ^4`