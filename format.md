## Without Encryption

**BIOS:**

We going to format boot partition (part2) to ext4:

    # mkfs.ext4 -m 1 -L GentooBios /dev/disk/by-id/ata-ST...-part2

**UEFI:**

Format EFI partition (part2) to FAT32, the name (after -n) must be in capitals.

    # mkfs.vfat -F32 -n EFI /dev/disk/by-id/ata-ST...-part1

Go to next [step](https://github.com/szorfein/Gentoo-ZFS/wiki/ZFS-system), we create our zpool.

## Encryption

For encryption, we create one directory for mount the key:

    # mkdir /tmp/usb

**BIOS:** We format partition 2 to ext4 non journaling, we drop journaling for limit Read/Write operation, this will increase a little his life.

    # mkfs.ext4 -m 1 -O "^has_journal" -L GentooBios /dev/disk/by-id/usb-090c...-part2
    # mount /dev/disk/by-id/usb-090c...-part2 /tmp/usb

**UEFI:** Format EFI to FAT32, the name EFI must be in capitals.

    # mkfs.vfat -F32 -n EFI /dev/disk/by-id/usb-090c...-part1
    # mount /dev/disk/by-id/usb-090c...-part2 /tmp/usb

## GPG key

We create a gpg key of 8192 Kb, (1024 * 8192 - 1 = 8388607 bytes) on the key.

    # dd if=/dev/urandom bs=8388607 count=1 | \
    gpg --symmetric --cipher-algo AES256 -c -a > /tmp/usb/key.gpg

## Cryptsetup

To see which is the best ciphers, hashes and modes for you with cryptsetup:

    # cryptsetup benchmark

On my netbook, aes-xts-plain64 with lenght of 256 seem the best but  
on an other computer, serpent-xts lenght 256 or 512 is better.

Now that you know what to use, we will encrypt the disk that will host our ZFS system, you may need to change value of -h and -b argument bellow.

We will use Whirlpool as the user key hashing, it is a 512 bit hash that has been recommended by the [NESSIE](http://en.wikipedia.org/wiki/NESSIE) project

An example with xts-plain-64 on poor computer (e.g: core 2):

    # gpg -qd /tmp/usb/key.gpg | cryptsetup -v --key-file=- \
    -c aes-xts-plain64 -s 256 -h sha256 \
    luksFormat /dev/disk/by-id/ata-ST...

    # gpg -qd /tmp/usb/key.gpg | cryptsetup -v --key-file=- \
    luksOpen /dev/disk/by-id/ata-ST... zfs_enc

Other example with serpent-xts-plain64:

    # gpg -qd /tmp/usb/key.gpg | cryptsetup -v --key-file=- \
    -c serpent-xts-plain64 -s 512 -h whirlpool \
    luksFormat /dev/disk/by-id/ata-ST...

    # gpg -qd /tmp/usb/key.gpg | cryptsetup -v --key-file=- \
    luksOpen /dev/disk/by-id/ata-ST... zfs_enc

LuksOpen will open our ZFS disk and name it `zfs_enc` into `/dev/mapper/`.

**Backup the header**:

If your header get damaged, you cannot boot anymore, so you will backup on separate device just in case:

    # cryptsetup luksHeaderBackup /dev/disk/by-id/ata-ST... --header-backup-file /tmp/luks-header.img

And one day, if you have to restore it:

    # cryptsetup luksHeaderRestore /dev/disk/by-id/ata-ST... --header-backup-file /tmp/luks-header.img

Next, we create our zpool and datasets.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/device-management) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/ZFS-system) |
|:--------------------------------|--------------------------------:|
