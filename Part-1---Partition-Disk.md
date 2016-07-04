##1 - Think how partitioning
***
###BIOS with GPT:
    partition 1 -> +2M - type BIOS BOOT (EF02)
    partition 2 -> +250M - type LINUX partition (8300)
    partition 3 -> ** - SOLARIS ROOT (BF00)
***
###UEFI with GPT:    
    partition 1 -> +100M - type EFI Partition (EF00)
    partition 2 -> ** - SOLARIS ROOT (BF00)
***
### If u have a SSD
You can use it as a memory cache (named ARC),  
you will need to create two partitions    
one for zfs log ( 6G will be enough )    
the rest will be reserved for zfs cache (a little SSD of 60G is good)  
    
    partition 1 -> +9G - type Solaris reserved 1 (BF07)
    partition 2 -> ** - type Solaris reserved 2 (BF08)
***
##2 - Clean older data
    # sgdisk -Z /dev/disk/by-id/xxx
***
##3 - Go to practice
I use gdisk for partition here:  

    BIOS
    # gdisk /dev/disk/by-id/xxx
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [+256M], code fs type [enter]
    n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
    w

    UEFI:
    # gdisk /dev/disk/by-id/xxx
    n # partition 1 [enter], from beginning [enter], [+100M], code [EF00]
    n # partition 2 [enter], from begginnin [enter], [enter], code [BF00]
    w

    if SSD:
    # gdisk /dev/disk/by-id/xxx
    n # partition 1 [enter], from beggining [enter], [+6G], code [BF07]
    n # partition 2 [enter], from beggining [enter], [enter], code [BF08]
    w
