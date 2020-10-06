# Some note on trying LLVM toolchain
**\* A GNU Toolchain is required for LLVM.**

```C
#include <stdio.h>

int main(){
  printf("hello world\n");
  return 0;
}
```

To compile the helloworld above with [Clang 10.0.1-1](https://github.com/archlinux/svntogit-packages/tree/8ff1bb4e4be5c6e5bede60c6b259a89f0cee6e6a/repos/extra-x86_64) / [LLVM 10.0.1-3](https://github.com/archlinux/svntogit-packages/tree/443467494fb440cc14001ebeab769a3fdbed3ab9/repos/extra-x86_64) obtained from Arch Linux Repo:


## riscv64-unknown-linux-gnu (glibc)

```shell
$ ls
helloworld.c

# $RISCV is pointed to riscv64-unknown-linux-gnu toolchain, ISA rv64imafd, ABI lp64d

# -fuse-ld instructs clang using the linker from the GNU toolchain, not the host linker or lld
# --gcc-toolchain let the LLVM discover and use the cross compiling GNU toolchain, so the compiler library for the target can be found and linked
# --sysroot let the code is compiled and linked with the header and library for target(RV64), not host(x64)
$ clang \
  -fuse-ld=$RISCV/bin/riscv64-unknown-linux-gnu-ld \
  --gcc-toolchain=$RISCV \
  --sysroot=$RISCV/sysroot \
  --target=riscv64-unknown-linux-gnu \
  -march=rv64imafd \
  -mabi=lp64d \
  -static \
  helloworld.c -o helloworld-llvm

$ ls
helloworld.c  helloworld-llvm

$ spike pk helloworld-llvm   
Requesting target memory 0x100000000
******* Resetting core ********** 
****Initializing the processor system****
******* Resetting core ********** 
******* Resetting core ********** 
****Initialization complete****
hello world
******* Resetting core **********

```

## riscv64-unknown-elf (newlib)

```shell
# $RISCV is pointed to riscv64-unknown-elf toolchain, ISA rv64imfd, ABI lp64d

$ ls
helloworld.c

# Here I cannot use -fuse-ld to set the linker I want clang to use, for some unknown reason, clang just give me an warning:
#   clang-10: warning: argument unused during compilation: '-fuse-ld=...'  [-Wunused-command-line-argument]
# So I have to call clang with -c to obtain the obj file first, then link the program using GNU baremetal toolchain manually
$ clang -g -c \
  -target riscv64-unknown-elf \
  --sysroot=$RISCV/riscv64-unknown-elf \
  --gcc-toolchain=$RISCV \
  -march=rv64imfd \
  -mabi=lp64d \
  -static \
  helloworld.c -o helloworld-llvm-bare.o

$ ls                                    
helloworld.c  helloworld-llvm-bare.o

# Check the clang output obj
$ llvm-objdump -S helloworld-llvm-bare.o       

helloworld-llvm-bare.o:	file format ELF64-riscv


Disassembly of section .text:

0000000000000000 main:
; int main(){
       0: 13 01 01 fd                  	addi	sp, sp, -48
       4: 23 34 11 02                  	sd	ra, 40(sp)
       8: 23 30 81 02                  	sd	s0, 32(sp)
       c: 13 04 01 03                  	addi	s0, sp, 48
      10: 13 05 00 00                  	mv	a0, zero
      14: 23 26 a4 fe                  	sw	a0, -20(s0)
;   printf("hello world\n");
      18: b7 05 00 00                  	lui	a1, 0
      1c: 93 85 05 00                  	mv	a1, a1
      20: 23 30 a4 fe                  	sd	a0, -32(s0)
      24: 13 85 05 00                  	mv	a0, a1
      28: 97 00 00 00                  	auipc	ra, 0
      2c: e7 80 00 00                  	jalr	ra
;   return 0;
      30: 83 35 04 fe                  	ld	a1, -32(s0)
      34: 23 3c a4 fc                  	sd	a0, -40(s0)
      38: 13 85 05 00                  	mv	a0, a1
      3c: 03 34 01 02                  	ld	s0, 32(sp)
      40: 83 30 81 02                  	ld	ra, 40(sp)
      44: 13 01 01 03                  	addi	sp, sp, 48
      48: 67 80 00 00                  	ret

# link the obj with crt
$ riscv64-unknown-elf-gcc helloworld-llvm-bare.o -o helloworld-llvm-bare

$ ls
helloworld.c  helloworld-llvm-bare  helloworld-llvm-bare.o

$ spike pk helloworld-llvm-bare
Requesting target memory 0x100000000
******* Resetting core ********** 
****Initializing the processor system****
******* Resetting core ********** 
******* Resetting core ********** 
****Initialization complete****
hello world
******* Resetting core ********** 

```

If met any error, add switch -v to clang to show a detailed trace for the compilation process.

Add switch -g to clang for compiling with source-level debug information.

`llvm-objdump -S` works fine with RV64 elf out-of-box

More test is needed.