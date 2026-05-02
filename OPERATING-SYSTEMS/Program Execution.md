Loop printing text repeatedly

Exploitation:
- **Control flow hijacking**
	- Buffer Overflow → change in execution path
	- Can be used in Shellcode, ROP Chains

**Return-oriented programming** (**ROP**) is a [computer security exploit](https://en.wikipedia.org/wiki/Computer_security_exploit "Computer security exploit") technique that allows an attacker to execute code in the presence of security defences such as [executable-space protection](https://en.wikipedia.org/wiki/Executable-space_protection "Executable-space protection") and [code signing](https://en.wikipedia.org/wiki/Code_signing "Code signing")

In this technique, an attacker gains control of the [call stack](https://en.wikipedia.org/wiki/Call_stack "Call stack") to hijack program [control flow](https://en.wikipedia.org/wiki/Control_flow "Control flow") and then executes carefully chosen [machine instruction](https://en.wikipedia.org/wiki/Machine_instruction "Machine instruction") sequences that are already present in the machine's memory, called "gadgets". Each gadget typically ends in a [return instruction](https://en.wikipedia.org/wiki/Return_instruction "Return instruction") and is located in a [subroutine](https://en.wikipedia.org/wiki/Subroutine "Subroutine") within the existing program and/or shared library code. Chained together, these gadgets allow an attacker to perform arbitrary operations on a machine employing defences that catch simpler attacks.