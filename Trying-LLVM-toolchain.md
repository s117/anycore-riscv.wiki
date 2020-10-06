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

# $RISCV is pointed to riscv64-unknown-linux-gnu toolchain, ISA rv64imafd and ABI lp64d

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
# to be continued.
```

If met any error, add switch -v to clang to show a detailed trace for the compilation process.

Add switch -g to clang for compiling with source-level debug information.

`llvm-objdump -S` works fine with RV64 elf out-of-box

More test is needed.