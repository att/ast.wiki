# Compilation
- Build system behaves strangely with clang. Disable any gcc related flags if build does not work with clang.

# Debugging
- Disable register keyword to correctly see values in stacktraces ```sed -i 1i"#define register" src/lib/libast/include/ast.h```.
- Compile with ```-O0 -ggdb3```
