# Fault Injection Scripts SetUp
There are 4 scripts that are provided to help the user automate the process of fault injection.
All scripts need to be placed in the src folder directory.
All scripts use input.yaml as input, for `targetDirectoryName`. Some scripts will require more parameters.

Here is a brief description of each:


**1) compile-IR.py**: 
This is an helper script that creates an IR file in the form of "program_name.ll". This script only works on certain configurations of the src folder. If there is a library directory where all the .h files are stored, it should be named "include" for this script to work. Compile-IR.py searches through all files recursively in and under its directory for file extensions that are .c,.cc, or .cpp. These source files are then compiled and linked to generate the IR file. For all src folders that cannot be compiled by this script, an IR file needs to be provided manually.
`example: ./compile-IR.py`


**2) create-executables.py**:
This script looks for the IR file and input.yaml to use them as input and produces 2 executables, prof.exe and fi.exe. This script should be run after an IR file is generated for a specific test program. Also, this should be run whenever changes are made to `compileOption` in input.yaml.
`example: ./create-executables.py`


**3) profile.py**:
This script executes prof.exe and generates llfi.prof.stat.txt which is used by fi.exe. To run, user must provide the IR file as the first argument, and the test program arguments after that.
`example: ./profile.py BZIP.ll -o chicken.jpg`


**4) inject.py**:
This script executes fi.exe and generates results in /std output and /program output. input.yaml must contain parameters under `runOption` Please see below for the input.yaml guide. Likewise to profile.py, user must provide the IR file as the first argument, and the test program arguments after that.
`example: ./inject.py BZIP.ll -o chicken.jpg`



These scripts should be run in order initially for each target source folder. After compilation of the target program, and the creation of the profiling and fault injection executables, you may choose to only run inject.py to test different fault injections.






#Input.yaml parameters

The Input.yaml file is used to configure the compilation and fault injection parameters and options. 
A few things to note about yaml formating is that you must use space instead of tabs, and that you must leave one space after using a : or - sign. Incorrect formatting will cause the script to crash or throw an error.



The yaml file in its original state already has the input layout for all options described.

(w/ the exception of `instSelMethod`and `regSelMethod`... See below)
 

**You can view the hierachy of the compile config as such.**
 
-`instSelMethod `can = insttype or = custominstselector
* if insttype: specify include and exclude list as described in masterlist.yaml
* if custominstselector: specify customInstSelector
 
-`regSelMethod `can = regloc or = customregselector
* if regloc: specify srcreg, dstreg etc... as described in masterlist.yaml
* if customregselector: specify customRegSelector
 
-`includeInjectionTrace` can be omitted or have -forward and/or -backward

-`tracingPropation`, when specified, turns on instruction tracing.
* outputFileName must be specified for this option to be valid
* maxTrace accepts an integer that specifies how many instructions to trace after fault is injected
* debugTrace can be selected as true to include debug information in the trace output file

**For runtime config. You can specify up to 6 options. numOfRuns is mandatory.**
 
* numOfRuns: 
* fi_type: 
* fi_cycle: 
* fi_reg_index: 
* fi_index:
* fi_bit: 


 
