## Overview

User-defined command is a primary feature of RunAnywhere. You can define a command line as a brief command, and input this command in RunAnywhere to execute the command line.

Beside, RunAnywhere will discover current opening file or directory from the application which you are now working on(as long as it is supported), and pass its path to your command line, thus make a connection between your command line and the application.

## Script file

User-defined commands are written in a script file, it locates in:
```
%AppData%\RunAnywhere\UserDefined.txt
```

After editing this file, you need to run `!reload` command to reload user-defined commands.

## Format of script file

A line starts with `#` is considered a comment, and any content in this line will be ignored. Empty lines will be ignored as well.

A user-defined command contains two lines: the first line is command itself, the second line is a command line that will be executed.

Here is an example:
```
#Open TortoiseGit to show git logs
log
"C:\Program Files\TortoiseGit\bin\TortoiseGitProc.exe" /command:log /path:%@
```

Note that if there are spaces in command line's paths, they need to be enclosed in double quotation marks.

## Active path parameter

You can use `%@` in your command line, it is named "active path parameter". It represents the path of opening file or directory in the application which you are working on. When the command line is executed, this parameter will be replaced to an actual path.

Note that it is not necessary to enclosed `%@` in double quotation marks, even if the path may contains spaces. RunAnywhere will do this thing automatically.