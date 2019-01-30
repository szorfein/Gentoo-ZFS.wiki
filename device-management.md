For this chapter and next, you will need to know your device name. All devices are in `/dev/disk` directory and you have one command to find them:

```
# ls -l /dev/disk/by-id
  lrwxrwxrwx 1 root root  9  7 sept. 07:08 ata-ST... -> ../../sda
  lrwxrwxrwx 1 root root  9  7 sept. 07:08 ata-KINGSTON... -> ../../sdb
  lrwxrwxrwx 1 root root  9  7 sept. 15:03 usb-090c... -> ../../sdc
```

As you can see, i will use 3 devices:

+ ata-ST... a HDD 2.5 for main ZFS system.  
+ ata-KINGSTOM... a little SSD which will contain zlog and a zfs cache.
+ usb-090c... a usb key for save our gpg key.

Only the first disc is really necessary especially if you don't need encryption.  
The ssd is optional but can improve the performance slightly.  
The usb key is an obligation if you want to encrypt the system.

## Reset devices

Destroy the GPT and MBR data structures with `sgdisk`.

    # sgdisk -Z /dev/disk/by-id/ata-ST...
    # sgdisk -Z /dev/disk/by-id/ata-KINGSTOM...
    # sgdisk -Z /dev/disk/by-id/usb-090c...

Wipe a signature from a device with `wipefs`.

    # wipefs -a /dev/disk/by-id/ata-ST...
    # wipefs -a /dev/disk/by-id/ata-KINGSTOM...
    # wipefs -a /dev/disk/by-id/usb-090c...

## Clear all datas.

For a flash device (USB, SDD, MicroSD...)

    # dd if=/dev/zero of=/dev/disk/by-id/ata-KINGSTOM... bs=1M status=progress
    # dd if=/dev/zero of=/dev/disk/by-id/usb-090c... bs=1M status=progress

For a HDD with random data:

    # dd if=/dev/urandom of=/dev/disk/by-id/ata-ST... status=progress

For an older luks device:

    # cryptsetup open --type plain -d /dev/urandom /dev/disk/by-id/ata-... to_be_wiped
    # cat /dev/zero > /dev/mapper/to_be_wiped
    # cryptsetup luksClose to_be_wiped

## Efi or not Efi.

We need to know if your motherboard is compatible with UEFI. Launch this command:

    # ls /sys/firmware/efi/efivars

If the directory does not exist then you have a BIOS else it an UEFI.

## Partition without encryption.

### BIOS

If you don't need encryption, we need 3 partitions:

+ partition 1 = GPT
+ partition 2 = BOOT partition (format later with EXT4)
+ partition 3 = ZFS.

And we format our disk with gdisk like this:

```
# gdisk /dev/disk/by-id/ata-ST...
  n # partition 1 [enter], from beginning [enter], [+1M], code [EF02]
  n # partition 2 [enter], from beginning [enter], [+256M], code [enter]
  n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
  w
```

### UEFI

UEFI need a special EFI-Boot partition that will be formatted with FAT32, it require an size between 260MB and 512MB for Advanced Format 4K (actual HDD) otherwise you risk encounter a problem at boot [Details](https://wiki.archlinux.org/index.php/EFI_System_Partition).  

+ partition 1 = GPT
+ partition 2 = EFI-BOOT (format later with FAT32)
+ partition 3 = ZFS.

```
# gdisk /dev/disk/by-id/ata-ST...
  n # partition 1 [enter], from beginning [enter], [+1M], code [EF02]
  n # partition 2 [enter], from beginning [enter], [+260M], code [EF00]
  n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
  w
 ```

## Partition for encrypted system.

For encryption, we partition only the flash device (usb, microsd, ...).  

### BIOS

+ partition 1 = GPT.
+ partition 2 = Boot (EXT4 filesystem).

```
# gdisk /dev/disk/by-id/usb-090c...
  n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
  n # partition 2 [enter], from beginning [enter], [enter], code [enter]
  w
```

### UEFI

+ partition 1 = GPT.
+ partition 2 = EFI (format with FAT32).

The EFI partition will be a bit bigger to save our gpg key. You do what you want from the remaining free space.

```
# gdisk /dev/disk/by-id/usb-090c...
  n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
  n # partition 2 [enter], from beginning [enter], [+256M], code [EF00]
  w
```

## SSD

If you have a ssd, we will use it to make a system cache and a little partition for log.

+ partition 1 = ZFS log device: 3-4G is enought.
+ partition 2 = ZFS cache (l2arc).

```
# gdisk /dev/disk/by-id/ata-KINGSTON...
  n # partition 1 [enter], from beginning [enter], [+3G], code [BF07]
  n # partition 2 [enter], from beginning [enter], [enter], code [BF08]
  w
```

| [< Prev](https://github.com/szorfein/Gentoo-ZFS/wiki/prepare-the-ground) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/format) |
|:--------------------------------|--------------------------------:|
