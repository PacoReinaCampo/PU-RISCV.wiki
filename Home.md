Processing Unit (PU) is an electronic system within a computer that carries out instructions of a program by performing the basic arithmetic, logic, controlling, and I/O operations specified by instructions. Instruction-level parallelism is a measure of how many instructions in a computer can be executed simultaneously. The PU is contained on a Single Metal Oxide Semiconductor (MOS) Integrated Circuit (IC).


| Typical    | Modified   |
| ---------- | ---------- |
| FETCH      | FETCH      |
|            | PRE-DECODE |
| DECODE     | DECODE     |
| EXECUTE    | EXECUTE    |
| MEMORY     | MEMORY     |
| WRITE-BACK | WRITE-BACK |


| Core                            | Instruction Memory           | Data Memory                  |
| ------------------------------- | ---------------------------- | ---------------------------- |
| riscv_core                      | riscv_imem_ctrl              | riscv_dmem_ctrl              |
| => riscv_if                     | => riscv_membuf              | => riscv_membuf              |
| => riscv_id                     | ===> riscv_ram_queue         | ===> riscv_ram_queue         |
| => riscv_execution              | => riscv_memmisaligned       | => riscv_memmisaligned       |
| ===> riscv_alu                  | => riscv_mmu                 | => riscv_mmu                 |
| ===> riscv_lsu                  | => riscv_pmachk              | => riscv_pmachk              |
| ===> riscv_bu                   | => riscv_pmpchk              | => riscv_pmpchk              |
| ===> riscv_mul                  | => riscv_icache_core         | => riscv_dcache_core         |
| ===> riscv_div                  | ===> riscv_ram_1rw           | ===> riscv_ram_1rw           |
| => riscv_memory                 | =====> riscv_ram_1rw_generic | =====> riscv_ram_1rw_generic |
| => riscv_wb                     | => riscv_dext                | => riscv_dext                |
| => riscv_state                  | => riscv_ram_queue           | => riscv_mux                 |
| => riscv_rf                     | => riscv_mux                 | riscv_biu                    |
| => riscv_bp                     | riscv_biu                    |                              |
| ===> riscv_ram_1r1w             |                              |                              |
| =====> riscv_ram_1r1w_generic   |                              |                              |
| => riscv_du                     |                              |                              |