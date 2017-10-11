( This page is under construction !!!! )

## SELinux [ref](https://wiki.gentoo.org/wiki/SELinux/Installation)

Next, install checkpolicy, policycoreutils and SELinux.

    # emerge -avl checkpolicy policycoreutils
    # FEATURES="-selinux" emerge -l selinux-base
    # FEATURES="-selinux -sesandbox" emerge -l selinux-base
    # FEATURES="-selinux -sesandbox" emerge selinux-base-policy

If package `libsemanage` fail to compile, u have to relaunch it.

## Launch service

    # systemctl start auditd
    # systemctl enable auditd

## SELinux, [ref](https://wiki.gentoo.org/wiki/SELinux/Installation):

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

Edit your fstab too if you use encryption and add `rootcontext=system_u:object_r:boot_t`:

    # vim /etc/fstab
    UUID=<uuid value> /boot ext4 rw,noatime,nodiratime,noauto,block_validity,delalloc,barrier,user_xattr,acl,rootcontext=system_u:object_r:boot_t 0 2

Reboot and set SELinux boolean.

    # reboot
    # setsebool -P global_ssp on

## Crate you own policy

    # cd ~
    # mkdir szor-selinux
    # cp /usr/share/selinux/strict/include/Makefile ./
    # vim szor.te
      policy_module(szor,1.0)
      type szor_t;
    # make
    # semodule -i szor.pp
    # semodule -l 

## Create a new SELinux user

    # semanage user -a -R "staff_r system_r sysadm_r" selinux_u
    # cp /etc/selinux/strict/contexts/users/staff_u /etc/selinux/strict/contexts/users/selinux_u
    # semanage login -a -s selinux_u ninja
    # semanage login -m -s selinux_u root
    # restorecon -FR -v /home/ninja
    # restorecon -FR -v /root
  
Log out & log back.

## Search Log

    # aureport -a 
    # ausearch -m avc |grep string

## Gen automactic rules

    # grep selinux_u /var/log/audit/audit.log |audit2allow -m szor_selinux_u > szor_selinux_u.te

## Sudo doesn't work :-(

We will enhance our module for authorize this.

## Configure SELinux before set enforcing mode

When SELinux is running in permissive mode, SELinux does not deny access, but denials are logged for actions that would have been denied if running in enforcing mode.  
If you enforce mode now, systemd will break, you need set a permissive domains.

**MLS mode**  
+ It's not recommanded to enable MLS when using X [ref](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/selinux_users_and_administrators_guide/mls).
+ MLS is currently still considered experimental in Gentoo
+ So we will stay on `strict` (for now)

## Disabling PTRACE

The ptrace() system call allows one process to observe and control the execution of another process and change its memory and registers.  
We use boolean with: 

    # setsebool -P deny_ptrace on

### User and sudo

    # semanage user -m -R "staff_r sysadm_r system_r" root

And reset a password !

    # passwd ninja

After make your account, apply SELinux rules to your directory:


Log out and log back.

### Troubleshoot

Use chcon if restorecon fail to relabel a directory:

    # chcon -v -R --type=stuff_t /home/ninja
    # chcon -v -R --role=stuff_r /home/ninja
    # chcon -v -R --user=stuff_u /home/ninja

Sudo risk to be blocked by SELinux:
    
    # journalctl -xe
        ...audit: SELINUX_ERR op=security_bounded_transition seresult=denied oldcontext=SELinux_user_u:sysadm_r:sysadm_t newcontext=SELinux_user_u:sysadm_r:sysadm_suto_t

### Sudo

Add user to sudo.d:

    # echo "ninja ALL=(ALL) TYPE=sysadm_t ROLE=sysadm_r /bin/sh "> /etc/sudoers.d/ninja

Test if sudo work:

    $ sudo -i

If you need delete this user:

    # userdel -Z -r ninja
    # semanage login -d ninja
    # semanage user -d SELinux_user_u

Create an new user:

    # useradd ninja -G wheel -s /bin/zsh
    # passwd ninja


### Permissive

    # semanage permissive -a sysadm_t
    # ausearch -r -m avc -ts today | audit2allow -M sysadm_cli
    # semodule -i sysadm_t
    # semanage permissive -d sysadm_cli

If semodule create an error, you need correct it and recreate the file:

    # make -f /usr/share/selinux/strict/include/Makefile sysadm_cli.pe


Find them with `semodule -l`, for list the permissive domains: `semodule -l | grep permissive`.  
First, disable unnecessary domains:

    # semodule -d dracut lvm

Add somes permissive:

    # semanage permissive -a init_t

Look permissives domain with `semodule -l | grep permissive`
Remove a permissive domain with `# semanage permissive -d init_t`
Find domais name with `ps axZ` and `journalctl -xe`

Test if it passes:

    # setenforce 1

If the system work, you're ready for enable this mode. If all is break, simply reboot :)

### SELinux and mkinitramfs-ll [ref](https://wiki.gentoo.org/wiki/Knowledge_Base:Booting_SELinux_with_an_initramfs)

We still have to configure the boot now... The idea is to boot with `SELINUX=permissive` mode and enable `SELINUX=enforce` on initramfs. We'll done like this:

    # vim /etc/mkinitramfs-ll.conf
        bins="... setenforce setsebool"

    # vim /usr/share/mkinitramfs-ll/init
        
Relaunch mkinitramfs-ll.sh

    # mount /boot
    # mkinitramfs-ll.sh -k 4.9.24-hardened --luks --gpg --hook=zfs --extension=img --keymap=fr-latin9 --font=i14n

## Troubleshoot

If when you are logged to user: `id -Z` print bad context like: `system_u:system_r:initrc_1` instead of `staff_u:staff_r:staff_t` for example.

Look journal:
```
pam_unix(login:session): session opened for user ninja by LOGIN(uid=0)
AVC avc: denied { create } for pid=1120 comm="systemd-logind" name="1000" scontext=system_u:system_r:init_t tcontext=user_u:object_r:user_runtime_t tclass=dir permissive=1
AVC avc: denied { relabelto } for pid=1120 comm="systemd-logind" name="/" dev="tmpfs" ino=11080 scontext=system_u:system_r:init_t tcontext=user_u:object_r:user_runtime_t tclass=dir permissive=1
```
You need so create a new module for authorize this:
```
# grep user_u /var/log/audit/audit.log |audit2allow -m systemd_log > systemd_log.te
# make -f /usr/share/selinux/strict/include/Makefile systemd_log.pp
# semodule -i systemd_log.pp
```
And normally, your user log a correct context now after a log back.

**Your Log file contain old entry**

A simple reset of log file will help

    # cat >/var/log/audit/audit.log
    # systemctl start auditd

**Bad Character** You need rebuild somes library:
```
# emerge -av ncurses slang
# revdep-rebuild --library libncurses.so.5
# revdev-rebuild --library libslang.so.1
```

### Syntax error at token constrain


### Update gcc

    # eselect gcc list
    # eselect gcc set <number gcc-7>
    # env-update && source /etc/profile
    # emerge -av libtool
    # revdep-rebuild --library 'libstdc++.so.6' -- --exclude gcc
    # emerge -av sys-devel/libtool sys-devel/llvm sys-devel/clang
    # emerge --ask --emptytree --verbose @system
    # emerge --ask --emptytree --verbose @world


| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/configure) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/after) |
|:--------------------------------|--------------------------------:|
