<img src="https://github.com/Zplutor/RunAnywhere/assets/1822051/4d07cee2-d877-47c5-9b4d-ec6d5b88fcab" width="50%" height="50%" />

<br/>

# MD5 Command

Calculate MD5 hash of the active file or a specified text.

## Usage

```
md5 [text] [/u8] [/u16] [/c]
```

`text` is a string to be calculated. If there are space characters in `text`, enclose it in double quotation marks `"`. Or use text block (press ALT+T to insert) to contain arbitrary text. If `text` is omitted, the active file will be calculated instead.

`/u8` , `/u16` switches indicate that which encoding will be used to calculate `text`. They represent UTF-8 and UTF-16 respectively. UTF-8 encoding is default if none of them is specified.

`/c` switch indicates that to use upper-case to display the result.

## Example

Calculate MD5 of specified text in UTF-16 encoding: `md5 "this is a string" /u16` 

Calculate MD5 of the active file, displaying the result in upper-case: `md5 /c`