## What it is

FileDedupe is a utility that checks one or more directories for duplicate files. Just run it with a list of directories on the command line. The default is to check all subdirectories. This can be controlled (see below). The output is a text file, which lists the name of files that have duplicates. The file is listed followed by its duplicates.

An article on this utility and how it was designed and written appears in [Oracle's Java Magazine](https://blogs.oracle.com/javamagazine/the-joy-of-writing-command-line-utilities-finding-duplicate-files-part-1)

## How to run
FileDedupe is written in Java 8. To run it, run the JAR file with the directory or directories to scan for duplicate files. Note that diretory of `.` is supported.
Options:

`-nosubdirs` this flag prevents FileDedupe from checking subdirectories for duplicates.
`-help` or `-h`: shows this usage information

## Testing
The tests presented here generate code coverage of 90%. And FileDedupe has been tested on directories of more than 600,000 files. 