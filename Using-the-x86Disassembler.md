## The x86Disassembler class

The x86Disassembler is used for translating bytes to x86 assembly instructions. Important methods are:

* **Disassemble(startOffset, length)**  
Disassembles an amount of bytes from a specific starting offset.
* **DisassembleNextInstruction()**  
Disassembles the instruction at the current offset and advances the current offset with the instruction's size.

These two functions will return an instance of the **InstructionCollection** class, which holds the disassembled instructions. 

Example  
`InstructionCollection instructions = assembly.Disassembler.Disassemble(startOffset, length);`

## The x86Instruction class

The **x86Disassembler** translates the bytes into x86Instruction instances. The x86Instruction has got the following properties:

* **Offset**  
Gets the offset of the disassembled instruction.
* **OpCode**  
Gets the OpCode of the instruction.
* **Operand1**  
Gets the first operand (if present) of the instruction.
* **Operand2**  
Gets the secondoperand (if present) of the instruction.
* **OperandBytes**  
Gets the bytes of the operand(s) of the instruction.
* **Size**
Gets the size in bytes of the instruction, including opcode and operand.

## The Offset class

The Offset class is a representation of an offset in an assembly file. It consists of the following properties:

* **FileOffset**  
Gets the raw offset.
* **Rva**
Gets the virtual address that's relative to the containing section's virtual address (Rva).
* **Va**
Gets the virtual address.

## The x86OpCode class

The x86OpCode is a representation of an opcode of an assembly instruction. 

* **Name**  
Gets the name of the opcode.
* **OpCodeBytes**  
Gets the raw representation of the opcode. This array of bytes is variable in some cases and might not be useful for comparing two opcodes.
* **OperandLength**  
Gets the operand length in bytes.
* **OperandType**  
Gets the operand type of the opcode.

## The Operand class

The Operand class is a representation of an operand value of an assembly instruction. 

* **Value**  
Gets the value of the operand.
* **OperandType**  
Gets the notation of the operand.
* **Addition**  
Gets an integer value that contains a memory addition of the operand (if present).