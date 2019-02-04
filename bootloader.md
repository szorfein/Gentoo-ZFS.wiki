## Mkinitramfs-ll

So, we going to install mkinitramfs-ll from my repo [ninjatools](https://github.com/szorfein/ninjatools), add `zfs` support and remove the `bash` version who doesn't work.

    # euse -p sys-kernel/mkinitramfs-ll -D bash -E zfs lz4
    # euse -p sys-apps/busybox -E mdev
    # euse -p media-fonts/terminus-font -E psf

And install:

    # emerge -av =mkinitramfs-ll-9999

Dont worry about error with `CONFIG_ZFS`, this will not be a problem.  

## Static binary

Install busybox into mkinitramfs directory (static install):

    # cd /usr/share/mkinitramfs-ll/scripts
    # ./busybox.sh

For encryption system, you will need add gnupg (static too):

d   # cd /usr/share/mkinitramfs-ll/scripts
    # ./gnupg.sh -d /usr/share/mkinitramfs-ll/usr

## mkinitramfs.conf

Now, you have to edit `/etc/mkinitramfs.conf`, unless you have a better solution, we've create two variables for store UUID of our disk.

    # disk1="disk1-$(blkid /dev/disk/by-id/ata-... | awk '{print $2}')"
    
For encryption, add our usb key too (partition 2): (for usb which contain a partition, this is `awk '{print $3}')`

    # usb1=$(blkid /dev/disk/by-id/usb-...-part2 | awk '{print $3}')

Control these variables just in case.

    # echo "disk: $disk1 | usb: $usb1"

**Non Encrypted**

    # cmd='env="${env} root=zfsforninja zfs=Yes"'
    # eval echo $cmd >> /etc/mkinitramfs.conf

**Encryption**

    # cmd='env="${env} root=zfsforninja zfs=$disk1 luks=gpg:$usb1:key.gpg"'
    # eval echo $cmd >> /etc/mkinitramfs.conf

**RAID-Z**: 

    # cmd='env="${env} root=zfsforninja zfs=$disk1:$disk2:$disk3:$disk4 luks=gpg:$usb1:key.gpg"'
    # eval echo $cmd >> /etc/mkinitramfs.conf

Control and ajust the `/etc/mkinitramfs.conf`.
+ change `env="${env}` 
+ add `""` 

Finally, it look like this, of course non encryption doesn't have `luks=` part:

    # vim /etc/mkinitramfs.conf
      env="${env} root=zfsforninja zfs=disk1-UUID=3a015a18-5beb-4bd6-ba6a luks=gpg:UUID=bb7e319c-9df9-4c96-96ec-79a1b4d38614:key.gpg"

## Build initramfs

Generate initramfs both command bellow should work for BIOS and UEFI, you have to know your kernel version:

    # ls -l /lib/modules/
        4.9.24-hardened

**Non Encryption:**

    # mkinitramfs-ll.sh -k 4.9.24-hardened --hook=zfs --extension=img \
      --keymap=fr-latin9

**Encryption:**, don't miss the keymap option if you use a non-english keyboard !

    # mkinitramfs-ll.sh --luks --gpg -k 4.9.24-hardened \
      --hook=zfs --extension=img --keymap=fr-latin9

## GRUB

Emerge grub with zfs support:

    # euse -p sys-boot/grub -E libzfs
    # emerge -av grub

Add systemd to GRUB for next reboot, we install system on the next chapter.

    # vim /etc/default/grub
      GRUB_CMDLINE_LINUX="init=/lib/systemd/systemd"

WARNING: look if file `/lib/systemd/systemd` exist, if it doesn't here, look into `/usr/lib/systemd/systemd` and make change to grub above.  

## Grub kernel argument

To install kernel argument, move to gentoo-weapons 

    # cd gentoo-weapons
    # ./kernel.sh -a "sysctl grub" -k /usr/src/linux

## Install Grub on the disk.

**BIOS:**, we install on the disk, dont choose a partition !!

For encryption, choose your USB key.

    # grub-install --target=i386-pc /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A
    # grub-mkconfig -o /boot/grub/grub.cfg

**UEFI:** your partition is normally alrealy mount into /boot

    # grub-install --target=x86_64-efi --efi-directory=/boot \
        --bootloader-id=gentoo
    # grub-mkconfig -o /boot/grub/grub.cfg

All commands must ended by:

    Installation finished. No error reported.

## Troubleshooting

If grub is complaining about this error: `grub-probe with "error: unknown filesystem"`, this is because the versions of ZFS and SPL are different from the archiso.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/kernel) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/configure) |
|:--------------------------------|--------------------------------:|
