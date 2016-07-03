#1 - Think Schema Partition

***
###BIOS with GPT:
    partition 1 -> +2M - type BIOS BOOT (EF02)
    partition 2 -> +250M - type LINUX partition (8300)
    partition 3 -> ** - SOLARIS ROOT (BF00)

***

###UEFI with GPT:    
    partition 1 -> +2M - type BIOS BOOT (EF02)
    partition 2 -> +100M - type EFI Partition (EF00)
    partition 3 -> ** - SOLARIS ROOT (BF00)

### If u have a SSD
U can using a ssd like a cache with SSD (named ARC),  
u have to create 2 partitions  
one for zfs log and second for zfs cache (a little SSD of 60G is good)
    
    partition 1 -> +9G - type Solaris reserved 1 (BF07)
    partition 2 -> ** - type Solaris reserved 2 (BF08)

***
# 2 - Clean older data
    # sgdisk -Z /dev/disk/by-id/xxx
***
# 3 - Make change
I use gfdisk for partition here:
    
    BIOS
    # gfdisk /dev/disk/by-id/xxx

    UEFI:
    # gdisk /dev/disk/by-id/xxx