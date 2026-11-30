SaC standard library
====================

[![build status](https://github.com/SacBase/Stdlib/workflows/Build%20On%20Changes/badge.svg)](https://github.com/SacBase/Stdlib/actions?query=workflow%3A"Build+On+Changes") [![contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](https://github.com/SacBase/Stdlib/issues)

This repository consists of SaC modules with basic functionality like
arithmetic, stdio, etc; which together form the standard library of the SaC
language.

Build instructions
==================

To build the system one requires an operational [CMake](https://cmake.org/) >= 3.20,
[Flex](http://flex.sourceforge.net/), and [Bison](https://www.gnu.org/software/bison/).

The quick and dirty option is just

```sh
make -j4
```

To build with Ninja, change the `GENERATOR` environment variable.

```sh
GENERATOR=Ninja make -jN
```

You can also use the `cmake` build system for more control

```sh
mkdir build
cd build
cmake <OPTIONS> ..
make -j4
```

**NOTE:** *When pulling the latest commit, remember to run `git submodule
update` or you will be missing changes to the `cmake-common` repository.*

> [!TIP]
> An advantage of doing a cmake build is that the generated Makefile will get targets to build individual standard library modules.
> For instance `make seq-module-File` will then only build the File module for sequential code.
> When using cmake do not forget to also build the `create-sac2crc-file` target to make the stdlib known to sac2c. 

Variables that can be passed to CMake
=========================================

When running CMake it is possible to pass the following variables:

* `-DTARGETS=x;y;z` --- build stdlib for targets x, y and z.
  (Default is `seq;mt_pth`)
* `-DBUILDGENERIC=ON|OFF` --- build stdlib without using architecture specific optimizations.
  (Useful when creating distributable packages)
  (Default is `OFF`)
* `-DSAC2C_EXEC=/path/to/sac2c` --- specify `sac2c` executable directly.
  Otherwise CMake will try to find `sac2c` on your PATH.
* `-DLINKSETSIZE=n` --- set `-linksetsize n` when calling `sac2c`.  This option is responsible
  for the number of C functions that are put in a single C file when compiling a SaC program.
  The rule of thumb:
  * value `0` is the fastest time-wise but potentially results in a large memory consumption
  * value `1` reduces the memory consumption to minimum, but significantly increases compilation time.

    *Default value: 500.*
* `-DFULLTYPES=ON|OFF` --- add support for further types to the stdlib, such as `short` and `longlong`
  (Default is `OFF`).
* `-DBUILD_EXT=ON|OFF` --- build extended stdlib (see `cmake/source-core-ext.txt` for details)
  (Default is `ON`)

Continuous Integration
=====================

We make use of Github Actions for our CI pipeline, building the standard library on different systems
anytime there is a pull request. Build will fail if there are any compile-time warnings.

Please look at `.github/workflows/` for more exact details on what we do.

Licensing
=========

This project is OSS, please have a look at [LICENSE.md][license] for more details. Contributions
are welcome!

[license]: https://github.com/SacBase/Stdlib/blob/master/LICENSE.md
