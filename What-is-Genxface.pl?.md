`genxface.pl` is a C prototype generator. This program is also included in the **sxe** build system `sxe/mak`. If you're using **baker** and it encounters a missing `*-proto.h` file, it will automatically use `genxface.pl` to generate the file, and will also regenerate `*-proto.h` files to make sure they're up-to-date. 

`genxface.pl` has many features that aren't used by **baker**. By default, `genxface.pl` will generate a prototype file for every `*.c` file in the current directory. Optionally, you can specify one or more directories or files on the command line.

## Command Line Options

|**Option**|**Description**|
|----------|---------------|
-d|generate an interface file per directory instead of per file
-e|exit on errors
-h|help
-m|generate mock functions in *file***_mock__.c** for each `.c` file
-o|sub-directory to write generated files to (default = .)
-q|don't print warning messages on errors
-v|verbose output
-w|generate documentation web pages

