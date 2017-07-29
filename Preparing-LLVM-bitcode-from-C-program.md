# Compiling

`clang` can be used to compile a C program into LLVM bitcode.

To compile a C program to LLVM, one would use: `clang -c -emit-llvm program.c`

That command should produce a file called `program.bc`.

# Disassembling

LLVM bitcode files can be disassembled using this simple command: `opt -S program.bc`