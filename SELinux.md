( This page is under construction !!!! )

## Audit service

    # systemctl start auditd
    # systemctl enable auditd

## Ralabel whole system, [ref](https://wiki.gentoo.org/wiki/SELinux/Installation):

So, if you don't have touch `/etc/selinux/config`, we have 
+ `SELINUX=permissive` 
+ `SELINUXTYPE=strict`

First, labelize `/dev` and `/lib64`.

    # mkdir /mnt/gentoo
    # mount -o bind / /mnt/gentoo

    # setfiles -r /mnt/gentoo /etc/selinux/strict/contexts/files/file_contexts /mnt/gentoo/dev
    # setfiles -r /mnt/gentoo /etc/selinux/strict/contexts/files/file_contexts /mnt/gentoo/lib64
    # umount /mnt/gentoo

Relabel the rest.

    # rlpkg -a -r

And when he terminate, look new permission with: `ls -lsZ /`.

    drwxr-xr-x. root root system_u:object_r:bin_t ... bin
    drwxr-xr-x. root root system_u:object_r:boot_t ... boot
    drwxr-xr-x. root root system_u:object_r:device_t ... dev
    ...

A context has form like: `User:Role:Type:Sensivity_Level`, the user `system_u` is a special SELinux user !  

## SELinux user

    # semanage user -a -R "staff_r system_r sysadm_r" selinux_u
    # cp /etc/selinux/strict/contexts/users/staff_u /etc/selinux/strict/contexts/users/selinux_u
    # semanage login -a -s selinux_u ninja
    # semanage login -m -s selinux_u root
    # restorecon -FR -v /home/ninja
    # restorecon -FR -v /root
  
Reboot the system.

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

## Create your own modules lab

    # cd
    # mkdir selinux_mymods && cd selinux_mymods
    # cp /usr/share/selinux/strict/include/Makefile ./

Create an minimal `mymods.te`.

    # echo "policy_module(mymods,1.0);" > mymods.te
    # make
    # semodule -i mymods.pp
    # semodule -l | grep mymods

We are create our first modules, the next will be more useful :)  

# Dont follow all content bellow for now !!

 ###################
 #  DONT GO        #
 #      BELLOW !!  #
 ###################


## Search Log

    # aureport -a 
    # ausearch -m avc |grep string

## Gen automactic rules

    # grep selinux_u /var/log/audit/audit.log |audit2allow -m szor_selinux_u > szor_selinux_u.te

## Configure SELinux before set enforcing mode

When SELinux is running in permissive mode, SELinux does not deny access, but denials are logged for actions that would have been denied if running in enforcing mode.  
If you enforce mode now, systemd will break, you need set a permissive domains.

**MLS mode**  
+ It's not recommanded to enable MLS when using X [ref](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/selinux_users_and_administrators_guide/mls).
+ MLS is currently still considered experimental in Gentoo
+ So we will stay on `strict` (for now)

### Troubleshoot

Use chcon if restorecon fail to relabel a directory:

    # chcon -v -R --type=stuff_t /home/ninja
    # chcon -v -R --role=stuff_r /home/ninja
    # chcon -v -R --user=stuff_u /home/ninja

## Sudo

Sudo is blocked by SELinux unless you are more lucky than me. We need create a module for authorize him.

    # semodule -l | grep sudo
    # semanage permissive -a sudo 
      Failed to resolve typepermissive statement at /var/lib/selinux/strict/tmp/modules/400/permissive_sudo/cil:1

Ok we have a useless module predefined, drop it, this will remove the special type sudo_t or the system..

    # semodule -r sudo

Recreate an empty sudo module:

    # cd /root/selinux_mymods
    # echo "policy_module(my_sudo,1.0);" > my_sudo.te
    # make sudo.pp
    # semodule -i my_sudo.pp

For enhance security, this module will contain a custom type: `sudo_exec_t` and a constrain for work only with our `selinux_u` user.

```
# vim my_sudo.te 
  policy_module(my_sudo,1.0);
  type sudo_exec_t;
  require {
      type sudo_exec_t;
      type sysadm_t;
      class file { rea
```

To check if our new type exist: `seinfo -t |grep sudo_exec_t`, and apply to `/usr/bin/sudo`

    # chcon -v --type=sudo_exec_t /usr/bin/sudo
    # ls -Z /usb/bin/sudo

Remove the old log file, we want read only our new policy appear.

    # cp /var/log/audit/audit.log /root/audit_10122017.log
    # cat >/var/log/audit/audit.log
    # systemctl start auditd


Gentoo install the modules in (selinux-base package), but contain only \*.if, then he has no type... :
    /usr/share/selinux/strict/include/admin/sudo

https://github.com/TresysTechnology/refpolicy/blob/794ed7efd0eca19d0353659a1ec9d4ef4e4b751c/policy/modules/admin/sudo.if

git clone https://github.com/TresysTechnology/refpolicy.git
cd /root/selinux_mymods
cp ../refpolicy/policy/modules/admin/sudo.\* ./
make sudo.pp
semodule -i sudo.pp

## Look how apply rule for module with audit2why

    # audit2why < /var/log/audit/audit.log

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

Reboot and set SELinux boolean.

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
