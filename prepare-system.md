We download stage3 of gentoo. Change directory, zfs is alrealy mount to `/mnt`:

    # cd /mnt

## Download and control

For the stage 3, i have make somes alias command: `pullstage-xxx`, choose your favorite text web browser and download the last stage3-amd64-hardened+nomultilib-YYYYMMDD.tar.bz2.

    # pullstage3-w3m or pullstage-links or pullstage-lynx or pullstage-elinks

If you want control the checksum and gpg signature, download too:  

+ stage3-amd64-hardened+nomultilib-\*.tar.bz2.DIGESTS  
+ stage3-amd64-hardened+nomultilib-\*.tar.bz2.DIGESTS.asc  

For download a .asc file with w3m, Shift + s and save buffer to `<file name>`
    
    # sha512sum stage3-amd64-<release>.tar.bz2

Compare signature with file in stage3-amd64-*.bz2.DIGESTS 

    # gpg --recv-key 0xBB572E0E2D182910
    # gpg --verify stage3-amd64-*.tar.bz2.DIGESTS.asc

```
  gpg: Signature made Fri 05 Dec 2014 02:42:44 AM CET
  gpg:                using RSA key 0xBB572E0E2D182910
  gpg: Good signature from "Gentoo Linux Release Engineering (Automated Weekly Release Key) <releng@gentoo.org>" [unknown]
  gpg: WARNING: This key is not certified with a trusted signature!
  gpg:          There is no indication that the signature belongs to the owner.
  Primary key fingerprint: 13EB BDBE DE7A 1277 5DFD  B1BA BB57 2E0E 2D18 2910
```

Only look `Good signature` here, you can compare fingerprint [here](https://www.gentoo.org/downloads/signatures/)

## Extract

    # tar xvjpf stage3-*.tar.bz2 --xattrs

Delete files download with pullstage.

    # rm stage3*

## Mount boot

For encrypted system, umount flash device.

    # umount /tmp/usb

**BIOS:**

    # mount /dev/disk/by-id/ata-ST...-part2 /mnt/boot

**UEFI:**

    # mkdir -p /mnt/boot/efi
    # mount -t vfat /dev/disk/by-id/usb...-part2 /mnt/boot/efi

## Config files

Generate fstab with archlinux tool `genfstab`: 

    # genfstab -U -p /mnt | grep boot > /mnt/etc/fstab

Clone my repository for copy config files, it contains the profile for use systemd and selinux and others thing. 

    # cd /mnt/root
    # git clone https://github.com/szorfein/Gentoo-ZFS.git

Copy files:

    # cp -L /etc/resolv.conf /mnt/etc/
    # cp -pr /mnt/root/Gentoo-ZFS/minimal-gentoo/* /mnt/

## make.conf

Control somes variable of the `/mnt/etc/portage/make.conf` file:

    # vim /mnt/etc/portage/make.conf

```sh
MAKEOPTS="-j3" # set '-j1' if you have only 2G RAM.
LINGUAS="fr fr_FR" # set you language
L10N="fr" 
GRUB_PLATFORMS="pc" # 'pc' for bios, 'efi-64' for uefi
INPUT_DEVICES="libinput" # add 'synaptics' if you use a touchpad.
```

+ List of use flag possible are in `/mnt/usr/portage/profile/use.desc`.  
+ List for LINGUAS,L10N,VIDEO\_CARD,CPU\_FLAGS\_x86 and INPUT\_DEVICES (and many more) are into `/mnt/usr/portage/profile/desc/`.

**CFLAGS and CPU_FLAGS_X86:** We configure in next chapter.

## Global use flags

Always into make.conf, you need uncomment lines bellow, depend of if you use encryption or not. The content may change but the file from repository is more up-to-date.

**Non Encryption:**
    
```
# Only secure system but not encrypted
USE="-* pam tcpd pax_kernel hardened nls unicode xtpax xattr \
  ssl acl openssl gpg cracklib zlib lz4 ncurses"
```

**Encryption:**

```
# For secure and encrypted system
USE="-* pam tcpd pax_kernel hardened nls unicode xtpax xattr \
  ssl acl cryptsetup gcrypt openssl gpg cracklib urandom zlib lz4 \
  ncurses device-mapper gnupg"
```

## Chroot

Finally chroot, open a terminal multiplexer and launch my script :)

    # cd /
    # tmux (or screen if you prefer)
    # gentoo-chroot /mnt

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/ZFS-system) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/install-gentoo) |
|:--------------------------------|--------------------------------:|
