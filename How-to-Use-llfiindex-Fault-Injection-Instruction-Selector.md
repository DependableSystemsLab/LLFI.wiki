## Overview
`llfiindex` is a custom fault injection instruction selector (defined under _llvm_passes/LLFIIndexFIInstSelector.cpp_ ). The goal of the pass is to only select specified instruction(s) as fault injection targets and instrument it(them) for profiling/fault injection. The instruction(s) is specified through a unique ID named LLFI index. At runtime, you can choose one runtime instance of the specified instruction(s) for fault injection. Of course, you can do fault injection on the selected instruction(s) in some other ways.

The process of using `llfiindex` as instruction selector is the same as what is described in [Get Started with LLFI](Get-Started-with-LLFI). However, there are two things need to be changed in order to use it. One is _input.yaml_, and the other is getting the LLFI index for the instructions.

## Configure _input.yaml_
Since `llfiindex` is a custom instruction selector, you need to specify `instSelMethod` to `custominstselector` and add two keys named `customInstSelector` and `customInstSelectorOption` (as is described in [Get Started with LLFI Using Command Line](Get Started with LLFI Using Command Line) ). For `customInstSelectorOption`, you can specify one or several `-injecttoindex=<specify llfi index for fault injection>` for fault injection. Below is the configuration of _input.yaml_
```
compileOption:
    instSelMethod: 
      - custominstselector:
          include:
            - llfiindex
          option:
            - -injecttoindex=<specify index for fault injection>
            [- -injecttoindex=<specify index for fault injection>]
            ...
```
## Get LLFI index for the instructions
Since you need to use LLFI index to specify the fault injection targets, you need to know the LLFI index of a specific instruction first. To do this, you can first run `instrument` with `--readable` as an option, and then you will see the _*.llfi_index.ll_ under the directory you specified through `--dir` (default _llfi/_). Then you can use the _*.llfi_index.ll_ as a reference to do 'real' instrumentation and fault injection.