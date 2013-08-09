## Overview
The goal of LLFI wiki page is to provide instructions for you to get started with LLFI and customize LLFI based on your requirement.

## User Guides
For those new to LLFI.

[Get Started with LLFI](Get-Started-with-LLFI)
    
    Discusses how to use provided utilities (scripts) to perform fault injections.

[How to Run the Fault Injection Experiment without Script](How-to-Run-the-Fault-Injection-Experiment-without-Script)
    
    Describes the overall working flow of LLFI. This is good for you to understand how LLFI works, and it is a good start when you want to replace certain scripts with your own version.

## Programming Documentation
For those who want to develop custom functions to customize LLFI.

[How to Create a Custom Instruction or Register Selector](How-to-Create-a-Custom-Instruction-or-Register-Selector)

    Describes how to create a customized instruction or register selector. The instruction/register selector is used to determine which instructions/registers to be included as fault injection targets.

[How to Create a Custom Fault Injector](How-to-Create-a-Custom-Fault-Injector)

    Describes how to create a customized fault injector. The fault injector is used to determine what kinds of fault to be injected (e.g. bitflip).

[How to Modify the Execution Cycles of Certain Instruction Types (Opcode)](How-to-Modify-the-Execution-Cycles-of-Certain-Instruction-Types-(Opcode) )
    
    Describes how to change the execution cycles of certain instructions types. Note the 'change' here means changes in the statistics, rather than changes in the 'real' execution cycles.