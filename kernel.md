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

I've create a tools to automated the kernel configuration, for now, it can enable only:   

    # git clone https://github.com/szorfein/gentoo-weapons
    # cd gentoo-weapons

## Old IDE support

+ [gentoo.org](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide)

## Firewall

+ Nftables: [gentoo.org](https://wiki.gentoo.org/wiki/Nftables), [nftables.org](https://wiki.nftables.org/wiki-nftables/index.php/Building_and_installing_nftables_from_sources).  
Install: `./kernel.sh -a nftables -k /usr/src/linux`
+ Iptables: [gentoo.org](https://wiki.gentoo.org/wiki/Iptables).  
Install: `./kernel.sh -a iptables -k /usr/src/linux`

## Security

+ [SELinux](https://wiki.gentoo.org/wiki/SELinux/Installation)
+ [Apparmor](https://wiki.gentoo.org/wiki/AppArmor)

## Systemd

Refs: [freedesktop.org](https://cgit.freedesktop.org/systemd/systemd/tree/README), [gentoo.org](https://wiki.gentoo.org/wiki/Systemd)  
Install: `./kernel.sh -a systemd -k /usr/src/linux`

## LUKS - DMCRYPT

+ [gentoo.org](https://wiki.gentoo.org/wiki/Dm-crypt)
Install: `./kernel.sh -a cryptsetup -k /usr/src/linux`

## Virtualization

+ QEMU - [gentoo.org](https://wiki.gentoo.org/wiki/QEMU)
+ XEN - [gentoo.org](https://wiki.gentoo.org/wiki/Xen)
+ VirtualBox - [gentoo.org](https://wiki.gentoo.org/wiki/Virtualbox)  
Install for a guest: `./kernel.sh -a virtualbox-guest -k /usr/src/linux` 

## NTFS

If want read and write on a NTFS filesystem, you will need to install `sys-fs/ntfs3g` too

    CONFIG_FUSE_FS=y

For FAT - only install sys-fs/dosfstools, this is alrealy activated on vanilla sources.

## UEFI and GPT

+ [git.kernel.org](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/plain/Documentation/x86/x86_64/uefi.txt). Install: `./kernel -a gpt -k /usr/src/linux`
+ [gentoo.org](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Kernel). Install: `./kernel -a uefi -k /usr/src/linux`

## Wifi

+ [gentoo.org](https://wiki.gentoo.org/wiki/Wifi)
+ [w1.fi](https://w1.fi/cgit/hostap/plain/wpa_supplicant/README)  
+ [intel driver iwlwifi](https://wiki.gentoo.org/wiki/Iwlwifi)  
Install: `./kernel.sh -a wifi -k /usr/src/linux`

## Hardened

Ref: [ClipOS](https://docs.clip-os.org/clipos/kernel.html#kernel), [kernsec.org](https://kernsec.org/wiki/index.php/Kernel_Self_Protection_Project/Recommended_Settings).  
Install: `./kernel.sh -a harden -k /usr/src/linux`.  

Bellow is what my script enable or disable:  

```txt
CONFIG_AUDIT=y # AppArmor or SELinux will need.
CONFIG_IKCONFIG=n # No need .config available at runtime.
CONFIG_EXPERT=y
CONFIG_USER_NS=y # Chrome like browser, TOR can need this
CONFIG_SLUB_DEBUG=y
CONFIG_SLAB_MERGE_DEFAULT=n # Merging SLAB caches can make heap exploitation easier.
CONFIG_SLAB_FREELIST_RANDOM=y # Randomize allocator freelists
CONFIG_SLAB_FREELIST_HARDENED=y # Harden slab metadata
CONFIG_COMPAT_BRK=n # Enabling this would disable brk ASLR
CONFIG_GCC_PLUGINS=y # Enable GCC plugins, some of which are security-relevant;
CONFIG_GCC_PLUGIN_LATENT_ENTROPY=y
CONFIG_ARCH_MMAP_RND_BITS=32 # Use maximum number of randomized bit
CONFIG_CC_STACKPROTECTOR=y
CONFIG_CC_STACKPROTECTOR_STRONG=y # add -fstack-protector-strong to CFLAGS !
CONFIG_VMAP_STACK=y # thus making kernel stack overflows harder to exploit.
CONFIG_RETPOLINE=y # Protect against Spectre v2. GCC 7.3.0 or higher is required.
CONFIG_LEGACY_VSYSCALL_NONE=y # The vsyscall table is not required anymore by libc and is a fixed-position potential source of ROP gadgets.
CONFIG_X86_VSYSCALL_EMULATION=n # See above.
CONFIG_MICROCODE=y # Needed to benefit from microcode updates and thus security fixes
CONFIG_X86_MSR=y
CONFIG_KSM=n # Enabling this feature can make cache side-channel attacks such as FLUSH+RELOAD much easier to carry out.
CONFIG_DEFAULT_MMAP_MIN_ADDR=65536 # This should in particular be non-zero to prevent the exploitation of kernel NULL pointer bugs.
CONFIG_MTRR=y 
CONFIG_X86_PAT=y 
CONFIG_ARCH_RANDOM=y
CONFIG_X86_SMAP=y # Enable Supervisor Mode Access Prevention to prevent ret2usr exploitation techniques.
CONFIG_X86_INTEL_UMIP=y # Enable User Mode Instruction Prevention.
CONFIG_X86_INTEL_MPX=n # Deprecated in GCC 8 and will probably be dropped in GCC 9.
CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS=n # Are a promising feature but they are still not supported on current hardware.
CONFIG_SECCOMP=y
CONFIG_SECCOMP_FILTER=y
CONFIG_RANDOMIZE_BASE=y
CONFIG_RANDOMIZE_MEMORY=y
CONFIG_KEXEC=n
CONFIG_KEXEC_FILE=n
CONFIG_CRASH_DUMP=n
CONFIG_MODIFY_LDT_SYSCALL=n # Only increases the kernel attack surface.
CONFIG_BINFMT_MISC=n
CONFIG_COREDUMP=n # Core dumps can provide an attacker with useful information.
CONFIG_SYN_COOKIES=y 
CONFIG_TCG_TPM=n 
CONFIG_DEVMEM=n # The /dev/mem device should not be required by any user application nowadays.
CONFIG_DEVKMEM=n # Allows direct kernel memory writing (particularly useful for rootkits).
CONFIG_LEGACY_PTYS=n # Only modern
CONFIG_DEVPORT=n
CONFIG_RANDOM_TRUST_CPU=n # Do not rely exclusively on the hardware RNG provided by the CPU manufacturer to initialize Linux’s CRNG
CONFIG_IOMMU_SUPPORT=y
CONFIG_INTEL_IOMMU=y
CONFIG_INTEL_IOMMU_SVM=y
CONFIG_INTEL_IOMMU_DEFAULT_ON=y
CONFIG_PROC_KCORE=n
CONFIG_MAGIC_SYSRQ=n # This should only be needed for debugging.
CONFIG_DEBUG_KERNEL=y # Usefull even in production
CONFIG_DEBUG_VIRTUAL=y
CONFIG_STRICT_KERNEL_RWX=n # zfs fail to compile with this
CONFIG_DEBUG_WX=y # Check and report any dangerous memory mapping permissions,
CONFIG_DEBUG_FS=n
CONFIG_PANIC_ON_OOPS=y
CONFIG_PANIC_TIMEOUT=-1 # Prevent potential further exploitation of a bug by immediately panicking the kernel.
CONFIG_DEBUG_CREDENTIALS=y
CONFIG_DEBUG_NOTIFIERS=y
CONFIG_DEBUG_LIST=y
CONFIG_DEBUG_SG=y
CONFIG_SCHED_STACK_END_CHECK=y
CONFIG_PAGE_POISONING=n
CONFIG_SECURITY_DMESG_RESTRICT=y # Prevent unprivileged users from gathering information from the kernel log buffer via dmesg
CONFIG_PAGE_TABLE_ISOLATION=y # Protect over Meltdown
CONFIG_INTEL_TXT=n
CONFIG_HARDENED_USERCOPY=y # preventing classes of heap overflow exploits and information leaks.
CONFIG_HARDENED_USERCOPY_FALLBACK=n
CONFIG_SECURITY=y
CONFIG_HIBERNATION=n # Enabling this allows replacement of running kernel.
CONFIG_GCC_PLUGIN_RANDSTRUCT=n # Will cause "unsupported stack pointer realignment" errors with zfs-kmod
CONFIG_FORTIFY_SOURCE=n # spl fails to compile with the line '->count_objects callback exists
```

Specific to **Hardened source**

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

And voila, now you will have to be able to find the rest, look at the official [guide](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide) if trouble.

## ZFS

+ [gentoo.org](https://wiki.gentoo.org/wiki/ZFS)
+ [zfsonlinux 1](https://github.com/zfsonlinux/zfs-buildbot/blob/master/scripts/bb-build-linux.sh)
+ [zfsonlinux 2](https://github.com/zfsonlinux/zfs/issues/1757)
Install: `./kernel.sh -a zfs -k /usr/src/linux`

## Compile the kernel

    # make && make modules_install && make install

## Install Zfs

You have to found the version of zfs on archiso, to do this, return to archlinux side (Alt + left/right):

    # pacman -Q | grep zfs
      zfs-linux-lts 0.7.8...
      zfs-utils-common 0.7.8-....

Then we need spl, zfs-kmod and zfs version 0.7.8.

    # emerge -av =spl-0.7.8 =zfs-kmod-0.7.8 =zfs-0.7.8

If zfs 0.7.8 is not available on gentoo repo, install it from `ninjatools` ! `emerge -av spl::ninjatools zfs-kmod::ninjatools zfs::ninjatools`

It's important to keep the same version than archlinux for the install. After reboot, each time You have to compile the kernel, you must recompile `spl`, `zfs-kmod` and `zfs` in any version.

## Linux firmware

Install linux-firmware:

    # emerge -av linux-firmware

You can be happy, it was the hardest part.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/install-gentoo) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/bootloader) |
|:--------------------------------|--------------------------------:|
