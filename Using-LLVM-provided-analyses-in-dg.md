# Using LLVM-provided analyses in dg

This page will describe how to add analyses provided by LLVM to dg.
Perhaps the most important section will be about converting blocks between LLVM blocks and dg blocks.

This page is WIP :) please come back later

Points to discuss here:
* use `LLVMDependenceGraph` as entry point for your analysis
* dg constructs its own `BasicBlock`-s
