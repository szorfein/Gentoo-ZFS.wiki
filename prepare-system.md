We download stage3 of gentoo. Change directory, zfs is alrealy mount to `/mnt`:

    # cd /mnt

## Download the last stage3 

    # links https://www.gentoo.org/downloads/mirrors/

After it, just choose a profile between hardened or hardened-nomultilib, depend if you whish use wine or not :)

+ multilib profile: `current-stage3-amd64-hardened/stage3-amd64-hardened-*.tar.xz`    
+ no multilib: `current-stage3-amd64-hardened+nomultilib/stage3-amd64-hardened+nomultilib-*.tar.xz`

If you want control the checksum and gpg signature, download too:  

+ stage3-amd64-hardened+nomultilib-\*.tar.bz2.DIGESTS  
+ stage3-amd64-hardened+nomultilib-\*.tar.bz2.DIGESTS.asc  

For download a .asc file with w3m, Shift + s and save buffer to `<file name>`.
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

Only look `Good signature` here, you can compare fingerprint [here](https://www.gentoo.org/downloads/signatures/).

The checksums: 

    # awk '/SHA512 HASH/{getline;print}' stage3-amd64-*.tar.bz2.DIGESTS.asc | sha512sum --check

```txt
stage3-amd64-*.tar.bz2: OK
stage3-amd64-*.tar.bz2.CONTENTS: OK
```

## Extract

    # tar xpf stage3-*.tar.{bz2,xz} --xattrs-include='*.*' --numeric-owner

Delete files download with pullstage.

    # rm stage3*

## Mount boot

For encrypted system, umount flash device.

    # umount /tmp/usb

**BIOS:**

    # mount /dev/disk/by-id/ata-ST...-part2 /mnt/boot

**UEFI:**

    # mount -t vfat /dev/disk/by-id/usb...-part2 /mnt/boot

## Config files

Generate fstab with archlinux tool `genfstab`: 

    # genfstab -U -p /mnt | grep boot > /mnt/etc/fstab

Copy resolv.conf to use correct dns setting into gentoo chroot:

    # cp -L /etc/resolv.conf /mnt/etc/

## make.conf

You have to edit the `make.conf` now, try to keep a minimal config bellow:

    # vim /mnt/etc/portage/make.conf

```sh
COMMON_FLAGS="-march=native -O2 -pipe"
CFLAGS="${COMMON_FLAGS}"
CXXFLAGS="${COMMON_FLAGS}"
FCFLAGS="${COMMON_FLAGS}"
FFLAGS="${COMMON_FLAGS}"

# MAKEOPTS is equal to CPU CORE|Thread than you have, set '-j1' if you have only 2G RAM.
MAKEOPTS="-j2" 

# LANGUAGE, fr or en-US or en-GB, look
# /usr/portage/profiles/desc/l10n.desc for all possible value
L10N="fr" 

# 'pc' for bios, 'efi-64' for uefi
GRUB_PLATFORMS="efi-64" 

INPUT_DEVICES="libinput" 

# Python settings update to 01-03-2019
PYTHON_TARGETS="python2_7 python3_6"
PYTHON_SINGLE_TARGET="python3_6"
```

+ List of use flag possible are in `/mnt/usr/portage/profile/use.desc`.  

## Chroot

Finally chroot, open a terminal multiplexer and launch my script :)

    # cd /
    # tmux (or screen if you prefer)
    # gentoo-chroot /mnt

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/ZFS-system) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/install-gentoo) |
|:--------------------------------|--------------------------------:|
