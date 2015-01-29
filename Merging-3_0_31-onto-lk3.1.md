**Merging 3_0_31 onto lk3.1**

Unmerged paths:

- drivers/mmc
- drivers/usb/musb 
- drivers/usb/otg
- drivers/gpio/gpio-ab8500.c
- drivers/staging/android/zram 
- fs/proc

Might be messy:

- arch/arm/vfp
- arch/arm/kernel, mm, common, include, - reverted to LK3.1-rc1 - files taken from LK3.1 doesn't work. Some files reverted to 3.0.31.

bugs:
- dead sleep issue (phone doesn't wakeup after deepsleep) - probably due to missing ARM_ERRATA_764369 fix
- not mounting sdcards
- usb doesn't work
- wifi doesn't work (not compiled bcmdhd)
- some brightness control issues