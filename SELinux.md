( This page is under construction !!!! )

## Targeted policy

We need change `SELINUXTYPE` to targeted (work best with systemd for now).

    # vim /etc/selinux/config
      SELINUXTYPE=targeted

Add `dbus`, `audit`, `peer_perms`, `ubac` and `unconfined` to global USE flags:

    # vim /etc/portage/make.conf
      USE="... dbus audit peer_perms ubac unconfined"

Remove audit from glibc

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

We create a new `selinux_u` which belong to the (admin) roles `staff_r system_r sysadm_r`.

    # semanage user -a -R "staff_r system_r sysadm_r" selinux_u
    # cp /etc/selinux/targeted/contexts/users/staff_u /etc/selinux/targeted/contexts/users/selinux_u

And we use it for map our linux user:

    # semanage login -a -s selinux_u ninja

We give to the root the missing `system_r`.

    # semanage user -m -R "staff_r sysadm_r system_r" root

Change our new label.

    # restorecon -FR -v /home/ninja
    # restorecon -FR -v /root
  
Add our user to sudoers.

    # echo "ninja ALL=(ALL) TYPE=sysadm_t ROLE=sysadm_r ALL"> /etc/sudoers.d/ninja

## Booleans

Selinux contain a lot of booleans, look the list:

    # semanage boolean -l

The booleans are here to avoid writing policy. You can enable or disable a boolean, but this state will not be save if you reboot, to make it persistent, use `setsebool`.

    # setsebool -P global_ssp on

The ptrace() system call allows one process to observe and control the execution of another process and change its memory and registers.  
Disable it:

    # setsebool -P allow_ptrace off

Systemd:

    # setsebool -P systemd_tmpfiles_manage_all on

Sudo:

    # setsebool -P secure_mode on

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

## Test enforcing

    # setenforce 1

It seem to work in first time, but you can't do anything. back to permissive.

    # setenforce 0

## Search Errors

To research error, we have somes tools like `ausearch`, `aureport`, `sesearch`.

    # ausearch -m avc -ts today
    # ausearch -m avc -ts recent
    # ausearch -m AVC,USER_AVC,SELINUX_ERR,USER_SELINUX_ERR -i
    # aureport -a
    # audit2allow -w -a

Raw message in `/var/log/audit/auditd.log`.  
To find how write a policy, look with `audit2why`;

    # audit2why < /var/log/audit/audit.log

## Fixing problems

Sometimes, AVC denial messages may not be logged when SELinux denies access making the task of debug impossible !!  
To temporarily disable `dontaudit`:
 
    # semodule -DB

To reenable this:

    # semodule -B

Else for list a `dontaudit` message, you can use `ausearch`:

    # ausearch --dontaudit 

## Relabel manually

Use chcon if restorecon fail to relabel a directory:

    # chcon -v -R --type=stuff_t /home/ninja
    # chcon -v -R --role=stuff_r /home/ninja
    # chcon -v -R --user=stuff_u /home/ninja

To make the security context changes permanent, use `semanage fcontext`.

    # semanage fcontext -a -t httpd_sys_content_t -r "s0-s0:c1" "/srv/backend1(/.*)?"

## Modules

Here, you can disable somes unnecessary in this case:

    # semodule -d dracut lvm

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

## Permissive

Before write a new policy, you can test if is really nessessary with `semanage permissive`.  
So per example, a proccess seem blocked, you list them with `ps -auxZ` and you want test `sysadm_t` and `init_t`.

    # semanage permissive -a sysadm_t
    # semanage permissive -a init_t

For list the permissive domains: `semodule -l | grep permissive`.  
When you have finish to test, remove this permissive:

    # semanage permissive -d sysadm_t  
    # semanage permissive -d init_t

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

**Your Log file contain old entry**

A simple reset of log file will help

    # cat "" >/var/log/audit/audit.log
    # systemctl start auditd

## Update gcc

    # eselect gcc list
    # eselect gcc set <number gcc-7>
    # env-update && source /etc/profile
    # emerge -av libtool
    # revdep-rebuild --library libstdc++.so.6 -- --exclude gcc
    # emerge -av sys-devel/libtool sys-devel/llvm sys-devel/clang
    # emerge --ask --emptytree --verbose @system
    # emerge --ask --emptytree --verbose @world

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/configure) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/after) |
|:--------------------------------|--------------------------------:|
