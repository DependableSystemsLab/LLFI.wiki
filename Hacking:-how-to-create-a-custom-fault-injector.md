1. Under _< LLFI_SRC_ROOT >/runtime_lib_, create a class that is the child of `class FaultInjector`. You have to implement the `injectFault()` in your class.

2. Register the class with `RegisterFaultInjector()`. In the registration, you also provide the name to find the fault injector.

3. Build the _< LLFI_SRC_ROOT >/runtime_lib_ by adding the created file(s) to _CMakeLists.txt_ in that directory, and go to the _< LLFI_DST_ROOT >_ and run `make`

4. run the fault injection executable with the custom fault injector. You need to use the option `fi_type=<name given in step 2>` in _llfi.config.fi.txt_ to invoke the custom fault injector.

5. There are some sample fault injectors in _< LLFI_SRC_ROOT >/runtime_lib/commonfaultinjectors.cpp_. Play it first to get an idea.