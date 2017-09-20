7.2 - Single Disk UEFI:

    # mkdir -p /mnt/boot/efi
    # mount -t vfat /dev/disk/by-id/*-part2 /mnt/boot/efi

7.3 - Activate normal swap ( unencrypted ):

    # mkswap /dev/zvol/zfsforninja/swap
    # swapon /dev/zvol/zfsforninja/swap

7.3 - Encrypted swap will be activate later after booting.

7.4 - Generate fstab with archlinux tool 'genfstab': 

    # genfstab -U -p /mnt | grep boot > /mnt/etc/fstab

## Step 8 - Clone my repository, configure system and Chroot:
8.1 - Clone my config file for minimal system:

9.6 - Initrd with mkinitramfs-ll:
    
9.6a - Install my repository:

    # emerge -av dev-vcs/git
    # mkdir /usr/local/ninjatools
    # emaint sync -r ninjatools 

9.6b - Emerge mkinitramfs-ll:

    # emerge -av "=mkinitramfs-ll-9999"

9.6c - Install busybox into initramfs:

    # cd /usr/share/mkinitramfs-ll/scripts
    # ./busybox.sh

For encrypted, you will need add gnupg too:
    
    # ./gnupg.sh -d /usr/share/mkinitramfs-ll/usr

9.6d - Configure initramfs: (add on the last line)

Non Encrypted add this 
    
    # vim /etc/mkinitramfs.conf 
    env="${env} root=<pool name> zfs=<UUID>"

If you have an encrypted device:

    # vim /etc/mkinitramfs.conf
    env="${env} root=<pool name> zfs=<UUID> luks=gpg:UUID=<UUID usb>:key.gpg

And ZRAID:

    # vim /etc/mkinitramfs.conf
    env="${env} root=<pool name> zfs=<UUID_1>,<UUID_2>,<UUID_3>,<UUID_4> luks=gpg:UUID=<UUID usb>:key.gpg
    
**Real example** for encrypted device (if you' are trouble)

    # vim /etc/mkinitramfs.conf
    env="${env} root=zfsforninja zfs=3a015a18-5beb-4bd6-ba6a \
    luks=gpg:UUID=bb7e319c-9df9-4c96-96ec-79a1b4d38614:key.gpg"

9.6e - Generate initramfs (both command should work for BIOS and UEFI):

Non Encrypted device can generate initrd like it:

    # mkinitramfs-ll.sh -k 4.7.10-hardened-r2 --hook=zfs --extension=img \
    --compressor=none --keymap=fr-latin9 --font=ter-i14n

And encrypted:

    # mkinitramfs-ll.sh --luks --gpg -k 4.7.10-hardened-r2 --compressor=none \
    --hook=zfs --extension=img --keymap=fr-latin9 --font=ter-i14n

## Step 10 - Fstab:
10.1 - Single Disk and Hybrid BIOS:  
change boot partition argument with this:

    # vim /etc/fstab
    UUID=<UUID boot partition> /boot ext4 defaults,noatime,nodiratime,noauto 0 2

10.1 - Single Disk and Hybrid UEFI:

    # vim /etc/fstab
    UUID=<UUID boot partition> /boot/efi vfat noauto 0 1

10.2 - Add memory for compilation if you are more than 4G. (optional):

    # vim /etc/fstab
    tmpfs /var/tmp/portage tmpfs size=2G,uid=portage,gid=portage,mode=775,noatime 0 0

    # mount /var/tmp/portage
    # echo "PORTAGE_TMPDIR="/var/tmp/notmpfs" > /etc/portage/env/notmpfs.conf
    # mkdir /var/tmp/notmpfs
    # chown portage:portage /var/tmp/notmpfs 
    # chmod 775 /var/tmp/notmpfs 

Some apps need to be compiled into HDD, cause acl or size problem:  

    # echo "sys-apps/systemd notmpfs.conf" >> /etc/portage/package.env
    # echo "dev-db/mongodb notmpfs.conf" >> /etc/portage/package.env
    # echo "sys-devel/gcc notmpfs.conf" >> /etc/portage/package.env

10.3 - Limit size for /tmp created by systemd, default will reserved all RAM / 2:
    
    tmpfs /tmp tmpfs size=2G,nodev,nosuid,noexec 0 0

10.4 - Encrypted - Swap  
Currently encrypted swap fail to start if fstab contain the line with swap,  
the tricks is to create a little script (1 line) in /etc/profile.d/swap.sh who start our swap.

    # vim /etc/profile.d/swap.sh
    swapon -o defaults /dev/mapper/swap_enc
    # chmod +x /etc/profile.d/swap.sh
    # echo "swap_enc /dev/zvol/zfsforninja/swap /dev/urandom swap,cipher=aes-xts-plain64:sha256,size=256" \
    > /etc/crypttab

And swap will be activate when you log with any account.

## Step 11 - Configure locale and system:
11.1 - Needed by systemd:

    # ln -sf /proc/self/mounts /etc/mtab

11.2 - Locale:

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

11.3 - Systemd:

    # vim /etc/systemd/journald.conf
    SystemMaxUse=50M

11.4 - Hostname: 

    # echo ninjacreep > /etc/hostname
    # vim /etc/hosts
    127.0.0.1   ninjacreep.localdomain  ninjacreep

if you don't have a real domain name (remove \O):

    # vim /etc/issue
    This is \n (\s \m \r) \t

11.5 - Network:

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

11.6 - Example of tools with systemd, install only what you need:

    # emerge -av net-wireless/wpa_supplicant
    # emerge -av dev-utils/dialog
    # Emerge -av net-misc/dhcpcd
    # emerge -av net-firewall/nftables
    # emerge -av sys-fs/ntfs3g
    # emerge -av sys-fs/dosfstools
    # emerge -av app-admin/sudo

11.7 - This section is purely optionnal ! just a lot of tips, next is if in a hurry [Step 12](https://github.com/szorfein/Gentoo-ZFS/wiki/gentoo-zfs#step-12---grub).

**Multimedia flag**

If you use Xorg, add some global into USE flag from make.conf:
    
    # vim /etc/portage/make.conf
    USE="X systemd udev infinality"

**Preserved lib** 

If emerge complain about preserved lib like bellow, Emerge gentoolkit

    !!! existing preserved libs:
    >>> package: dev-lang/python-3.4.5
     *  - /usr/lib64/libpython3.4.so.1.0
     *     used by /usr/lib64/python3.4/site/..............
    
install revdep-rebuild and rebuild library:

    # emerge -av gentoolkit
    # revdep-rebuild --library /usr/lib64/libpython3.4.so.1.0

**Non-Root X:** 

Add video card into /etc/portage/package.accept_keyword/system.

    # vim /etc/portage/package.accept_keywords/system
    x11-drivers/xf86-video-nouveau
    x11-drivers/xf86-video-intel

    # emerge -uDNav xorg-server

**Sudo**:

    # emerge -av sudo
    # vim /etc/sudoers
    User_Alias ADMINS = <user>
    Defaults env_keep += "http_proxy https_proxy ftp_proxy rsync_proxy \  
    SSH_KEY_PATH SSH_AGENT_PID SSH_AUTH_SOCK"
    ADMINS ALL=(ALL) ALL

**Emerge and verification with gpg**

    # emerge --ask app-crypt/gentoo-keys

    # vim /etc/portage/make.conf (uncomment line)
    FEATURES="webrsync-gpg"
    PORTAGE_GPG_DIR="/var/lib/gentoo/gkeys/keyrings/gentoo/release"

    # emerge --ask app-crypt/gnupg
    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --with-fingerprint --list-keys
    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --edit-key 0xDB6B8C1F96D8BF6D trust
    gpg > 4
    gpg > quit

**Add 1 nice repository if you {need,want} security tools or remove it**

ADD:

    # mkdir /usr/local/pentoo 
    # emaint sync -r pentoo
    # ln -s /usr/local/pentoo/profiles/pentoo/base/package.accept_keywords/net-analyzer \
    /etc/portage/package.accept_keywords/

REMOVE:

    # rm /etc/portage/repos.conf/pentoo.conf

## Step 12 - Grub:
12.1 - Emerge grub:

    # emerge -av grub

12.2 - Control parameter for grub and /etc/mkinitramfs.conf:

All install must have it for systemd:

    # vim /etc/default/grub
    GRUB_CMDLINE_LINUX="init=/usr/lib/systemd/systemd 

12.3 - Single Disk and Hybrid BIOS: (enter full disk or external device, **No partition**)

    # grub-install --target=i386-pc /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A
    # grub-mkconfig -o /boot/grub/grub.cfg

12.3 - Single disk and Hybrid UEFI (normally alrealy mount into /boot/efi):

    # grub-install --target=x86_64-efi --efi-directory=/boot/efi \
    --bootloader-id=gentoo
    # grub2-mkconfig -o /boot/grub/grub.cfg

12.4 - All command must ended by:

    Installation finished. No error reported.

Else boot will fail.

If error concern UEFI, create entry manually with efibootmgr:

    # mkdir -p /boot/efi/EFI/GENTOO
    # cp /boot/vmlinuz-* /boot/efi/EFI/GENTOO/BOOTX64.EFI

    # efibootmgr -c -d /dev/sda -p 1 -L "Gentoo" -l "\EFI\GENTOO\BOOTX64.EFI" \
    initrd='\initramfs-genkernel-amd64-3.16.5-gentoo'

If grub cry about <code>grub-probe with "error: unknown filesystem"</code>.  
Version of ZFS and SPL is not the same than from archiso.

## Step 13 - Create group, user:
13.1 - Define group and create new user:

    # groupadd -g 666 procr
    # useradd -m -G users,wheel,audio,video -s /bin/zsh user
    # chown -R <user>:<user> /home/<user>
    # gpasswd -a root procr
    # gpasswd -a portage wheel

13.2 - Define user password:

    # passwd root
    # passwd user

## Step 14 - Reboot:

    # umount /boot
    # swapoff -v /dev/mapper/zvol/swap
    # exit
    # systemctl reboot

## After reboot:
Now than we can use systemd, we will add some services:

    # systemctl enable zfs.target

For stop, systemd make a lott of time
    
    # vim /etc/systemd/system.conf
    TimeoutStopUSec=30s
    # systemctl daemon-reload


### References use for this wiki:
https://wiki.gentoo.org/wiki/Handbook:AMD64/Full/Installation  
https://wiki.gentoo.org/wiki/Sakaki's_EFI_Install_Guide/Preparing_the_LUKS-LVM_Filesystem_and_Boot_USB_Key  
https://github.com/zfsonlinux/zfs/wiki/faq  
https://github.com/zfsonlinux/zfs/wiki/Ubuntu-16.04-Root-on-ZFS  
https://archlinux.org/  
https://gitlab.com/cryptsetup/cryptsetup/wikis/FrequentlyAskedQuestions  
https://blogofterje.wordpress.com/2012/01/14/optimizing-fs-on-sd-card/  
and many many more...
