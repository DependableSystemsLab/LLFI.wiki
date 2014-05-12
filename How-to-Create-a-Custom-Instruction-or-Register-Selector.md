## How to create a custom instruction selector

1. Under _< LLFI_SRC_ROOT >/llvm_passes/_, create a class that is the child of `class FIInstSelector`. You have to implement the `bool isInstFITarget(Instruction *inst)` in your class. The method returns `true` if the input `inst` is the intended fault injection targets. If the selection criteria is purely based on the characteristics of the specified instruction, this is good enough. However, if your selection criteria is based on the relative order of instructions (e.g. a instruction is fault injection target only when it is after a specific instruction), you (also) need to rewrite the `getInitFIInsts()` method. The selector can also accepts command line options through LLVM command line options.

2. Register the class with `RegisterFIInstSelector()`. In the registration, you also provide the name to find the selector.

3. Build the _llvm_passes/_. Add the created file(s) to _CMakeLists.txt_ in _llvm_passes/_. Go to _< LLFI_DST_ROOT >_ and run `make`. 

4. Run passes with the custom instruction selector. You need to use the option `-custominstselector -fiinstselectorname <name given in step 2>` to invoke the custom instruction selector.

5. There is a sample instruction selector in _SampleFIInstselector.cpp_, and a LLFI index based instruction selector in _LLFIIndexFIInstSelector.cpp_. Play with them first to get an idea.

6. [GUI] To get the custom instruction selector to show up in the LLFI GUI, add the name of the selector, exactly as registered, to the file LLFI_SRC_ROOT/LLFI-GUI/customInstruction-list.txt

## How to create a custom register selector

1. Under _< LLFI_SRC_ROOT >/llvm_passes/_, create a class that is the child of `class FIRegSelector`. You have to implement the `bool isRegofInstFITarget(Value *reg, Instruction *inst)` in your class. The method returns `true` if the input `reg` of `inst` is the intended fault injection targets.

2. Register the class with RegisterFIRegSelector(). In the registration, you also provide the name to find the selector.

3. Build the _llvm_passes/_. Add the created file(s) to _CMakeLists.txt_ in _llvm_passes/_. Go to _< LLFI_DST_ROOT >_ and run `make`. 

4. Run passes with the custom register selector. You need to use the option `-customregselector -firegselectorname <name given in step 2>` to invoke the custom register selector.

5. There is a sample register selector in _SampleFIRegSelector.cpp_. Play it first to get an idea.

6. [GUI] To get the custom register selector to show up in the LLFI GUI, add the name of the selector, exactly as registered, to the file LLFI_SRC_ROOT/LLFI-GUI/customRegister-list.txt
