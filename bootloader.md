## Mkinitramfs-ll

So, we going to install mkinitramfs-ll from my [repository](https://github.com/szorfein/ninjatools). For that, we need git for be able to synchronise.

    # emerge -av dev-vcs/git
    # mkdir /usr/local/ninjatools
    # emaint sync -r ninjatools

Emerge mkinitramfs-ll:

    # emerge -av "=mkinitramfs-ll-9999"

Install busybox into mkinitramfs directory:

    # cd /usr/share/mkinitramfs-ll/scripts
    # script requiert to USE="-pam" cause non compatible with static
    # ./busybox.sh

For encryption system, you will need add gnupg too:

    # cd /usr/share/mkinitramfs-ll/scripts
    # ./gnupg.sh -d /usr/share/mkinitramfs-ll/usr

Configure initramfs: (add on the last line)

Non Encrypted add this

    # vim /etc/mkinitramfs.conf
    env="${env} root=<pool name> zfs=<UUID>"

If you have an encrypted device:

    # vim /etc/mkinitramfs.conf
    env="${env} root=<pool name> zfs=<UUID> luks=gpg:UUID=<UUID usb>:key.gpg

And RAID-Z:

    # vim /etc/mkinitramfs.conf
    env="${env} root=<pool name> zfs=<UUID_1>,<UUID_2>,<UUID_3>,<UUID_4> luks=gpg:UUID=<UUID usb>:key.gpg

For encrypted device, you need `cryptsetup luksUUID /dev/disk/by-id/ata...` value.  
**Real example:** for encrypted device (if you' are trouble)

    # vim /etc/mkinitramfs.conf
    env="${env} root=zfsforninja zfs=3a015a18-5beb-4bd6-ba6a \
    luks=gpg:UUID=bb7e319c-9df9-4c96-96ec-79a1b4d38614:/key.gpg"

Generate initramfs both command bellow should work for BIOS and UEFI, you have need know your kernel version:

    # ls -l /lib/modules/
        4.9.24-hardened

Set this version in command line on argument -k.
**Non Encryption:** device can generate initrd like it:

    # mkinitramfs-ll.sh -k 4.9.24-hardened --hook=zfs --extension=img \
        --keymap=fr-latin9 --font=ter-i14n

**Encryption:**

    # mkinitramfs-ll.sh --luks --gpg -k 4.9.24-hardened \
        --hook=zfs --extension=img --keymap=fr-latin9 --font=ter-i14n


## GRUB

Emerge grub:

    # emerge -av grub

Add systemd to GRUB for next reboot, we install system on the next chapter.

    # vim /etc/default/grub
    GRUB_CMDLINE_LINUX="init=/usr/lib/systemd/systemd"

Install Grub on the disk.

**BIOS:**, we install on the disk, dont choose a partition (no -part1 or -part2).  
For encryption, choose your USB key.

    # grub-install --target=i386-pc /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A
    # grub-mkconfig -o /boot/grub/grub.cfg

**UEFI:** your partition is normally alrealy mount into /boot/efi

    # grub-install --target=x86_64-efi --efi-directory=/boot/efi \
        --bootloader-id=gentoo
    # grub-mkconfig -o /boot/grub/grub.cfg

All commands must ended by:

    Installation finished. No error reported.

Else boot will fail.

If error concern UEFI, create entry manually with efibootmgr:

    # mkdir -p /boot/efi/EFI/GENTOO
    # cp /boot/vmlinuz-* /boot/efi/EFI/GENTOO/BOOTX64.EFI

    # efibootmgr -c -d /dev/sda -p 1 -L "Gentoo" -l "\EFI\GENTOO\BOOTX64.EFI" \
    initrd='\initramfs-genkernel-amd64-3.16.5-gentoo'

If grub is complaining about this error: `grub-probe with "error: unknown filesystem"`, this is because the versions of ZFS and SPL are different from the archiso.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/kernel) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/configure) |
|:--------------------------------|--------------------------------:|
