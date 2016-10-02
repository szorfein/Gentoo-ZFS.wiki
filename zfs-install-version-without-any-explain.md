REFERENCE use for this wiki:  
https://wiki.gentoo.org/wiki/Non_root_Xorg
https://wiki.gentoo.org/wiki/Handbook:AMD64/Full/Installation
https://github.com/zfsonlinux/zfs/wiki/Ubuntu-16.04-Root-on-ZFS


######################################################
#0 - Change default keyboard 
***

    # loadkeys fr-latin9

######################################################
#1 - Clear old data
***

    # zpool destroy <name pool>
    # sgdisk -Z /dev/sdX
    # dd if=/dev/zero of=/dev/sda bs=1M

######################################################
#2 - Partition HDD
***

Old BIOS:

    # gdisk /dev/disk/by-id/
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [+256M], code [enter]
    n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
    w

UEFI Legacy Mode:

    # gdisk /dev/disk/by-id/
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [enter], code [BF00]
    w

UEFI PUR:

    # gidsk /dev/disk/by-id/
    n # partition 1 [enter], from beginning [enter], [+126M], code [EF00]
    n # partition 2 [enter], from beginning [enter], [enter], code [BF00]
    w

SSD:

    # gdisk /dev/disk/by-id/
    n # partition 1 [enter], from beginning [enter], [+3G], code [BF07]
    n # partition 2 [enter], from beginning [enter], [enter], code [BF08]
    w

#####################################################
#3 - Format HDD
***

BIOS:

    # mkfs.ext2 -m 1 /dev/sda2

UEFI:

    # mkfs.vfat -F32 /dev/sda1

ZPOOL:
    
    # zpool create \
    -o ashift=12 \
    -O atime=off -O compression=lz4 
    -O normalization=formD \
    -O mountpoint=/ -O canmount=off \
    -O xattr=sa -O acltype=posixacl \
    -R /mnt <pool name> /dev/disk/by-id/ata-disk-part2

SSD:

    # zpool add <pool name> \
    log /dev/disk/by-id/<ssd>-part1 \
    cache /dev/disk/by-id/<ssd>-part2
  
######################################################
#4 - Dataset
***

    # zfs create -o mountpoint=none -o canmount=off <pool name>/ROOT
    # zfs create -o mountpoint=/ <pool name>/ROOT/gentoo

    # zfs create -o setuid=off <pool name>/home

    # zfs create -o canmount=off -o setuid=off -o exec=on <pool name>/usr
    # zfs create -o canmount=off -o setuid=off -o exec=off <pool name>/var

    # zfs create -o setuid=off <pool name>/opt

    # zfs create -o mountpoint=/root <pool name>/home/root
    # zfs create <pool name>/home/<you're user>

    # zfs create <pool name>/usr/src # if u compile kernel

    # zfs create <pool name>/var/log
    # zfs create -o com.sun:auto-snapshot=false <pool name>/var/cache
    # zfs create -o com.sun:auto-snapshot=false -o compression=off -o exec=on <pool name>/var/tmp
    # zfs create -o mountpoint=/var/lib/znc <pool name>/var/znc


Database -> REF: http://www.solarisinternals.com/wiki/index.php/ZFS_for_Databases:

    # zfs create -o recordsize=8K -o mountpoint=/var/lib/postgresql <pool name>/var/postgres  
    # zfs create -o recordsize=16K -o mountpoint=/var/lib/mysql <pool name>/var/mysql

    # zfs create <pool name>/opt/musics
    # zfs set devices=off <pool name>

#######################################################
#5 - Populate system with stage3. 
***

    # cd /mnt
    # w3m https://linux.rz.ruhr-uni-bochum.de/download/gentoo-mirror/
    
go to :  
    
    releases/amd64/autobuilds/current-stage3-amd64-hardened+nomultilib/stage3-amd64-hardened+nomultilib-20160707.tar.bz2

    # tar xvjpf stage3-*.tar.bz2 --xattrs

######################################################
#6 - Export, import pool.
***

    # zpool export <pool name>
    # zpool import -d /dev/disk/by-id -R /mnt <pool name>

Some dataset can fail to mount because directory are not empty, be carefull.
All directory must be mount !


#######################################################
#7 - Mount filesystem before chroot
***

BIOS and LEGACY:

    # mount /dev/sda2 /mnt/boot

UEFI:

    # mkdir -p /mnt/boot/efi
    # mount -t vfat /dev/sda2 /mnt/boot/efi

In all case:

    # mount -t proc proc /mnt/proc
    # mount --rbind /sys /mnt/sys
    # mount --rbind /dev /mnt/dev
    # mount --make-rslave /mnt/sys
    # mount --make-rslave /mnt/dev

#######################################################
#8 - Configure and Chroot
***

    # cp -L /etc/resolv.conf /mnt/etc/

    # vim /mnt/etc/portage/make.conf
    MAKEOPTS="-j3" # SET -j1 if u have only 2G RAM, yeah compilation will be slow.
    USE="-* systemd udev acl xattr \   
    pax_kernel xtpax hardened unicode \  
    nls ncurses ssl gpg lz4"  
    PAX_MARKINGS="XT"
    PYTHON_TARGETS="python2_7 python3_4"
    PYTHON_SINGLE_TARGET="python2_7"
    LINGUAS="fr fr_FR or en en_US or ..."
    VIDEO_CARS="intel i965 or nouveau or radeon"
    DONT_MOUNT_BOOT=1
    INPUT_DEVICES="evdev"
    GRUB_PLATFORMS="efi-64 (UEFI) or i386-pc (BIOS)"

Find you're [CFLAGS](https://wiki.gentoo.org/wiki/Safe_CFLAGS). 

Add repository:

    # mkdir /mnt/etc/portage/repos.conf
    # mkdir /mnt/etc/portage/package.accept_keywords/
    # mkdir /mnt/usr/local/portage
    # mkdir /mnt/usr/local/pentoo // if need pentest tools

    # vim /mnt/etc/portage/repos.conf/gentoo.conf
    [DEFAULT]
    main-repo = gentoo

    [gentoo]
    location = /usr/portage
    #sync-type = webrsync
    sync-type = rsync
    sync-uri = rsync
    sync-uri = rsync://rsync.gentoo.org/gentoo-portage
    auto-sync = yes
    force = eclass-overrides

    # vim /mnt/etc/portage/repos.conf/ninjatools.conf
    [Ninja-Tools]
    location = /usr/local/portage
    sync-type = git
    sync-uri = https://github.com/szorfein/ninjatools.git
    auto-sync = no

    # vim /mnt/etc/portage/repos.conf/pentoo.conf  
    [pentoo]
    location = /usr/local/pentoo
    sync-type = git
    sync-uri = https://github.com/pentoo-overlay.git
    auto-sync = no

Chroot:  

    # chroot /mnt /bin/bash
    # source /etc/profile

    # emerge-webrsync
    # emaint sync -r Ninja-Tools
    # emaint sync -r pentoo
    # ln -s /usr/share/pentoo/profiles/pentoo/base/package.accept_keywords/net-analyzer /etc/portage/package.accept_keywords/

    # eselect profile list
    # eselect profile set <number> # hardened/linux/amd64/no-multilib

    # echo "sys-libs/gdbm berkdb" > /etc/portage/package.use/gdbm
    # echo "net-misc/openssh -X hpn sctp" > /etc/portage/package.use/openssh
    # echo "dev-libs/openssl tls-heartbeat rfc3779" > /etc/portage/package.use/openssl
    # echo "sys-kernel/hardened-sources symlink" > /etc/portage/package.use/hardened-sources

    # echo "=net-misc/openssh-7.2_p2" > /etc/portage/package.mask/openssh

    # cp /usr/share/zoneinfo/Europe/Paris /etc/localtime
    # echo "Europe/Paris" > /etc/timezone
    # emerge --config sys-libs/timezone-data 
    # ln -sf /proc/self/mounts /etc/mtab
    
    # vim /etc/locale.gen
    fr_FR.UTF-8 UTF-8
    fr_FR@euro ISO-8859-15

    # locale-gen

    # vim /etc/vconsole.conf
    FONT=lat9u-16
    FONT_MAP=8859-15
    KEYMAP=fr-latin9

    # vim /etc/locale.conf
    LANG="fr_FR.utf8" # or en_US.uft8, en_GB.utf8, etc...

    # env-update && source /etc/profile
    # emerge --ask --update --deep --newuse @world

Systemd

    # echo "<sys-apps/openrc-0.13.0" > /etc/portage/package.mask/openrc
    # emerge --deselect sys-fs/udev
    # vim /etc/systemd/journald.conf
    SystemMaxUse=50M

Repository
    
enable emerge-webrsync verification with gpg

    # emerge --ask app-crypt/gentoo-keys
    # vim /etc/portage/make.conf
    FEATURES="webrsync-gpg"
    PORTAGE_GPG_DIR="/var/lib/gentoo/gkeys/keyrings/gentoo/release"

    # emerge --ask app-crypt/gnupg
    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --with-fingerprint --list-keys

    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --edit-key 0xDB6B8C1F96D8BF6D trust
    gpg > 4
    gpg > quit

Non-Root X

    # vim /etc/portage/package.keywords
    x11-base/xorg-server
    x11-base/xorg-drivers
    x11-drivers/xf86-input-keyboard
    x11-drivers/xf86-input-mouse
    x11-drivers/xf86-input-evdev
    # Select from the following based on your video hardware, both may be needed for multi-GPU systems.
    x11-drivers/xf86-video-nouveau
    x11-drivers/xf86-video-intel

    # echo "x11-base/xorg-server -suid" > /etc/portage/package.use/xorg-server
    # emerge -uDNav xorg-server
    # vim /etc/udev/rules.d/99-dev-input-group.rules
    SUBSYSTEM=="input", ACTION=="add", GROUP="input"

Hostname:

    # echo "hostname" > /etc/hostname
    # echo 'hostname="hostname"' > /etc/conf.d/hostname

if no domain name:

    # vim /etc/issus
    This is \n (\s \m \r) \t

Network:

    # emerge -av netctl
    # vim /etc/netctl/eth
    Description="Eth"
    Interface=enp1s0f2
    Connection=ethernet
    IP=static
    Address=('192.168.1.33/24')
    Gateway=('192.168.1.1')
    DNS=('8.8.8.8')

    # netctl enable eth

Sudo:

    # emerge -av sudo
    # vim /etc/sudoers
    User_Alias ADMINS = user
    Defaults env_keep += "http_proxy https_proxy ftp_proxy rsync_proxy \  
    SSH_KEY_PATH SSH_AGENT_PID SSH_AUTH_SOCK"
    ADMINS ALL=(ALL) ALL

FSTAB
    
For BIOS:

    # cat /etc/fstab
    UUID="" /boot ext2 default 0 2

FOR UEFI:

    # blkid | grep vfat >> /etc/fstab
    # vim /etc/fstab
    UUID="" /boot/efi vfat noauto 0 1

In Both case, fstab have only one line if u follow this guide

If you have a lot of memory (like more than 4G), use one part for compilation:

    # vim /etc/fstab
    tmpfs /var/tmp/portage tmpfs size=2G,uid=portage,gid=portage,mode=775,noatime 0 0

    # mount /var/tmp/portage
    # echo "PORTAGE_TMPDIR="/var/tmp/notmpfs" > /etc/portage/env/notmpfs.conf
    # mkdir /var/tmp/notmpfs
    # chown portage:portage /var/tmp/notmpfs 
    # chmod 775 /var/tmp/notmpfs 

    Need for compile systemd:  
    # echo "sys-apps/systemd notmpfs.conf" >> /etc/portage/package.env


#######################################################
#9 - THE KERNEL (ZFS, GRSEC, ...shizo style) 
***

    # echo "sys-kernel/hardened-sources symlink" > \
    /etc/portage/package.use/hardened-sources
    # emerge -av "=sys-kernel/hardened-sources-4.6
    # cd /usr/src/linux

    # vim .config

    // SATA disk support
    // REF: https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide
    CONFIG_SCSI=y
    CONFIG_BLK_DEV_SD=y
    #CONFIG_BLK_DEV_SR=y // only if u want to use CD/DVD drive
    CONFIG_ATA=y

    // OLD IDE support
    // REF: https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide
    CONFIG_IDE=y
    CONFIG_IDE_GD=y
    CONFIG_IDE_GD_ATA=y
    #CONFIG_IDE_GD_ATAPI=y // only for floppy drive
    #CONFIG_BLK_DEV_IDECD=y // only for CD/DVD drive
    CONFIG_IDE_GENERIC=y

    // CRYPT LUKS
    // REF: https://wiki.gentoo.org/wiki/Dm-crypt
    CONFIG_MODULES=y
    CONFIG_MD=y
    CONFIG_BLK_DEV_DM=y
    CONFIG_DM_CRYPT=y
    CONFIG_CRYPTO=y
    CONFIG_CRYPTO=XTS=y
    CONFIG_CRYPTO_SHA256=y
    CONFIG_CRYPTO_AES=y
    CONFIG_CRYPTO_AES_X86_64=y
    CONFIG_CRYPTO_USER_API_SKCIPHER=y
    CONFIG_BLK_DEV_INITRD=y

    // ZFS
    // REF: https://github.com/zfsonlinux/zfs-buildbot/blob/master/scripts/bb-build-linux.sh
    // REF: https://github.com/zfsonlinux/zfs/issues/1757
    CONFIG_CRYPTO_DEFLATE=y
    CONFIG_ZLIB_DEFLATE=y
    CONFIG_KALLSYMS=y
    CONFIG_CRYPTO_LZ4=y
    CONFIG_CRYPTO_LZ4HC=y
    CONFIG_RD_LZ4=y
    CONFIG_LZ4_DECOMPRESS=y
    CONFIG_LZ4_COMPRESS=y

    // for mount vfat
    CONFIG_FAT_DEFAULT_IOCHARSET="iso8859-1"
    CONFIG_NLS_ISO8859_1=y
    CONFIG_FAT_DEFAULT_CODEPAGE=437
    CONFIG_VFAT_FS=y
    CONFIG_FAT_FS=y

    // NTFS - you will need to install sys-fs/ntfs3g too
    CONFIG_FUSE_FS=y

    // FAT - install sys-fs/dosfstools
    CONFIG_VFAT_FS=y
    CONFIG_FAT_DEFAULT_CODEPAGE=437
    CONFIG_FAT_DEFAULT_IOCHARSET="iso8859-1"

    // TMPFS
    CONFIG_TMPFS=y

    // SYSTEMD
    // REF: https://cgit.freedesktop.org/systemd/systemd/tree/README
    CONFIG_DEVTMPFS=y
    CONFIG_CGROUPS=y 
    CONFIG_INOTIFY_USER=y
    CONFIG_SIGNALFD=y
    CONFIG_TIMERFD=y
    CONFIG_EPOLL=y
    CONFIG_NET=y
    CONFIG_SYSFS=y
    CONFIG_PROC_FS=y
    CONFIG_FHANDLE=y
    # CONFIG_SYSFS_DEPRECATED=n
    CONFIG_UEVENT_HELPER_PATH=""
    # CONFIG_FW_LOADER_USER_HELPER=n
    CONFIG_DMIID=y
    CONFIG_BLK_DEV_BSG=y
    CONFIG_NET_NS=y
    CONFIG_DEVPTS_MULTIPLE_INSTANCES=y
    CONFIG_IPV6=y
    CONFIG_AUTOFS4_FS=y
    CONFIG_FS_POSIX_ACL=y
    CONFIG_TMPFS_POSIX_ACL=y
    CONFIG_TMPFS_XATTR=y
    CONFIG_EXT4_FS_POSIX_ACL=y
    CONFIG_SECCOMP=y
    CONFIG_CGROUP_SCHED=y
    CONFIG_FAIR_GROUP_SCHED=y
    CONFIG_CFS_BANDWIDTH=y
    CONFIG_SCHEDSTATS=y
    CONFIG_SCHED_DEBUG=y
    # CONFIG_RT_GROUP_SCHED=n
    # CONFIG_AUDIT=n

    // UEFI - DON'T NEED FOR BIOS SYSTEM
    // REF: https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/plain/Documentation/x86/x86_64/uefi.txt
    CONFIG_RELOCATABLE=y
    CONFIG_EFI=y
    CONFIG_EFI_STUB=y
    CONFIG_FB_EFI=y
    CONFIG_FRAMEBUFFER_CONSOLE=y
    CONFIG_EFI_VARS=y

    CONFIG_EFI_ESRT=y
    CONFIG_EFI_RUNTIME_MAP=y
    CONFIG_EFI_RUNTIME_WRAPPERS=y
    CONFIG_EFIVAR_FS=y

    // GPT
    CONFIG_EFI_PARTITION=y
    CONFIG_CRYPTO_CRC32C=y
    CONFIG_CRC32=y

    // for mount ISO or other image
    CONFIG_BLK_DEV_LOOP=y
    CONFIG_BLK_DEV_LOOP_MIN_COUNT=8

    // WIFI
    // REF: https://w1.fi/gitweb/gitweb.cgi?p=hostap.git;a=blob_plain;f=wpa_supplicant/README
    WIRELESS=y
    CONFIG_NET=y
    #CONFIG_CFG80211_DEFAULT_PS=n 
    CONFIG_WIRELESS=y
    CONFIG_CFG80211=y
    CONFIG_MAC80211=y
    CONFIG_MAC80211_RC_MINSTREL=y
    CONFIG_MAC80211_RC_MINSTREL_HT=y
    CONFIG_MAC80211_LEDS=y
    CONFIG_CFG80211_WEXT=y
    CONFIG_WLAN=y
    <Select the driver for your Wifi network device as Module>
    CONFIG_CRYPTO_AES=y
    CONFIG_CRYPTO_AES_X86_64=y
    CONFIG_CRYPTO_AES_NI_INTEL=y

    // NFTABLES
    // REF: https://wiki.nftables.org/wiki-nftables/index.php/Building_and_installing_nftables_from_sources  
    CONFIG_NFT_EXTHDR=m
    CONFIG_NFT_META=m
    CONFIG_NFT_CT=m
    CONFIG_NFT_RBTREE=m
    CONFIG_NFT_HASH=m
    CONFIG_NFT_COUNTER=m
    CONFIG_NFT_LOG=m
    CONFIG_NFT_LIMIT=m
    CONFIG_NFT_MASQ=m
    CONFIG_NFT_REDIR=m
    CONFIG_NFT_NAT=m
    CONFIG_NFT_QUEUE=m
    CONFIG_NFT_REJECT=m
    CONFIG_NFT_REJECT_INET=m
    CONFIG_NFT_COMPAT=m
    CONFIG_NFT_CHAIN_ROUTE_IPV4=m
    CONFIG_NFT_REJECT_IPV4=m
    CONFIG_NFT_CHAIN_NAT_IPV4=m
    CONFIG_NFT_MASQ_IPV4=m
    # CONFIG_NFT_REDIR_IPV4 is not set
    CONFIG_NFT_CHAIN_ROUTE_IPV6=m
    CONFIG_NFT_REJECT_IPV6=m
    CONFIG_NFT_CHAIN_NAT_IPV6=m
    CONFIG_NFT_MASQ_IPV6=m
    # CONFIG_NFT_REDIR_IPV6 is not set
    CONFIG_NFT_BRIDGE_META=m
    CONFIG_NFT_BRIDGE_REJECT=m

    // Grsecurity
    CONFIG_PAX_KERNEXEC_PLUGIN=y
    CONFIG_PAX_PER_CPU_PGD=y
    CONFIG_TASK_SIZE_MAX_SHIFT=42
    CONFIG_PAX_USERCOPY_SLABS=y
    CONFIG_GRKERNSEC=y
    CONFIG_GRKERNSEC_CONFIG_CUSTOM=y
    CONFIG_GRKERNSEC_PROC_GID=666
    CONFIG_GRKERNSEC_TPE_TRUSTED_GID=10
    CONFIG_GRKERNSEC_SYMLINKOWN_GID=1006

    // Pax
    CONFIG_PAX=y
    CONFIG_PAX_XATTR_PAX_FLAGS=y
    CONFIG_PAX_HAVE_ACL_FLAGS=y
    CONFIG_PAX_NOEXEC=y
    CONFIG_PAX_PAGEEXEC=y
    CONFIG_PAX_EMUTRAMP=y
    CONFIG_PAX_MPROTECT=y
    CONFIG_PAX_MPROTECT_COMPAT=y
    CONFIG_PAX_KERNEXEC=y
    CONFIG_PAX_KERNEXEC_PLUGIN_METHOD_BTS=y
    CONFIG_PAX_KERNEXEC_PLUGIN_METHOD="bts"
    CONFIG_PAX_ASLR=y
    CONFIG_PAX_RANDKSTACK=y
    CONFIG_PAX_RANDUSTACK=y
    CONFIG_PAX_RANDMMAP=y
    CONFIG_PAX_REFCOUNT=y
    CONFIG_PAX_CONSTIFY_PLUGIN=y
    CONFIG_PAX_USERCOPY=y

    CONFIG_GRKERNSEC_PERF_HARDEN=y
    CONFIG_GRKERNSEC_PROC_MEMMAP=y
    CONFIG_GRKERNSEC_HIDESYM=y

    CONFIG_GRKERNSEC_PROC=y
    CONFIG_GRKERNSEC_PROC_USERGROUP=y
    CONFIG_GRKERNSEC_LINK=y
    CONFIG_GRKERNSEC_SYMLINKOWN=y
    CONFIG_GRKERNSEC_DEVICE_SIDECHANNEL=y
    CONFIG_GRKERNSEC_CHROOT=y
    CONFIG_GRKERNSEC_CHROOT_MOUNT=y
    CONFIG_GRKERNSEC_CHROOT_DOUBLE=y
    CONFIG_GRKERNSEC_CHROOT_PIVOT=y
    CONFIG_GRKERNSEC_CHROOT_CHDIR=y
    CONFIG_GRKERNSEC_CHROOT_CHMOD=y
    CONFIG_GRKERNSEC_CHROOT_FCHDIR=y
    CONFIG_GRKERNSEC_CHROOT_MKNOD=y
    CONFIG_GRKERNSEC_CHROOT_SHMAT=y
    CONFIG_GRKERNSEC_CHROOT_UNIX=y
    CONFIG_GRKERNSEC_CHROOT_FINDTASK=y
    CONFIG_GRKERNSEC_CHROOT_NICE=y
    CONFIG_GRKERNSEC_CHROOT_SYSCTL=y
    CONFIG_GRKERNSEC_CHROOT_RENAME=y
    CONFIG_GRKERNSEC_CHROOT_CAPS=y
    CONFIG_GRKERNSEC_CHROOT_INITRD=y

    CONFIG_GRKERNSEC_RESLOG=y
    CONFIG_GRKERNSEC_CHROOT_EXECLOG=y
    CONFIG_GRKERNSEC_AUDIT_CHDIR=y
    CONFIG_GRKERNSEC_AUDIT_MOUNT=y
    CONFIG_GRKERNSEC_SIGNAL=y
    CONFIG_GRKERNSEC_FORKFAIL=y
    CONFIG_GRKERNSEC_TIME=y
    CONFIG_GRKERNSEC_PROC_IPADDR=y
    CONFIG_GRKERNSEC_RWXMAP_LOG=y

    CONFIG_GRKERNSEC_DMESG=y
    CONFIG_GRKERNSEC_TPE=y
    CONFIG_GRKERNSEC_TPE_INVERT=y
    CONFIG_GRKERNSEC_TPE_GID=10

    CONFIG_GRKERNSEC_FLOODTIME=10
    CONFIG_GRKERNSEC_FLOODBURST=6
    CONFIG_KEYS=y

    CONFIG_SECURITY=y
    CONFIG_SECURITYFS=y
    CONFIG_SECURITY_NETWORK=y
    CONFIG_INTEGRITY=y
    CONFIG_DEFAULT_SECURITY_DAC=y
    CONFIG_DEFAULT_SECURITY=""
    CONFIG_CRYPTO=y

Complete with all other specific hardware, find them with # lsmod

    # make
    
    # env EXTRA_ECONF='--enable-linux-builtin' \
    ebuild /usr/portage/sys-kernel/spl/spl-0.6.5.7.ebuild clean configure
    # (cd /var/tmp/portage/sys-kernel/spl-0.6.5.7/work/spl-0.6.5.7 && \
    ./copy-builtin /usr/src/linux)
    # env EXTRA_ECONF='--with-spl=/usr/src/linux \
    --enable-linux-builtin --with-spl-obj=/usr/src/linux' \
    ebuild /usr/portage/sys-fs/zfs-kmod/zfs-kmod-0.6.5.7.ebuild clean configure
    # (cd /var/tmp/portage/sys-fs/zfs-kmod-0.6.5.7/work/zfs-kmod-0.6.5.7/ && \
    ./copy-builtin /usr/src/linux)

After this, you just need to edit the kernel config to enable  
CONFIG_SPL, CONFIG_ZFS and emerge the zfs binaries.

    # vim .config
    CONFIG_SPL=y
    CONFIG_ZFS=y

    # mkdir -p /etc/portage/profile
    # echo 'sys-fs/zfs -kernel-builtin' >> /etc/portage/profile/package.use.mask
    # echo 'sys-fs/zfs kernel-builtin' >> /etc/portage/package.use/zfs.conf
    # emerge --oneshot --verbose sys-fs/zfs

// Before remake your kernel, enable first some options in .config
    
    # vim .config
    # make && make modules_install && make install


#######################################################
#10 - INSTALL DRACUT AND GRUB
***

    # echo "sys-boot/grub -libzfs" >> /etc/portage/profile/package.use.mask
    # echo "sys-boot/grub libzfs" > /etc/portage/package.use/grub
    # emerge -av grub dracut

    # vim /etc/default/grub
    GRUB_CMDLINE_LINUX="init=/usr/lib/systemd/systemd"

    # vim /etc/dracut.conf
    hostonly="yes"
    dracutmodules+="bash kernel-modules rootfs-block udev-rules base fs-lib shutdown"
    add_dracutmodules+="ustmount zfs"
    filesystems+="zfs"

    # dracut --kernel-image /boot/vmlinuz-4.6.1-hardened --kver 4.6.1-hardened

For BIOS and LEGACY:

    # grub-install --target=i386-pc /dev/sda
    # grub-mkconfig -o /boot/grub/grub.cfg

For UEFI

    # grub-install --target=x86_64-efi --efi-directory=/boot/efi \
    --bootloader-id=gentoo
    # grub2-mkconfig -o /boot/grub/grub.cfg

If problem with UEFI, try create entry manually

    # mkdir -p /boot/efi/boot
    # cp /boot/vmlinuz-* /boot/efi/boot/bootx64.efi

    # efibootmgr -c -d /dev/sda -p 1 -L "Gentoo" -l "\efi\boot\bootx64.efi" \
    initrd='\initramfs-genkernel-amd64-3.16.5-gentoo'


#######################################################
#11 - CREATE GROUP, USER
***

    # groupadd -g 666 procr
    # groupadd input
    # useradd -m -G users,wheel,audio,video -s /bin/zsh user
    # gpasswd -a root procr
    # gpasswd -a portage wheel

    # passwd root
    # passwd user

#######################################################
#12 - EXIT CHROOT, UMOUNT, REBOOT AND CYA :)
