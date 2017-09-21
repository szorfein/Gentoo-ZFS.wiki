##  Fstab, noauto:

For **BIOS** system, change boot partition argument with this:

    # vim /etc/fstab
    UUID=<UUID boot partition> /boot ext4 rw,noatime,nodiratime,noauto,block_validity,delalloc,barrier,user_xattr,acl 0 2

For **UEFI:** 

    # vim /etc/fstab
    UUID=<UUID boot partition> /boot/efi vfat noauto 0 2

## Systemd.

Create a symlink to /etc/mtab.

    # ln -sf /proc/self/mounts /etc/mtab

Limit size for /tmp created by systemd, default uses half of all RAM, put one or two Giga, that's enough.
    
    # vim /etc/fstab
    tmpfs  /tmp  tmpfs  size=2G,nodev,noexec,nosuid,rootcontext=system_u:object_r:tmp_t  0 0

## Configure locale and system:

List of timezone into /usr/share/zoneinfo/

    # echo "Europe/Paris" > /etc/timezone
    # emerge --config sys-libs/timezone-data 
    # ln -s /usr/share/zoneinfo/Region/City /etc/localtime

    # vim /etc/locale.gen : (uncomment what u use)
    fr_FR.UTF-8 UTF-8

    # locale-gen

    # vim /etc/locale.conf
    LANG=fr_FR.UTF-8
    LC_COLLATE=C

    # env-update && source /etc/profile
    # locale
    
Set console font, she are located in /usr/share/consolefonts:  
(replace -m 8859-15 with 8859-1 for En)

    # showconsolefont
    # setfont ter-i14n -m 8859-15

And fix it into file /etc/vconsole.conf.

    # vim /etc/vconsole.conf
    FONT=ter-i14n
    FONT_MAP=8859-15
    KEYMAP=fr-latin9

## Hostname: 

    # echo ninjacreep > /etc/hostname
    # vim /etc/hosts
    127.0.0.1   ninjacreep.localdomain  ninjacreep

if you don't have a real domain name (remove \O):

    # vim /etc/issue
    This is \n (\s \m \r) \t

## Network:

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

## Create group, user:

Define group and create new user:

    # groupadd -g 666 procr
    # useradd -m -G users,wheel,audio,video -s /bin/zsh user
    # chown -R <user>:<user> /home/<user>
    # gpasswd -a root procr
    # gpasswd -a portage wheel

Define user password:

    # passwd root
    # passwd user

## Reboot:

    # umount /boot
    # exit
    # systemctl reboot

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/bootloader) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/) |
|:--------------------------------|--------------------------------:|
