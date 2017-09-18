## Without Encryption/

**BIOS:**

We going to format boot partition (part2) to ext4 no journaling: 

    # mkfs.ext4 -m 1 -O "^has_journal" -L GentooBios /dev/disk/by-id/ata-ST...-part2

**UEFI:**

Format EFI partition (part2) to FAT32.

    # mkfs.vfat -F32 -n GentooEfi /dev/disk/by-id/ata-ST...-part2

Next step at the bottom of [page](https://github.com/szorfein/Gentoo-ZFS/wiki/part-3-format-device#create-a-zpool), we create our zpool.

## Encryption:

For encryption, we format only the flash device and we create a temporary directory for mount this partition.

    # mkdir /tmp/usb

**BIOS:** We format partition 2 to ext4 non journaling.

    # mkfs.ext4 -m 1 -O "^has_journal" -L GentooBios /dev/disk/by-id/usb-090c...-part2
    # mount /dev/disk/by-id/usb-090c...-part2 /tmp/usb

**UEFI:** Format EFI to FAT32.

    # mkfs.vfat -F32 -n GentooEfi /dev/disk/by-id/usb-090c...-part2
    # mount /dev/disk/by-id/usb-090c...-part2 /tmp/usb

### GPG Key.

We will create a gpg key of 8192 Kb, (1024 * 8192 - 1 = 8388607 bytes) in the temporary directory.

    # dd if=/dev/urandom bs=8388607 count=1 | \
    gpg --symmetric --cipher-algo AES256 -c -a > /tmp/usb/key.gpg

To see which is the best ciphers, hashes and modes for you with cryptsetup:

    # cryptsetup benchmark

On my netbook, aes-xts-plain64 with lenght of 256 seem the best but  
on an other computer, serpent-xts lenght 256 or 512 is better.

Now that you know what to use, we will encrypt the disk that will host our ZFS system, you may need to change value of -h and -b argument bellow.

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

LuksOpen will open our ZFS disk and will name it zfs_enc into /dev/mapper/.

## Create a zpool.

**With my script:** He create zpool and datasets.

***Script not work with RAID system for now***, you have to do it manually...(Look bellow - ZRAID)

A faster example bellow with argument '-s' [swap](https://en.wikipedia.org/wiki/Swap_partition) and '-a' [advanced format](https://en.wikipedia.org/wiki/Advanced_Format). 

    # format-zfs -s -a -d /dev/disk/by-id/ata-ST...-part3

A more complete example with encrypted device can be:

    # format-zfs -s -S 2G -a -H bob -z zfsforninja -d /dev/mapper/zfs_enc

It enable [swap](https://en.wikipedia.org/wiki/Swap_partition) '-s', -S '2G' with size of 2G,  
'-a' enable [advanced format](https://en.wikipedia.org/wiki/Advanced_Format),  
'-H' will create Home directory (/home/bob),  
'-z' change default name 'rpool' with 'zfsforninja'.

Check format-zfs -h for more examples.  

**Manually:**

    # zpool create \
    -o ashift=12 \
    -O atime=off -O compression=lz4 \
    -O normalization=formD \
    -O mountpoint=/ -O canmount=off \
    -O xattr=sa -O acltype=posixacl \
    -O devices=off -O setuid=off \
    -R /mnt zfsforninja \
    /dev/disk/by-id/ata-ST...

With RAIDZ: (example with 4 disk here)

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

## SSD:

If you have one or more, add cache & log:

    # zpool add zfsforninja \
    log /dev/disk/by-id/ata-KINGSTON...-part1
    cache /dev/disk/by-id/ata-KINGSTON...-part2

SSD Mirror (2 SSD) (optional):

    # zpool add zfsforninja \
    log mirror <device-id-1>-part1 <device-id-2>-part1 \
    cache mirror <device-id-1>-part2 <device-id-2>-part2
  
Next, we add zpool & datasets.

| [< Home](https://github.com/szorfein/Gentoo-ZFS/wiki/device-management) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/ZFS-system) |
|:--------------------------------|--------------------------------:|
