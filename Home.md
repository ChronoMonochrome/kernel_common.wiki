Merging 3_0_31 onto lk3.1

Unmerged paths:

- drivers/mmc
- drivers/usb/musb 
- drivers/usb/otg
- drivers/gpio/gpio-ab8500.c
- drivers/staging/android/zram 
- fs/proc

Might be messy:

- arch/arm/vfp
- arch/arm/mm (half-merged)

bugs:
- dead sleep issue (phone doesn't wakeup after deepsleep) - probably due to missing ARM_ERRATA_764369 fix
- not mounting sdcards
- usb doesn't work
- wifi doesn't work (not compiled bcmdhd)
- some brightness control issues