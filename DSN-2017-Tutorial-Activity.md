# DSN 2017 Tutorial Activity - Instructions

## Setup
For Windows, install [Putty](http://www.putty.org/). (Optional: [XMing](https://sourceforge.net/projects/xming/) for GUI forwarding) 
For Mac and Linux, no installation is necessary.

## Connecting to the LLFI Server  
### Windows  

Use Putty to connect to the LLFI Server.  
First, launch Putty and go to Connection > SSH. Check the box beside "Enable compression".  
Then, go to X11 and check the box beside "Enable X11 forwarding".  
Finally, return back to Session and enter the host name, 45.79.106.97. The port number should remain at 22.  
Login with the username "llfi".  

### Mac and Linux  
For Mac and Linux, ssh to the LLFI server with compression and X11 forwarding enabled.  
`ssh -C -Y llfi@45.79.106.97`  

## Folder Assignments  
You will be assigned a folder on the server for this tutorial. Please navigate to that folder and only make changes within that folder.  

## Part 1: Hardware Fault Injection  
1. Navigate to the Hardware folder.

2. Compilation from C file to IR.  
`clang -S -emit-llvm binarytree.c -o binarytree.ll`

3. Instrumentation  
`instrument --readable -lm binarytree.ll`

4. Profiling  
`profile llfi/binarytree-profiling.exe 6`

5. Fault Injection  
`injectfault llfi/binarytree-faultinjection.exe 6`


## Part 2: Software Fault Injection  
1. Navigate to the Software folder.

2. Compilation from C file to IR.  
`clang -S -emit-llvm binarytree.c -o binarytree.ll`

3. Instrumentation  
`instrument --readable -lm binarytree.ll`

4. Profiling  
`profile llfi/binarytree-profiling.exe 6`

5. Fault Injection  
`injectfault llfi/binarytree-faultinjection.exe 6`

6. Trace Propagation  
For Windows users, press the XMing icon once in the start menu before attempting this step. Linux and Mac users do not require XMing.

`tracediff llfi/baseline/llfi.stat.trace.prof.txt llfi/llfi_stat_output/llfi.stat.trace.0-5.txt > diffReport.txt` (Modify the 5 to the desired trace number.)  
`traceontograph diffReport.txt llfi.stat.graph.dot > tracedGraph.dot`  
`zgrviewer tracedGraph.dot`  


