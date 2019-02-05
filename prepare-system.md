We download stage3 of gentoo. Change directory, zfs is alrealy mount to `/mnt`:

    # cd /mnt

## Download the last stage3 

    # links https://www.gentoo.org/downloads/mirrors/

Choose a mirror preferably with `https` and go at:

    releases/amd64/autobuilds/

After it, you have the choice between:

    current-stage3-amd64-hardened or
    current-stage3-amd64-hardened+nomultilib

Personnaly, i prefer the nomultilib version, you can always make a chroot 32 bit later if need but the choice is your :)   
Choose one and download all the files that match ( .tar.xz , .tar.xz.CONTENTS , .tar.xz.DIGESTS , .tar.xz.DIGESTS.asc ) and quit with by pressing 'q'.

## Verify the stage3

Download the last gpg key of [Gentoo release](https://wiki.gentoo.org/wiki/Project:RelEng).  

    # gpg --recv-key 0x2D182910
    # gpg --verify stage3-amd64-*.DIGESTS.asc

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

    # awk '/SHA512 HASH/{getline;print}' stage3-amd64-*.tar.xz.DIGESTS.asc | sha512sum --check

```txt
stage3-amd64-*.tar.xz: OK
stage3-amd64-*.tar.xz.CONTENTS: OK
```

## Extract

    # tar xvJpf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner

You can now delete all files downloaded.

    # rm stage3*

## Mount boot

For encrypted system, umount flash device.

    # umount /tmp/usb

**BIOS:**

    # mount /dev/disk/by-id/ata-ST...-part2 /mnt/boot

**UEFI:**

    # mount -t vfat /dev/disk/by-id/usb...-part1 /mnt/boot

## Config files

Generate fstab with archlinux tool `genfstab`: 

    # genfstab -U -p /mnt | grep boot > /mnt/etc/fstab

Copy resolv.conf to use correct dns setting into gentoo chroot:

    # cp -L /etc/resolv.conf /mnt/etc/

## make.conf

You have to edit the `make.conf` to add content bellow:

    # vim /mnt/etc/portage/make.conf

```sh
# MAKEOPTS is equal to CPU CORE|Thread than you have,  
# Set '-j1' if you have only 2G RAM.
# If need see how munch CPU core you have, launch the command `nproc`
MAKEOPTS="-j2" 

# LANGUAGE, fr or en-US or en-GB, look
# /usr/portage/profiles/desc/l10n.desc for all possible value
L10N="fr" 

# GRUB, 'pc' for bios, 'efi-64' for uefi
GRUB_PLATFORMS="efi-64" 

# Later for Xorg
INPUT_DEVICES="libinput" 
```

# Configure emerge with gpg verification
Copy the default config file for the base gentoo repository.

    # mkdir --parents /mnt/etc/portage/repos.conf
    # cp /mnt/usr/share/portage/config/repos.conf /mnt/etc/portage/repos.conf/gentoo.conf

Modify the `/mnt/etc/portage/repos.conf/gentoo.conf`, add lines who doesn't exist:

```python
[DEFAULT]
sync-allow-hardlinks = yes

[gentoo]
sync-type = webrsync
#sync-type = rsync
sync-webrsync-verify-signature = true
auto-sync = yes
```

## Chroot to gentoo

    # cd 
    # gentoo-chroot /mnt
    # source /etc/profile

## Updates gentoo ebuild
It can take 10 min on my low-cost netbook.  

    # emaint sync --auto

## Finalyze emerge with gpg
You have to reedit the gentoo.conf:

    # vim /etc/portage/repos.conf/gentoo.conf

Modify the `sync-type`:

```txt
[gentoo]
#sync-type = webrsync
sync-type = rsync
```

Relaunch an update with rsync now, rsync will download only new files:

    # emaint sync --auto

Now than we have grab all the lastest ebuilds with a secure way, before recompile each packages, we have to finish to configure your CPU correctly.  

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/ZFS-system) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/install-gentoo) |
|:--------------------------------|--------------------------------:|
