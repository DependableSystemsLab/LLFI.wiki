This page will give a quick overview and guide to the LLFI instTrace Pass.

The instTrace pass inserts function calls that record every LLFI-indexed instructions value and execution order at run time. When a program that has had the instTrace pass performed on it is executed, an output file will be generated containing a list LLFI-indexed instructions executed by the program, in order of their execution, and with their value.

**Quick Start**
1. Compile the target program to a single linked llvm IR file ie main.ll

2. Run the LLFI genllfiindexpass on main.ll > generate main.indexed.ll (etc)

3. **OPTIONAL** Run any other LLFI fault injection/Profiling passes

4. Run the instTrace pass generating main.traced.ll

4a. instTrace Options: -verboseTrace = output trace insertion information, -out <filename> = store tracing 
output in <filename> when the final program is run

5. Compile and link instTraceLib.c to main.traced.ll > main.linked.ll

6. Execute "lli main.linked.ll" and view output in <filename> or default traceoutput.txt