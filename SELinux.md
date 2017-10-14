( This page is under construction !!!! )

## Targeted policy

We need change policy to targeted (work best with systemd for now).

    # vim /etc/selinux/config
      SELINUXTYPE=targeted

Add `dbus`, `audit`, `peer_perms`, `ubac` and `unconfined` to global USE flags:

    # vim /etc/portage/make.conf
      USE="... dbus audit peer_perms ubac unconfined"

And remove audit to glibc

    # echo "sys-libs/glibc -audit" > /etc/portage/package.use/glibc

Recompile selinux:
  
    # emerge -av selinux-base selinux-base-policy
    # emerge -avDN @world

And reboot the system

## Relabel system [ref](https://wiki.gentoo.org/wiki/SELinux/Installation):

So, normally, from `/etc/selinux/config`, we have:
+ `SELINUX=permissive` 
+ `SELINUXTYPE=targeted`

First, labelize `/dev` and `/lib64`.

    # mkdir /mnt/gentoo
    # mount -o bind / /mnt/gentoo

    # setfiles -r /mnt/gentoo /etc/selinux/targeted/contexts/files/file_contexts /mnt/gentoo/dev
    # setfiles -r /mnt/gentoo /etc/selinux/targeted/contexts/files/file_contexts /mnt/gentoo/lib64
    # umount /mnt/gentoo

Relabel the rest.

    # rlpkg -a -r -v

And when he terminate, look new permission with: `ls -lsZ /`.

    drwxr-xr-x. root root system_u:object_r:bin_t ... bin
    drwxr-xr-x. root root system_u:object_r:boot_t ... boot
    drwxr-xr-x. root root system_u:object_r:device_t ... dev
    ...

A context has form like: `User:Role:Type:Sensivity_Level`, the user `system_u` is a special SELinux user !  

Reboot again the system.

## SELinux user

We create an new `selinux_u` which belong to the (admin) roles `staff_r system_r sysadm_r`.

    # semanage user -a -R "staff_r system_r sysadm_r" selinux_u
    # cp /etc/selinux/targeted/contexts/users/staff_u /etc/selinux/targeted/contexts/users/selinux_u

And we use it for map our linux user:

    # semanage login -a -s selinux_u ninja

We give to the root the missing `system_r`.

    # semanage user -m -R "staff_r sysadm_r system_r" root

Change our new label.

    # restorecon -FR -v /home/ninja
    # restorecon -FR -v /root
  
## Booleans

Selinux contain a lot of booleans, look the list:

    # semanage boolean -l

You can enable or disable a boolean, but this state will not be save if you reboot, to make it persistent, use `setsebool`.

    # setsebool -P global_ssp on

The ptrace() system call allows one process to observe and control the execution of another process and change its memory and registers.  
Drop it:

    # setsebool -P allow_ptrace off

Systemd:

    # setsebool -P systemd_tmpfiles_manage_all on

## Audit service

    # systemctl start auditd
    # systemctl enable auditd

## Create your own modules lab

    # cd
    # mkdir selinux_mods && cd selinux_mods
    # cp /usr/share/selinux/targeted/include/Makefile ./

Create an minimal `mymods.te`.

    # echo "policy_module(mymods,1.0);" > mymods.te
    # make mymods.pp
    # semodule -i mymods.pp
    # semodule -l | grep mymods

We have create our first modules, we will improve it for the next.

# Test enforcing

    # setenforce 1

It seem to work in first time, but you can't do anything. back to permissive.

    # setenforce 0

## Fixing problems

Sometimes, AVC denial messages may not be logged when SELinux denies access making the task of debug impossible !!  
To temporarily disable `dontaudit`:
 
    # semodule -DB

To reenable this:

    # semodule -B

Else for list a `dontaudit` message, you can use `ausearch`:

    # ausearch --dontaudit 

## Search Errors

    # ausearch -m avc -ts today
    # ausearch -m avc -ts recent
    # aureport -a
    # audit2allow -w -a
    # audit2why < /var/log/audit/audit.log

Raw message in `/var/log/audit/auditd.log`

# Dont follow all content bellow for now !!

 \###################
 \#  DONT GO        #
 \#      BELLOW !!  #
 \###################


## Gen automactic rules

    # grep selinux_u /var/log/audit/audit.log |audit2allow -m szor_selinux_u > szor_selinux_u.te

### Troubleshoot

Use chcon if restorecon fail to relabel a directory:

    # chcon -v -R --type=stuff_t /home/ninja
    # chcon -v -R --role=stuff_r /home/ninja
    # chcon -v -R --user=stuff_u /home/ninja

## Module

Disable / Enable

    # semodule -d sudo
      SELinux: Context system_u:object_r:sudo_exec_t became invalid (unmapped)
      SELinux: Context selinux_u:staff_r:staff_sudo_t became invalid (unmapped)
      SELinux: Context selinux_u:sysadm_r:sysadm_r became invalid (unmapped)

    # semodule -e sudo
      SELinux: Context system_u:object_r:sudo_exec_t became valid (mapped)
      SELinux: Context selinux_u:staff_r:staff_sudo_t became valid (mapped)
      SELinux: Context selinux_u:sysadm_r:sysadm_r became valid (mapped)

Remove / Reinstall

    # semodule -r sudo
      SELinux: Context system_u:object_r:sudo_exec_t became invalid (unmapped)
      SELinux: Context selinux_u:staff_r:staff_sudo_t became invalid (unmapped)
      SELinux: Context selinux_u:sysadm_r:sysadm_r became invalid (unmapped)

    # semodule -i /usr/share/selinux/targeted/sudo.pp
      SELinux: Context system_u:object_r:sudo_exec_t became valid (mapped)
      SELinux: Context selinux_u:staff_r:staff_sudo_t became valid (mapped)
      SELinux: Context selinux_u:sysadm_r:sysadm_r became valid (mapped)

## Look how apply rule for module with audit2why

Restore label...

    # restorecon -FR -v /
    # semanage permissive -a sudo 

    # semanage permissive -d sudo
Add user to sudo.d:

    # echo "ninja ALL=(ALL) TYPE=sysadm_t ROLE=sysadm_r /bin/sh "> /etc/sudoers.d/ninja

Test if sudo work:

    $ sudo -i

If you need delete this user:

    # userdel -Z -r ninja
    # semanage login -d ninja
    # semanage user -d selinux_u

Create an new user:

    # useradd ninja -G wheel -s /bin/zsh
    # passwd ninja

### Permissive

    # semanage permissive -a sysadm_t
    # ausearch -r -m avc -ts today | audit2allow -M sysadm_cli
    # semodule -i sysadm_t
    # semanage permissive -d sysadm_cli

If semodule create an error, you need correct it and recreate the file:

    # make -f /usr/share/selinux/targeted/include/Makefile sysadm_cli.pe


Find them with `semodule -l`, for list the permissive domains: `semodule -l | grep permissive`.  
First, disable unnecessary domains:

    # semodule -d dracut lvm

Add somes permissive:

    # semanage permissive -a init_t

Look permissives domain with `semodule -l | grep permissive`
Remove a permissive domain with `# semanage permissive -d init_t`
Find domais name with `ps axZ` and `journalctl -xe`

### SELinux and mkinitramfs-ll [ref](https://wiki.gentoo.org/wiki/Knowledge_Base:Booting_SELinux_with_an_initramfs)

We still have to configure the boot now... The idea is to boot with `SELINUX=permissive` mode and enable `SELINUX=enforce` on initramfs. We'll done like this:

    # vim /etc/mkinitramfs-ll.conf
        bins="... setenforce setsebool"

    # vim /usr/share/mkinitramfs-ll/init
        
Relaunch mkinitramfs-ll.sh

    # mount /boot
    # mkinitramfs-ll.sh -k 4.9.24-hardened --luks --gpg --hook=zfs --extension=img --keymap=fr-latin9 --font=i14n

## ZFS Label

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
# make -f /usr/share/selinux/targeted/include/Makefile systemd_log.pp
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

## Update gcc

    # eselect gcc list
    # eselect gcc set <number gcc-7>
    # env-update && source /etc/profile
    # emerge -av libtool
    # revdep-rebuild --library libstdc++.so.6 -- --exclude gcc
    # emerge -av sys-devel/libtool sys-devel/llvm sys-devel/clang
    # emerge --ask --emptytree --verbose @system
    # emerge --ask --emptytree --verbose @world

## Sudo 

Sudo doesn't work and you will going crazy !  
After a few days of searching, i find these links:
+ [ref](https://superuser.com/questions/877967/sudo-fails-when-running-as-service#877993)
+ [Danwalsh](https://danwalsh.livejournal.com/76220.html)

Audit message:
```
type=SYSCALL msg=audit(XXX): arch=XXX syscall=59 success=yes exit=0...
type=SELINUX_ERR msg=audit(XXX): op=security_bounded_transition seresult=denied
oldcontext=selinux_u:sysadm_r:sysadm_t newcontext=selinux_u:sysadm_r:sysadm_suto_t
```
For resolv this, you have to:
+ enable user_write_removable boolean
+ write a module with the rule `typebounds`:

    # setsebool -P user_write_removable on
    # vim opensudo.te
      policy_module(opensudo,1.0);
      require {
        type sysadm_t;
        type sysadm_sudo__t;
        type removable_device_t;
        class blk_file {ioctl read getattr lock open}; 
      }
      typebounds sysadm_sudo_t sysadm_t;
      allow sysadm_t removable_device_t:blk_file {ioctl read getattr lock open};

And compile this:

    # make opensudo.pp
    # semodules -i opensudo.pp

If is concern systemd, you have to set NoNewPrivileges=true to the service file.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/configure) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/after) |
|:--------------------------------|--------------------------------:|
