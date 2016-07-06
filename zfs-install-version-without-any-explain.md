######################################################
#1 - CLEAR DATA
***

    # zpool destroy <name pool>
    # sgdisk -Z /dev/sdX
    # dd if=/dev/zero of=/dev/sda bs=1M

######################################################
#2 - PARTITION HDD
***

Old BIOS:

    # sgdisk /dev/disk/by-id/
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [+256M], code [enter]
    n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
    w

UEFI Legacy Mode:

    # sgdisk /dev/disk/by-id/
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [enter], code [BF00]
    w

UEFI PUR:

    # sgidsk /dev/disk/by-id/
    n # partition 1 [enter], from beginning [enter], [+126M], code [EF00]
    n # partition 2 [enter], from beginning [enter], [enter], code [BF00]
    w

SSD:

    # sgdisk /dev/disk/by-id/
    n # partition 1 [enter], from beginning [enter], [+3G], code [BF07]
    n # partition 2 [enter], from beginning [enter], [enter], code [BF08]
    w

#####################################################
#3 - FORMAT HDD
***

BIOS:

    # mkfs.ext2 -m 1 /dev/sda2

UEFI:

    # mkfs.vfat -F32 /dev/sda1

ZPOOL:
    
    # zpool create \
    -o ashift=12 -o atime=off -O compression=lz4 
    -O normalization=formD \
    -O mountpoint=/ -O canmount=off \
    -O xattr=sa -O acltype=posixacl \
    -R /mnt <pool name> /dev/disk/by-id/ata-disk-part2

SSD:

    # zpool add <pool name> \
    log /dev/disk/by-id/<ssd>-part1 \
    cache /dev/disk/by-id/<ssd>-part2
  
######################################################
#4 - DATASET
***

    # zfs create -o mountpoint=none -o canmount=off <pool name>/ROOT
    # zfs create -o mountpoint=/ <pool name>/ROOT/<linux system>

    # zfs create -o setuid=off <pool name>/home
    # zfs create -o canmount=off -o setuid=off -o exec=on <pool name>/usr
    # zfs create -o canmount=off -o setuid=off -o exec=off <pool name>/var
    # zfs create -o setuid=off <pool name>/opt

    # zfs create -o mountpoint=/root <pool name>/home/root
    # zfs create <pool name>/home/<you're user>

    # zfs create <pool name>/usr/src # if u compile kernel

    # zfs create <pool name>/var/log
    # zfs create -o com.sun:auto-snapshot=false <pool name>/var/cache
    # zfs create -o mountpoint=/var/lib/znc <pool name>/var/znc
    # zfs create -o mountpoint=/var/lib/postgresql <pool name>/var/postgres
    # zfs create <pool name>/opt/musics
    # zfs set devices=off <pool name>

######################################################
#5 - EXPORT - IMPORT
***

    # zpool export <pool name>
    # zpool import -d /dev/disk/by-id -R /mnt <pool name>

BIOS:

    # mkdir -p /mnt/boot
    # mount /dev/sda2 /mnt/boot

UEFI:

    # mkdir -p /mnt/boot/efi
    # mount -t vfat /dev/sda2 /mnt/boot/efi

#######################################################
#6 - Populate system
***

    # cd /mnt
    # wget -cv https://linux.rz.ruhr-uni-bochum.de/download/gentoo-mirror/releases/amd64/autobuilds/current-stage3-amd64-hardened+nomultilib/stage3-amd64-hardened+nomultilib-2016XXXX.tar.bz2
    # tar xvjpf stage3-*.tar.bz2 --xattrs

#######################################################
#7 - Mount dataset
***

    # mount -t proc proc /mnt/proc
    # mount --rbind /sys /mnt/sys
    # mount --rbind /dev /mnt/dev
    # mount --make-rslave /mnt/sys
    # mount --make-rslave /mnt/dev

#######################################################
#8 - Chroot and configure
***

    # chroot /mnt /bin/bash

    # ln -s /usr/share/zoneinfo/Europe/Paris /etc/localtime
    
    # vim /etc/locale.gen
    fr_FR.UTF-8 UTF-8
    fr_FR@euro ISO-8859-15

    # locale-gen

    # vim /etc/vconsole.conf
    FONT=lat9u-16
    FONT_MAP=8859-15
    KEYMAP=fr-latin9

    # vim /etc/locale.conf
    LANG=fr_FR.utf8

    # vim /etc/portage/make.conf
    MAKEOPTS="-j3" # SET -j1 if u have only 2G RAM, yeah compilation will be slow.
    USE="-* systemd udev acl xattr pax_kernel xtpax hardened"
    PAX_MARKINGS="XT"
    LINGUAS=""
    VIDEO_CARS=""
    DONT_MOUNT_BOOT=1
    GRUB_PLATFORMS="efi-64 (UEFI) or i386-pc (BIOS)"

Disable openrc, conflict with systemd

    # echo "<sys-apps/openrc-0.13.0" > /etc/portage/package.mask/openrc

#######################################################
#9 - THE KERNEL (ZFS, GRSEC, ...shizo style) 
***

For systemd, look [here](https://cgit.freedesktop.org/systemd/systemd/tree/README)

    # echo "sys-kernel/hardened-sources symlink" > \
    /etc/portage/package.use/hardened-sources
    # emerge -av "=sys-kernel/hardened-sources-4.6 ?? not exist on gentoo
    # cd /usr/src/linux

    # vim .config

    // SCSI device support
    CONFIG_SCSI_MOD=y
    CONFIG_SCSI=y
    CONFIG_SCSI_DMA=y
    CONFIG_SCSI_PROC_FS=y

    CONFIG_BLK_DEV_SD=y

    // ZLIB
    CONFIG_CRYPTO_ZLIB=y
    CONFIG_ZLIB_INFLATE=y
    CONFIG_ZLIB_DEFLATE=y

    // SYSTEMD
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
    CONFIG_FB_EFI=y
    CONFIG_EFI_VARS=y
    CONFIG_EFI_ESRT=y
    CONFIG_EFI_RUNTIME_MAP=y
    CONFIG_EFI_RUNTIME_WRAPPERS=y
    CONFIG_EFIVAR_FS=y
    CONFIG_EFI_PARTITION=y
    CONFIG_EFI=y
    CONFIG_EFI_STUB=y

    // GPT
    CONFIG_CRYPTO_CRC32C=y
    CONFIG_CRC32=y

    // for mount ISO or other image
    CONFIG_BLK_DEV_LOOP=y
    CONFIG_BLK_DEV_LOOP_MIN_COUNT=8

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
#10 - INSTALL GRUB
***

For BIOS and LEGACY:

    # grub-install --target=i386-pc /dev/sda
    # grub-mkconfig -o /boot/grub/grub.cfg

For UEFI

    # grub-install --target=x86_64-efi --efi-directory=/boot/efi \
    --bootloader-id=gentoo
    # grub2-mkconfig -o /boot/grub/grub.cfg

If problem with UEFI, try create entry manually

    # efibootmgr -c -d /dev/sda -p 1 -L "Gentoo" -l "\efi\boot\bootx64.efi" \
    initrd='\initramfs-genkernel-amd64-3.16.5-gentoo'


#######################################################
#11 - CREATE GROUP, USER
***


#######################################################
#12 - EXIT CHROOT, UMOUNT, REBOOT AND CYA :)
