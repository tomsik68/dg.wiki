# Creating a dg-based dump tool

## llvm-df-dump

This wiki page was written after I had created [llvm-df-dump](https://github.com/tomsik68/dg/blob/ssa/tools/llvm-df-dump.cpp), which dumps CFG, immediate dominators, dominators and dominance frontiers.

## Compiling

To create a custom tool, create a `cpp` file in `tools/` directory and specify the target executable in `/tools/CMakeLists.txt`, somewhat like this:

```cmake
add_executable(llvm-df-dump llvm-df-dump.cpp)
target_link_libraries(llvm-df-dump LLVMdg)
```

## Skeleton of a dump tool

Dump tool consists of the following parts:

1. Load LLVM module
1. Build needed graphs
1. Perform some analyses on graphs
1. Dump the result!

## Loading LLVM module 

```cpp
    llvm::Module *M;
    llvm::LLVMContext context;
    llvm::SMDiagnostic SMD; 

    const char *module = "module.bc";

#if ((LLVM_VERSION_MAJOR == 3) && (LLVM_VERSION_MINOR <= 5))
    M = llvm::ParseIRFile(module, SMD, context);
#else
    auto _M = llvm::parseIRFile(module, SMD, context);
    // _M is unique pointer, we need to get Module *
    M = _M.get();
#endif
    if (!M) {
        // error, halt the program
    }

```

## Build needed graphs

In my case, the needed graph was `LLVMDependenceGraph` that is constructible from `llvm::Module *`, so it was pretty straightforward.

## Perform some analyses

Any number of analyses might be performed. In my case, this only involves `g.computeDominators(true);`

## Dump the result

[Graphviz](http://www.graphviz.org/) dot format is a good way to dump results in form of graphs.
Results can later be viewed using `xdot [file.dot]` or converted to PNG/PDF/SVG/... using `dot -Tpng [file.dot]`

## Misc: Time Measurement

DG contains number of useful classes to aid debugging various components. One of them is `debug::TimeMeasure`.
It provides methods to `start()` timer, `stop()` timer and `report(const char *)` to report how long it took to perform the specified action. `TimeMeasure` may be re-used more times.