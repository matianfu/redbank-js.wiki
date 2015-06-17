Welcome to the Redbank-js wiki!

Redbank is a Javascript Engine targeting microcontroller (MCU) applications.

Redbank is split into two parts: Redbank-JS and Redbank-C.

Redbank-JS consists of:

1. A Compiler, which compile Javascript AST into bytecodes.

2. A VM, which runs the bytecode.

3. A Simple Test Runner.

All three parts are written in Javascript. 

The VM in Redbank-JS is written in Javascript. It is very similar to an interpreter / meta-circular evaluator. But its implementation is NOT quite Javascript-ish, by which I mean, the coding style, the data structures and algorithms, and the way to solve common problems. Actually they are more C-like, as C-ish as possible. The intention is to have a fully functional VM before starting to code or to do some fundamental refactoring in C, especially to prove key concepts and designs, or their changes. You can consider the VM in Redbank-JS as a prototype for it's C counterparts.

The Redbank-C is something simpler. It does NOT have a compiler module. Only the VM, with test automation and debugging support. The source code can be compiled into a linux application and run on linux desktop. But this is mainly used for the Redbank runtime developer. For platform developers (like the bsp developers or kernel driver developers), they should mainly work on target MCU board, that is, compiling the code to target binaries and debugging using JTAG debuggers.

For the application developer, they should not touch the source code of Redbank C. They are supposed to use the Redbank JS with the target board with Redbank C preloaded. Up to now, we do NOT have a clear imagination or roadmap for integrated development environment, yet.


Key Design


