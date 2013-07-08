# FaultInject.py Set Up


**Will update when the structure is fully developed**

#Input.yaml parameters

The Input.yaml file is used to configure the compilation and fault injection parameters and options. 
A few things to note about yaml formating is that you must use space instead of tabs, and that you must leave _one _space after using a : or - sign. Incorrect format will cause the script to crash or throw an error.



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

 For runtime config. You can specify up to 6 options.
 
* numOfRuns: 
* fi_type: 
* fi_cycle: 
* fi_reg_index: 
* fi_index:
* fi_bit: 


 
