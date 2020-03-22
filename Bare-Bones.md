Preamble: Most of the guide is found on the OS dev wiki but will be distilled in how I processed the information... [startup sometime around 3 PM?]

First things first:
**Setting up the Cross-compiler**
I'm advised to use i686-elf because the OS that I will build, no matter how similar it is to Linux, will need a standalone compiler. Since my host machine is Ubuntu which utilizes the Linux kernel, the GCC it uses to produce ELF programs does not suffice. i686-elf is verified by the OSDev community and follows the System V Application Binary Interface (ABI) so we are good to go.
[Setting up the i386-elf Cross-Compiler](https://wiki.osdev.org/GCC_Cross-Compiler)

Actual Code:
The code is well-documented - lots of setting up, reading documentation for what flags to set by the standard.
Then, the assembly file is compiled using the newly constructed cross-compiler i686-elf
Kernel-hello.c is very similar to terminal driver my team wrote in ECE 391. Will have to see if the Hardware text mode still works in QEMU (was warned that it might not for newer systems??)
After adding the linker script, and linking the kernel object file and boot object file using the new cross-compiler, we have a complete binary. This binary is then converted to a bootable ISO format using grub-mkrescue and xorriso. Lastly, this is emulated using QEMU which prints everything nicely (except the newline which is a future exercise :open_mouth: )

_Side Comments...._
* Holy crap installing things from source (still relatively new to Linux) takes a loooong time...especially when binutils doesn't like some versions of texinfo
* [Linker Scripts](http://www.scoberlin.de/content/media/http/informatik/gcc_docs/ld_3.html) are new.. but it does what it's supposed to - you tell where things are, labeled by the .sections in the boot.s we wrote earlier 
