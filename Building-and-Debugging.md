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

# Compilation
- Build system behaves strangely with clang. Disable any gcc related flags if build does not work with clang.
- To build with clang you need to do the following before running `bin/package make`:

```
export USE_CLANG=yes
export CC=clang
```

# Debugging
- Disable register keyword to correctly see values in stacktraces ```sed -i 1i"#define register" src/lib/libast/include/ast.h```.
- Compile with ```-O0 -ggdb3```
