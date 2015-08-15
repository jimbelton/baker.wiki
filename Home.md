# What is Baker?

Baker is a tool to automatically build C libraries and programs. It attempts to do what maven does for building Java. That is, it tries to make building C code an intuitive, convention oriented process. Rather than writing complicated Makefiles, one simply goes to the root source directory and types "baker".

# How Does Baker Work?

Short answer: like a person. Baker scans the projects directories, looking for source code files. It then tries to compile them. When it finds a missing header file, it searches for it, first in the project, then outside the project. If it can't find one, it gives up. If it finds more than one, it tells you and gives up (though you can provide hints to allow it to choose the right file). Otherwise, it adds the file's directory to the include paths and tries to compile the source again.

By convention, baker outputs all object files corresponding to the source files in a directory to a `target` subdirectory. If there are no programs (i.e. object files that define the symbol **main**), baker archives all the objects into a library with the same name as the directory. By convention, nonprogram source files in the same directory as programs are not archived, and will only be linked with programs in the same directory.

# Ease of Use

Unless there is a warning or an error, baker eats the outputs of the commands it runs. If a command fails in a way that baker can't resolve, the command's output is printed, followed by a succinct error message from baker. If you want to see what baker would do without having it actually build anything, you can run it with the `-n` (or `--noaction`) option. If you want more feedback on what baker is doing, you can run it with the `-v` (or `--verbose`) option.

Baker also integrates [[genxface.pl|What is Genxface.pl?]], a program for automatically generating prototypes. If code includes a header file with the `-proto.h` extension, baker will use genxface.pl to generate or regenerate the prototypes automatically.

# Efficiency

The first time it's used, baker construct the rules used to build the project in memory as it goes. When it's successful, it writes the rules out in a file named [[baker.doh|baker.doh Reference Page]]. This file contains a JSON (javascript object notation) representation of the rules. The next time baker runs, it reads in the `baker.doh` file in each directory and uses it as a starting point to build the code.

# Baker as a Test Tool

Baker supports a `-t` (or `--test`) option that, if specified, automatically runs any program whose name begins with `test`, failing if the program returns a nonzero exit status. Baker is test library agnostic. Currently, tests must be written in C, but support for C++ and python can be added in future.

# Future Directions

One of the first things to do with baker is to use it to build more projects and see what additional features are truly useful. One important goal is to keep the amount of hand written **doh** to an absolute minimum. Ideally, baker should be able to build most common libraries from source code in a way that allows them to be quickly incorporated into your development process.

For additional efficiency, baker should keep track of whether source files have been modified and only rebuild changed targets. It can use file times, as is done by **make**, keep additional metadata (last build time and size) in files, or use **git** history to see if a file has been changed from the last version built.
Baker should integrate **mkdeps.pl**, a program for automatically determining dependencies from C sources without using a C compiler.