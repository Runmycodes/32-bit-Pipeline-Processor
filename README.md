# 32-bit-Pipeline-Processor
This is a project detailing the creation of a 32-bit processor that has both Accumulator architecture and Load-Store architecture that it implements. It also is pipelined, so it can run multiple instructions at once unlike a single cycle processor.

<img width="1125" height="322" alt="image" src="https://github.com/user-attachments/assets/3d1035af-50d6-40bc-98e0-944581711064" />


This processor will require a 32-bit ALU for mathematical operations, a 32-bit Register file for quick access, a 32-bit Data memory, which can write into RAM and read from RAM, a 32-bit Accumulator to write and read from Accumulator register, a 32-bit Control Unit that matches the Opcodes, a 32-bit Instruction fetch involving program counter (PC), and a bunch of pipeline registers.

You will first need to specify your ISA, which instructions it will have and what they will do(ADD, SUB, LW, LDA, etc.). You will also need to choose your format, for each instruction there is a certain format that it follow. I implemented all 3, R-type, J-type, I-type. Next, you need to decide what is the opcode for each of these instructions. Opcode size can be to your wish, I used 6 bits, to match the 32 bit size for the formatting. It also gives you room for adding 64 different instructions. Then you need to define a control table.

For the control table, write down what your control signals are. Let's say RegWrite. It will control whether data will be written to all the resistors in Register File or not. So during ADD, does it need to be written to Register files? Yes, then put a 1 in the table row. Then do the rest. 

You can read more in the showcase doc file.
