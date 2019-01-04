## Custom use flags

We can customize our global `USE` flags, edit the file `/etc/portage/make.conf`, for a advanced usage, we can remove all flags with `-*` and add your own list of flags, e.g:

```sh
USE="-* hardened pam xattr urandom seccomp acl pie
    ssl gpg openssl ssl socks5 tcpd
    systemd udev dbus
    libzfs rootfs kmod lz4"
```
By doing this, you should known what you need because you can miss a lot of usefull flags for your system.

For a normal use, just add or remove a flags like this:

```sh
USE="-ipv6 ffmpeg alsa audit urandom nftables"
```
Here i remove `-ipv6` and add `alsa audit urandom nftables` as global flags.  

For an encrypted system, you may add: `cryptsetup device-mapper`.  
You're free to add what you want/need, the list of USE flags are into:
+ `/usr/portage/profile/use.desc`
+ `/usr/portage/use.local.desc`.  

You may use `equery` to list all USE flags per package:

    $ equery u ffmpeg

To search which packages have a special flag:

    $ equery hasuse cryptsetup

So once time you finish, recompile the whole system.

    # emerge -avDN @world

## Fstab

We must set `noauto` for encrypted disk cause we are supposed remove the usb key after boot.

**BIOS:** change boot partition argument with this:

    # vim /etc/fstab
      UUID=<UUID boot partition> /boot ext4 rw,noatime,nodiratime,noauto,block_validity,delalloc,barrier,user_xattr,acl 0 2

**UEFI:** 

    # vim /etc/fstab
      UUID=<UUID boot partition> /boot/efi vfat noauto 0 2

## Systemd

Create a symlink to /etc/mtab.

    # ln -sf /proc/self/mounts /etc/mtab

## Locale and time

    # ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
    # echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen
    # echo "LANG=fr_FR.UTF-8" >> /etc/locale.conf
    # locale-gen

Run hwclock to generate `/etc/adjtime`:

    # hwclock --systohc
    
## Console font

Console font are located in /usr/share/consolefonts:  

(replace -m 8859-15 with 8859-1 for En)

    # showconsolefont
    # setfont ter-i14n -m 8859-15

And fix it into file /etc/vconsole.conf.

    # vim /etc/vconsole.conf
      FONT=ter-i14n
      FONT_MAP=8859-15
      KEYMAP=fr-latin9

## Hostname

    # echo "myhostname" > /etc/hostname
    # echo "127.0.0.1 myhostname.localdomain myhostname" >> /etc/hosts

if you don't have a domain name, remove `\O` to `/etc/issue`:

    # vim /etc/issue
    This is \n (\s \m \r) \t

## Network

    # emerge -av netctl

Example with ethernet:

    # vim /etc/netctl/eth
    Description="Ethernet Home"
    Interface=enp1s0f2
    Connection=ethernet
    IP=static
    Address=('192.168.1.33/24')
    Gateway=('192.168.1.1')
    DNS=('8.8.8.8')

    # netctl enable eth

Example with wifi:

    # vim /etc/netctl/wifi
    Description="Wifi Home"
    Interface=wlp2s0
    Connection=wireless
    Security=wpa-configsection
    WPAConfigSection=(
        'ssid="openwrt"'
        'psk=<code wifi here>'
    )
    IP=static
    Address=('192.168.1.33/24')
    Gateway=('192.168.1.1')
    DNS=('8.8.8.8')

    # netctl enable wifi

## Tools to install: 

Some apps that can be usefull: 

    # emerge -av net-wireless/wpa_supplicant
    # emerge -av dev-utils/dialog
    # Emerge -av net-misc/dhcpcd
    # emerge -av net-firewall/nftables
    # emerge -av sys-fs/ntfs3g
    # emerge -av sys-fs/dosfstools
    # emerge -av app-admin/sudo
    # emerge -av app-shells/zsh

## User and Group

Define group and create new user, named for example `ninja`:

    # useradd -m -G users,wheel,audio,video -s /bin/zsh ninja
    # chown -R ninja:ninja /home/ninja 

For grsec system, add a new procr group, and add portage and root behind:

    # groupadd -g 666 procr
    # gpasswd -a root procr
    # gpasswd -a portage wheel


Define our passwords:

    # passwd root
    # passwd ninja

## Reboot

    # umount /boot
    # exit
    # systemctl reboot

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/bootloader) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/Xorg) |
|:--------------------------------|--------------------------------:|
