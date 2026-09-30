# Compiler, Linker and Interpreter

## Ahead of Time Compilation(AoT)

#### Compilation
Compilation converts the source code into machine code for a CPU architecture(x86, ARM), producing Object files(`.o`).
```
file.c -> file.o
```
<br>Compile 10 source files, we get 10 object files.<br>
Object files contain pure machine code but cannot run on their own.<br>
Because they lack the headers or metadata that specify where code execution start, where the heap is, where static data lives, etc.<br>

#### Linking
The linker takes all the object files and merges them into a single executable.<br>
Linking adds headers that tell the kernel where the code starts, where the heap is, where data sections is, and so on.<br>
These headers are known as `ELF` in linux or `PE` in windows.

The source code may depend on libraries, when and where does the library code get connected to the program?<br>

**Static Linking**(`.a`): Required library code is copied into the executable during the linking stage.<br>
The executable can run without needing that particular library file to be present on the machine.<br>
But this produces a large executable file.<br>

**Dynamic Linking**: The executable file only contains reference to the library.<br>
The library exists as `.so` on linux or `.dll` on windows.

`gcc` and `clang` can act as both compiler and linker.

### Executable File Format
Executable files on linux, does not have any extension.<br>
On windows, they have `.exe` extension.<br>
Each executable file needs a format with headers, where the code starts, where the heap is,<br> so that Kernel knows how to create a process from the file.<br>
These format are known as,<br>
`ELF` in Linux<br>
`PE`(Portable executable) in Windows<br>
`Mach-O` in MacOS<br>

## Interpretation
Compiled programs are not **portable.**<br>
When a source code is compiled to machine code, it gets compiled for that particular CPU architecture(x86, ARM),<br>
we cannot run that file on other system, because CPU architecture may differ.<br>

#### Why do we even want portability?
The machine where you write a program is often not the machine where the program will actually run.<br>
We don't want to compile it for every architecture and OS(x86, ARM).

#### Write once, Run anywhere solution: Interpreter
Interpreted languages solve the portability problem via a program, which is Interpreter.<br>
An interpreter is itself a program, which is ahead-of-time compiled for a particular OS and CPU architecture, Sitting on disk just like other executables.<br>
Interpreter was made by running it through a real compiler at some point.<br>So the interpreter is machine code, and it talks to the CPU, the same way any compiled program does.<br>
Like we have `python.exe` for Python, JVM for Java, V8 for Javascript.<br>
In interpretation, source code is not compiled to machine code, it runs on top of the interpreter.<br>

The interpreter program contains its own implementation of operations, in the form of machine code,<br> interpreter has pre-built machine code functions that does assignment(`=`), addition(`+`), function call, `if else`, etc. <br>
Interpreter takes the source code, read it as plain text, understand what operation source code wants to do<br>
like an addition(`+`), function call<br>
and then interpreter's native machine code perform those operation.<br>
Here the **source code never gets converted to machine code**, the interpreter program understand source code's operation
and then native machine code perform those operation.<br>
So CPU never execute the source code, it executes the interpreter's native machine code.<br>
This is Pure interpretation used in languages like Shell(`sh`)<br>

Pure interpreter has to understand what the operation source code wants to perform and then perform those operations<br>
Ahead of Time compilation do the understanding beforehand, and that is why **Compiled programs are faster** and **Interpretation is Slower**.

### Optimizing Interpreter: Bytecode
In pure interpretation, at runtime the interpreter understands the operations of source code and then native machine code perform those operations, so pure interpretation is slow.<br>
To make this fast, before running the source code, it gets compiled to Bytecode(like `.class` in Java, `.pyc` in python)<br>
Compiling does not always mean producing machine code, it fundamentally means translating source code from one form into another.<br>
Interpreting bytecode is much faster than interpreting raw source code and it is portable at the same time.<br>
Bytecode is not source code, not native machine code, its an intermediate form.<br>
Think bytecode as machine code for an imaginary computer, which is a Virtual machine(like JVM, V8)<br>
Virtual machine contains interpreter in itself.<br>

### Just-In-Time(JIT) Compiler
Interpreter reads the bytecode and execute its own native machine code to perform the operation.<br>
If the runtime(Virtual machine like JVM, V8) keeps on interpreting the same code again and again, multiple times, the runtime decides its "hot" and worth optimizing.<br>
So the JIT compiler, translate that bytecode to real machine code for the CPU architecture.

### Security concern with Interpreter and Bytecode
Bytecode(`.class`, `.pyc`) can be easily reverse engineered and anyone can see nearly the original source code.<br>
Native machine code, is hardest to reverse engineer, but not impossible.<br>
Disassemblers can convert machine code to nearly assembly level code.<br>
Bytecode obfuscator(like ProGuard) is used to make the reverse engineering of Bytecode harder.

