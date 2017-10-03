## Download stage3 of gentoo.

Change directory, zfs is alrealy mount to /mnt:

    # cd /mnt

Download stage 3 with command: `pullstage3` and choose the last stage3-amd64-hardened+nomultilib-YYYYMMDD.tar.bz2.

    # pullstage3-w3m or pullstage-links or pullstage-lynx or pullstage-elinks

If you want to control the checksum and gpg signature, download too:  

+ stage3-amd64-hardened+nomultilib-*.tar.bz2.DIGESTS  
+ stage3-amd64-hardened+nomultilib-*.tar.bz2.DIGESTS.asc  

For download a .asc file with w3m, Shift + s and save buffer to: <NameOfChoice>**
    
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

## Extract stage3.

    # tar xvjpf stage3-*.tar.bz2 --xattrs

Delete files download with pullstage.

    # rm stage3*

## Export and reimport our zpool.

Change directory before:

    # cd

**Non encrypted device:**

    # zpool export zfsforninja
    # zpool import -d /dev/disk/by-id -R /mnt zfsforninja

**For encrypted:**

We rename our devices now, we change our zfs_enc to UUID value.  
Export our zpool and create a variable UUID as bellow.

    # zpool export zfsforninja
    # cryptsetup luksClose zfs_enc
    # UUID=$(cryptsetup luksUUID /dev/disk/by-id/ata-ST...)

Look if our variable contain been something.

    # echo $UUID
    # gpg -d /tmp/usb/key.gpg 2>/dev/null | cryptsetup --key-file=- \
    luksOpen /dev/disk/by-id/ata-ST9500*****_******** $UUID
    # zpool import -R /mnt zfsforninja

And we've done with rename.

    # zpool status
        pool: zfsforninja
        state: ONLINE
        ...
            zfsforninja 
                xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx ONLINE 0 0 0

Remount our boot partition on new system: 

    # umount /tmp/usb

**BIOS:**

    # mount /dev/disk/by-id/ata-ST...-part2 /mnt/boot

**UEFI:**

    # mkdir -p /mnt/boot/efi
    # mount -t vfat /dev/disk/by-id/usb...-part2 /mnt/boot/efi


## Configurations needed before chroot.

Generate fstab with archlinux tool 'genfstab': 

    # genfstab -U -p /mnt | grep boot > /mnt/etc/fstab

Clone my repository for copy config files (else emerge will complain about dependencies :))

    # cd /mnt/root
    # git clone git://github.com/szorfein/Gentoo-ZFS.git

Copy files:

    # cp -L /etc/resolv.conf /mnt/etc/
    # cp -pr /mnt/root/Gentoo-ZFS/minimal-gentoo/* /mnt/

Control some variables from /mnt/etc/portage/make.conf:

    # vim /mnt/etc/portage/make.conf
    MAKEOPTS="-j3" # set '-j1' if you have only 2G RAM.
    LINGUAS="fr fr_FR" # set you language
    L10N="fr" 
    GRUB_PLATFORMS="pc" # 'pc' for bios, 'efi-64' for uefi
    INPUT_DEVICES="evdev" # add 'synaptics' for laptop.

List of USE into /usr/portage/profile/use.desc.  
List of LINGUAS,L10N,VIDEO_CARD,CPU_FLAGS_x86 and INPUT_DEVICES (and many more) are into /usr/portage/profile/desc/

**CFLAGS:** We configure CFLAGS in next step.

**Non Encryption:** Need uncomment 2 lines:
    
    # vim /mnt/etc/portage/make.conf
        USE="-* pam tcpd pax_kernel hardened nls unicode xtpax xattr \
        ssl acl openssl gpg cracklib zlib lz4 ncurses"

**Encryption:** Need uncomment 3 lines:

    # vim /mnt/etc/portage/make.conf
        # For secure and encrypted system
        USE="-* pam tcpd pax_kernel hardened nls unicode xtpax xattr \
        ssl acl cryptsetup gcrypt openssl gpg cracklib urandom zlib lz4 \
        ncurses device-mapper gnupg"

### Chroot

Finally chroot, launch my script :)

    # cd /
    # tmux (or screen if you prefer ( highty recommend before chroot ))
    # gentoo-chroot /mnt

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/ZFS-system) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/install-gentoo) |
|:--------------------------------|--------------------------------:|
