## SELinux [ref](https://wiki.gentoo.org/wiki/SELinux/Installation)

Before install `mkinitramfs-ll` which will install `SELinux` as a naughty, we prepare this installation.

    # emerge -avl checkpolicy policycoreutils
    # FEATURES="-selinux" emerge -l selinux-base
    # FEATURES="-selinux -sesandbox" emerge -l selinux-base
    # FEATURES="-selinux -sesandbox" emerge selinux-base-policy

If package `libsemanage` fail to compile, u have to relaunch it (`# emerge -av libsemanage`).

## Mkinitramfs-ll

So, we going to install mkinitramfs-ll from my [repository](https://github.com/szorfein/ninjatools). For that, we need git for be able to synchronise.

    # emerge -av dev-vcs/git
    # mkdir /usr/local/ninjatools
    # emaint sync -r ninjatools

Emerge mkinitramfs-ll:

    # emerge -av mkinitramfs-ll

Dont worry about error with `CONFIG_ZFS`, this will not be a problem.  

## Static binary

Install busybox into mkinitramfs directory (static install):

    # cd /usr/share/mkinitramfs-ll/scripts
    # ./busybox.sh

For encryption system, you will need add gnupg (static too):

    # cd /usr/share/mkinitramfs-ll/scripts
    # ./gnupg.sh -d /usr/share/mkinitramfs-ll/usr

## mkinitramfs.conf

Now, you have to edit `/etc/mkinitramfs.conf`, unless you have a better solution, we've create two variables for store UUID of our disk.

    # disk1=$(blkid /dev/disk/by-id/ata-... |awk '{print $2}')
    
For encryption, add our usb key too (partition 2): (for usb which contain a partition, this is `awk '{print $3}')

    # usb1=$(blkid /dev/disk/by-id/usb-...-part2 |awk '{print $3}')

Control these variables just in case.

    # echo "disk: $disk1 | usb: $usb1"

**Non Encrypted**

    # cmd='env="${env} root=zfsforninja zfs=$disk1"'
    # eval echo $cmd >> /etc/mkinitramfs.conf

**Encryption**

    # cmd='env="${env} root=zfsforninja zfs=$disk1 luks=gpg:$usb1:key.gpg"'
    # eval echo $cmd >> /etc/mkinitramfs.conf

**RAID-Z**: 

    # cmd='env="${env} root=zfsforninja zfs=$disk1,$disk2,$disk3,$disk4 luks=gpg:$usb1:key.gpg"'
    # eval echo $cmd >> /etc/mkinitramfs.conf

Control and ajust the `/etc/mkinitramfs.conf`.
+ change `env="${env}` 
+ remove `UUID=` to `zfs=UUID=`
+ add `""` 

Finally, it look like this, of course non encryption doesn't have `luks=` part:

    # vim /etc/mkinitramfs.conf
      env="${env} root=zfsforninja zfs=3a015a18-5beb-4bd6-ba6a luks=gpg:UUID=bb7e319c-9df9-4c96-96ec-79a1b4d38614:/key.gpg"

## Build initramfs

Generate initramfs both command bellow should work for BIOS and UEFI, you have need know your kernel version:

    # ls -l /lib/modules/
        4.9.24-hardened

**Non Encryption:**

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

**BIOS:**, we install on the disk, dont choose a partition !!

For encryption, choose your USB key.

    # grub-install --target=i386-pc /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A
    # grub-mkconfig -o /boot/grub/grub.cfg

**UEFI:** your partition is normally alrealy mount into /boot/efi

    # grub-install --target=x86_64-efi --efi-directory=/boot/efi \
        --bootloader-id=gentoo
    # grub-mkconfig -o /boot/grub/grub.cfg

All commands must ended by:

    Installation finished. No error reported.

## Troubleshooting

### Existing preserved libs

```
!!! existing preserved libs:
>>> package: sys-libs/readline-XXX
 * - /lib64/libreadline.so.6
 * - /lib64/libreadline.so.6.3
 ...
```
You have to install `gentoolkit` and launch an `revdevp-rebuild`

    # emerge -av gentoolkit
    # revdev-rebuild --library libreadline.so.6

### Grub has fail

If error concern UEFI, create entry manually with efibootmgr:

    # mkdir -p /boot/efi/EFI/GENTOO
    # cp /boot/vmlinuz-* /boot/efi/EFI/GENTOO/BOOTX64.EFI

    # efibootmgr -c -d /dev/sda -p 1 -L "Gentoo" -l "\EFI\GENTOO\BOOTX64.EFI" \
    initrd='\initramfs-genkernel-amd64-3.16.5-gentoo'

If grub is complaining about this error: `grub-probe with "error: unknown filesystem"`, this is because the versions of ZFS and SPL are different from the archiso.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/kernel) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/configure) |
|:--------------------------------|--------------------------------:|
