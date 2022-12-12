# Using `Makefile` in AssemblerCalculator

## Preamble
AssemblerCalculator uses Makefile in order to automate the build process. This wiki page is intended to show how to properly utilize project's Makefile.

## Building the Project via `Makefile`
### Quick Start
A quick build may be conducted using the command
``` bash
$ make
```
This command will create a build directory in which applications and intermediate files (i. e., object and listing files needed for compiling and debugging purposes) would be located. After creating build directory, `Make` will prompt `nasm` to compile all the source files in source directory.

> **Warning**. As for now, `Makefile` only complies files located in source directory. It does not compile files in subdirectories of source directory.

As soon as the build is done, `Make` will inform of that:
``` bash
 === Build has finished === 
```

### Advanced Usage
> *Note*. Because of internal `Makefile` mechanisms, it sometimes may not compile the files. To tackle such a problem one could use internal `Makefile` flag `-B` (which is equivalent to `--always-make`).

+ In order to remove intermediate directory, one could type
``` bash
$ make clean-int
```

+ Build directory could also be removed completely via the command below:
``` bash
$ make clean
```

+ One could compile only desired source files by typing `<name>.asm` — files that are located in source directory. Consider the example:
``` bash
$ make test1.asm test2.asm clean-int
```
This command will prompt `Makefile` to successively compile `test1.asm`, then `test2.asm` and afterwards remove intermediate directory.

> *Note 1*. `Makefile` distinguishes source files (those with `.asm` extension) and include files (these have `.inc` extension and do not get compiled).

> *Note 2*. To pass files as arguments one has to precisely type `<name>.asm`, not `<directory>/<name>.asm`. This drawback is on its way to be solved sooner.

+ To build source files with debug flags, one should use a `debug=enable` option as follows:
``` bash
$ make debug=enable
```

For example, the following command:
``` bash
$ make test1.asm debug=enable
```
will compile _only_ test1.asm with debug flags.

+ To urge `Makefile` to use absolute paths instead of relative ones, the following command is handy:
``` bash
$ make pathformat=absolute
```


