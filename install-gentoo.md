Update environment:

    # source /etc/profile && env-update

Updates ebuild
 
It can take 10 min on my low-cost netbook :), dont worry about ninjatools and pentoo repository error.

    # emerge-webrsync

### CFLAGS: REF - [CFLAGS](https://wiki.gentoo.org/wiki/Safe_CFLAGS) 
    
    # touch native.cc march.cc
    # gcc -fverbose-asm -march=native native.cc -S
    # grep march native.s
    options passed:    -D_GNU_SOURCE native.cc -march=core2 -mmmx -mno-3dnow
 
Replace core2 with you result:

    # gcc -fverbose-asm -march=core2 march.cc -S
    # sed -i 1,/options\ enabled/d march.s
    # sed -i 1,/options\ enabled/d native.s
    # diff march.s native.s
    20.21c20,21
    < # -mlong-double-80 -mmmx -mno-sse4 -mpush-args -mred-zone -msahf -msse
    ...
    ---
    > # -mlong-double-80 -mmmx -mpush-arg -mred-zone -msahf -msse -msse2 -msse3
    ...

Look on the first line the flag -mno-sse4, (prefix mno = disable sse4), i need enable it (prefix -m).

    # gcc -fverbose-asm -march=core2 -msse4 march.cc -S 
    # sed -i 1,/options\ enabled/d march.s
    # diff march.s native.s
    21c21
    < # -mlong-double-80 -mmmx -mpopcnt -mpush-args -mred-zone -msahf -msse
    < # -msse2 -msse3 -msse4 -msse4.1 -msse4.2 -mssse3 -mtls-direct-seg-refs
    ---
    > # -mlong-double-80 -mmmx -mpush-args -mred-zone -msahf -msse -msse2 -msse3
    > # -msse2 -msse3 -msse4.1 -mssse3 -mtls-direct-seg-refs

Now, 2 first lines, i need disable 'popcnt' and 'sse4.2' features.

    # gcc -fverbose-asm -march=core2 -msse4 -mno-popcnt -mno-sse4.2 march.cc -S 
    # sed -i 1,/options\ enabled/d march.s
    # diff march.s native.s
    
    <return nothing, it's good we have finally found !>

Now, in /etc/portage/make.conf: (always add -O2 pipe at the end)

    CFLAG="-march=core2 -msse4 -mno-popcnt -mno-sse4.2 -O2 pipe"
    
## Hardened sources.

Unmask hardened-sources, we going to install.

    # mkdir -p /etc/portage/package.unmask
    # echo "sys-kernel/hardened-sources" > /etc/portage/package.unmask/hardened-sources
    # emerge -av sys-kernel/hardened-sources

If you have an error when you try to install hardened-source like `make.profile is not a symlink`, you need to reselect `hardened+nomultilib` profile.

    # eselect profile list
    # eselect profile set (number of hardened+nomultilib)
    # source /etc/profile && env-update
    # emerge -av sys-kernel/hardened-sources

Emerge you favorite editor file (vim, nano, emacs...).

    # emerge -av app-editors/vim

### SELinux. [ref](https://wiki.gentoo.org/wiki/SELinux/Installation)

Next, install checkpolicy, policycoreutils and SELinux.

    # emerge -avl checkpolicy policycoreutils
    # FEATURES="-selinux" emerge -l selinux-base
    # FEATURES="-selinux -sesandbox" emerge -l selinux-base
    # FEATURES="-selinux -sesandbox" emerge selinux-base-policy

### Emerge the world.

Emerge the first world, we need remove `eudev` too: 
Open a new window with tmux - Ctrl + a + c. 

    # gentoo-chroot /mnt
    # source /etc/profile && env-update 
    # emerge --unmerge eudev
    # emerge --ask --update --deep --newuse @world 

And back to previous window - Ctrl + a + p.

### Trouble 

During world install, if Bash fail to compile because `/lib64/libreadline file format not recognied`, simply reinstall readline.

    # emerge -av sys-libs/readline
    # emerge --ask --update --deep --newuse @world 

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/prepare-system) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/kernel) |
|:--------------------------------|--------------------------------:|
