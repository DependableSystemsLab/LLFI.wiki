##Overview
Here we describe the procedure for performing fault injections in LLFI using GUI. We provide step by step  instruction to inject fault and to view the results. 

##Fault Injection Procedure using GUI
The first step is to select the target program for fault injection. The user can upload any C/C++ source file by selecting; File->Open->Select. It also possible to directly upload the intermediate representation (IR) file with .ll file extension. 

The procedure contains the following steps once the file is uploaded: 

**1) Compile To IR**: If a C/C++ source file is uploaded then click on the "Compile To IR" button.  When the program is successfully compiled then a success message with the name of IR file that is created will be displayed. If IR file is uploaded then this step will be skipped.

**2) Instrument**: