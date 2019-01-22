Create our zpool.
<!--
### With a script

**WARNING:** don't do this, i have to rewrite the script !!!, follow manually method bellow. 

He create zpool and datasets.

***Script not work with RAID system for now***, but may create our dataset after. You have to do it manually...(Look [bellow](https://github.com/szorfein/Gentoo-ZFS/wiki/ZFS-system#raid-z))

A faster example bellow with argument `-s` [swap](https://en.wikipedia.org/wiki/Swap_partition) and `-a` [advanced format](https://en.wikipedia.org/wiki/Advanced_Format). 

    # format-zfs -s -S 2G -a -d /dev/disk/by-id/ata-ST...-part3

A more complete example with encrypted device can be:

    # format-zfs -s -S 4G -a -H bob -z zfsforninja -d /dev/mapper/zfs_enc

+ `-s` enable [swap](https://en.wikipedia.org/wiki/Swap_partition), with a size of 2G -S '2G',  
+ `-a` enable [advanced format](https://en.wikipedia.org/wiki/Advanced_Format),  
+ `-H` will create Home directory (/home/bob),  
+ `-z` change default name 'rpool' to 'zfsforninja'.

Check format-zfs -h for more examples.  

### Manually
-->

You have to know the sector size of you disk:

    # blockdev --getbsz /dev/disk/by-id/ata-ST...
    4096

Here, i have to format with the flag `ashift=12`, which correspond to `2^12 = 4096`.  
If the sector size is `512`, u choose `9`, if sector size is `8096`, u choose `13`.

Here, just change zfsforninja by what you want, i choose the same name than hostname to create a zpool.

    # zpool create \
      -o ashift=12 \
      -O atime=off -O compression=lz4 \
      -O normalization=formD \
      -O mountpoint=/ -O canmount=off \
      -O xattr=sa -O acltype=posixacl \
      -O devices=off -O setuid=off \
      -R /mnt zfsforninja \
      /dev/disk/by-id/ata-ST...

## RAID-Z

An example with 4 disks:

    # zpool create \
      -o ashift=12 \
      -O atime=off -O compression=lz4 \
      -O normalization=formD \
      -O mountpoint=/ -O canmount=off \
      -O xattr=sa -O acltype=posixacl \
      -O devices=off -O setuid=off \
      -R /mnt <pool name> \
      raidz \
      /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A \
      /dev/disk/by-id/ata-ST3000DM001-9YN166_S1F0KDGY \
      /dev/disk/by-id/ata-ST3000DM001-9YN166_S1F0JKRR \
      /dev/disk/by-id/ata-ST3000DM001-9YN166_S1F0KBP8

## SSD

If you have one or more, add cache & log:

    # zpool add zfsforninja \
      log /dev/disk/by-id/ata-KINGSTON...-part1 \
      cache /dev/disk/by-id/ata-KINGSTON...-part2

SSD Mirror (2 SSD) (optional):

    # zpool add zfsforninja \
      log mirror <device-id-1>-part1 <device-id-2>-part1 \
      cache mirror <device-id-1>-part2 <device-id-2>-part2
  
## Create datasets
<!--
WARNING: don't use my script, it should rework for the next iso but not for now ! do it manually

**if you have alrealy launch format-zfs**  

You can go to next step, datasets are alrealy created.

### Else with my script

WARNING: don't use my script, it should rework for the next iso but not for now ! do it manually

If you want create all datasets with my script, it's possible with the arg -O ans -z which do match with our zpool name:

    # format-zfs -H username -s -S 4G -O -H bob -z zfsforninja

### Else manually
-->
I just follow https://wiki.gentoo.org/wiki/Security_Handbook/Mounting_partitions to make this system, replace `zfsfornija` with that you want:

Add Gentoo with `suid,exec,device`:

    # zfs create -o mountpoint=none -o canmount=off zfsforninja/ROOT
    # zfs create -o setuid=on -o devices=on -o exec=on \
      -o mountpoint=/ zfsforninja/ROOT/gentoo

Add `/var` with `nosuid,noexec`:

    # zfs create -o setuid=off -o exec=off zfsforninja/var
    # zfs create -o com.sun:auto-snapshot=false zfsforninja/var/cache

For compilation on `/var/tmp/portage` by default, `-o primarycache=metadata` will save a bit of memory and don't miss to set `exec=on` to be able to compile :).

    # zfs create -o com.sun:auto-snapshot=false -o sync=disabled -o exec=on -o primarycache=metadata zfsforninja/var/tmp

Next, we add `readonly=on` and `setuid=on` on /usr to be able to use `sudo` or `passwd`.

    # zfs create -o exec=on -o setuid=on zfsforninja/usr

Opt need `setuid=on` too if you wish use Virtualbox and probably few other programs too.

    # zfs create -o setuid=on -o exec=on zfsforninja/opt

For `home`, we enable `nodev,nosuid`, we add the root behind and your user directory, just change `-o exec=on` if you wish launch some scripts:

    # zfs create -o exec=off zfsforninja/home
    # zfs create -o exec=on zfsforninja/home/<username>
    # zfs create -o mountpoint=/root zfsforninja/home/root

Databases: [refs 1: solarisinternals.com](http://www.solarisinternals.com/wiki/index.php/ZFS_for_Databases)

    # zfs create -o recordsize=8K -o primarycache=metadata -o mountpoint=/var/lib/postgresql zfsforninja/var/postgres  
    # zfs create -o recordsize=16K -o mountpoint=/var/lib/mysql zfsforninja/var/mysql
    
Torrent: 

    # zfs create -o primarycache=metadata -o recordsize=16k zfsforninja/opt/torrent

Add a `swap` with a size of 2G (largely enough) and `zle` as compression (this is the more lighter):

    # zfs create -V 2G -b $(getconf PAGESIZE)
      -o compression=zle
      -o logbias=throughput -o sync=always
      -o primarycache=metadata -o secondarycache=none
      -o com.sun:auto-snapshot=false zfsforninja/swap"

Next, we chroot for install gentoo.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/format) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/prepare-system) |
|:--------------------------------|--------------------------------:|
