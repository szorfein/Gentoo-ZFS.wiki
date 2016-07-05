#1 - Disk Formatting  
***
##a - Think how partitioning

    BIOS with GPT:
    partition 1 -> +2M - type BIOS BOOT (EF02)
    partition 2 -> +250M - type LINUX partition (8300)
    partition 3 -> ** - SOLARIS ROOT (BF00)

    UEFI with GPT:    
    partition 1 -> +100M - type EFI Partition (EF00)
    partition 2 -> ** - SOLARIS ROOT (BF00)

In both case, if u have a SSD:
You can use it as a memory cache (named [ARC](http://www.c0t0d0s0.org/archives/5329-Some-insight-into-the-read-cache-of-ZFS-or-The-ARC.html)), you will need to create two partitions  
one for zfs log ( 6G will be enough )    
the rest will be reserved for zfs cache (a little SSD of 60G is good)  
    
    partition 1 -> +6G - type Solaris reserved 1 (BF07)
    partition 2 -> ** - type Solaris reserved 2 (BF08)

##b - Clean older data
    # sgdisk -Z /dev/disk/by-id/xxx
***
##c - Go to practice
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

#2 - Format and create pool and filesystem
***
###a - Preliminary, you'll need to answre a few questions ^^
###a1 - what's my ***ing disk-id?
From now, we will use only /dev/disk/by-id/<you're disk> instead of /dev/sdX  
It's a recommand practice from ZOL  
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

###a2 - My hard drive disk have ths ***ing Advanced Feature ??
You will also need to know how munch sector use you're HDD, older disk use 512  
new disk use [Advanced Format](https://en.wikipedia.org/wiki/Advanced_Format), and have 4096 because this is information used for created pool and this cannot be changed after !

    # fdisk -l
    example in my case, it's been an advanced format, older disk have only 512 everywhere:
    Disque /dev/sda : 465,8 GiB, 500107862016 octets, 976773168 secteurs
    Unités : secteur de 1 × 512 = 512 octets
    Taille de secteur (logique / physique) : 512 octets / 4096 octets
    taille d'E/S (minimale / optimale) : 4096 octets / 4096 octets

###a3 - and the last question, what's the name of my pool ??
Personaly, i use the same name of my 'hostname', say to this wiki, myPool = zfsmonster 

###b - create pool
    Warning with 'ashift' below, if you're disk have Avanced Format, ashift=12, else ashift=9
    # zpool create -o ashift=12 \
    -O atime=off -O canmount=off \
    -O compression=lz4 -O normalization=formD \
    -O xattr=sa -O acltype=posixacl \
    -R /mnt \
    zfsmonster /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A-part3 
    
ok, now if u have an SSD

    # zpool add zfsmonster \
    log /dev/disk/by-id/ata-KINGSTON_SMS200S360G_50026B72510FC8A5-part1 \
    cache /dev/disk/by-id/ata-KINGSTON_SMS200S360G_50026B72510FC8A5-part2

### 'Voila', now let's create filesystem (in hardmode)
  
    main system:
    # zfs create -o mountpoint=none -o canmount=off zfsmonster/ROOT
    # zfs create -o mountpoint=/ zfsmonster/ROOT/gentoo
    
    home data with root and user (create now or later)
    # zfs create zfsmonster/home
    # zfs create -o mountpoint=/root zfsmonster/home/root
    # zfs create zfsmonster/home/<you're user>

    just some abstract filesystem for place other directory
    i suggest you do not make conmount=on bellow, or u will use legacy mode with fstab...
    # zfs create -o canmount=off -o setuid=off -o exec=off zfsmonster/usr
    # zfs create -o canmount=off -o setuid=off -o exec=off zfsmonster/var
    # zfs create -o setuid=off zfsmonster/opt
    
    if u compile kernel, exec=on bellow
    # zfs create -o exec=on zfsmonster/usr/src
    
    exec=on bellow or you're cannot compile anything
    # zfs create -o exec=on zfsmonster/var/tmp
    # zfs create zfsmonster/var/log
    # zfs create zfsmonster/var/cache
    
    u can add znc, tor, database and other...
    # zfs create -o mountpoint=/var/lib/znc zfsmonster/var/znc
    
    adapt bellow if u use postgres, mysql, or anything
    # zfs create -o mountpoint=/var/lib/postgresql zfsmonster/var/postgres
    
    populate /opt with musics, videos or nothing
    # zfs create zfsmonster/opt/musics
