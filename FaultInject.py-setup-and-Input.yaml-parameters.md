# FaultInject.py Set Up
**Will update when the structure is fully developed**

#Input.yaml parameters

The yaml file in its original state already has the input layout for all options described.
(w/ the exception of `instSelMethod`and `regSelMethod`... See below)
 
You can view the hierachy of the compile config as such.
 
-instSelMethod can = insttype or = custominstselector
* if `insttype`: specify include and exclude list as described in yaml
* if `custominstselector`: specify customInstSelector
 
-regSelMethod can = regloc or = customregselector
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


 
