For this chapter and next, you will need to know your device name. All devices are in /dev/disk directory and you have 1 usefull commands to find them:

    # ls -l /dev/disk/by-id
    lrwxrwxrwx 1 root root  9  7 sept. 07:08 ata-ST... -> ../../sda
    lrwxrwxrwx 1 root root  9  7 sept. 07:08 ata-KINGSTON... -> ../../sdb
    lrwxrwxrwx 1 root root  9  7 sept. 15:03 usb-090c... -> ../../sdc

As you can see, i will use 3 devices:

+ ata-ST... a HDD 2.5 for main ZFS system.  
+ ata-KINGSTOM... a little SSD for store ZFS LOG (zlog) and ZFS cache (l2arc)
+ usb-090c... a usb key for save our gpg key.

Only the first disc is really necessary especially if you don't want encrypted anything.  
The ssd is optional but can improve the performance slightly.  
The usb key is an obligation if you want to encrypt the system.

## Reset devices.

Remove an old zfs system:

    # zpool destroy zfsforninja        

Destroy the GPT and MBR data structures.

    # sgdisk -Z /dev/disk/by-id/ata-ST...
    # sgdisk -Z /dev/disk/by-id/ata-KINGSTOM...
    # sgdisk -Z /dev/disk/by-id/usb-090c...

Wipe a signature from a device.

    # wipefs -a /dev/disk/by-id/ata-ST...
    # wipefs -a /dev/disk/by-id/ata-KINGSTOM...
    # wipefs -a /dev/disk/by-id/usb-090c...

## Clear all the datas.

For a flash device (USB, SDD, MicroSD...)

    # dd if=/dev/zero of=/dev/disk/by-id/ata-KINGSTOM... bs=1M status=progress
    # dd if=/dev/zero of=/dev/disk/by-id/usb-090c... bs=1M status=progress

For a HDD with random data:

    # dd if=/dev/urandom of=/dev/disk/by-id/ata-ST... status=progress

## Efi or not Efi.

We need to know if your motherboard is compatible with UEFI. Launch this command:

    # ls /sys/firmware/efi/efivars

If the directory does not exist then you have a BIOS else it an UEFI.

## Partition without encryption.

**For BIOS:**

If you don't need encryption, we need 3 partitions:

+ partition 1 = GPT
+ partition 2 = BOOT partition (format later with EXT4)
+ partition 3 = ZFS.

And we format our disk with gdisk like this:

```sh
# gdisk /dev/disk/by-id/ata-ST...
n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
n # partition 2 [enter], from beginning [enter], [+256M], code [enter]
n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
w
```

**For UEFI:**

UEFI need a special EFI-Boot partition that will be formatted with FAT32 otherwise it will not start.

+ partition 1 = GPT
+ partition 2 = EFI-BOOT (format later with FAT32)
+ partition 3 = ZFS.

```sh
# gdisk /dev/disk/by-id/ata-ST...
n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
n # partition 2 [enter], from beginning [enter], [+128M], code [EF00]
n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
w
 ```

## Partition for encrypted system.

For encryption, we partition only the flash device (usb, microsd, ...).  

**BIOS:** 

+ partition 1 = GPT.
+ partition 2 = Boot (EXT4 filesystem).

```sh
# gdisk /dev/disk/by-id/usb-090c...
n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
n # partition 2 [enter], from beginning [enter], [enter], code [enter]
w
```

**UEFI:**

+ partition 1 = GPT.
+ partition 2 = EFI (format with FAT32).

The EFI partition will be a bit bigger to save our gpg key. You do what you want from the remaining free space.

```sh
# gdisk /dev/disk/by-id/usb-090c...
n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
n # partition 2 [enter], from beginning [enter], [+256M], code [EF00]
w
```

## SSD.

If you own an ssd, we will use it to make a system cache and a little partition for log.

+ partition 1 = ZFS log device: 3-4G is enought.
+ partition 2 = ZFS cache (l2arc).

```sh
# gdisk /dev/disk/by-id/ata-KINGSTON...
n # partition 1 [enter], from beginning [enter], [+3G], code [BF07]
n # partition 2 [enter], from beginning [enter], [enter], code [BF08]
w
```

## Format Devices.

3.1 - BIOS:

Non encryption: format boot (partition2) to ext4 no journaling: 

    # mkfs.ext4 -m 1 -O "^has_journal" -L GentooBios /dev/disk/by-id/ata-ST...-part2

Encryption: format boot partition from usb key.

    # mkfs.ext4 -m 1 -O "^has_journal" -L GentooBios /dev/disk/by-id/usb-090c...-part2

3.1 - UEFI:

Non encryption: format EFI partition to FAT32.

    # mkfs.vfat -F32 -n GentooEfi /dev/disk/by-id/ata-ST...-part2

Encryption: format EFI and boot from usb.

    # mkfs.vfat -F32 -n GentooEfi /dev/disk/by-id/usb-090c...-part2
    # mkfs.ext4 -m 1 -O "^has_journal" -L GentooBoot /dev/disk/by-id/usb-090c...-part3

3.2 - Create a GPG key for encrypt HDD (go to 3.3 if don't need encryption), require usb or microsd format on step 3.1. 

3.2a - Create a tmp directory for mount usb & create gpg key for encrypt/decrypt our ZFS system.  

    # mkdir /tmp/usb
    # mount /dev/disk/by-id/usb-090c...-part3 /tmp/usb

We will create a key of 8192 Kb, (1024 * 8192 - 1 = 8388607 bytes).

    # dd if=/dev/urandom bs=8388607 count=1 | \
    gpg --symmetric --cipher-algo AES256 -c -a > /tmp/usb/key.gpg

*3.2b* - To see which is the best ciphers, hashes and modes for you:

    # cryptsetup benchmark

On my netbook, aes-xts-plain64 with lenght of 256 seem the best but  
on an other computer, serpent-xts lenght 256 or 512 is better.

*3.2c* - Encrypt Zfs disk with gpg key, you may need to change value of -h and -b argument.

An example with xts-plain-64:

    # gpg -q -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup -v --key-file=- \
    -c aes-xts-plain64 -h sha256 -b 256 \
    luksFormat /dev/disk/by-id/ata-ST...

    # gpg -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup -v --key-file=- \
    luksOpen /dev/disk/by-id/ata-ST... zfs_enc

Other example with serpent-xts-plain64:

    # gpg -q -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup -v --key-file=- \
    -c serpent-xts-plain64 -h sha512 -b 512 \
    luksFormat /dev/disk/by-id/ata-ST...

    # gpg -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup -v --key-file=- \
    luksOpen /dev/disk/by-id/ata-ST... zfs_enc

LuksOpen will create a ZFS encrypt into /dev/mapper/zfs_enc

3.3 - Create a root pool.

3.3a - Automatic: with my format-zfs script. (watch step 4.2 for see what he doing)

***Script not work with RAID system for now***, you have to do it manually...(step 3.3c - ZRAID)

A faster example bellow with argument '-s' (swap) and '-a' (advanced disk), is recommended here because many drives today have 4KiB (or larger) physical sectors, even though they present 512B logical sectors. Also, a future replacement drive may have 4KiB physical sectors (in which case ashift=12 is desirable) or 4KiB logical sectors (in which case ashift=12 is required).feature for new disk).

    # format-zfs -s -a -d /dev/disk/by-id/ata-ST...-part3

A more complete example with encrypted device can be:

    # format-zfs -s -S 2G -a -P -H bob -z zfsforninja -d /dev/mapper/zfs_enc

It enable swap '-s', -S '2G' with space of 2G,  
'-a' enable Advanced format disk with (4096 Sector size) 
'-P' create Postgresql directory, 
'-H' will create Home directory (/home/bob),  
'-z' change name 'rpool' with 'zfsforninja'.

Check format-zfs -h for more example.  

3.3b - Create a root pool manually.

    # zpool create \
    -o ashift=12 \
    -O atime=off -O compression=lz4 \
    -O normalization=formD \
    -O mountpoint=/ -O canmount=off \
    -O xattr=sa -O acltype=posixacl \
    -O devices=off -O setuid=off \
    -R /mnt zfsforninja \
    /dev/disk/by-id/ata-ST...

3.3c - Manual root pool with RAIDZ: (example with 4 disk here)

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

3.4 - SSD (optional), add cache & log:

    # zpool add zfsforninja \
    log /dev/disk/by-id/ata-KINGSTON...-part1
    cache /dev/disk/by-id/ata-KINGSTON...-part2

3.4 - SSD Mirror (=2 SSD) (optional):

    # zpool add zfsforninja \
    log mirror <device-id-1>-part1 <device-id-2>-part1 \
    cache mirror <device-id-1>-part2 <device-id-2>-part2
  

| [< Home](https://github.com/szorfein/Gentoo-ZFS/wiki/part-1-prepare-the-ground) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/part-3-format-device) |
|:--------------------------------|--------------------------------:|
