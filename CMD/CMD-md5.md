<img src="https://github.com/Zplutor/RunAnywhere/assets/1822051/4d07cee2-d877-47c5-9b4d-ec6d5b88fcab" width="50%" height="50%" />

<br/>

## `md5`

Calculates MD5 of file or text.

#### Usage

```
md5 [<text>] [@=<path>] 
    [/u8] [/u16] [/f] [/c]
```

`text` is the text to be calculated. If there are spaces in `text`, enclose it in double quotation marks `"`. Or use text block (press ALT+T to insert) to contain arbitrary text. If `text` is omitted, the active file will be calculated instead.

`path` prefixed by `@=` is an overriding path which replaces the active path and can be used to specify a file explicitly. If there are spaces in `path`, enclose it in double quotation marks `"`. Or use shortcut (CTRL + 2) to paste an overriding path object from clipboard.

`/u8`, `/u16` switches indicate what encoding `text` uses. They represent UTF-8 and UTF-16 respectively. UTF-8 is default if none of them is specified. If `text` is omitted and one of them is present, the active path will be treated as a text in corresponding encoding rather than a path.

`/f` switch indicates that `text` is a file path and the file will be calculated.

`/c` switch indicates the result will be shown in upper-case.

#### Example

Calculate MD5 of specified text in UTF-16 encoding:  
`md5 "this is a string" /u16`

Calculate MD5 of the active file, show the result in upper-case:  
`md5 /c`

Calculate MD5 of the active path in UTF-8 string:  
`md5 /u8`

Calculate MD5 of a specified file:  
`md5 C:\Windows\notepad.exe /f`

Calculate MD5 of a specified file using overriding path:  
`md5 @="C:\Program Files\RunAnywhere.exe"`