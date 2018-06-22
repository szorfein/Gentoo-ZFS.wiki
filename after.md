## Enable ZFS service

    # systemctl enable zfs.target
    # systemctl enable zfs-import-cache
    # systemctl enable zfs-mount
    # systemctl enable zfs-import.target

You can turn off some feature than you don't use like sharesmb, sharenfs, dedup, etc...

    # zfs set sharenfs=off zfsforninja
    # zfs set sharesmb=off zfsforninja

Dedup is nice but requiere a nice cpu and consume many RAM too, i don't need for my little netbook:

    # zfs set dedup=off zfsforninja

## Enable swap [ref: github](https://github.com/zfsonlinux/zfs/wiki/Ubuntu-17.10-Root-on-ZFS#step-7-configure-swap)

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

## Sudo

    # visudo

```
User_Alias      ADMINS = ninja
Defaults env_keep += "ftp_proxy http_proxy https_proxy no_proxy"
ADMINS ALL=(ALL) ALL
ADMINS ALL=(ALL) NOPASSWD: /usr/bin/systemctl poweroff,/usr/bin/systemctl reboot,/usr/bin/emerge-webrsync
```

You can disable root login too, just verify than sudo work fine before disable root:

    $ sudo passwd -l root

And if you need to enable root:

    $ sudo passwd root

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

## Emerge with GPG control [ref: gentoo](https://wiki.gentoo.org/wiki/Handbook:AMD64/Working/Features#Validated_Gentoo_repository_snapshots)

    # emerge --ask app-crypt/gentoo-keys

    # vim /etc/portage/make.conf
      FEATURES="webrsync-gpg"
      PORTAGE_GPG_DIR="/var/lib/gentoo/gkeys/keyrings/gentoo/release"

Clear the sync-uri variable from `gentoo.conf`:

    # vim /etc/portage/repos.conf/gentoo.conf
      [gentoo]
      sync-type = webrsync
      sync-uri =

Emerge gnupg:

    # emerge --ask app-crypt/gnupg

Use gpg to accept the correct gentoo key:

    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --with-fingerprint --list-keys

Official keys are [here](https://wiki.gentoo.org/wiki/Project:RelEng#Keys)

    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --edit-key 0xDB6B8C1F96D8BF6D trust
      gpg > 4
      gpg > quit

And start update with: `emerge-webrsync`

## Add or remove  pentoo for security tools

Add repo to `/etc/portage/repos.conf/pentoo`

    $ sudo vim /etc/portage/repos.conf/pentoo

```
[pentoo]
location = /usr/local/pentoo
sync-type = git
sync-uri = https://github.com/pentoo/pentoo-overlay.git
auto-sync = no
```

Then, create the directory:

    $ sudo mkdir /usr/local/pentoo 

Sync it:

    $ sudo emaint sync -r pentoo

And create two symbolic link:

    $ sudo ln -s /usr/local/pentoo/profiles/pentoo/base/package.accept_keywords/net-analyzer /etc/portage/package.accept_keywords/
    $ sudo ln -s /usr/local/pentoo/profiles/pentoo/base/package.use/dev-ruby /etc/portage/package.use/

You can install their package metasploit as follow:

    $ sudo emerge -av metasploit::pentoo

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
