### How to create a custom instruction selector

1. Under _/lib_, create a class that is the child of `class FaultInjector`. You have to implement the `injectFault()` in your class.

2. register the class with `RegisterFaultInjector()`. In the registration, you also provide the name to find the fault injector.

3. build the _/lib_

4. run the fault injection executable with the custom fault injector. You need to use the option `fi_type=<name given in step 2>` in _llfi.config.fi.txt_ to invoke the custom fault injector.

5. There is some sample fault injectors in commonfaultinjectors.cpp. Play it first to get an idea.