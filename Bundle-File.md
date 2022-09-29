# Overview

A bundle file is a script file that defines a collection of user-defined commands. Bundle files have extension `.ra-bundle`.

RunAnywhere loads all bundle files locate in the bundle depot directory `%appdata%\RunAnywhere\Bundles` on startup. You can also use `!reload` command to reload them manually.

# Importing Bundle File

After installing RunAnywhere, you can choose to register bundle file association with RunAnywhere. And then when a bundle file is double clicked, it can be imported into RunAnywhere, actually it will be copied to the bundle depot directory.

Bundle files are identified by its file name, thus if there is already a bundle file with same file name as the imported one in the bundle depot directory, RunAnywhere will prompt you whether to overwrite the old file. If you choose to overwrite, all user-defined commands defined in the old file will be removed.

Bundle files with different file names may contain same user-defined commands though. In such case, RunAnywhere will also prompt you there are conflict user-defined commands when importing a bundle file. You can choose to import anyway, but it is undefined that which command will be executed when you input the command.

# Format of Bundle File

To learn how to write a bundle file, see [Format of Bundle File](https://github.com/Zplutor/RunAnywhere/wiki/Format-of-Bundle-File).

# Bundle File Repository

To get bundles files that are already available, visit [this repository](https://github.com/Zplutor/RunAnywhere-Bundles).