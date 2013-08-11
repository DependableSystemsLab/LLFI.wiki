LLFI allows users to specify the execution cycle of all instruction types (opcodes). This is to better simulate hardware fault injections.

Change the last field of HANDLE_INST() in _< LLFI_SRC_ROOT >/runtime_lib/Instruction.def_ for the instruction type you want to change. The default value is 1 cycle of all instructions. Then go to _< LLFI_DST_ROOT >_ and run `make`