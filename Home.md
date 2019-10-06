**PU-RISCV ORGANIZATION**

Processing Unit (PU) is an electronic system within a computer that carries out instructions 
of a program by performing the basic arithmetic, logic, controlling, and I/O operations 
specified by instructions. Instruction-level parallelism is a measure of how many 
instructions in a computer can be executed simultaneously. The PU is contained on a Single 
Metal Oxide Semiconductor (MOS) Integrated Circuit (IC).

| Processing Unit              | Module description              |
| ---------------------------- | ------------------------------- |
| riscv_pu                     | Processing Unit                 |
|...riscv_core                 | Core                            |
|...riscv_imem_ctrl            | Instruction Memory Access Block |
|...riscv_dmem_ctrl            | Data Memory Access Block        |
|...riscv_biu                  | Bus Interface Unit              |


**RISCV CORE**

The RISCV core is based on the Harvard architecture is a computer architecture with separate 
storage and signal pathways for instructions and data. These early machines had data storage 
entirely contained within the PU, and provided no access to the instruction storage as data. 
Programs needed to be loaded by an operator; the processor could not initialize itself.

In a Harvard architecture, there is no need to make the two memories share characteristics. 
In particular, the word width, timing, implementation technology, and memory address 
structure can differ. In some systems, instructions for pre-programmed tasks can be stored 
in read-only memory while data memory generally requires read-write memory. In some systems, 
there is much more instruction memory than data memory so instruction addresses are wider 
than data addresses.

| Core                         | Module description                 |
| ---------------------------- | ---------------------------------- |
| riscv_core                   | Core                               |
|...riscv_if                   | Instruction Fetch                  |
|...riscv_id                   | Instruction Decoder                |
|...riscv_execution            | Execution Unit                     |
|.....riscv_alu                | Arithmetic & Logical Unit          |
|.....riscv_lsu                | Load Store Unit                    |
|.....riscv_bu                 | Branch Unit                        |
|.....riscv_mul                | Multiplier Unit                    |
|.....riscv_div                | Division Unit                      |
|...riscv_memory               | Memory Unit                        |
|...riscv_wb                   | Data Memory Access (Write Back)    |
|...riscv_state                | State Unit                         |
|...riscv_rf                   | Register File                      |
|...riscv_bp                   | Correlating Branch Prediction Unit |
|.....riscv_ram_1r1w           | RAM 1RW1                           |
|.......riscv_ram_1r1w_generic | RAM 1RW1 Generic                   |
|...riscv_du                   | Debug Unit                         |


**INSTRUCTION & DATA CACHE**

A PU cache is a hardware cache used by the PU to reduce the average cost (time or energy) to 
access instruction/data from the main memory. A cache is a smaller, faster memory, closer to 
a core, which stores copies of the data from frequently used main memory locations. Most 
CPUs have different independent caches, including instruction and data caches.

| Instruction Memory          | Module description                 |
| --------------------------- | ---------------------------------- |
| riscv_imem_ctrl             | Instruction Memory Access Block    |
|...riscv_membuf              | Memory Access Buffer               |
|.....riscv_ram_queue         | Fall-through Queue                 |
|...riscv_memmisaligned       | Misalignment Check                 |
|...riscv_mmu                 | Memory Management Unit             |
|...riscv_pmachk              | Physical Memory Attributes Checker |
|...riscv_pmpchk              | Physical Memory Protection Checker |
|...riscv_icache_core         | Instruction Cache (Write Back)     |
|.....riscv_ram_1rw           | RAM 1RW                            |
|.......riscv_ram_1rw_generic | RAM 1RW Generic                    |
|...riscv_dext                | Data External Access Logic         |
|...riscv_ram_queue           | Fall-through Queue                 |
|...riscv_mux                 | Bus-Interface-Unit Mux             |
| riscv_biu                   | Bus Interface Unit                 |

| Data Memory                 | Module description                 |
| --------------------------- | ---------------------------------- |
| riscv_dmem_ctrl             | Data Memory Access Block           |
|...riscv_membuf              | Memory Access Buffer               |
|.....riscv_ram_queue         | Fall-through Queue                 |
|...riscv_memmisaligned       | Misalignment Check                 |
|...riscv_mmu                 | Memory Management Unit             |
|...riscv_pmachk              | Physical Memory Attributes Checker |
|...riscv_pmpchk              | Physical Memory Protection Checker |
|...riscv_dcache_core         | Data Cache (Write Back)            |
|.....riscv_ram_1rw           | RAM 1RW                            |
|.......riscv_ram_1rw_generic | RAM 1RW Generic                    |
|...riscv_dext                | Data External Access Logic         |
|...riscv_mux                 | Bus-Interface-Unit Mux             |
| riscv_biu                   | Bus Interface Unit                 |


**RISC PIPELINE**

In computer science, instruction pipelining is a technique for implementing instruction-
level parallelism within a single processor. Pipelining attempts to keep every part of the 
processor busy with some instruction by dividing incoming instructions into a series of 
sequential steps performed by different PUs with different parts of instructions processed 
in parallel. It allows faster CPU throughput than would otherwise be possible at a given 
clock rate, but may increase latency due to the added overhead of the pipelining process 
itself.

| Typical    | Modified   | Module          |
| ---------- | ---------- | --------------- |
| FETCH      | FETCH      | riscv_if        |
| ...        | PRE-DECODE | riscv_id        |
| DECODE     | DECODE     | riscv_id        |
| EXECUTE    | EXECUTE    | riscv_execution |
| MEMORY     | MEMORY     | riscv_memory    |
| WRITE-BACK | WRITE-BACK | riscv_wb        |