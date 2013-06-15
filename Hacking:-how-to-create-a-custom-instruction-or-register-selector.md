### How to create a custom instruction selector

1. Under _src/LLFI_, create a class that is the child of `class FIInstSelector`. You have to implement the `bool isInstFITarget(Instruction *inst)` in your class. The method returns `true` if the input `inst` is the intended fault injection targets. If the selection criteria is purely based on the characteristics of the specified instruction, this is good enough. However, if your selection criteria is based on the relative order of instructions (e.g. a instruction is fault injection target only when it is after a specific instruction), you (also) need to rewrite the `getInitFIInsts()` method.

2. register the class with RegisterFIInstSelector(). In the registration, you also provide the name to find the selector.

3. build the _src/LLFI_

4. run passes with the custom instruction selector. You need to use the option `-custominstselector -fiinstselectorname <name given in step 2>` to invoke the custom instruction selector.

5. There is a sample instruction selector in _samplefiinstselector.cpp_. Play it first to get an idea.

### How to create a custom register selector

1. Under _src/LLFI_, create a class that is the child of `class FIRegSelector`. You have to implement the `bool isRegofInstFITarget(Value *reg, Instruction *inst)` in your class. The method returns `true` if the input `reg` of `inst` is the intended fault injection targets.

2. register the class with RegisterFIRegSelector(). In the registration, you also provide the name to find the selector.

3. build the _src/LLFI_

4. run passes with the custom register selector. You need to use the option `-customregselector -firegselectorname <name given in step 2>` to invoke the custom register selector.

5. There is a sample register selector in samplefiregselector.cpp. Play it first to get an idea.