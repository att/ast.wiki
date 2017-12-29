# Build steps
Always make sure you start off on a clean workspace.

```sh
git clean -xfd
```
removes any derived files, such as meson meta file, generated intermediate files.
Any modified source files are left as is.

Next, you want to prepare the for building.
```sh
meson build
```
launches `meson` and generates the build folder and some file like bin/conf, bin/iffe and bin/lcgen.

Now your workspace is ready for compilation.

If you have both `clang` and `gcc`, you can specify it with `meson`.
Launch `meson` accordingly.

E.g.
```sh
CC=clang meson build
```
or
```sh
CC=gcc meson build
```

# Compilation
Compilation can be performed from the root folder or in the build/ folder.
From the root folder, enter:

```sh
ninja -C build
```
from the build folder
```sh
ninja
```

Cleaning the object files, along with the shared libraries is a simple
```sh
ninja -C build -t clean
```
or from the build/ folder
```sh
ninja -t clean
```

## macOS
Use `CC=clang` or `CC=gcc`; both work nicely.

# Debugging
- Compile with ```-O0 -ggdb3```
- ```meson test --wrapper valgrind <test name>``` to run tests under ```valgrind```.
- ```meson test --gdb <test name>``` to debug under ```gdb```.

# Testing
Some unit tests behave flakey.
E.g. the `signal` tests are known to FAIL every now and then.
At the moment, `glob` FAILs if LC_ALL is used and it is not set to 'C'.
Every test case comes in 3 modes:
- normal
- shcomp - shell compile
- C.UTF-8
E.g. `glob` is run as `glob` (normal), `glob(shcomp)` and `glob(C.UTF-8)`

On macOS these tests are known to FAIL repeatedly:
- `builtin`
- `cubetype`
- `directoryfd`
- `io`
- `leaks`
- `sigchld`
- `signal`
- `wchar`
