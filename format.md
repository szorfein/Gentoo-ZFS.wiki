## Without Encryption

**BIOS:**

We going to format boot partition (part2) to ext4 no journaling: 

    # mkfs.ext4 -m 1 -O "^has_journal" -L GentooBios /dev/disk/by-id/ata-ST...-part2

**UEFI:**

Format EFI partition (part2) to FAT32.

    # mkfs.vfat -F32 -n GentooEfi /dev/disk/by-id/ata-ST...-part2

Go to next [step](https://github.com/szorfein/Gentoo-ZFS/wiki/part-3-format-device#create-a-zpool), we create our zpool.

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

Next, we add zpool & datasets.

| [< Home](https://github.com/szorfein/Gentoo-ZFS/wiki/device-management) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/ZFS-system) |
|:--------------------------------|--------------------------------:|
