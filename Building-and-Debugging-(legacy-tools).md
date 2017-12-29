# Build script
```
!/usr/bin/ksh
XTRAFLAGS="-Wno-unknown-pragmas -Wno-missing-braces -Wno-unused-result -Wno-return-type -Wno-int-to-pointer-cast -Wno-parentheses -Wno-unused -P"
export CCFLAGS="-fno-strict-aliasing $XTRAFLAGS -O0 -ggdb3"
export CC=gcc
sed -i 1i"#define register" src/lib/libast/include/ast.h
./bin/package
./bin/package make -S
```

You probably should also do `export NPROC=4` (pick an appropriate value for your server) to avoid [issue #89](https://github.com/att/ast/issues/89).

# Compilation
- Build system behaves strangely with clang. Disable any gcc related flags if build does not work with clang.
- To build with clang you need to do the following before running `bin/package make`:

```
export USE_CLANG=yes
export CC=clang
```

- To build with gcc on macOS you'll need to `export CC=/path/to/real/gcc` since the default */usr/bin/gcc* is actually an alias for `clang` but that sets up default clang behavior more like that of gcc. You can't actually build with */usr/bin/gcc* unless you also `export USE_CLANG=yes` (see the previous point).

# Debugging
- Disable register keyword to correctly see values in stacktraces ```sed -i 1i"#define register" src/lib/libast/include/ast.h```.
- Compile with ```-O0 -ggdb3```
- With Meson:
  - ```meson test --wrapper valgrind <test name>``` to run tests under ```valgrind```.
  - ```meson test --gdb <test name>``` to debug under ```gdb```.
