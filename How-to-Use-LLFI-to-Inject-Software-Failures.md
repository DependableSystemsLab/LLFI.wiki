LLFI is a fault injection framework which allows user to experiment fault injection procedure for the Software fault types. To do so, user needs to follow four steps;

1. Select an appropriate test bench for a particular user-defined failure mode
2. Configure input.yaml file
3. compile test bench to IR code
4. Start fault injection experimentation

## 1. Select an appropriate test bench

Appropriate test bench is a test program which includes targeted instruction for injecting a particular user-defined fault type. In contrast to hardware fault injection in which every instruction can be targeted for fault injection, software faults are injected to a sub-set of specific instructions based on their related fault model. So, if a test program is not containing those specified instructions, there won't exist any target point for fault injection inside it; Hence, the program is not considered an appropriate test bench.

## 2. Configure *input.yaml* file

The *input.yaml* file is used to configure the compilation and fault injection parameters and options, and is containing two mandatory sections; `compileOption:`, and `runOption:` which have to be defined for mentioned software faults. We assume that user has the basic knowledge of different types of software failure modes, and required target of fault injection accordingly. *input.yaml* file has to be located in the same folder of test program and its input file (if it has any).

### `compileOption:`

`instSelMethod` have to be `= custominstselector`
- Specify the name of customInstSelector to select specific instructions as fault injection targets.
- Select related CustomInstSelector for each of failure modes from the list;

# INSERT FIDL LIST

`regSelMethod` have to be `= customregselector`
- Specify the name of `customRegSelector:` to select specific registers as fault injection register target.
- Select related CustomRegSelector for each of mentioned failure modes by selecting `Automatic`

### `TraceOption:`
LLFI provides the trace information af faulty and fault free executions for future fault injection analysis. To this end, user needs to configure input.yaml file for trace options which is including two options; full trace or limited trace. After performing fault injection, the related trace files are created in llfi/llfi_stat_output folder.

### `RunOption:`
fi_type is the type of faults to be injected (including bitflip and custom fault injectors).
- Select related CustomFaultInjector for each of mentioned failure modes by selecting `AutoInjection`
Sample input.yaml
In order for implementing "Buffer Underflow" as a subcategory of API failure class, user needs to set input.yaml file for CompileOptions and RuntimeOptions as follows.
```
    instSelMethod: custominstselector
      custominstselector: BufferUnderflow(API)
    regSelMethod: customregselector
      customregselector: Automatic
    tracingPropagation: True # trace dynamic instruction values.
    tracingPropagationOption:
      maxTrace: 250 # max number of instructions to trace during fault injection run
      debugTrace: True/False
      generateCDFG: True
    numOfRuns: 2
      fi_type: AutoInjection
```

## 3. Compile test bench to IR code
If your test bench is a unique C/C++ file, you can directly execute "compiletoIR" command, and create .ll format of your test bench for the next step.
If your test bench is containing multiple C/C++ modules, firstly, you need apply the following changes to its makefile.
- current C compiler → llvm-gcc
- current C++ compiler →llvm-g++
- current linker → llvm-link
- use llvm-dis to create .ll format
Secondly, run make to compile test bench to a unique IR code file(.ll file).

## 4. Start fault injection experimentation

This step proceeds the same as [Hardware Fault Injection](https://github.com/DependableSystemsLab/LLFI/wiki/Get-Started-with-LLFI-Using-Command-Line).
