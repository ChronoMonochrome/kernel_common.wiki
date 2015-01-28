Merging 3_0_31 onto lk3.1

Unmerged paths:

- drivers/mmc
- drivers/usb/musb 
- drivers/usb/otg
- drivers/staging/android/zram 
- fs/proc

Might be messy:

- arch/arm/vfp
- arch/arm/mm (half-merged)

bugs:
- dead sleep issue (phone doesn't wakeup after deepsleep)
- not mounting sdcards
- usb doesn't work
- wifi doesn't work (not compiled bcmdhd)
- some brightness control issues