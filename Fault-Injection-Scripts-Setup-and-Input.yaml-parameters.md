# Fault Injection Scripts SetUp
There are 4 scripts that are provided to help the user automate the process of fault injection.
All scripts need to be placed in the src folder directory.

Here is a brief description of each:

1) **Compile-IR.py**: This is an helper script that creates an IR file in the form of <program_name>.ll. This script only works on certain configurations of the src folder. If there is a library directory where all the .h files are stored, it should be named "include" for this script to work. Compile-IR.py searches through all files recursively in and under its directory for file extensions that are .c,.cc, or .cpp. These source files are then compiled and linked to generate the IR file. For all src folders that cannot be compiled by this script, an IR file needs to be provided manually.




These scripts should be run in order initially for each target source folder. After compilation of the target program, and the creation of the profiling and fault injection executables, you may choose to only run inject.py to test different fault injections.



#Input.yaml parameters

The Input.yaml file is used to configure the compilation and fault injection parameters and options. 
A few things to note about yaml formating is that you must use space instead of tabs, and that you must leave one space after using a : or - sign. Incorrect format will cause the script to crash or throw an error.



The yaml file in its original state already has the input layout for all options described.

(w/ the exception of `instSelMethod`and `regSelMethod`... See below)
 

**You can view the hierachy of the compile config as such.**
 
-`instSelMethod `can = insttype or = custominstselector
* if insttype: specify include and exclude list as described in yaml
* if custominstselector: specify customInstSelector
 
-`regSelMethod `can = regloc or = customregselector
* if insttype: specify include and exclude list as described in yaml
* if customregselector: specify customRegSelector
 
-trace can be omitted or have -forward and/or -backward



 For runtime config. You can specify up to 6 options. numOfRuns is mandatory.
 
* numOfRuns: 
* fi_type: 
* fi_cycle: 
* fi_reg_index: 
* fi_index:
* fi_bit: 


 
