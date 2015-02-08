Only random notes for now.
Notes format:

1) changed files

2) found patches


-------------------------------------------------------------------------

1)

arch/arm/Makefile
arch/arm/boot/Makefile 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/5fd1a2ed0ec6fb5449c71a988cc15edb8671b3d0

2)

arch/arm/Kconfig                        |   11 ++++

 arch/arm/boot/compressed/.gitignore     |    9 +++

 arch/arm/boot/compressed/Makefile       |   23 ++++++-

 arch/arm/boot/compressed/atags_to_fdt.c |   97 +++++++++++++++++++++++++++++++

 arch/arm/boot/compressed/head.S         |   32 ++++++++++

 arch/arm/boot/compressed/libfdt_env.h   |   15 +++++

 arch/arm/boot/compressed/misc.c         |   52 ++++++++++++++++

 ARM_zImage_allow supplementing appended DTB with traditional ATAG data.patch
 
 3)

arch/arm/boot/compressed/vmlinux.lds.in

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/72bf0bce411d9df0935eb77256604212de8f89cc


4)
 arch/arm/common/Kconfig

 arch/arm/common/Makefile

 arch/arm/common/fiq_debugger.c

arch/arm/common/fiq_debugger_ringbuf.h

arch/arm/include/asm/fiq_debugger.h 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/09688d1a7adb260070d7ae1e6ff5f2e9678e0cea


5)

arch/arm/common/Kconfig

arch/arm/common/Makefile

arch/arm/common/fiq_glue.S

arch/arm/common/fiq_glue_setup.c

arch/arm/include/asm/fiq_glue.h 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/997e6551584471aec053826e02626c8936a99430


6)

arch/arm/common/dmabounce.c

arch/arm/common/it8152.c

arch/arm/common/sa1111.c

arch/arm/include/asm/dma-mapping.h

 arch/arm/mach-ixp4xx/common-pci.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/0703ed2a6b260cd743adf49a8281eb064d728832


7)

 arch/arm/common/gic.c

 https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/5dfc54e087c15f823ee9b6541d2f0f314e69cbed
 

8)
 
  arch/arm/include/asm/assembler.h

  https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/8f51965e7033441cb10ce577d1ef2d580a80af08
  
  

9)

arch/arm/Kconfig

arch/arm/include/asm/bug.h

arch/arm/kernel/traps.c

arch/arm/kernel/vmlinux.lds.S 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/87e040b6456fd3416a1f6831c1eedaef5c0a94ff



10)

 arch/arm/include/asm/cacheflush.h

 arch/arm/mm/cache-fa.S

 arch/arm/mm/cache-v3.S

 arch/arm/mm/cache-v4.S

 arch/arm/mm/cache-v4wb.S

 arch/arm/mm/cache-v4wt.S

 arch/arm/mm/cache-v6.S

 arch/arm/mm/cache-v7.S

arch/arm/mm/proc-macros.S

 arch/arm/mm/proc-v7.S 

 https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/d406ed2f763ea85223c38b33a0de4376b999b100
https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/96714b5dfe283cd8ab13aac1f9ccb565064af152


11)

 arch/arm/Kconfig

arch/arm/include/asm/cputype.h

arch/arm/include/asm/topology.h

 arch/arm/kernel/Makefile

arch/arm/kernel/smp.c

arch/arm/kernel/topology.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/c9018aab8eee24b993c12c7aff7fc99d3d73f298


12)

arch/arm/include/asm/delay.h

arch/arm/lib/delay.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/958c216e22e59927b49edc01bbc513b21db7611d


13)

( arch/arm/include/asm/dma-mapping.h )

arch/arm/include/asm/memory.h

arch/arm/mm/dma-mapping.c

arch/arm/mm/init.c

arch/arm/mm/mm.h 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/022ae537b23cb14a391565e9ad9e9945f4b17138

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/0703ed2a6b260cd743adf49a8281eb064d728832

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/8021a4a048a85906302bd0236f3d125473be65b1


14)

 arch/arm/include/asm/dma.h

 https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/2fb3ec5c9503ba8874e24170de2b40e8f1a58370

 https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/650320181a08b64d4421c65c639cf47ad8cc2cd6

 https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/fb89fcfb151698776be6c900aec8161b01990e92
 

16) 
 
 arch/arm/include/asm/elf.h

 arch/arm/kernel/elf.c 

 https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/e41e399ab5554c467fcef0e603033eab426536e8


17) 

arch/arm/include/asm/hardirq.h

arch/arm/include/asm/irq.h

arch/arm/include/asm/smp.h

arch/arm/kernel/process.c

arch/arm/kernel/smp.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/b64f7cc09ea139549e6007b84de1f2458714774e


18)

arch/arm/include/asm/hardware/cache-l2x0.h

arch/arm/mm/cache-l2x0.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/74b6cdd9573abba116584c08003ee5e87e96ea14


19)

( arch/arm/include/asm/hardware/coresight.h )

arch/arm/kernel/etm.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/0c3da535a0ed017ddeea0f3925a77150e3c5d7f8

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/992cd59960f613af65f0ecea49f3380fe7cb228f


20)

 arch/arm/include/asm/hwcap.h

arch/arm/kernel/setup.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/254cdf8ec39653d19cce71b6622f38a6b62ac3a8

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/194a7f720f6f009867a01b760f311b68f1e81872


21)

arch/arm/include/asm/io.h

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/7ef0b5717dd7edcae9f2602cc69e48cf148ec87f

-#define writeb(v,c) ({ __iowmb(); writeb_relaxed(v,c); })

-#define writew(v,c) ({ __iowmb(); writew_relaxed(v,c); })

-#define writel(v,c) ({ __iowmb(); writel_relaxed(v,c); })

+#ifdef CONFIG_SAMSUNG_LOG_BUF

+extern unsigned int * log_buf_writel;

+#define __write_log(a) ({ if (log_buf_writel) *(volatile unsigned int __force *)log_buf_writel = (unsigned int)(a);})

+#else

+#define __write_log(a)

+#endif

+

+#define writeb(v,c) ({ __write_log(c); __iowmb(); writeb_relaxed(v,c); })

+#define writew(v,c) ({ __write_log(c); __iowmb(); writew_relaxed(v,c); })

+#define writel(v,c) ({ __write_log(c); __iowmb(); writel_relaxed(v,c); })



22)

arch/arm/include/asm/kprobes.h

arch/arm/kernel/kprobes-arm.c

arch/arm/kernel/kprobes.c

arch/arm/kernel/kprobes.h 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/221bf15ffd2ad6cdc624aa4274f706499501c123

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/c6a7d97d57ef41477a85f4c0f48ea5243132ee1f

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/e2960317d4581689bf80dbad4d75e7a59f11a3f7


23)

arch/arm/include/asm/mach/arch.h

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/85cad1b0b6409c62bce4828da2fd8a535e2148b0

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/4fddcaebb9014b4814f859420595cc419400fba6

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/a528721da08a793e0cec6ef6281d404eddd6e27b

24)

arch/arm/include/asm/outercache.h

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/c2c3ab729556898b501c67e5b78a2d2b0369d528

25)

arch/arm/include/asm/perf_event.h

arch/arm/kernel/perf_event.c

arch/arm/kernel/perf_event_v7.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/0c205cbe20654616e2f8389c0c1ff707d9dccb63

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/14abd038a7a209193c58ee7dde01ef4bf1523a91


26) 

arch/arm/Kconfig

( arch/arm/include/asm/prom.h )

arch/arm/kernel/devtree.c

include/linux/irq.h

include/linux/irqdomain.h

include/linux/of_irq.h

kernel/irq/Kconfig

kernel/irq/Makefile

kernel/irq/irqdomain.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/08a543ad33fc188650801bd36eed4ffe272643e1


27)

arch/arm/include/asm/ptrace.h

arch/arm/kernel/ptrace.c

arch/arm/kernel/traps.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/592201a9f154cdd5db59304d1369e94d8b551803

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/7460bce42323df6570c7ba5091cb5201c7af1944


28)

arch/arm/common/Makefile

 arch/arm/common/boottime.c

( arch/arm/include/asm/setup.h )

 include/linux/boottime.h

init/Kconfig

 init/Makefile

 init/boottime.c

 init/main.c 

 https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/bc52cfb0c0aebaed24dab77b33477a20d4e0a430

 
29)

arch/arm/include/asm/smp_twd.h

arch/arm/kernel/smp_twd.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/2e64ac0ca64482f78d32a955dd8e49eb87582a4e


30)

arch/arm/Kconfig

arch/arm/include/asm/system.h

arch/arm/kernel/process.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/c7b0aff44a0740eedd31b759fd08d9e25672fa76


31)

 arch/arm/kernel/Makefile

arch/arm/kernel/kprobes-thumb.c

arch/arm/kernel/kprobes.c

arch/arm/kernel/kprobes.h 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/2437170710c4a3dee137a65623960aa7ac82a32e

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/0ab4c02ddae2e1d32d686a7773608f6c44fb2a83

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/691b2ff294a4787f3e54f5bb541570ac74bcb6f4


32)

arch/arm/include/asm/delay.h

arch/arm/kernel/armksyms.c

arch/arm/lib/delay.S

arch/arm/lib/delay.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/7ad8c791b913fa602dcfeb597d566daa71dff7f9


33) 

Documentation/arm/kernel_user_helpers.txt

arch/arm/kernel/entry-armv.S 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/37b8304642c7f91df54888955c373ae89b577fcc

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/40fb79c8a88625504857d44de1bc89dc0341e618

34)

arch/arm/kernel/entry-header.S

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/594810621d9605dd40b6ce42e2e188a7dd6ba27c


35)

arch/arm/kernel/hw_breakpoint.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/02e5d5302d571654906c181750d502c9f06d004b

36)

arch/arm/kernel/irq.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/1dbfa187dad57d3e17207328ec8bd2d90b4177d2

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/617912440bf20497d23d01ab58076998aced3f15

37)

arch/arm/kernel/leds.c

arch/arm/kernel/process.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/1feb42e7fbd6549f665573c1f97673cb48805c5b

38)

arch/arm/kernel/machine_kexec.c

include/linux/kexec.h

kernel/kexec.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/72c8ed036da99fd4586227f0b4123ea81ab17fa4

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/9bac6a0efe0993a13822a3cf84371d6ff92e1abb

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/8280c41dc2d47aa7291cad3256f87e073ea785f8

39)

arch/arm/kernel/perf_event_v7.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/6d4eaf991c654af54a19c0fa48e0ad62cefbc37c


40)

arch/arm/Kconfig

arch/arm/kernel/process.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/82a3b9c100f34967fed1ab892aa3a7446ce5e42f

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/7227fb4047e4e7be98bba7217cbc243eeefebf8d

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/17ef9643d378f3c12ec33a2040e2e3b394db3133

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/2d1fe03b4f144b92feda3caa5cd9d09a7e9b2878

(check for samsung changes)


41)

arch/arm/kernel/return_address.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/a55813dffeb7a0527ae29b64b3de19fab967be67


42)

arch/arm/kernel/sched_clock.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/f153d017ab70d2954f5456278f3cbc39e6e060f3

43)

arch/arm/include/asm/hwcap.h

arch/arm/kernel/setup.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/254cdf8ec39653d19cce71b6622f38a6b62ac3a8

44)

arch/arm/kernel/smp.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/5fbd036b552f633abb394a319f7c62a5c86a9cd7

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/eb0474544bc16a9dab53b26abd846e86ba814eb1

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/7deabca0acfe02b8e18f59a4c95676012f49a304

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/f056e01dcf46e1eaa261d60a604b35c6f023b6ff

@ -551,10 +552,65 @@ static void ipi_cpu_stop(unsigned int cpu)

local_fiq_disable();

local_irq_disable();

+ flush_cache_all();

+ local_flush_tlb_all();

+

while (1)

cpu_relax();
}


45)

 arch/arm/kernel/smp_twd.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/dfc40b24c0a37593724f3317cd485c73ee878c18

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/54d15b1d7ac550ecd8ab6b04309c2def614f8c80

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/5def51b0f827931bb559e6195060d774894fc9f9

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/4fd7f9b128107034fa925b6877fae3c275f0da86

46)

arch/arm/kernel/traps.c

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/bdf800c4fceb6d8dbe65471d214eb44a61f5bfc9

(check for samsung changes)


47)

arch/arm/mm/fault.c

??????

48)

arch/arm/mm/proc-v7.S

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/7665d9d2df2eb26284467c2f8591004bd511c75f

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/15eb169bfec291faf25b158cfa9842b72f7803ad

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/dc939cd835d0e2d3ff4197d6e2c017d269616d20

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/78a8f3c365b8851eb9862c54425e95bfd523f22d

49)

arch/arm/mm/tlb-v7.S

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/2ba564b90f4c53d7a25cdcf12c6fa15028db7bc9

50)

 arch/arm/vfp/entry.S

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/0dbef5cd404e7d167ee5da71320ec31452cb13fd

51)

 arch/arm/vfp/vfphw.S
arch/arm/vfp/vfpmodule.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/af61bdf035e2e4dd646b37b270bd558188a127c0
https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/08409c33d6fdb43fa19d7dbdafd4f280b7835592

52) arch/arm/vfp/vfpmodule.c 

https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commit/6fb6e046190ae76725a62937d6334c7cdfa46c91


