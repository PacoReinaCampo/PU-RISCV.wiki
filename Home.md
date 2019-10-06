Processing Unit (PU) is an electronic system within a computer that carries out instructions of a program by performing the basic arithmetic, logic, controlling, and I/O operations specified by instructions. Instruction-level parallelism is a measure of how many instructions in a computer can be executed simultaneously. The PU is contained on a Single Metal Oxide Semiconductor (MOS) Integrated Circuit (IC).


| Typical    | Modified   |
| ---------- | ---------- |
| FETCH      | FETCH      |
|            | PRE-DECODE |
| DECODE     | DECODE     |
| EXECUTE    | EXECUTE    |
| MEMORY     | MEMORY     |
| WRITE-BACK | WRITE-BACK |


| Core                           | Instruction Memory           | Data Memory                  |
| ------------------------------ | ---------------------------- | ---------------------------- |
| riscv_pu                       |  riscv_imem_ctrl             |   riscv_dmem_ctrl            |
|   riscv_core                   |    riscv_membuf              |     riscv_membuf             |
|     riscv_if                   |      riscv_ram_queue         |       riscv_ram_queue        |
|     riscv_id                   |    riscv_memmisaligned       |    riscv_memmisaligned       |
|     riscv_execution            |    riscv_mmu                 |    riscv_mmu                 |
|       riscv_alu                |    riscv_pmachk              |    riscv_pmachk              |
|       riscv_lsu                |    riscv_pmpchk              |    riscv_pmpchk              |
|       riscv_bu                 |    riscv_icache_core         |    riscv_dcache_core         |
|       riscv_mul                |      riscv_ram_1rw           |      riscv_ram_1rw           |
|       riscv_div                |        riscv_ram_1rw_generic |        riscv_ram_1rw_generic |
|     riscv_memory               |    riscv_dext                |    riscv_dext                |
|     riscv_wb                   |    riscv_ram_queue           |    riscv_mux                 |
|     riscv_state                |    riscv_mux                 |                              |
|     riscv_rf                   |                              |                              |
|     riscv_bp                   |                              |                              |
|       riscv_ram_1r1w           |                              |                              |
|         riscv_ram_1r1w_generic |                              |                              |
|     riscv_du                   |   riscv_biu                  |   riscv_biu                  |