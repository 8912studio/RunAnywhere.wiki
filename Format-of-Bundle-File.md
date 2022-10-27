A bundle file must use UTF-8 encoding without BOM. Here is an example that illustrates what a bundle file looks like:

```
; Global properties go at the head of file.

; A global property.
ExplorerPath=C:\Windows\explorer.exe

; A global property whose value is read from registry.
GitExePath=HKLM\SOFTWARE\TortoiseGit@ProcPath

; A user-defined command entry starts with a keyword enclosed with square brackets.
[dir]
; An entry property defines the command line to be executed.
Command={ExplorerPath} {@.}

[diff]
Command={GitExePath} /command:diff /path:{@}
```

# Comment

A comment line starts with a `;` character. All content in this line will be ignored. Note that `;` must be the first non-blank character in the line for comment.

# Property

Property is a key value pair delimited by a `=` character. Only letters, numbers and `_` character are allowed in the key, whereas there is no limit to the value. The key is case-sensitive.

There are two kinds of properties: global properties and entry properties. Global properties go at the head of file, they are commonly used to define reusable values used in variables. Entry properties go within user-defined command entries, they define properties of a command, such as the command line to be executed.

See the content blew for more information about global properties and entry properties.

# Entry

An entry defines a user-defined command. It consists of a keyword and entry properties. 

Keyword is a unique identifier of a user-defined command, users input keyword to execute the command in RunAnywhere. Keyword can contain any character except blank characters, and it must be enclosed with a pair of square brackets.  Once a keyword appears, all properties defined behind are belong to its entry, until the next keyword appears. Keyword is case-insensitive.

Entry properties specify property values for a user-defined command. The key of an entry property must be one of the pre-defined ones. Pre-defined keys are listed below:

**Command**

Required. Specifies a command line to be executed when the user-defined command is executed. Variables and placeholders are supported in this property.

**Description**

Optional. Specifies a brief description of the command, which will be displayed in the suggestion command list. Variables and placeholders are not supported in this property.

**WorkDir**

Optional. Specifies a working directory path to the command when it is executed. Variables are supported in this property.

**ShowWindow**

Optional. Specifies the way that how window to be shown when the application specified in Command starts. The effect of this property is depended on how the application handles it. Valid values are listed below:

- Normal. The Window is shown normally, this is the default.
- Hide. The window is hidden.

# Variable

Variables are used to refer global properties in the values of entry properties. A variable is the key of the referred global property with an optional modifiers suffix, enclosed with a pair of curly brackets. 

When an entry property is used, the values of global properties referred by variables will be expanded first, and all variables will be replaced to the expanded content then. The expanding procedure differs according to the type of variable and modifiers.

## **File Path Variable**

The value of a global property is considered as a file path by default. If the file system object it pointed to can not be found, the expanding fails and the variable will be replaced to an empty string.

## **Registry Variable**

The value of a global property may use the registry format to specify a value in registry. The registry format consists of a key path and a value name, delimited by a `@` character:

```
<KeyPath>@[ValueName]
```

The key path must start with `HKLM` or `HKCU`, with case-insensitive. The value name may be empty if the default value of the key is specified. The value type in registry must be REG_SZ or REG_EXPAND_SZ, or the expanding fails. If the value in registry can not be found, the expanding fails too.

The value read from registry is considered as a file path as well. The rest handling is described as above.

## **Modifiers**

Modifiers are used to control how the value of global property be expanded. They appear as a suffix of a variable. Here are all modifiers you can use:

### **Do-not Expand Modifier**

A `!` character. It indicates that do not expand the value of global property. It means that raw content of the value will be reserved. It is useful if the value of global property is just a simple string rather than a file path or a registry value. Example: `{Title!}` .

### **Do-not Check Existent Modifier**

A `?` character. It indicates that do not check whether the file system object is existent when expanding the value of global property. The expanding fails if the file system object is inexistent by default, you can use this modifier to skip the check. Example: `{NewFile?}` .

### **Expand to Directory Modifier**

A `.` character. It indicates that the value of global property will be expanded to its directory path if it points to a file. There is no effect if it points to a directory. Example: `{OneFile.}` .

## Multi-Value Variable

Multiple global properties can have a same key. In such case, they will be expanded one by one in the order they appear, until one is succeeded. This is useful to find an application that may locate in different place.

For example:

```
MyApp=HKCU\Software\MyApp@ExePath
MyApp=C:\Program Files\MyApp\MyApp.exe

[myapp]
Command={MyApp}
```

When you execute `myapp` in RunAnywhere, it will try to read the registry value named `ExePath` at key path `HKCU\Software\MyApp` first. If the value is not existent or is not a string value, it will try to find the file `C:\Program Files\MyApp\MyApp.exe`.

## Active Path Variable

An active path variable is a kind of special variable, which is an active path directive enclosed with a pair of curly brackets, such as `{@}` . An active path variable is used to accept the active path delivered to the command. The variable will be replaced to the content of actvie path. For more information about active path and active path directive, see [Active Path](https://github.com/Zplutor/RunAnywhere/wiki/Active-Path).

If there are modifiers in the active path directive, the content of active path will be changed by them. This is not conflict with the modifiers that user inputs, it means that both modifers will take effect. 

For example, there is a user-defined command like that:

```
[parent]
Command=explorer.exe {@..}
```

and the active path current is `C:\One\Two\Three\App.exe`. When a user execute `parent @..` in RunAnywhere, the actual executed command line will be `explorer.exe C:\One`.

# Placeholder

Placeholders are used to accept input arguments of the command. A placeholder consists with a `%` character and a `1` to `9` number. The number specifys the index of the referred input argument, starting from 1.

For example, there is a user-defined command like that:

```
[arg]
Command=app.exe %3 %2 %1
```

When a user executes `arg one two three` in RunAnywhere, the actual executed command line will be `app.exe three two one`.

Note that the active path directive is not considered as an input argument even if it appears as the first argument of the command. Use active path variable to accept the active path.

# About Spaces

If there are spaces in path or argument in command line, you should use double quotes to enclose them. For example:

```
[app]
Command="C:\Program Files\MyApp\MyApp.exe" "C:\My Documents\My File.txt"
```

If there are spaces in the values of variables and placeholders, and they are not in the range of double quotes, they will be enclosed with double quotes automatically after they are replaced.

For example:

```
MyApp=C:\Program Files\MyApp\MyApp.exe
MyFile=C:\My Documents\My File.txt

[app1]
Command={MyApp} /path={MyFile}
; "C:\Program Files\MyApp\MyApp.exe" /path="C:\My Documents\My File.txt"

[app2]
Command="{MyApp}" "/path={MyFile}"
; "C:\Program Files\MyApp\MyApp.exe" "/path=C:\My Documents\My File.txt"
```