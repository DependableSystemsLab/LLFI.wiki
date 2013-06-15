# How to run one fault injection without script
## Note: this is a basic writeup, and I assume you already know some of the basic command like llvm-gcc, opt, llvm-link, etc.

1. compile the program source codes to one single llvm IR file (.bc, or .ll), using llvm-gcc (and llvm-link). make sure the final IR file contains function 'main'.

2. (optional) run `opt -mem2reg` to replace the load/store operations to PHI node.

3. run `opt -load <LLFI pass> -genllfiindexpass` to generate an IR file in which each instruction has a unique ID.

4. run `opt -load <LLFI pass> -profilingpass` on the output IR file of step 3 to generate an IR file with profiling function calls instrumented. You need to pass in a list of options which can be found in /src/LLFI/controller.cpp.

5. run `opt -load <LLFI pass> -faultinjectionpass` on the output IR file of step 3 to generate an IR file with fault injection function calls instrumented. You need to pass in exactly the same list of options as step 4.

6. use llvm-gcc or clang to generate profiling and fault injection executables with the IR files in step 4 and 5. To generate the executables, you need to link the runtime library under /lib (assuming you know how to link a runtime library). 