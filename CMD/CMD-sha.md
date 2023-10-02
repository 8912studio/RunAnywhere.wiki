## `sha`

Calculates SHA hash of the active file or a specified text.

#### Usage

```
sha [<text>] [/u8] [/u16]
    [/1] [/256] [/384] [/512]
```

`text` is the string to be calculated. If there are space characters in `text`, enclose it in double quotation marks `"`. Or use text block (press ALT+T to insert) to contain arbitrary text. If `text` is omitted, the active file will be calculated instead.

`/u8`, `/u16` switches indicate what encoding `text` uses. They represent UTF-8 and UTF-16 respectively. UTF-8 is default if none of them is specified.

`/1`, `/256`, `/384`, `/512` switches indicate which SHA algorithm is used. SHA256 is default if none of them is specified.

#### Example

Calculate SHA256 of specified text in UTF-16 encoding:  
`sha "this is a string" /u16`


Calculate SHA1 of the active file:  
`sha /1`