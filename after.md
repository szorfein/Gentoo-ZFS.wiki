### Enable Swap

Unencrypted: 

    # mkswap -f /dev/zvol/zfsforninja/swap
    # echo /dev/zvol/zfsforninja/swap none swap defaults 0 0 >> /etc/fstab

Crypted swap:

Cipher is sha256 or sha512, depend of what you have choice for your root:

    # echo "cryptswap /dev/zvol/zfsforninja/swap /dev/urandom swap,cipher=aes-xts-plain64:sha256,size=256" >> /etc/crypttab
    # systemctl daemon-reload
    # systemctl start systemd-cryptsetup@cryptswap1.service
    # echo /dev/mapper/cryptswap none swap defaults 0 0 >> /etc/fstab

Enable the swap:

    # swapon -av

### SELinux, [ref](https://wiki.gentoo.org/wiki/SELinux/Installation):

We don't have enable SELinux for now, but we'll do it now...  
So, if you don't have touch `/etc/selinux/config`, we have `SELINUX=permissive` and `SELINUXTYPE=strict`.

    # mkdir /mnt/gentoo
    # mount -o bind / /mnt/gentoo

    # setfiles -r /mnt/gentoo /etc/selinux/strict/contexts/files/file_contexts /mnt/gentoo/dev
    # setfiles -r /mnt/gentoo /etc/selinux/strict/contexts/files/file_contexts /mnt/gentoo/lib64
    # umount /mnt/gentoo

Relabel all the system:

    # rlpkg -a -r

And when he have finish, look what he have do with: `ls -lsZ /`.

    drwxr-xr-x. root root system_u:object_r:bin_t ... bin
    drwxr-xr-x. root root system_u:object_r:boot_t ... boot
    drwxr-xr-x. root root system_u:object_r:device_t ... dev
    ...

A context has form like: User:Role:Type:Sensivity_Level, the user is a special SELinux user !  
You need to match the different mountpoint with `zfs` and `rootcontext` setting, cause by default, all mountpoint are `none`.

    # zfs list -o name,mountpoint,rootcontext

        zfsforninja         /newroot        none     
        zfsforninja/ROOT    none            none     
        zfsforninja/bin     /newroot/bin    none     
        ...

I put what i have done, your mountpoint may be different, be carreful.

ZFS:

    # zfs set rootcontext="system_u:object_r:default_t" zfsforninja
    # zfs set rootcontext="system_u:object_r:default_t" zfsforninja/ROOT
    # zfs set rootcontext="system_u:object_r:root_t" zfsforninja/ROOT/gentoo
    # zfs set rootcontext="system_u:object_r:bin_t" zfsforninja/bin
    # zfs set rootcontext="system_u:object_r:home_root_t" zfsforninja/home
    # zfs set rootcontext="staff_u:object_r:user_home_dir_t" zfsforninja/home/ninja
    # zfs set rootcontext="root:object_r:user_home_dir_t" zfsforninja/home/root
    # zfs set rootcontext="system_u:object_r:usr_t" zfsforninja/opt
    # zfs set rootcontext="system_u:object_r:usr_t" zfsforninja/usr
    # zfs set rootcontext="system_u:object_r:portage_ebuild_t" zfsforninja/usr/portage
    # zfs set rootcontext="system_u:object_r:src_t" zfsforninja/usr/src
    # zfs set rootcontext="system_u:object_r:var_t" zfsforninja/var
    # zfs set rootcontext="system_u:object_r:var_t" zfsforninja/var/cache
    # zfs set rootcontext="system_u:object_r:tmp_t" zfsforninja/var/tmp

Edit your fstab too if you use encryption:

    # vim /etc/fstab
    system_u:object_r:boot_t

Reboot and set SELinux boolean.

    # setsebool -P global_ssp on

Define an SELinux user:

    # semanage login -a -s staff_u ninja
    # restorecon -R -F /home/ninja

### Use Ram for compilation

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

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/configure) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/) |
|:--------------------------------|--------------------------------:|
