
## Enable swap

**Unencrypted:** 

    # mkswap -f /dev/zvol/zfsforninja/swap
    # echo /dev/zvol/zfsforninja/swap none swap defaults 0 0 >> /etc/fstab

**Crypted swap:**

Cipher is sha256 or sha512, depend of what you have choice for your root:

    # echo "cryptswap /dev/zvol/zfsforninja/swap /dev/urandom swap,cipher=aes-xts-plain64:sha256,size=256,noearly" >> /etc/crypttab
    # echo "/dev/mapper/cryptswap none swap sw 0 0" >> /etc/fstab
    # systemctl daemon-reload
    # systemctl start systemd-cryptsetup@cryptswap.service

Enable the swap:

    # swapon -av

## Cryptsetup, backup your header [ref: archlinux](https://wiki.archlinux.org/index.php/Dm-crypt/Device_Encryption#Manual_backup_and_restore)

If you have a encryption setup, we can backup the header just in case. You wont lost all your data because the header is damaged !.  
First Determine the key size:

    # cryptsetup luksDump /dev/mapper/dm-0 | grep Payload
      Payload offset: 4040

Second, determine sector size of your device:

    # fdisk -l /dev/disk/by-id/ata-... | grep Sector
       512 bytes / 512 bytes

Finally, dump that with dd:

    # dd if=/dev/disk/by-id/ata-... of=header-save.img bs=512 count=4040

TODO: encrypt header with gpg:

For Restore it:

    # dd if=header-save.img of=/dev/disk/by-id/ata-... bs=512 count=4040

Of course, a bad value here break all your device then be careful :)

## Emerge with GPG control

    # emerge --ask app-crypt/gentoo-keys

    # vim /etc/portage/make.conf (uncomment line)
      FEATURES="webrsync-gpg"
      PORTAGE_GPG_DIR="/var/lib/gentoo/gkeys/keyrings/gentoo/release"

    # emerge --ask app-crypt/gnupg
    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --with-fingerprint --list-keys
    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --edit-key 0xDB6B8C1F96D8BF6D trust
    gpg > 4
    gpg > quit

## Add or remove  pentoo for security tools

ADD:

    # mkdir /usr/local/pentoo 
    # emaint sync -r pentoo
    # ln -s /usr/local/pentoo/profiles/pentoo/base/package.accept_keywords/net-analyzer \
    /etc/portage/package.accept_keywords/

REMOVE:

    # rm /etc/portage/repos.conf/pentoo.conf

## Enable zfs.target

    # systemctl enable zfs.target

## Troubleshooting

<!--
### Refs

https://wiki.gentoo.org/wiki/Sakaki's_EFI_Install_Guide/Preparing_the_LUKS-LVM_Filesystem_and_Boot_USB_Key  
https://github.com/zfsonlinux/zfs/wiki/Ubuntu-16.04-Root-on-ZFS  
https://gitlab.com/cryptsetup/cryptsetup/wikis/FrequentlyAskedQuestions  
https://blogofterje.wordpress.com/2012/01/14/optimizing-fs-on-sd-card/  
and many many more...
-->

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/Xorg) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/privacy) |
|:--------------------------------|--------------------------------:|
