## Overview

FIDL (Fault Injection Description Language) is a systematic way of specifying Software Fault model for the LLFI system. The FIDL Algorithm takes a FIDL model .yaml and automatically generate a [custom instruction selector](https://github.com/DependableSystemsLab/LLFI/wiki/How-to-Create-a-Custom-Instruction-or-Register-Selector) and a [custom fault injector](https://github.com/DependableSystemsLab/LLFI/wiki/How-to-Create-a-Custom-Fault-Injector).

This tool is located under `<LLFI_SRC_ROOT>/tools/FIDL/` directory.

```
%(prog)s takes a FIDL (Fault Injection Descriptor Language) yaml and generates
an instruction/register selector, and a fault injection runtime.

Usage: %(prog)s [OPTIONS]

List of options:
-a <fidl .yaml>: add a FI runtime and selector from the fidl .yaml
-r <name>      : removes the specified injector by '<FMode>(<FClass>)'
                 or remove all 'custom' or 'default' injector
-l <name>      : lists all active injectors/selectors by 'custom' or 'default'
-h             : shows help

Everytime the content of a fidl yaml is changed, this script should be executed to create new passes/selectors
and injectors. It is assumed that the script is executed in the `<LLFI_SRC_ROOT>/tools/FIDL/` directory.
Class and Mode pair must be unique, or else the previous Class and Mode is overwritten.
```

To use the tool, please find below how to write a FIDL file and execute the FIDL Algorithm, then rebuild LLFI using your favorite method to include your new Software Failure(s).

LLFI comes default with 39 software injectors:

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
 2. HighFrequentEvent(Timing) (not specified as a FIDL .yaml)
```

These 39 fault are automatically built with the setup script, or build these yourself using `./FIDL-Algorithm.py -a default`.

## FIDL .yaml parameters

A FIDL .yaml contains the following fields:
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
Failure_Class and Failure_Mode will be the name of the fault injector. 

Trigger: (required)
Under Trigger, you can use call: [<selected instructions>] to select these instructions for fault injection, or use return, to target all return values

Trigger*: (not required)
To narrow down target instruction, you can specify llfi indices here (as a list) and the LLFI system will only select these instructions for injection

Target: 
If return is selected in trigger, this does not need to be specified. Otherwise you can specify dst, or src

If specifying src, selected from 1 or more register for each instruction, like so:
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
Action: (required)
The following basic can be specified for Action
Corrupt - Uses BitCorrupt to change bits in the register
Freeze - while(true) is injected
Delay - Delays computation in the injected fault by 3s

More complicated actions can be specified under Perturb
Perturb: 
<All the things possible>
For certain instruction, additional details need to be provided such as

If these do not meet your need, you can also specify a custom injector, like so:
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

The code provided under the `Custom_Injector` field will be inserted into this function:
```
virtual void injectFault(long llfi_index, unsigned size, unsigned fi_bit, char *buf);
```
Which will perform the fault injection

For sample or FIDL .yaml files, visit `<LLFI_SRC_ROOT>/tools/FIDL/config/default_failures.yaml` or under the `<LLFI_SRC_ROOT>/tools/FIDL/sample_scripts` directory.