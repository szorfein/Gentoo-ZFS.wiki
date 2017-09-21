During the last command work, we have time for compile the kernel.  
I have a config file for kernel preconfigured **ONLY** with:

+ [Nftables](https://wiki.gentoo.org/wiki/Nftables), [Ref1](https://wiki.nftables.org/wiki-nftables/index.php/Building_and_installing_nftables_from_sources)
+ [Zfs](https://wiki.gentoo.org/wiki/ZFS), [Ref1](https://github.com/zfsonlinux/zfs-buildbot/blob/master/scripts/bb-build-linux.sh), [Ref2](https://github.com/zfsonlinux/zfs/issues/1757)
+ [Grsecurity](https://wiki.gentoo.org/wiki/Hardened/Grsecurity2_Quickstart)
+ [SELinux](https://wiki.gentoo.org/wiki/SELinux/Installation)
+ [Systemd](https://cgit.freedesktop.org/systemd/systemd/tree/README)

Copy to /usr/src/linux if need, (you can win somes time).

    # cd /usr/src/linux
    # cp /root/config .config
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

If you use old disk, enable [IDE](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide)

    CONFIG_IDE=y
    CONFIG_IDE_GD=y
    CONFIG_IDE_GD_ATA=y
    #CONFIG_IDE_GD_ATAPI=y // active only for floppy drive
    #CONFIG_BLK_DEV_IDECD=y // active only for CD/DVD drive
    CONFIG_IDE_GENERIC=y

If you want to use a Cd/DVD drive:

    CONFIG_BLK_DEV_SR=y

If you wand MICROSD support:

    CONFIG_MMC=y
    CONFIG_MMC_BLOCK=y
    CONFIG_MEMSTICK=y

If you use encryption, enable [LUKS](https://wiki.gentoo.org/wiki/Dm-crypt)

    CONFIG_DM_CRYPT=y
    CONFIG_CRYPTO_XTS=y
    CONFIG_CRYPTO_AES_X86_64=y
    CONFIG_CRYPTO_USER_API_SKCIPHER=y
    CONFIG_CRYPTO_SERPENT=y
    CONFIG_CRYPTO_SHA512=y

If want read and write on a NTFS filesystem, you will need to install `sys-fs/ntfs3g` too

    CONFIG_FUSE_FS=y

For FAT - only install sys-fs/dosfstools

On recent computer, enable [UEFI](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/plain/Documentation/x86/x86_64/uefi.txt)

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

For laptop, enable [Wifi](https://w1.fi/gitweb/gitweb.cgi?p=hostap.git;a=blob_plain;f=wpa_supplicant/README)

    CONFIG_NET=y
    #CONFIG_CFG80211_DEFAULT_PS=n 
    CONFIG_CFG80211_WEXT=y
    CONFIG_WLAN=y
    <Select the driver for your Wifi network device as Module>
    CONFIG_CRYPTO_AES=y
    CONFIG_CRYPTO_AES_X86_64=y

Personal change that i made on Grsecurity:

    CONFIG_GRKERNSEC_TPE_TRUSTED_GID=10
    CONFIG_GRKERNSEC_SYMLINKOWN_GID=1006
    CONFIG_PAX_XATTR_PAX_FLAGS=y
    CONFIG_GRKERNSEC_PROC_GID=666
    CONFIG_GRKERNSEC_FIFO=n   (bspwm require FIFO in /tmp, i dont have try to enable)
    CONFIG_GRKERNSEC_EXECLOG=n (produce a lot of message, kill performance on little netbook)
    CONFIG_GRKERNSEC_TPE=y
    CONFIG_GRKERNSEC_TPE_INVERT=y
    CONFIG_GRKERNSEC_TPE_GID=10

### Enable graphic Card.

Nvidia:  
[Nouveau](https://wiki.gentoo.org/wiki/Nouveau)  
[nvidia-optimus](https://wiki.gentoo.org/wiki/NVIDIA/Optimus)  
[Closed-source nvidia](https://wiki.gentoo.org/wiki/NVidia/nvidia-drivers)  

Amd: (AMD has dropped the support for closed source fglrx)  
[New GPU](https://wiki.gentoo.org/wiki/Amdgpu)  
[Radeon](https://wiki.gentoo.org/wiki/Radeon)  

Intel:  
[Intel](https://wiki.gentoo.org/wiki/Intel)  

### Other modules.

For find what you need to compile, it depend of your computer. The archlinux system that is on the usb key has alrealy loaded all modules that your hardware could open, for list them, launch it:

    # lsmod | less

I show you a small example if this is your first time.

    # lsmod
    ...
    iwlmvm                228237  0
    iwlwifi               147295  1 iwlmvm
    hci_uart               39048  0
    btbcm                   7231  1 hci_uart
    btqca                   4565  1 hci_uart
    ...
 
Ok, now you go in `/usr/src/linux`, open config file, and search these modules, they are prefixed by CONFIG_

    # cd /usr/src/linux
    # vim .config
        CONFIG_IWLMVM=y
        CONFIG_IWLWIFI=y
        CONFIG_BT_HCIUART=y
        CONFIG_BT_HCIUART_BCM=y
        CONFIG_BT_HCIUART_QCA=y

And voila, now you will have to be able to find the rest, look the official [guide](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide), it's a good resource.

### Build Zfs.

Launch a first `make` necessary for compile zfs:

    # make
    
Now, we will add ZFS, we must install the same version as this archlinux system otherwise you will not be able to restart.  
To find the right version, open a new widows (with tmux, Ctrl + a + c):  

    # pacman -Q | grep zfs
        zfs-linux-lts 0.7.1...
        
We must install this version.

    # env EXTRA_ECONF='--enable-linux-builtin' ebuild /usr/portage/sys-kernel/spl/spl-0.7.1.ebuild clean configure
    # (cd /var/tmp/portage/sys-kernel/spl-0.7.1/work/spl-0.7.1 && ./copy-builtin /usr/src/linux)
    # env EXTRA_ECONF='--with-spl=/usr/src/linux --enable-linux-builtin --with-spl-obj=/usr/src/linux' ebuild /usr/portage/sys-fs/zfs-kmod/zfs-kmod-0.7.1.ebuild clean configure
    # (cd /var/tmp/portage/sys-fs/zfs-kmod-0.7.1/work/zfs-0.7.1/ && ./copy-builtin /usr/src/linux)

After this, you just need to edit the kernel (AGAIN ^) for enable  
CONFIG_SPL, CONFIG_ZFS and emerge the zfs binaries.

    # make menuconfig (save && quit)
    # vim .config
    CONFIG_SPL=y
    CONFIG_ZFS=y

    # emerge --oneshot --verbose "=sys-fs/zfs-0.7.1-r1"

Remake a last make and install kernel:

    # make && make modules_install && make install

Install linux-firmware:

    # emerge -av linux-firmware

You can be happy, it was the hardest part.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/install-gentoo) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/bootloader) |
|:--------------------------------|--------------------------------:|
