## Introduction

About this wiki, i assume than:  

+ you have follow advice on [repository](https://github.com/szorfein/Gentoo-ZFS) for download and install iso.
* you have boot on my custom iso and we're ready to start.
+ you have a little knowledge of linux & want to learn more about GNU/Linux system.

## Step 0 - Prepare the ground.

*0.1* - Change default keyboard for non-english.  

    # loadkeys fr-latin9

*0.2* - If you don't have a network:  
It will be necessary to identify your network card. This command line will help you: `# ip a`.  
Ethernet card start with enpXXX and wifi wlpXXX.  
In my case, my ethernet card has name enp3s0 and wifi card: wlp2s0.

*0.2a* - For Ethernet, try with dhcpcd:

    # dhcpcd enp3s0

Or manually with **ip** tools:

    # ip link set enp3s0 up
    # ip addr add 192.168.1.2/24 broadcast 192.168.1.255 dev enp3s0
    # ip route add default via 192.168.1.1

*0.2b* - For wifi:

    # wifi-menu wlp2s0

---
Your absolutly need a working connection for the next chapters, if you don't, post an [issue](https://github.com/szorfein/Gentoo-ZFS/issues).

## Step 1 - Clear your Hard Disk Drive or USB key.

For this chapter and next, you will need to know your device name. All devices are in /dev/disk directory and you have 1 usefull commands to find them:

    # ls -l /dev/disk/by-id
    lrwxrwxrwx 1 root root  9  7 sept. 07:08 ata-ST... -> ../../sda
    lrwxrwxrwx 1 root root  9  7 sept. 07:08 ata-KINGSTON... -> ../../sdb
    lrwxrwxrwx 1 root root  9  7 sept. 15:03 usb-090c... -> ../../sdc

As you can see, i will use 3 devices:
+ ata-ST... (an HDD 2.5 7200rpm) for main ZFS system.  
+ ata-KINGSTOM... (my SSD) for store ZFS LOG (zlog) and ZFS cache (l2arc) *(OPTIONAL)* 
+ usb-090c... for store crypted key required by dm-crypt *(OPTIONAL, usefull only for encryption)*.

*1.1* - Quickly reset a device:

Remove an old zfs system:

    # zpool destroy zfsforninja        

Destroy the GPT and MBR data structures.

    # sgdisk -Z /dev/disk/by-id/ata-ST...
    # sgdisk -Z /dev/disk/by-id/ata-KINGSTOM...
    # sgdisk -Z /dev/disk/by-id/usb-090c...

Wipe a signature from a device.

    # wipefs -a /dev/disk/by-id/ata-ST...
    # wipefs -a /dev/disk/by-id/ata-KINGSTOM...
    # wipefs -a /dev/disk/by-id/usb-090c...
 
*1.2* - Ok now, it time to clear all the datas. 

For a flash device (USB, SDD, MicroSD...)

    # dd if=/dev/zero of=/dev/disk/by-id/ata-KINGSTOM... bs=1M status=progress
    # dd if=/dev/zero of=/dev/disk/by-id/usb-090c... bs=1M status=progress

For a HDD with random data:

    # dd if=/dev/urandom of=/dev/disk/by-id/ata-ST... status=progress

## Step 2 - Partition HDD, BIOS or UEFI, SSD is optional.

For find if your system use BIOS or UEFI, do it: 

    # ls /sys/firmware/efi/efivars

If output contain anything, it's an UEFI system else a BIOS.

*2.1* - BIOS without encryption:

+ partition 1 = GPT
+ partition 2 = BOOT partition (format later with EXT4)
+ partition 3 = ZFS.

    # gdisk /dev/disk/by-id/ata-ST...
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [+256M], code [enter]
    n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
    w

*2.1* - UEFI without encryption: 

+ partition 1 = GPT
+ partition 2 = EFI-BOOT (format later with FAT32)
+ partition 3 = ZFS.

    # gdisk /dev/disk/by-id/ata-ST9500*****_********
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [+128M], code [EF00]
    n # partition 3 [enter], from beginning [enter], [enter], code [BF00]
    w

*2.1* - BIOS with encryption (we partition only a flash device here !!):

+ partition 1 = GPT.
+ partition 2 = Boot (EXT4 filesystem).

    # gdisk /dev/disk/by-id/usb-090c...
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [enter], code [enter]
    w
    
*2.1* - UEFI with encryption (we partition only a flash device here !!): 

+ partition 1 = GPT.
+ partition 2 = EFI (format with FAT32).
+ partition 3 = Boot (EXT4 filesystem).

    # gdisk /dev/disk/by-id/usb-090c...
    n # partition 1 [enter], from beginning [enter], [+2M], code [EF02]
    n # partition 2 [enter], from beginning [enter], [+128M], code [EF00]
    n # partition 3 [enter], from beginning [enter], [enter], code [enter]
    w

*2.2* - If you have SSD.

+ partition 1 = ZFS log device: 3-4G is enought.
+ partition 2 = ZFS cache (l2arc).

    # gdisk /dev/disk/by-id/ata-KINGSTON...
    n # partition 1 [enter], from beginning [enter], [+3G], code [BF07]
    n # partition 2 [enter], from beginning [enter], [enter], code [BF08]
    w

## Step 3 - Format HDD and create Dataset:

3.1 - Single disk BIOS and hybrid BIOS: format partition 2 with non journaling filesystem ext4.

    # mkfs.ext4 -m 1 -O "^has_journal" -L GentooBios /dev/disk/by-id/ata-ST9500*****_********-part2

3.1 - Single disk UEFI and hybrid UEFI: format partition 2 with FAT32.

    # mkfs.vfat -F32 -n GentooEfi /dev/disk/by-id/ata-ST9500*****_********-part2

3.2 - Encryption (optional), require usb or microsd format on step 3.1. 

3.2a - Create tmp directory for mount usb key and create gpg key for encrypt/decrypt ZFS system.  
<code>cryptsetup --help<code> we tell supported key with maximum size of 8192 Kb. We will create that. (1024 * 8192 - 1 = 8388607)

    # mkdir /tmp/usb
    # mount /dev/disk/by-id/usb-Generic_Flash_Disk_********-part2 /tmp/usb
    # dd if=/dev/urandom bs=8388607 count=1 | \
    gpg --symmetric --cipher-algo AES256 -c -a > /tmp/usb/key.gpg

3.2b - Look what's the best ciphers, hashes and modes for you:

    # cryptsetup benchmark

On my netbook, aes-xts-plain64 with lenght of 256 seem the best but  
on other computer, serpent-xts lenght 256 or 512 is better.

3.2d - Encrypt Zfs disk with gpg key, u can change value bellow of -h and -b.

With xts-plain-64:

    # gpg -q -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup -v --key-file=- \
    -c aes-xts-plain64 -h sha256 -b 256 \
    luksFormat /dev/disk/by-id/ata-ST9500*****_********

    # gpg -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup -v --key-file=- \
    luksOpen /dev/disk/by-id/ata-ST9500*****_******** zfs_enc

with serpent-xts-plain64:

    # gpg -q -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup -v --key-file=- \
    -c serpent-xts-plain64 -h sha512 -b 512 \
    luksFormat /dev/disk/by-id/ata-ST9500*****_********

    # gpg -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup -v --key-file=- \
    luksOpen /dev/disk/by-id/ata-ST9500*****_******** zfs_enc

LuksOpen will create a ZFS encrypt into /dev/mapper/zfs_enc

3.3 - Zpool, automatic way for create zfs system with 'format-zfs' (Look to step 4.2 for look what he doing if you want)

***Script not work with RAID system for now***, you must do it manually...(step #3.3 ZRAID)
Faster way, for activate swap '-s' and '-a' (set sector size to 4096, enable this for new disk):

    # format-zfs -s -a -d /dev/disk/by-id/ata-ST9500*****_********-part3

A more complete example with encrypted device can be:

    # format-zfs -s -S 2G -a -P -H bob -z zfsforninja -d /dev/mapper/zfs_enc

It enable swap 's', size it to '2G' with '-S 2G',  
'-a' enable Advanced format disk with (4096k Sector size hdd) 
'-P' create Postgresql directory, 
'-H' will create Home directory (/home/bob),  
'-z' change name 'rpool' with 'zfsforninja' and '-d', u know :)  

Check format-zfs -h for more example.  

3.3 - ZRAID: (example with 4 disk here)

    # zpool create \
    -o ashift=12 \
    -O atime=off -O compression=lz4 \
    -O normalization=formD \
    -O mountpoint=/ -O canmount=off \
    -O xattr=sa -O acltype=posixacl \
    -O devices=off -O setuid=off \
    -R /mnt <pool name> \
    raidz \
    /dev/disk/by-id/ata-ST9500423AS_S2V0QX6A \
    /dev/disk/by-id/ata-ST3000DM001-9YN166_S1F0KDGY \
    /dev/disk/by-id/ata-ST3000DM001-9YN166_S1F0JKRR \
    /dev/disk/by-id/ata-ST3000DM001-9YN166_S1F0KBP8

3.4 - SSD (optional):

    # zpool add <pool name> \
    log /dev/disk/by-id/ata-KINGSTON_SMS200S360G_50026B72510FC8A5-part1
    cache /dev/disk/by-id/ata-KINGSTON_SMS200S360G_50026B72510FC8A5-part2

3.4 - SSD Mirror (=2 SSD) (optional):

    # zpool add <pool name> \
    log mirror <device-id-1> <device-id-2> \
    cache mirror <device-id-1> <device-id-2>
  
## Step 4 - Manual Dataset (Switch to [Step 5](https://github.com/szorfein/Gentoo-ZFS/wiki/gentoo-zfs#step-5---populate-the-new-system-with-stage3-gentoo) if u have alrealy launch format-zfs)
4.1 - launch my script for create dataset if zpool is created manually (argument -O (argument -O)).

    # format-zfs -H username -s -M -O -z nameOfZpoolCreated
    
4.1 - If you found my script disgusting or you want customize you system, go!

4.2 - My script 'format-zfs' do it if you enable all options:

    # zfs create -o mountpoint=none -o canmount=off <pool name>/ROOT
    # zfs create -o mountpoint=/ <pool name>/ROOT/gentoo
    # zfs create -o exec=on -o setuid=on <pool name>/bin
    # zfs create -o exec=on -o setuid=on -o canmount=off <pool name>/usr
    # zfs create -o setuid=off <pool name>/usr/src 
    # zfs create -o canmount=off -o exec=off -o setuid=off <pool name>/var
    # zfs create -o com.sun:auto-snapshot=false <pool name>/var/cache
    # zfs create -o com.sun:auto-snapshot=false -o compression=off -o sync=diabled -o exec=on <pool name>/var/tmp
    # zfs create <pool name>/home
    # zfs create -o exec=on -o mountpoint=/root <pool name>/home/root
    # zfs create -o exec=on <pool name>/home/<you're user>
    # zfs create <pool name>/opt
    # zfs create -o recordsize=8K -o primarycache=metadata -o mountpoint=/var/lib/postgresql <pool name>/var/postgres  
    # zfs create -o recordsize=16K -o mountpoint=/var/lib/mysql <pool name>/var/mysql
    # zfs create -V 4G -b $(getconf PAGESIZE) \
    -o logbias=throughput -o sync=always \
    -o primarycache=metadata \
    -o com.sun:auto-snapshot=false <pool name>/swap

DATABASE: 
Ref: http://www.solarisinternals.com/wiki/index.php/ZFS_for_Databases
For mongodb, actualy, i don't know what is the best...

## Step 5 - Populate the new system with stage3 gentoo. 
5.1 - Change directory:

    # cd /mnt

5.2 - Download stage 3 from 'pullstage3' and choose stage3-amd64-hardened+nomultilib-*.tar.bz2:

    # pullstage3-w3m or pullstage-links or pullstage-lynx or pullstage-elinks

If you want control gpg signature and sha512 digest, download too:  
stage3-amd64-hardened+nomultilib-*.tar.bz2.DIGESTS  
stage3-amd64-hardened+nomultilib-*.tar.bz2.DIGESTS.asc  
**tips for download *.asc file with w3m, Shift + s and save buffer to: <NameOfChoice>**
    
    # sha512sum stage3-amd64-<release>.tar.bz2
    Compare signature with file in stage3-amd64-*.bz2.DIGESTS 
    # gpg --recv-key 0xBB572E0E2D182910
    # gpg --verify stage3-amd64-*.tar.bz2.DIGESTS.asc
    gpg: Signature made Fri 05 Dec 2014 02:42:44 AM CET
    gpg:                using RSA key 0xBB572E0E2D182910
    gpg: Good signature from "Gentoo Linux Release Engineering (Automated Weekly Release Key) <releng@gentoo.org>" [unknown]
    gpg: WARNING: This key is not certified with a trusted signature!
    gpg:          There is no indication that the signature belongs to the owner.
    Primary key fingerprint: 13EB BDBE DE7A 1277 5DFD  B1BA BB57 2E0E 2D18 2910

5.2 - Extract

    # tar xvjpf stage3-*.tar.bz2 --xattrs

5.3 - Remove all files downloaded:

    # rm stage3-amd64-hardened*

## Step 6 - Export, import pool.
6.1 - Change directory before:

    # cd

6.2 - Non Encrypted device:

    # zpool export zfsforninja
    # zpool import -d /dev/disk/by-id -R /mnt zfsforninja

6.2 - Crypted device:  
You can rename device mapper now (<code>zpool status</code> for look actual name), we replace 'zfs_enc' with UUID value).  
Create a variable UUID as bellow.

    # zpool export zfsforninja
    # cryptsetup luksClose /dev/mapper/zfs_enc

    # UUID=$(cryptsetup luksUUID /dev/disk/by-id/ata-ST9500*****_********)

    # gpg -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup --key-file=- \
    luksOpen /dev/disk/by-id/ata-ST9500*****_******** $UUID
    # zpool import -R /mnt zfsforninja

## Step 7 - Mount boot partition now: 
7.1 - If used encryption before, umount device:

    # umount /tmp/usb

7.2 - Single Disk and Hybrid BIOS:

    # mount /dev/disk/by-id/*-part2 /mnt/boot

7.2 - Single Disk and Hybrid UEFI:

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

    # cd /mnt/root
    # git clone git://github.com/szorfein/Gentoo-ZFS.git

8.2 - Copy files:

    # cp -L /etc/resolv.conf /mnt/etc/
    # cp -pr /mnt/root/Gentoo-ZFS/minimal-gentoo/* /mnt/

8.3 - Control some variable from /mnt/etc/portage/make.conf:

    # vim /mnt/etc/portage/make.conf
    MAKEOPTS="-j2" "-j1" if you have only 2G RAM.
    USE="" 
    LINGUAS=""
    L10N=""
    GRUB_PLATFORMS="" "pc" for bios, "efi-64" for uefi
    CPU_FLAGS_X86=""
    INPUT_DEVICES="" 

List of USE into /usr/portage/profile/use.desc.  
List of LINGUAS,L10N,VIDEO_CARD,CPU_FLAGS_x86 and INPUT_DEVICES (and many more) are into /usr/portage/profile/desc/

**CFLAGS**: We configure CFLAGS after in chroot, step 8.7.  
**Encrypt**: Crypt system need to add use flag "cryptsetup urandom device-mapper gcrypt" from make.conf, alrealy present, just uncomment it and remove useless USE lines.

8.4 - Chroot, launch my script :)

    # cd /
    # tmux (or screen if you prefer ( highty recommend before chroot ))
    # gentoo-chroot /mnt

8.5 - Update environment:

    # source /etc/profile && env-update

8.6 - Update packages: (10 min on my netbook...), dont worry about ninjatools and pentoo repository error.

    # emerge-webrsync

8.7 - CFLAGS: REF - [CFLAGS](https://wiki.gentoo.org/wiki/Safe_CFLAGS) 
    
    # touch native.cc march.cc
    # gcc -fverbose-asm -march=native native.cc -S
    # grep march native.s
    options passed:    -D_GNU_SOURCE native.cc -march=core2 -mmmx -mno-3dnow
 
Replace core2 with you result:

    # gcc -fverbose-asm -march=core2 march.cc -S
    # sed -i 1,/options\ enabled/d march.s
    # sed -i 1,/options\ enabled/d native.s
    # diff march.s native.s
    20.21c20,21
    < # -mlong-double-80 -mmmx -mno-sse4 -mpush-args -mred-zone -msahf -msse
    ...
    ---
    > # -mlong-double-80 -mmmx -mpush-arg -mred-zone -msahf -msse -msse2 -msse3
    ...

Look on the first line the flag -mno-sse4, (prefix mno = disable sse4), i need enable it (prefix -m).

    # gcc -fverbose-asm -march=core2 -msse4 march.cc -S 
    # sed -i 1,/options\ enabled/d march.s
    # diff march.s native.s
    21c21
    < # -mlong-double-80 -mmmx -mpopcnt -mpush-args -mred-zone -msahf -msse
    < # -msse2 -msse3 -msse4 -msse4.1 -msse4.2 -mssse3 -mtls-direct-seg-refs
    ---
    > # -mlong-double-80 -mmmx -mpush-args -mred-zone -msahf -msse -msse2 -msse3
    > # -msse2 -msse3 -msse4.1 -mssse3 -mtls-direct-seg-refs

Now, 2 first lines, i need disable 'popcnt' and 'sse4.2' features.

    # gcc -fverbose-asm -march=core2 -msse4 -mno-popcnt -mno-sse4.2 march.cc -S 
    # sed -i 1,/options\ enabled/d march.s
    # diff march.s native.s
    
    <return nothing, it's good we have finally found !>

Now, in /etc/portage/make.conf:

    CFLAG="-march=core2 -msse4 -mno-popcnt -mno-sse4.2 -O2 pipe"
    
If you found the result of CFLAGS, 
you can send me this with output of command:
<code>cat /proc/info | head -n 8</code>, i can register that in a file anywhere in this repository for futur install or for other peoples.

8.8 - Emerge kernel now and you favorite editor file before install system.

    # emerge -av ">=hardened-sources-4.7"
    # emerge -av vim

8.9 - Emerge the first world: 
Open a new windows with tmux - Ctrl + a + c. 

    # gentoo-chroot /mnt
    # source /etc/profile && env-update 
    # emerge --ask --update --deep --newuse @world 

And back to previous window - Ctrl + a + p.

## Step 9 - THE KERNEL (ZFS, GRSEC, ...shizo style): 
During the last command work, we have time for compile the kernel.  
Copy my config preconfigured with nftables - zfs and grsecurity **ONLY**:

    # cp ~/root/config /usr/src/linux/.config
    # make oldconfig

9.1 - General Options: 

**For beginners**: don't enable IDE, WIFI or LUKS if you don't use.  
And do not remove anything !!

    # cd /usr/src/linux
    # make menuconfig ( save - quit )
    # vim .config

    // SATA disk support
    // REF: https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide
    #CONFIG_BLK_DEV_SR=y // only if u want to use CD/DVD drive

    // OLD IDE support 
    // REF: https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide
    CONFIG_IDE=y
    CONFIG_IDE_GD=y
    CONFIG_IDE_GD_ATA=y
    #CONFIG_IDE_GD_ATAPI=y // active only for floppy drive
    #CONFIG_BLK_DEV_IDECD=y // active only for CD/DVD drive
    CONFIG_IDE_GENERIC=y

    // MICROSD support (driver depend of your computer)
    CONFIG_MMC=y
    CONFIG_MMC_BLOCK=y
    CONFIG_MEMSTICK=y

    // CRYPT LUKS
    // REF: https://wiki.gentoo.org/wiki/Dm-crypt
    CONFIG_DM_CRYPT=y
    CONFIG_CRYPTO_XTS=y
    CONFIG_CRYPTO_AES_X86_64=y
    CONFIG_CRYPTO_USER_API_SKCIPHER=y
    CONFIG_CRYPTO_SERPENT=y
    CONFIG_CRYPTO_SHA512=y

    // NTFS - you will need to install sys-fs/ntfs3g too
    CONFIG_FUSE_FS=y

    // UEFI - DON'T NEED FOR BIOS SYSTEM
    // REF: https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/plain/Documentation/x86/x86_64/uefi.txt
    CONFIG_RELOCATABLE=y
    CONFIG_EFI=y
    CONFIG_EFI_STUB=y
    CONFIG_FB_EFI=y
    CONFIG_FRAMEBUFFER_CONSOLE=y
    #CONFIG_EFI_VARS=n 
    CONFIG_EFI_ESRT=y
    CONFIG_EFI_RUNTIME_MAP=y
    CONFIG_EFI_RUNTIME_WRAPPERS=y
    CONFIG_EFIVAR_FS=y

    // WIFI
    // REF: https://w1.fi/gitweb/gitweb.cgi?p=hostap.git;a=blob_plain;f=wpa_supplicant/README
    CONFIG_NET=y
    #CONFIG_CFG80211_DEFAULT_PS=n 
    CONFIG_CFG80211_WEXT=y
    CONFIG_WLAN=y
    <Select the driver for your Wifi network device as Module>
    CONFIG_CRYPTO_AES=y
    CONFIG_CRYPTO_AES_X86_64=y

    ------------ Alrealy Enable ----------------------
    // Zfs 
    // REF: https://github.com/zfsonlinux/zfs-buildbot/blob/master/scripts/bb-build-linux.sh
    // REF: https://github.com/zfsonlinux/zfs/issues/1757

    // FAT - install sys-fs/dosfstools

    // EXT4 Security flag

    // Systemd
    // REF: https://cgit.freedesktop.org/systemd/systemd/tree/README
    // REF: https://wiki.gentoo.org/wiki/Systemd

    // GPT alrealy enable
    // mount ISO, alrealy enable

    // NFTABLES - alrealy enable in my config
    // REF: https://wiki.nftables.org/wiki-nftables/index.php/Building_and_installing_nftables_from_sources  
    // REF: https://wiki.gentoo.org/wiki/Nftables

    // Grsecurity - alrealy enable in my config
    // REF: https://wiki.gentoo.org/wiki/Hardened/Grsecurity2_Quickstart
    // Change than i have make:

    CONFIG_GRKERNSEC_TPE_TRUSTED_GID=10
    CONFIG_GRKERNSEC_SYMLINKOWN_GID=1006
    CONFIG_PAX_XATTR_PAX_FLAGS=y
    CONFIG_GRKERNSEC_PROC_GID=666
    # CONFIG_GRKERNSEC_FIFO=n   (bspwm require FIFO in /tmp, i dont have try to enable)
    # CONFIG_GRKERNSEC_EXECLOG (produce a lot of message, kill performance on little netbook)
    CONFIG_GRKERNSEC_TPE=y
    CONFIG_GRKERNSEC_TPE_INVERT=y
    CONFIG_GRKERNSEC_TPE_GID=10
    --------------------------------------------------

9.2 - Enable graphic Card too:

9.2a - nvidia:  
[Nouveau](https://wiki.gentoo.org/wiki/Nouveau)  
[nvidia-optimus](https://wiki.gentoo.org/wiki/NVIDIA/Optimus)  
[Closed-source nvidia](https://wiki.gentoo.org/wiki/NVidia/nvidia-drivers)  

9.2b - amd: (AMD has dropped the support for closed source fglrx)  
[New GPU](https://wiki.gentoo.org/wiki/Amdgpu)  
[Radeon](https://wiki.gentoo.org/wiki/Radeon)  

9.2c - Intel:  
[Intel](https://wiki.gentoo.org/wiki/Intel)  

9.3 - Launch a first 'make' necessary for compile zfs:
When you have finish, (don't missed to enable network card, wifi, sound card, etc...).  
If you are trouble for find what enable -> [howto_kernel](https://github.com/szorfein/Gentoo-ZFS/wiki/gentoo-zfs#trouble-for-find-what-enable-in-kernel-config)

    # make
    
9.3 - Time for build ZFS, work only with v6.5.8:

    # env EXTRA_ECONF='--enable-linux-builtin' \
    ebuild /usr/portage/sys-kernel/spl/spl-0.6.5.8.ebuild clean configure
    # (cd /var/tmp/portage/sys-kernel/spl-0.6.5.8/work/spl-0.6.5.8 && \
    ./copy-builtin /usr/src/linux)
    # env EXTRA_ECONF='--with-spl=/usr/src/linux \
    --enable-linux-builtin --with-spl-obj=/usr/src/linux' \
    ebuild /usr/portage/sys-fs/zfs-kmod/zfs-kmod-0.6.5.8.ebuild clean configure
    # (cd /var/tmp/portage/sys-fs/zfs-kmod-0.6.5.8/work/zfs-0.6.5.8/ && \
    ./copy-builtin /usr/src/linux)

After this, you just need to edit the kernel (AGAIN ^) for enable  
CONFIG_SPL, CONFIG_ZFS and emerge the zfs binaries.

    # make menuconfig (save && quit)
    # vim .config
    CONFIG_SPL=y
    CONFIG_ZFS=y

    # emerge --oneshot --verbose =sys-fs/zfs-0.6.5.8

9.4 - Remake and install kernel:

    # make && make modules_install && make install

9.5 - Install linux-firmware:

    # emerge -av linux-firmware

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

## Troubleshooting:

### Your hardware
Find device HDD - SDD - USB by-id:

    # ls -l /dev/disk/by-id/
    lrwxrwxrwx 1 root root  9  8 nov.  07:58 ata-KINGSTON_***********_**************** -> ../../sdb
    lrwxrwxrwx 1 root root  9  8 nov.  07:58 ata-ST*********_******** -> ../../sda

Find **uuid** with blkid: 

    # blkid
    /dev/sda2: LABEL="EFI" UUID="F32C-95A8" TYPE="vfat" PARTLABEL="EFI System" PARTUUID="be89d2b8-04be-4acb-956a-3145cf54a661"
    /dev/sda3: LABEL="zpool" UUID="17065924834064799333" UUID_SUB="14552116868091272296" TYPE="zfs_member" PARTLABEL="Solaris root" PARTUUID="03899e87-0d4c-4647-a94d-601373e5b241"

sda2 = "F32C-95A8"
sda3 = "17065924834064799333"

Find your network card with ip: 
  
    # ip a
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    2: enp3s0:<BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether **:**:**:**:**:** brd ff:ff:ff:ff:ff:ff
    4: wlp2s0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether **:**:**:**:**:** brd ff:ff:ff:ff:ff:ff

enp3s0 is ethernet card, wlp2s0 is wifi card.

[return top](https://github.com/szorfein/Gentoo-ZFS/wiki/gentoo-zfs#introduction)

### Single or Hybrid install
**Single disk install** = 1 device HDD format with 3 partitions, can be BIOS or UEFI.  
**Hybrid install** = 1 usb key (minimum size of 1G) contain /boot partition + 1 device HDD contain ZFS system, can be BIOS or UEFI.  
If you want encryption with luks, choose a hybrid install, usb key will contain unencrypted /boot or /boot/efi partition with gpg key.  
[return top](https://github.com/szorfein/Gentoo-ZFS/wiki/gentoo-zfs#introduction)

### Trouble for find what enable in kernel config
A little example who can help:

    # lsmod
    iwlmvm                228237  0
    iwlwifi               147295  1 iwlmvm
    hci_uart               39048  0
    btbcm                   7231  1 hci_uart
    btqca                   4565  1 hci_uart

After, you go into /usr/src/linux and find this in .config, all option are prefix by "CONFIG_",  
bellow, options which corresponding.

    # cd /usr/src/linux
    # vim .config
    CONFIG_IWLMVM=y
    CONFIG_IWLWIFI=y
    CONFIG_BT_HCIUART=y
    CONFIG_BT_HCIUART_BCM=y
    CONFIG_BT_HCIUART_QCA=y
    
Else look on [gentoo](https://wiki.gentoo.org/wiki/Handbook:AMD64/Full/Installation#Default:_Manual_configuration), the wiki is instructive :)

### Test with Qemu or other virtual tool
On qemu, disk are named 'vda' bellow 'sda', u can found it with fdisk:

    # fdisk -l

### References use for this wiki:
https://wiki.gentoo.org/wiki/Handbook:AMD64/Full/Installation  
https://wiki.gentoo.org/wiki/Sakaki's_EFI_Install_Guide/Preparing_the_LUKS-LVM_Filesystem_and_Boot_USB_Key  
https://github.com/zfsonlinux/zfs/wiki/faq  
https://github.com/zfsonlinux/zfs/wiki/Ubuntu-16.04-Root-on-ZFS  
https://archlinux.org/  
https://gitlab.com/cryptsetup/cryptsetup/wikis/FrequentlyAskedQuestions  
https://blogofterje.wordpress.com/2012/01/14/optimizing-fs-on-sd-card/  
and many many more...
