## Enable Swap

Unencrypted: 

    # mkswap -f /dev/zvol/zfsforninja/swap
    # echo /dev/zvol/zfsforninja/swap none swap defaults 0 0 >> /etc/fstab

Crypted swap:

Cipher is sha256 or sha512, depend of what you have choice for your root:

    # echo "cryptswap /dev/zvol/zfsforninja/swap /dev/urandom swap,cipher=aes-xts-plain64:sha256,size=256,noearly" >> /etc/crypttab
    # echo "/dev/mapper/cryptswap none swap sw 0 0" >> /etc/fstab
    # systemctl daemon-reload
    # systemctl start systemd-cryptsetup@cryptswap.service

Enable the swap:

    # swapon -av

## Crypsetup, backup your header

If you have used crypsetup, we can backup the header just in case. You wont lost all your data.  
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

## Use Ram for compilation

If you own more than 4G of RAM, use in one part for compilation:

    # vim /etc/fstab
    tmpfs /var/tmp/portage tmpfs size=2G,uid=portage,gid=portage,mode=775,noatime 0 0

    # mount /var/tmp/portage
    # echo "PORTAGE_TMPDIR="/var/tmp/notmpfs" > /etc/portage/env/notmpfs.conf
    # mkdir /var/tmp/notmpfs
    # chown portage:portage /var/tmp/notmpfs 
    # chmod 775 /var/tmp/notmpfs 

Some apps need to be compiled into HDD, because it uses more than 2G of Ram or acl.

    # vim /etc/portage/package.env
        sys-apps/systemd notmpfs.conf
        dev-db/mongodb notmpfs.conf
        sys-devel/gcc notmpfs.conf
        dev-java/icedtea notmpfs.conf
        app-office/libreoffice notmpfs.conf


### Non-root X

Add video card into /etc/portage/package.accept_keyword/system.

    # vim /etc/portage/package.accept_keywords/system
    x11-drivers/xf86-video-nouveau
    x11-drivers/xf86-video-intel

    # emerge -uDNav xorg-server

### Sudo

    # emerge -av sudo
    # vim /etc/sudoers
    User_Alias ADMINS = <user>
    Defaults env_keep += "http_proxy https_proxy ftp_proxy rsync_proxy \  
    SSH_KEY_PATH SSH_AGENT_PID SSH_AUTH_SOCK"
    ADMINS ALL=(ALL) ALL

### Infinality-Ultimate

If you use Xorg, add some global into USE flag from make.conf:
    
    # vim /etc/portage/make.conf
    USE="X systemd udev infinality"

Emerge:

    # emerge -av eselect-infinality
    # emerge -av fontconfig-infinality infinality-ultimate-meta
    
Configure Fontconfig, find `52-infinality.conf` and remove all others flags:

    # eselect fontconfig list
    # eselect fontconfig enable <52-infinality-number>
    # eselect fontconfig disable <all others>

Configure Infinality

    # eselect infinality list
    # eselect infinality set <ultimate-free number>
    # eselect lcdfilter list
    # eselect lcdfilter set <ultimate number>


And we'll done with this.

### Emerge with GPG control.

    # emerge --ask app-crypt/gentoo-keys

    # vim /etc/portage/make.conf (uncomment line)
    FEATURES="webrsync-gpg"
    PORTAGE_GPG_DIR="/var/lib/gentoo/gkeys/keyrings/gentoo/release"

    # emerge --ask app-crypt/gnupg
    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --with-fingerprint --list-keys
    # gpg --homedir /var/lib/gentoo/gkeys/keyrings/gentoo/release --edit-key 0xDB6B8C1F96D8BF6D trust
    gpg > 4
    gpg > quit

### Add or remove  pentoo for security tools.

ADD:

    # mkdir /usr/local/pentoo 
    # emaint sync -r pentoo
    # ln -s /usr/local/pentoo/profiles/pentoo/base/package.accept_keywords/net-analyzer \
    /etc/portage/package.accept_keywords/

REMOVE:

    # rm /etc/portage/repos.conf/pentoo.conf

### Enable zfs.target

    # systemctl enable zfs.target


### Refs:

https://wiki.gentoo.org/wiki/Sakaki's_EFI_Install_Guide/Preparing_the_LUKS-LVM_Filesystem_and_Boot_USB_Key  
https://github.com/zfsonlinux/zfs/wiki/Ubuntu-16.04-Root-on-ZFS  
https://gitlab.com/cryptsetup/cryptsetup/wikis/FrequentlyAskedQuestions  
https://blogofterje.wordpress.com/2012/01/14/optimizing-fs-on-sd-card/  
and many many more...

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/SELinux) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/) |
|:--------------------------------|--------------------------------:|
