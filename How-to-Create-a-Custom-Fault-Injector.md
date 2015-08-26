1. Under _< LLFI_SRC_ROOT >/runtime_lib_, create a class that is the child of `class HardwareFaultInjector` or `class SoftwareFaultInjector`. You have to implement the `injectFault(long llfi_index, unsigned size, unsigned fi_bit,char *buf)` in your class.

2. Register the class with `RegisterFaultInjector()`. In the registration, you also provide the name to find the fault injector.

3. Build the _< LLFI_SRC_ROOT >/runtime_lib_ by adding the created file(s) to _CMakeLists.txt_ in that directory, and go to the _< LLFI_DST_ROOT >_ and run `make`

4. run the fault injection executable with the custom fault injector. You need to use the option `fi_type=<name given in step 2>` in _llfi.config.runtime.txt_ to invoke the custom fault injector.

5. There are some sample fault injectors in _< LLFI_SRC_ROOT >/runtime_lib/CommonFaultInjectors.cpp_. Play it first to get an idea.

6. [GUI] To get the custom fault injector to show up in the LLFI GUI, add the name of the fault injector, exactly as registered, to the file `LLFI_SRC_ROOT/gui/config/fault_type.txt` (hardware injection only).

[FIDL] Alternatively, use the [FIDL tool](https://github.com/DependableSystemsLab/LLFI/wiki/Using-FIDL-to-create-a-Custom-Software-Fault-Injector-and-a-Custom-Instruction-Selector) to generate a Custom Software Fault Injector and a Custom Instruction Selector instead.