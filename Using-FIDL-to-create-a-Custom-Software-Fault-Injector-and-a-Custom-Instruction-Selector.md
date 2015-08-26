## Overview

FIDL (_Fault Injection Description Language_) is a systematic way of specifying a Software Fault Model for the LLFI system. The FIDL Algorithm takes a FIDL yaml and automatically generate a [custom instruction selector](https://github.com/DependableSystemsLab/LLFI/wiki/How-to-Create-a-Custom-Instruction-or-Register-Selector) and a [custom fault injector](https://github.com/DependableSystemsLab/LLFI/wiki/How-to-Create-a-Custom-Fault-Injector).

This tool is located under `<LLFI_SRC_ROOT>/tools/FIDL/` directory as `FIDL-Algorithm.py`.

```
FIDL-Algorithm.py takes a FIDL (Fault Injection Description Language) yaml and 
generates an instruction/register selector C++ code, and a fault injection 
run-time C++ code.

Usage: FIDL-Algorithm.py [OPTIONS]

List of options:
-a <FIDL yaml> : add a FI run-time and selector from a FIDL yaml
-r <name/type> : removes the specified injector by '<FMode>(<FClass>)'
                 or remove all 'custom' or 'default' injector
-l <type>      : lists all active injectors/selectors by 'custom' or 'default'
-h             : shows help

Every time the content of a FIDL yaml is changed, this script should be executed
(-a <FIDL yaml>) to reflect the change(s) in the generated C++ code.

Failure Class and Failure Mode pair should be unique, otherwise the previous 
Failure Class and Failure Mode pair is overwritten.

It is assumed that the script is located in the '<LLFI_SRC_ROOT>/tools/FIDL/' 
directory.
```

To use the tool, create a FIDL yaml file (described in the section below) and execute `FIDL-Algorithm.py -a <fidl file>.yaml`. Rebuild LLFI to use your new Software Failure(s). The new failure mode should automatically appear in the GUI if it is applicable to the software being injected. For injection using the command line, simply include the fault in the _input.yaml_ as you would any other software faults.

LLFI comes with 39 default software failures, with 38/39 failures written as a FIDL yaml:

A) API Failure Class:
```
 1. NoOpen(API)
 2. NoClose(API)
 3. IncorrectOutput(API)
 4. NoOutput(API)
 5. WrongMode(API)
 6. WrongAPI(API)
 7. BufferOverflow(API)
 8. BufferUnderflow(API)
 9. InappropriateClose(API)
```

B) Resource Failure Class:
```
 1. MemoryExhaustion(Res)
 2. DeadLock(Res)
 3. InvalidPointer(Res)
 4. LowMemory(Res)
 5. CPUHog(Res)
 6. MemoryLeak(Res)
 7. ThreadKiller(Res)
 8. StalePointer(Res)
 9. UnderAccumulator(Res)
```

C) Input/Output Failure Class:
```
 1. WrongSavedAddress(I/O)
 2. WrongRetrievedAddress(I/O)
 3. WrongSavedFormat(I/O)
 4. WrongRetrievedFormat(I/O)
```

D) Data Failure Class:
```
 1. BufferOverflowMalloc(Data)
 2. BufferOverflowMemmove(Data)
 3. WrongPointer(Data)
 4. WrongDestination(Data)
 5. WrongSource(Data)
 6. NoOutput(Data)
 7. IncorrectOutput(Data)
 8. DataCorruption(Data)
```

E) Message Passing Failure Class:
```
 1. NoMessage(MPI)
 2. InvalidMessage(MPI)
 3. NoAck(MPI)
 4. NoDrain(MPI)
 5. InvalidSender(MPI)
 6. PacketStorm(MPI)
 7. Deadlock(MPI)
```

F) Timing Failure Class:
```
 1. RaceCondition(Timing)
 2. HighFrequentEvent(Timing) (not specified as a FIDL yaml)
```

These 39 faults are automatically built with the `setup` script, or build these yourself by executing `./FIDL-Algorithm.py -a default`.

38 of the software failures are specified in `<LLFI_SRC_ROOT>/tools/FIDL/config/default_failures.yaml`. To modify these failures, modify the `default_failures.yaml` then rebuild LLFI.

## FIDL yaml parameters

This is an example of a FIDL yaml:
```
Failure_Class: Class3
Failure_Mode: FMode3

New_Failure_Mode:
    Trigger: 
        call: [fread, fwrite]
    Target:
        src:  
          fread: [2]
          fwrite: [0]
    Action:
        Perturb: InappropriateCloseInjector
        option: False
```

`Failure_Class:` and `Failure_Mode:` will be the name (`<F_Mode>(<F_Class>`) of the fault model.

Under `New_Failure_Mode:` you can specify the following options: 

`Trigger:` (required)
Under Trigger, you can use `call: [<selected instructions>]` (as a list) to select these instructions for fault injection, `call*: [<selected instructions>]` (as a list) to select all instructions containing the keyword in `call*`, or `call: all` to select all instructions, or use `return`, to target all return and return values. If selecting all instructions, only 1 `src` register or `dst` register can be specified.

`Trigger*:` (not required)
To narrow down the range of targeted instructions, you can specify LLFI indices here (as a list) and the LLFI system will only select these instructions for injection. For example, adding `Trigger*: [3, 4, 7, 9]` will only target the instruction at these indices *if* they are applicable under the current injection model.

`Target: `
If `return` is selected in `Trigger:`, this does not need to be specified. Otherwise you can specify `dst` or `src`. You cannot simultaneously inject both a `src` and a `dst` register. If specifying `src`, selected from 1 or more register(s) for each instruction (as a list), like so:
```
- Failure_Class: API
  Failure_Mode: WrongAPI

  New_Failure_Mode:
    Trigger: 
      call: [fread, fwrite, fgetc, fopen]
    Target:
      src: 
        fread: [3]
        fwrite: [3]
        fgetc: [2]
        fopen: [0, 1]
    Action:
      Corrupt
```

`Action:` (required)
The following basic injection can be specified:

1. `Corrupt` - Uses the BitCorruptionInjectorto to flip a random bit in the register
2. `Freeze` - A `while (true);` is injected.
3. `Delay` - Delays computation in the injected instruction by 3s.

More complicated injections can be specified under `Action: Perturb:`:
```
MemoryLeakInjector - allocates a block which is not freed afterward
WrongFormatInjector - changes the format of fread or fwrite
PthreadDeadLockInjector - injects a deadlock via a mutex
PthreadThreadKillerInjector - cancels a thread
PthreadRaceConditionInjector - unlock a mutex
StalePointerInjector - frees a block of memory
ChangeValueInjector
InappropriateCloseInjector
MemoryExhaustionInjector
```

For `ChangeValueInjector` you also need to specify a boolean `option:` and an integer `value:`, like so: 
```
Action:
  Perturb: ChangeValueInjector
  option: False
  value: -45
```
`True` indicates that the value will be replaced by `value:`, while `False` indicates that the value will increased by `value:`.

For `MemoryExhaustionInjector`, you just need to specify a boolean `option:`, like so: 
```
Action:
  Perturb: MemoryExhaustionInjector
  option: False
```
`True` indicates that no memory should be allocated, while `False` indicates that some memory should be allocated for `malloc` or `calloc`.

For `InappropriateCloseInjector` you also need to specify a boolean `option:`, like so: 
```
Action:
  Perturb: InappropriateCloseInjector
  option: False
```
`True` indicates the `FILE` should be close, while `False` indicates that a fake `FILE` will remain open.

If the above injectors do not meet your need, you can also specify a custom injector, like so:
```
Failure_Class: Class2
Failure_Mode: FMode2

New_Failure_Mode:
    Trigger: 
        call: [fread, fwrite]
    Trigger*: [1, 50, 55, 60]
    Target:
        src: 
            fread: [2]
            fwrite: [0]
    Action:
        Perturb: Custom_Injector

Custom_Injector: | 
    int *Target = (int *) buf;
    *Target = *Target + 1000;
```

The code provided under the `Custom_Injector` field will be inserted into this function
```
virtual void injectFault(long llfi_index, unsigned size, unsigned fi_bit, char *buf);
```
which will perform the fault injection at a randomly selected instruction.

FIDL yaml can be provided to the script file by file or multiple FIDL yaml can be provided in a single file by storing each configuration as an item in a list.

For sample or FIDL yaml files, visit `<LLFI_SRC_ROOT>/tools/FIDL/config/default_failures.yaml` or under the `<LLFI_SRC_ROOT>/tools/FIDL/sample_scripts` directory.

For further details regarding what each action does, refer to the file `<LLFI_SRC_ROOT>/runtime_lib/_SoftwareFaultInjectors.cpp`.