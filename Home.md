## What it is

FileDedupe is a utility that checks files and directories for duplicates. If called with the name of a directory, it will look for duplicates in the directory and all sub-directories. If called with two filenames, it will compare the two and tell you whether they are the same.

The output is a text file, which lists the name of files that have duplicates. The file is listed followed by its duplicates.

## How to run
FileDedupe is written in Java 8. To run it, call it with:
* 1 argument: the directory to scan for duplicate files. The scan includes all sub-directories.
* 2 arguments: two filenames. The two named files are compared and their match/not match status is shown on stdout
* -help or -h: shows this usage information



