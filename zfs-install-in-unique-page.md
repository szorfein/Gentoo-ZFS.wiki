#1 - Clean older data
***

if reside a older ZFS system, destroy him:

    # zpool destroy <zfs pool name>

Clean older GPT and MBR data structure:

    # sgdisk -Z /dev/disk/by-id/xxx

If you want fully reset:

    # mdadm --zero-superblock --force /dev/disk/by-id/scsi-SATA_disk1

Or with dd:

    # dd if=/dev/zero of=/dev/sdX bs=1M

Or simply with cat:

    cat /dev/zero > /dev/sdX

if need more info about dd -> go [here](http://www.noah.org/wiki/Dd_-_Destroyer_of_Disks)


#2 - Disk Formatting  
***

##a - Think how partitioning

###a 1 - BIOS with GPT:

On my older computer (aged over 7 year ^^), the system don't boot without a little partition 2 as container /boot.  
Partition 1 is needed for grub if we want GPT.

    partition 1 -> +2M - type BIOS BOOT (EF02)
    partition 2 -> +250M - type LINUX partition (8300)
    partition 3 -> ** - SOLARIS ROOT (BF00)

###a 1 - UEFI with GPT:    

    partition 1 -> +100M - type EFI Partition (EF00)
    partition 2 -> ** - SOLARIS ROOT (BF00)

###a 2 - In both case, if u have a SSD:

You can use it as a memory cache (named [L2ARC](http://www.c0t0d0s0.org/archives/5329-Some-insight-into-the-read-cache-of-ZFS-or-The-ARC.html)).  
You can create two partitions:  

one for zfs log (called ZIL)( 2-3G will be enough )    
the rest will be reserved for zfs cache (a little SSD of 60G is good)  
    
    partition 1 -> +3G - type Solaris reserved 1 (BF07)
    partition 2 -> ** - type Solaris reserved 2 (BF08)

##b - Now than we have been think, go to practice.

I use gdisk for partition here:  

###b 1 - For BIOS: ( partition 2 is not a must if u boot with UEFI legacy mode )

    # gdisk /dev/disk/by-id/xxx
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [+256M], code fs type [enter]
    n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
    w

###b 1 - For UEFI:

    # gdisk /dev/disk/by-id/xxx
    n # partition 1 [enter], from beginning [enter], [+100M], code [EF00]
    n # partition 2 [enter], from begginnin [enter], [enter], code [BF00]
    w

###b 2 - if SSD:

    # gdisk /dev/disk/by-id/xxx
    n # partition 1 [enter], from beggining [enter], [+6G], code [BF07]
    n # partition 2 [enter], from beggining [enter], [enter], code [BF08]
    w

#3 - Format and create pool and filesystem
***

Preliminary, you'll need to answre a few questions ^^

###a 1 - what's my disk-id?

From now, we will only use /dev/disk/by-id/<you're disk> instead of /dev/sdX.  

It's a recommand practice from ZOL.  
For find the good name, launch it:  

    # ls -l /dev/disk/by-id
    example:
    lrwxrwxrwx 1 root root  9  4 juil. 07:04 ata-KINGSTON_SMS200S360G_50026B72510FC8A5 -> ../../sdb
    lrwxrwxrwx 1 root root 10  4 juil. 07:04 ata-KINGSTON_SMS200S360G_50026B72510FC8A5-part1 -> ../../sdb1
    lrwxrwxrwx 1 root root 10  4 juil. 07:04 ata-KINGSTON_SMS200S360G_50026B72510FC8A5-part2 -> ../../sdb2
    lrwxrwxrwx 1 root root  9  4 juil. 07:04 ata-ST9500423AS_S2V0QX6A -> ../../sda
    lrwxrwxrwx 1 root root 10  4 juil. 07:04 ata-ST9500423AS_S2V0QX6A-part1 -> ../../sda1
    lrwxrwxrwx 1 root root 10  4 juil. 07:04 ata-ST9500423AS_S2V0QX6A-part2 -> ../../sda2
    lrwxrwxrwx 1 root root 10  4 juil. 07:04 ata-ST9500423AS_S2V0QX6A-part3 -> ../../sda3

###a 2 - My hard drive disk have ths ***ing Advanced Feature ??

You will also need to know how munch sector use you're HDD,  
older disk use 512, new disk use [Advanced Format](https://en.wikipedia.org/wiki/Advanced_Format), and have 4096 sector size.  
This is information needed for created pool with parameter ashift= (2^9 = 512) or (2^12 = 4096) and this cannot be changed after !

    # fdisk -l
    Disque /dev/sda : 465,8 GiB, 500107862016 octets, 976773168 secteurs
    Unités : secteur de 1 × 512 = 512 octets
    Taille de secteur (logique / physique) : 512 octets / 4096 octets
    taille d'E/S (minimale / optimale) : 4096 octets / 4096 octets

Example in my case, it's been an advanced format, older disk have only 512 everywhere:

###a 3 - And the last question, what's the name of my pool ??

Personaly, i use the same name of my 'hostname', say to this wiki, myPool = zfsmonster.  

You can simply call it: zroot, tank, rpool.  

If need inspiration: [reddit](https://www.reddit.com/r/DataHoarder/comments/2su8o6/what_is_your_zfs_pool_name/)

###b - create pool and format partitions.

Warning with 'ashift' below, if you're disk have Avanced Format, ashift=12, else ashift=9.  

###b 1 - create pool:

    # zpool create -o ashift=12 \
    -O atime=off -O canmount=off \
    -O compression=lz4 -O normalization=formD \
    -O xattr=sa -O acltype=posixacl \
    -R /mnt \
    zfsmonster /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A-part3 
    
###b 2 - add ZIL and L2ARC (optional):

Ok, now if u have an SSD, we will add ZIL and L2ARC:

    # zpool add zfsmonster \
    log /dev/disk/by-id/ata-KINGSTON_SMS200S360G_50026B72510FC8A5-part1 \
    cache /dev/disk/by-id/ata-KINGSTON_SMS200S360G_50026B72510FC8A5-part2

###b 3 - format boot partition:

For BIOS, format partition 2:

    # mkfs.ext2 -m 1 /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A-part2

For UEFI, format partition 1 EFI with FAT32:

    # mkdir.vfat -F32 /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A-part1 

###c - 'Voila', now let's create filesystem dataset. 
  
Main system:

    # zfs create -o mountpoint=none -o canmount=off zfsmonster/ROOT
    # zfs create -o mountpoint=/ zfsmonster/ROOT/gentoo
    
Home dataset with root and user (create now or later):

    # zfs create zfsmonster/home
    # zfs create -o mountpoint=/root zfsmonster/home/root
    # zfs create zfsmonster/home/<you're user>

Some root dataset act like container,    
i suggest you do not make conmount=on bellow, or u will use legacy mode with fstab...

    # zfs create -o canmount=off -o setuid=off -o exec=on zfsmonster/usr
    # zfs create -o canmount=off -o setuid=off -o exec=off zfsmonster/var
    # zfs create -o setuid=off zfsmonster/opt
    
    # zfs create zfsmonster/usr/src
    
Exec=on bellow or you're cannot compile anything, compilation don't need be compressing.

    # zfs create -o exec=on -o com.sun:auto-snapshot=false -o compression=off zfsmonster/var/tmp
    # zfs create zfsmonster/var/log
    # zfs create -o com.sun:auto-snapshot=false zfsmonster/var/cache
    
Dataset /var/lib/ can containt a lot of data like znc, tor, database...

    # zfs create -o mountpoint=/var/lib/znc zfsmonster/var/znc
    
Adapt bellow if u use postgres, mysql, or anything

    # zfs create -o mountpoint=/var/lib/postgresql zfsmonster/var/postgres
    
Populate /opt with musics, videos or nothing

    # zfs create zfsmonster/opt/musics

If need the swap:

    # zfs create -V 4G -b $(getconf PAGESIZE) \
    -o logbias=throughput -o sync=always \
    -o primarycache=metadata \
    -o com.sun:auto-snapshot=false zenmonster/swap

Last command:

    # zfs set devices=off zenmonster

#4 - Populate with Gentoo snapshot.
***

###4 a - mount /boot for BIOS:

    # mkdir -p /mnt/boot
    # mount /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A-part2 /mnt/boot

###4 a - mount /boot/efi for UEFI:

    # mkdir -p /mnt/boot/efi
    # mount /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A-part1 /mnt/boot/efi

###4 b - download snapshot: (laster amd64-hardened+nomultilib)

From now, you can again choose an other distribution GNU/Linux instead of gentoo,  
it work if choose archlinux and populate data with:
    
    # pacstrap /mnt base  

I don't have test with other distribution, sry :), if you're continious with this way, continue adapting the rest of this wiki.

Resume at gentoo.  

I recommand always choose amd64+nomultilib, even if you need multilib, u can chroot a 32 bit environnement later, it work fine even you play with wine !  

    # cd /mnt/
    # w3m https://linux.rz.ruhr-uni-bochum.de/download/gentoo-mirror/releases/amd64/autobuilds/current-stage3-amd64-hardened+nomultilib/
    
Download the last:  

    stage3-amd64-hardened+nomultilib-2016XXXX.tar.bz2

If you want choose a [mirror](https://www.gentoo.org/downloads/mirrors/), go on with w3m or lynks and follow directory bellow:  

    /download/gentoo-mirror/releases/amd64/autobuilds/current-stage3-amd64-hardened+nomultilib

###4 c - extract it:

    # cd /mnt/
    # tar xvjpf stage3-*.tar.bz2 --xattrs

#5 - Umount And Remount.
***

At this step, we realized only 30% of the process... but be optimistic :)

    # zpool export zenmonster
    # zpool import -d /dev/disk/by-id -R /mnt zenmonster

You may with l

