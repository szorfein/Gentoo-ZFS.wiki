During the last command work, we have time for compile the kernel.  
I have a config file for kernel preconfigured **ONLY** with:

+ [Nftables](https://wiki.gentoo.org/wiki/Nftables) 
+ [Zfs](https://wiki.gentoo.org/wiki/ZFS)
+ [Grsecurity](https://wiki.gentoo.org/wiki/Hardened/Grsecurity2_Quickstart)
+ [SELinux](https://wiki.gentoo.org/wiki/SELinux/Installation)

Copy to /usr/src/linux if need, (you can win somes time).

    # cp ~/root/config /usr/src/linux/.config
    # make oldconfig

You can press Enter all times.

### General options: 

I will list the options to not miss to be able to reboot.  
For more options like wifi, sound card, etc, look on [Gentoo Handbook](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide).  
**For beginners**: don't disable any default options. He's alrealy a vanilla kernel.

Ok, go to kernel sources directory.

    # cd /usr/src/linux
    # make menuconfig ( save - quit )
    # vim .config

SATA disk support is alrealy enable.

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
    # CONFIG_GRKERNSEC_EXECLOG=n (produce a lot of message, kill performance on little netbook)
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


| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/install-gentoo) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/configure-system) |
|:--------------------------------|--------------------------------:|
