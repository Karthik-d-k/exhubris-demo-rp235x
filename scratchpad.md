## Kernel panic analysis

### cbiffle hubris fork

❯ `humility -a .\cortex-m33-build.zip registers -s`

```bash
humility: attached via CMSIS-DAP
   R0 = 0x20000358 <- kernel: KERNEL_HAS_FAILED+0x0
   R1 = 0x00000001
   R2 = 0x10000220 <- idle: 0x10000220+0x0
   R3 = 0x200002a0 <- idle: 0x200002a0+0x0
   R4 = 0x00000160
   R5 = 0x200004c0 <- kernel: HUBRIS_TASK_TABLE_SPACE+0x160
   R6 = 0x10002950 <- kernel: HUBRIS_TASK_DESCS+0x58
   R7 = 0x200001c8 <- kernel: 0x20000000+0x1c8
   R8 = 0x200004c0 <- kernel: HUBRIS_TASK_TABLE_SPACE+0x160
   R9 = 0x00000210
  R10 = 0x200002c0 <- super: 0x200002c0+0x0
  R11 = 0x20000258 <- blinky: 0x20000220+0x38
  R12 = 0x00000064
   SP = 0x200001c8 <- kernel: 0x20000000+0x1c8
        |
        +--->  0x200001c8 0x100004f8 cortex_m::asm::inline::__nop
               0x200001c8 0x100004f8 cortex_m::asm::nop
               0x200001c8 0x100004f8 rust_begin_unwind
               0x200001c8 0x100004f8 core::panicking::panic_fmt
               0x200001c8 0x10000504 core::slice::<impl [T]>::copy_from_slice::len_mismatch_fail

   LR = 0x10000505 <- kernel: len_mismatch_fail+0x1
   PC = 0x100004f8 <- kernel: panic_fmt+0xc
  PSR = 0x09000000 <- 0000_1001_0000_0000_0000_0000_0000_0000
                      |||| | ||         |       |           |
                      |||| | ||         |       |           + Exception = 0x0
                      |||| | ||         |       +------------ IC/IT = 0x0
                      |||| | ||         +-------------------- GE = 0x0
                      |||| | |+------------------------------ T = 1
                      |||| | +------------------------------- IC/IT = 0x0
                      |||| +--------------------------------- Q = 1
                      |||+----------------------------------- V = 0
                      ||+------------------------------------ C = 0
                      |+------------------------------------- Z = 0
                      +-------------------------------------- N = 0

  MSP = 0x200001c8 <- kernel: 0x20000000+0x1c8
  PSP = 0x00000000
  SPR = 0x00000000 <- 0000_0000_0000_0000_0000_0000_0000_0000
                            |||         |         |         |
                            |||         |         |         + PRIMASK = 0
                            |||         |         +---------- BASEPRI = 0x0
                            |||         +-------------------- FAULTMASK = 0
                            ||+------------------------------ CONTROL.nPRIV = 0
                            |+------------------------------- CONTROL.SPSEL = 0
                            +-------------------------------- CONTROL.FPCA = 0

FPSCR = 0x00000000
```


### oxide hubris master

❯ humility -a .\cortex-m33-build.zip registers -s

```bash
humility: attached via CMSIS-DAP
   R0 = 0x20000074 <- kernel: 0x20000000+0x74
   R1 = 0x00000001
   R2 = 0x00000000
   R3 = 0x00000000
   R4 = 0x20000074 <- kernel: 0x20000000+0x74
   R5 = 0x0000014b
   R6 = 0xe0000020
   R7 = 0x20000020 <- kernel: 0x20000000+0x20
   R8 = 0x100035aa <- kernel: .Lanon.e05bdb3ae0849c6fc8e538c143097ef2.296+0x0
   R9 = 0x00110000
  R10 = 0x20000041 <- kernel: 0x20000000+0x41
  R11 = 0x10003528 <- kernel: .Lanon.e05bdb3ae0849c6fc8e538c143097ef2.221+0x0
  R12 = 0x00000003
   SP = 0x1fffffc8
humility: stack unwind failed: Do not have unwind info for the given address.
   LR = 0xfffffff9
   PC = 0xeffffffe
  PSR = 0x49000003 <- 0100_1001_0000_0000_0000_0000_0000_0011
                      |||| | ||         |       |           |
                      |||| | ||         |       |           + Exception = 0x3
                      |||| | ||         |       +------------ IC/IT = 0x0
                      |||| | ||         +-------------------- GE = 0x0
                      |||| | |+------------------------------ T = 1
                      |||| | +------------------------------- IC/IT = 0x0
                      |||| +--------------------------------- Q = 1
                      |||+----------------------------------- V = 0
                      ||+------------------------------------ C = 0
                      |+------------------------------------- Z = 1
                      +-------------------------------------- N = 0

  MSP = 0x1fffffc8
  PSP = 0x00000000
  SPR = 0x00000000 <- 0000_0000_0000_0000_0000_0000_0000_0000
                            |||         |         |         |
                            |||         |         |         + PRIMASK = 0
                            |||         |         +---------- BASEPRI = 0x0
                            |||         +-------------------- FAULTMASK = 0
                            ||+------------------------------ CONTROL.nPRIV = 0
                            |+------------------------------- CONTROL.SPSEL = 0
                            +-------------------------------- CONTROL.FPCA = 0

FPSCR = 0x00000000
```

> Increasing Stack-size in chip.kdl solved this kernel panic !!
