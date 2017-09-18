## Step 5 - Populate the new system with stage3 gentoo. 

5.1 - Change directory, zfs is alrealy mount to /mnt:

    # cd /mnt
t
5.2 - Download stage 3 with command `pullstage3` alias and choose the last stage3-amd64-hardened+nomultilib-YYYYMMDD.tar.bz2.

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

5.3 - Delete files download with pullstage.

    # rm stage3*

## Step 6 - Export, import pool.
6.1 - Change directory before:

    # cd

6.2 - Non Encrypted device:

    # zpool export zfsforninja
    # zpool import -d /dev/disk/by-id -R /mnt zfsforninja

6.2 - Encrypted file system:
We rename device mapper now (<code>zpool status</code> for look actual name), we replace 'zfs_enc' with UUID value).  
Create a variable UUID as bellow.

    # zpool export zfsforninja
    # cryptsetup luksClose zfs_enc

    # UUID=$(cryptsetup luksUUID /dev/disk/by-id/ata-ST...)

Look if our variable contain something.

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

## Step 7 - Mount boot partition now: 
7.1 - If you have encrypted your system, umount your flash device.

    # umount /tmp/usb

7.2 - BIOS no encrypted:

    # mount /dev/disk/by-id/ata-ST...-part2 /mnt/boot



7.2 - Single Disk UEFI:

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


| [< Home](https://github.com/szorfein/Gentoo-ZFS/wiki/part-2-device-management) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/part-4-configure) |
|:--------------------------------|--------------------------------:|
