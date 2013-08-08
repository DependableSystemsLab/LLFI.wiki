## Overview
This page describes the procedure of performing fault injections on the target program. The first part of the page is a description of the procedure. However, since the whole procedure relies on a configuration script named _input.yaml_, we will describe the parameters in _input.yaml_ in the second part of the page.

## Fault Injection Procedure
LLFI Accepts a single intermediate representation (IR) file as input and performs the fault injections. To do the fault injection, you first need an _input.yaml_ file in the same directory as the input IR file. The _input.yaml_ should contain appropriate configurations that will be further explained in the second part of the page.

LLFI also provides a tool named `compiletoIR` under _< LLFI_DST_ROOT >/tools/_ to compile your source files to a single IR file. Run `compiletoIR --help` to see more details. However, there might be cases that `compiletoIR` will not work, and in that case, you need to generate the single IR file by yourself.

The procedure contains 3 main steps, and each of which is coded in a separate file. Here is a brief description of each step/file:

**1) instrument**:
The script exists under _< LLFI_DST_ROOT >/bin/_. The goal of the script is to instrument the input IR file with function calls to profiling and fault injection libraries and get the transformed IR files ( _*-profiling.ll_ and _*-faultinjection.ll_). After that, the script can also generate profiling executable ( _*-profiling.exe_ ) and fault injection executable ( _*-faultinjection.exe_ ). The script requires the _input.yaml_ under the same directory as input IR file, and generates the instrumented IR files (and executables) under a subdirectory (default: _llfi/_ ). More details can be found by running `instrument --help`.

This should be run whenever changes are made to `compileOption` in _input.yaml_.

**2) profile**:
The script exists under _< LLFI_DST_ROOT >/bin/_. The script executes the profiling executable that is generated in step 1), and produces _llfi.prof.stat.txt_ which will be used by the fault injection executable. To run this, you need to sit at the parent directory of the profiling exeuctable ( _*-profiling.exe_ ), which is the same directory as input IR file if you haven't moved files after step 1). More details can be found by running `profile --help`

**3) injectfault**:
The script exists under _< LLFI_DST_ROOT >/bin/_. The script executes the fault injection executable that is generated in step 1). To run this, you need to sit at the parent directory of the fault injection exeuctable ( _*-faultinjection.exe_ ), which is the same directory as input IR file if you haven't moved files after step 1). More details can be found by running `injectfault --help`. To run this, _input.yaml_ must contain parameters under `runOption` Please see below for the _input.yaml_ guide.

These scripts should be run in order initially for each target IR file. After compilation of the target program, and the creation of the profiling and fault injection executables, you may choose to only run `injectfault` to test different fault injections. However, if you need to make changes on the `compileOption` in _input.yaml_ (e.g. Inject into different sets of instructions.), you need to restart the procedure from step 1)


##_input.yaml_ parameters
The _input.yaml_ file is used to configure the compilation and fault injection parameters and options. This file must be provided in same directory as your single IR file before going through the whole procedure. If you have moved the directory created in step 1), you also need to provide the file in the parent directory of your profiling/faultinjection executable in order to run the step 2)/3).

A few things to note about yaml formating is that you must use spaces instead of tabs, and that you must leave one space after using a : or - sign. Incorrect formatting will cause the script to crash or throw an error.

_input-masterlist.yaml_ under _< LLFI_SRC_ROOT >/bin/_ is provided as a guide that contains all possible input keys and values that will be described below. It will be a useful reference for constructing your own _input.yaml_. There is a sample _input.yaml_ is provided as _sample-input.yaml_ also.

The input.yaml file can be thought of as having 2 mandatory sections. compileOption, and runOption. An optional kernelOption, and an optional timeOut can be selected also. 

**compileOption hierachy**
 
-`instSelMethod` can = insttype or = custominstselector
* if insttype: specify include and exclude list as described in _input-masterlist.yaml_, to include/exclude certain types of instructions as fault injection targets.
* if custominstselector: specify customInstSelector (and customInstSelectorOption), to use the custom instruction selector to select instructions as fault injection targets.
 
-`regSelMethod` can = regloc or = customregselector
* if regloc: specify srcreg, dstreg etc... as described in _input-masterlist.yaml_, to include certain operands as fault injection register target.
* if customregselector: specify customRegSelector (and customRegSelectorOption), to use the custom register selector to select registers as fault injection register target.

-`includeInjectionTrace` can be omitted or have -forward and/or -backward, to include forward/backward trace of the selected instructions above as fault injection targets.

-`tracingPropation`, when specified, turns on instruction tracing, which trace the dynamic instruction values of all instructions. This can be used to study the fault propagation at the instruction level.
* maxTrace accepts an integer that specifies how many instructions to trace after fault is injected during fault injection run
* debugTrace can be selected as true to include debug information during the instrumentation.
If you enable this option and get the trace information during the fault injections, you can use tracediff under _<LLFI_DST_ROOT>/tools_ to get a summary of the comparison between a golden trace and a fault injection trace.

**For runOptions. You can specify up to 6 options. numOfRuns is mandatory.**
 
* numOfRuns: 
* fi_type: type of faults to be injected. bitflip, etc, default is bitflip. You can also develop custom fault types and specify them here.
* fi_cycle: The runtime cycle to do the fault injection; if not specified, LLFI will randomly pick one of total runtime cycles collected in the profiling run. We recommend you not to specify the option unless you know what you are doing (e.g. you are reproducing a fault injection experiment).
* fi_reg_index: The register index you intend to inject faults into. If not specified, LLFI will randomly pick one of the target registers of the selected instruction for fault injection. We recommend you not to specify the option unless you know what you are doing (e.g. you are reproducing a fault injection experiment).
* fi_index: The LLFI index you intend to inject faults into. NOTE here if you specify this option, LLFI will inject faults into every runtime instances of the specified instruction. Also NOTE that if you have specified fi_cyle, this option will not be used. We recommend you not to specify the option unless you know what you are doing (e.g. you are reproducing a fault injection experiment).
* fi_bit: The bit you want to inject faults into. If not specified, LLFI will randomly pick one of the target register bits for fault injection. We recommend you not to specify the option unless you know what you are doing (e.g. you are reproducing a fault injection experiment).


**kernelOption**
If you wish to not be prompted by a confirmation screen whenever all runOptions are specified and numOfRuns is greater than 1, you may include the flag `-forceRun`. We recommend you not to specify the option unless you know what you are doing.

**timeOut**
To specify a timeOut value for fault injection experiments. The timeOut value is used to decide whether the program hangs or not.

