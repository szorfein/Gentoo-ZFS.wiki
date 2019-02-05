During the last command work, we have time for compile the kernel (in theory :)).  

**Manually configuring a kernel is often seen as the most difficult procedure a Linux user ever has to perform**

Advice for beginners: don't disable any default options. He's alrealy a vanilla kernel.

To start, we go to kernel sources directory.

    # cd /usr/src/linux

To enable modules, you have 2 choices:

+ 1 - With ncurse (semi-graphical) :)), you use `make menuconfig`, you can activate all modules with it and look all dependencies, but it's sometime boring to search a specific module...
+ 2 - In console with a text editor like vim or nano directly on the `.config`. After activate a module, save - quit, run a `make olddefconfig` to develop the tree view and back.  

Bellow, enable only what you need.

## My repo gentoo-weapons 

I've create a tools to automated the kernel configuration:

    # git clone https://github.com/szorfein/gentoo-weapons
    # cd gentoo-weapons

When an install by this repo is possible, you'll see the keyword **Install** bellow.

## Old IDE support

+ [gentoo.org](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide)

## Firewall

+ Nftables: [gentoo.org](https://wiki.gentoo.org/wiki/Nftables), [nftables.org](https://wiki.nftables.org/wiki-nftables/index.php/Building_and_installing_nftables_from_sources). **Install**: `./kernel.sh -a nftables -k /usr/src/linux`
+ Iptables: [gentoo.org](https://wiki.gentoo.org/wiki/Iptables). **Install**: `./kernel.sh -a iptables -k /usr/src/linux`

## Security

+ [SELinux](https://wiki.gentoo.org/wiki/SELinux/Installation)
+ [Apparmor](https://wiki.gentoo.org/wiki/AppArmor)

## Systemd

Refs: [freedesktop.org](https://cgit.freedesktop.org/systemd/systemd/tree/README), [gentoo.org](https://wiki.gentoo.org/wiki/Systemd)  

**Install**: `./kernel.sh -a systemd -k /usr/src/linux`

## LUKS - DMCRYPT

+ [gentoo.org](https://wiki.gentoo.org/wiki/Dm-crypt)

**Install**: `./kernel.sh -a cryptsetup -k /usr/src/linux`

## Virtualization

+ QEMU - [gentoo.org](https://wiki.gentoo.org/wiki/QEMU)
+ XEN - [gentoo.org](https://wiki.gentoo.org/wiki/Xen)
+ VirtualBox - [gentoo.org](https://wiki.gentoo.org/wiki/Virtualbox)  

**Install for a virtualbox guest**: `./kernel.sh -a virtualbox-guest -k /usr/src/linux` 

## NTFS
If need read and write on a NTFS filesystem, you will need to install `sys-fs/ntfs3g` too

    CONFIG_FUSE_FS=y

For FAT - only install sys-fs/dosfstools, this is alrealy activated on vanilla sources.

## UEFI and GPT
+ [git.kernel.org](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/plain/Documentation/x86/x86_64/uefi.txt).
+ [gentoo.org](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Kernel).

**Install GPT**: `./kernel -a gpt -k /usr/src/linux`   
**Install EFI**: `./kernel -a uefi -k /usr/src/linux`

## Wifi

+ [gentoo.org](https://wiki.gentoo.org/wiki/Wifi)
+ [w1.fi](https://w1.fi/cgit/hostap/plain/wpa_supplicant/README)  
+ [intel driver iwlwifi](https://wiki.gentoo.org/wiki/Iwlwifi)  

**Install**: `./kernel.sh -a wifi -k /usr/src/linux`

## Gentoo source
Ref: [ClipOS](https://docs.clip-os.org/clipos/kernel.html#kernel), [kernsec.org](https://kernsec.org/wiki/index.php/Kernel_Self_Protection_Project/Recommended_Settings).  

I highly recommend you to install this.

**Install**: `./kernel.sh -a harden -k /usr/src/linux`.  

## Hardened-sources
Specific to **Hardened source** no longer available on portage :-(

+ [Grsecurity](https://wiki.gentoo.org/wiki/Hardened/Grsecurity2_Quickstart)


```txt
CONFIG_SLAB_HARDENED=y
CONFIG_SLAB_CANARY=y
CONFIG_SLAB_SANITIZE=y
CONFIG_SLAB_SANITIZE_VERIFY=y
CONFIG_FORTIFY_SOURCE_STRICT_STRING=n
CONFIG_SECURITY_PERF_EVENTS_RESTRICT=y
CONFIG_PAGE_SANITIZE=y
CONFIG_PAGE_SANITIZE_VERIFY=y
CONFIG_SECURITY_TIOCSTI_RESTRICT=y
```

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

To find what you need, it depend of your computer. The archlinux on the usb key has alrealy loaded all modules that your hardware could open, for list them, launch:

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
 
Now you go at `/usr/src/linux`, open config file, and search these modules, they are prefixed by CONFIG_

    # cd /usr/src/linux
    # vim .config
        CONFIG_IWLMVM=y
        CONFIG_IWLWIFI=y
        CONFIG_BT_HCIUART=y
        CONFIG_BT_HCIUART_BCM=y
        CONFIG_BT_HCIUART_QCA=y

And voila, now you will have to be able to find the rest, look at the official [guide](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide) if trouble.

## ZFS
+ [gentoo.org](https://wiki.gentoo.org/wiki/ZFS)
+ [zfsonlinux 1](https://github.com/zfsonlinux/zfs-buildbot/blob/master/scripts/bb-build-linux.sh)
+ [zfsonlinux 2](https://github.com/zfsonlinux/zfs/issues/1757)

**Install**: `./kernel.sh -a zfs -k /usr/src/linux`

## Microcode intel

    # echo 'MICROCODE_SIGNATURES="-S"' >> /etc/portage/make.conf
    # emerge -av sys-firmware/intel-microcode
    # iucode_tool -S
    # iucode_tool -S -l /lib/firmware/intel-ucode/*

Try to find the last `rev`.

    ---
    iucode_tool: system has processor(s) with signature 0x00030678
    microde bundle 5: /lib/firmware/intel-ucode/06-37-09
    selected microcodes:
    ---
    005/001: sig 0x00030679, pf_mask 0x0f, 2018-01-10, rev 0x090a, size 52224

`bundle 5`, match with `005/` and into your `linux/.config`:

```txt
CONFIG_MICROCODE=y
CONFIG_MICROCODE_INTEL=y
CONFIG_FIRMWARE_IN_KERNEL=y
CONFIG_EXTRA_FIRMWARE="intel-ucode/06-37-09"
```
launch a `make olddefconfig` to develop `CONFIG_EXTRA_FIRMWARE_DIR` and return look the `.config`
```txt
CONFIG_EXTRA_FIRMWARE_DIR="/lib/firmware"
```

## Microcode AMD

[Ref](https://wiki.gentoo.org/wiki/AMD_microcode)

## Compile the kernel

When you are sure to not forget anything, compile the kernel:

    # cd /usr/src/linux
    # make -j 2 && make modules_install && make install

## Install Zfs

You have to found the version of zfs on archiso, to do this, return to archlinux side (Alt + left/right):

    # pacman -Q | grep zfs
      zfs-linux-lts 0.7.12_...
      zfs-utils-common 0.7.12-....

Then we need `spl, zfs-kmod and zfs` version 0.7.12.

    # emerge -av =spl-0.7.12 =zfs-kmod-0.7.12 =zfs-0.7.12

It's important to keep the same version than archlinux for the install else grub will not recognize the filesystem.  
After reboot, **each time** you have to recompile the kernel, you should recompile `spl`, `zfs-kmod` and `zfs` in any version.

## Linux firmware

Install linux-firmware:

    # emerge -av linux-firmware

You can be happy, it was the hardest part.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/install-gentoo) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/bootloader) |
|:--------------------------------|--------------------------------:|
