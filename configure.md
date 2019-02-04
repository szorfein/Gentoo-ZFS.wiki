## Fstab

We must set `noauto` for encrypted disk cause we are supposed remove the usb key after boot.

**UEFI:** 

    # vim /etc/fstab
      UUID=<UUID boot partition> /boot/efi vfat noauto 0 2

# Configure Systemd

Create a symlink to /etc/mtab required by systemd.

    # ln -sf /proc/self/mounts /etc/mtab

### Locale

    # eselect locale list | grep -i en_us
      [253] en_US.utf8

It is recommended to choose an UTF-8 variant.

    # eselect locale set 253
    # source /etc/profile

### Keymap

Next, find you keymap:

    # loadkey fr
    # echo "KEYMAP=fr" > /etc/vconsole.conf

### Console font

Console font are located in /usr/share/consolefonts:  

(replace -m 8859-15 with 8859-1 for En)

    # showconsolefont
    # setfont ter-i14n -m 8859-15

And fix it into file /etc/vconsole.conf.

    # vim /etc/vconsole.conf
      FONT=ter-i14n
      FONT_MAP=8859-15
      KEYMAP=fr-latin9

### Time and Date

    # ln -sf /usr/share/zoneinfo/Europe/Paris /etc/localtime
    # hwclock --systohc

### Network

The file `/etc/issue` print a message when you will log in, you can completely clear it.

    # clear > /etc/issue

Or print a message like this:
   
    # vim /etc/issue
      \d at \t 
      Access to this system is for authorized persons only.

The `\d` and `\t` display current date and time.

## Last tools to install: 

Before reboot, dont missed apps that can be usefull: 

    # emerge -av net-wireless/wpa_supplicant
    # Emerge -av net-misc/dhcpcd
    # emerge -av sys-fs/ntfs3g
    # emerge -av sys-fs/dosfstools
    # emerge -av app-editors/vim

## User and Group

For `grsec` system, add a new procr group, and add portage and root behind:

    # groupadd -g 666 procr
    # gpasswd -a root procr
    # gpasswd -a portage wheel

## Password

Define the root password (dont skip this part)

    # passwd root

## Reboot

    # umount /boot
    # exit
    # systemctl reboot

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/bootloader) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/Xorg) |
|:--------------------------------|--------------------------------:|
