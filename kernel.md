During the last command work, we have time for compile the kernel (in theory :)).  

**Manually configuring a kernel is often seen as the most difficult procedure a Linux user ever has to perform**

Advice for beginners: don't disable any default options. He's alrealy a vanilla kernel.

To start, we go to kernel sources directory.

    # cd /usr/src/linux

To enable modules, you have 3 choices:

+ 1 - With make menuconfig, you can activate all modules with it and look all dependencies, but it's sometime boring to search a specific module...
+ 2 - With a text editor like vim directly on the `.config`, but many modules will be hidden.
+ 3 - And a mix between the both above, basicaly, you start with vim and when a module is hidden, you launch a make menuconfig (save - quit) to find new modules, and back on vim :)

Bellow, enable only what you need.

## Old IDE support

+ [gentoo.org](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide)

## Firewall

+ Nftables: [gentoo.org](https://wiki.gentoo.org/wiki/Nftables), [nftables.org](https://wiki.nftables.org/wiki-nftables/index.php/Building_and_installing_nftables_from_sources)
+ Iptables: [gentoo.org](https://wiki.gentoo.org/wiki/Iptables)

## Security

+ [SELinux](https://wiki.gentoo.org/wiki/SELinux/Installation)
+ [Apparmor](https://wiki.gentoo.org/wiki/AppArmor)

## Systemd

+ [freedesktop.org](https://cgit.freedesktop.org/systemd/systemd/tree/README)
+ [gentoo.org](https://wiki.gentoo.org/wiki/Systemd)

## LUKS - DMCRYPT

+ [gentoo.org](https://wiki.gentoo.org/wiki/Dm-crypt)

## Virtualization

+ QEMU - [gentoo.org](https://wiki.gentoo.org/wiki/QEMU)
+ XEN - [gentoo.org](https://wiki.gentoo.org/wiki/Xen)
+ VirtualBox - [gentoo.org](https://wiki.gentoo.org/wiki/Virtualbox)

## NTFS

If want read and write on a NTFS filesystem, you will need to install `sys-fs/ntfs3g` too

    CONFIG_FUSE_FS=y

For FAT - only install sys-fs/dosfstools, this is alrealy activated on vanilla sources.

## UEFI and GPT

+ [git.kernel.org](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/plain/Documentation/x86/x86_64/uefi.txt)
+ [gentoo.org](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Kernel)

## Wifi

+ [gentoo.org](https://wiki.gentoo.org/wiki/Wifi)
+ [w1.fi](https://w1.fi/gitweb/gitweb.cgi?p=hostap.git;a=blob;f=wpa_supplicant/README;h=730714bebaed318edac8a29c15795c99d0613da0;hb=HEAD)
+ [intel driver iwlwifi](https://wiki.gentoo.org/wiki/Iwlwifi)

## Hardened

Configure theses option on normal and hardened source. [ClipOS](https://docs.clip-os.org/clipos/kernel.html#kernel) and don't paste comment, it just for information :)

```txt
CONFIG_AUDIT=y # AppArmor or SELinux will need.
CONFIG_IKCONFIG=n # No need .config available at runtime.
CONFIG_KALLSYMS=n # Only usefull for debug and attack purposes.
CONFIG_EXPERT=y
CONFIG_USER_NS=n # Chrome will need unless you start it with firejail !



```
 
## Hardened-sources

+ [Grsecurity](https://wiki.gentoo.org/wiki/Hardened/Grsecurity2_Quickstart)

Personal change made on Grsecurity:

```sh
CONFIG_GRKERNSEC_TPE_TRUSTED_GID=10
CONFIG_GRKERNSEC_SYMLINKOWN_GID=1006
CONFIG_PAX_XATTR_PAX_FLAGS=y
CONFIG_GRKERNSEC_PROC_GID=666
CONFIG_GRKERNSEC_EXECLOG=n # produce a lot of message, kill performance on little netbook
CONFIG_GRKERNSEC_TPE=y
CONFIG_GRKERNSEC_TPE_INVERT=y
CONFIG_GRKERNSEC_TPE_GID=10
```
## Graphic card

Nvidia:  
[Nouveau](https://wiki.gentoo.org/wiki/Nouveau)  
[nvidia-optimus](https://wiki.gentoo.org/wiki/NVIDIA/Optimus)  
[Closed-source nvidia](https://wiki.gentoo.org/wiki/NVidia/nvidia-drivers)  

Amd: (AMD has dropped the support for closed source fglrx)  
[New GPU](https://wiki.gentoo.org/wiki/Amdgpu)  
[Radeon](https://wiki.gentoo.org/wiki/Radeon)  

Intel:  
[Intel](https://wiki.gentoo.org/wiki/Intel)  

## Sound card

[Alsa](https://wiki.gentoo.org/wiki/ALSA)  
[Pulseaudio](https://wiki.gentoo.org/wiki/PulseAudio)  
[Power managment](https://wiki.gentoo.org/wiki/Power_management/Soundcard)

## Other modules

To find what you need, it depend of your computer. The archlinux on the usb key has alrealy loaded all modules that your hardware could open, for list them, launch it:

    # lsmod | less

You have to add all modules listed left side.  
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

And voila, now you will have to be able to find the rest, look at the official [guide](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide).

## ZFS

+ [gentoo.org](https://wiki.gentoo.org/wiki/ZFS)
+ [zfsonlinux 1](https://github.com/zfsonlinux/zfs-buildbot/blob/master/scripts/bb-build-linux.sh)
+ [zfsonlinux 2](https://github.com/zfsonlinux/zfs/issues/1757)

We disable `CONFIG_MODULE_COMPRESS`, it causes many problems.

    #CONFIG_MODULE_COMPRESS=n
    CONFIG_ZLIB_INFLATE=y
    CONFIG_ZLIB_DEFLATE=y

And finish by:

    # make && make modules_install && make install

## Install Zfs

You have to found the version of zfs on archiso, to do this, return to archlinux side (Alt + left/right):

    # pacman -Q | grep zfs
      zfs-linux-lts 0.7.8...
      zfs-utils-common 0.7.8-....

Then we need spl, zfs-kmod and zfs version 0.7.8.

    # emerge -av =spl-0.7.8 =zfs-kmod-0.7.8 =zfs-0.7.8

If zfs 0.7.8 is not available on gentoo repo, install it from ninjatools ! `emerge -av spl::ninjatools zfs-kmod::ninjatools zfs::ninjatools`

You have to launch this command each time you recompile the kernel.

## Linux firmware

Install linux-firmware:

    # emerge -av linux-firmware

You can be happy, it was the hardest part.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/install-gentoo) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/bootloader) |
|:--------------------------------|--------------------------------:|
