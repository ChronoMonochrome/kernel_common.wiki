Some time ago I found that Linux Kernel 3.1 can boot with arch/arm/* backport from 3.0.31 tree. This patch was too big, and didn't worked properly because of some other changes in kernel core, which were introduced in LK3.1. Because of that, after some thoughts I came to conclusion that ours 3.0.x tree (XXLQL) in compare with LK3.0.x contains some fixes to arch/arm/* .

 These patches https://github.com/ChronoMonochrome/kernel_common/compare/61a733214ca5d6d4df2adb59e1cb38ac21efbd5a...dc7bfa8d71ab848d5a50a
 were gotten from compare two branches: original LK3.0 and 3_0_1-dirt. 3_0_1-dirt is ours 3.0.31 branch, reverted to 3.0.1. I didn't care so much about conflicts which occured during reverting and haven't tried to resolve it - because with 99% of probability I would be messed it. After applying these patches again caused conflicts - I had to use files from 3.0.31 instead. These patches worked on LK3.1-rc1, but unluckily, some changes in LK3.1 caused bootloop, so for now I reverted all changes in arch/arm/mm, kernel, common and include to lk3.1-rc1. 

Fortunately, obtained patches were small enough and at least didn't cause oopses at boot. 


UPD. it turned out that patches above "transforms" into known commits:
https://github.com/ChronoMonochrome/kernel_common/compare/c77f4a2017762...13760e7dbc7fbae31969c3342981aa1fe5d34203