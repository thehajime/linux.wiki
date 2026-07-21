- why gcc isn't built with -pie on Alpine Linux ?
https://gcc.gnu.org/bugzilla/show_bug.cgi?id=67812

- how risc-v nommu uses gcc ? (https://github.com/riscv-collab/riscv-gnu-toolchain)

- uclinux memo: https://www.monstr.eu/wiki/doku.php?id=uclibc:uclibc

## nommu in general
- drop nommu support on LTP(long thread): https://lore.kernel.org/ltp/20240411143025.352507-1-pvorel@suse.cz/
- Introduction to uClinux (https://bootlin.com/doc/legacy/uclinux/uclinux_introduction.pdf)
- arm uclinux (http://events17.linuxfoundation.org/sites/events/files/slides/uClinux%20ELC_43_small.pdf)
- blackfinn https://web.archive.org/web/20180829084721/https://blackfin.uclinux.org/
- fdpic https://maskray.me/blog/2024-02-20-mmu-less-systems-and-fdpic
- linux mag: https://www.linuxjournal.com/article/7221

- history
http://lists.landley.net/pipermail/toybox-landley.net/2024-January/029957.html
https://www.zopfco.de/entry/2018/12/03/000313

## fsbase/gsbase resiter
- https://docs.kernel.org/arch/x86/x86_64/fsgs.html
- https://wiki.osdev.org/SWAPGS
- https://fasterthanli.me/series/making-our-own-executable-packer/part-13

## vfork/fork, etc
- https://gist.github.com/nicowilliams/a8a07b0fc75df05f684c23c18d7db234
- https://stackoverflow.com/questions/74957125/vforkexecve-strange-when-using-syscall

## ELF, fdpic, etc
- https://lore.kernel.org/lkml/d2d1acae-b2a1-9f41-d3bf-9d3b35a62664@landley.net/T/

## stack, etc (-fstack-protector)
- https://security.stackexchange.com/questions/158609/how-is-the-stack-protection-enforced-in-a-binary

## x86 instruction
- https://wiki.osdev.org/SYSENTER
- https://uchan.hateblo.jp/entry/2018/02/16/232029

## misc.
- https://github.com/ko1nksm/psig (super helpful to debug signals)

## SASOS (single address space operating system)
- http://wiki.c2.com/?SingleAddressSpaceOperatingSystem
- https://news.ycombinator.com/item?id=7554921

