Update environment:

    # source /etc/profile && env-update

Updates ebuild
 
It can take 10 min on my low-cost netbook :), dont worry about ninjatools and pentoo repository error.

    # emerge-webrsync

## Configure your cpu flag [ref](https://wiki.gentoo.org/wiki/GCC_optimization)

The full list can be found with `cat /proc/cpuinfo` but we Install app-portage/cpuid2cpuflags:

    # emerge -av app-portage/cpuid2cpuflags
    # cpuid2cpuflags
        CPU_FLAGS_X86: mmx mmxext sse sse2 sse3 sse4_1 ssse3

And add the result to /etc/portage/make.conf

    # echo "CPU_FLAGS_X86="mmx mmxext sse sse2 sse3 sse4_1 ssse3" >> /etc/portage/make.conf

## Find -march and other options - [ref](https://wiki.gentoo.org/wiki/Safe_CFLAGS) 
    
    # gcc -c -Q -march-native -help=target | grep march
        -march= core2

    # vim /etc/portage/make.conf
        CFLAGS="-march=core2 -O2 -pipe"

For further optimize:

    # gcc -### -march=native /usr/include/stdlib.h
        ...
        COLLECT_GCC_OPTIONS=
            ...
            "-march=core2" -mmx -mno-3dnow -msse -msse3 -msse3 -mno-see4a ...

The result shows you everything that is enable or disable, everything begins with `-mxxx` means enable and `-mno-xxx disable`. In theory, we could add everything on the `CFLAGS=` line but sure sure this is useful.

For more explains, go to [gentoo](https://wiki.gentoo.org/wiki/GCC_optimization).

## Hardened sources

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

## SELinux [ref](https://wiki.gentoo.org/wiki/SELinux/Installation)

Next, install checkpolicy, policycoreutils and SELinux.

    # emerge -avl checkpolicy policycoreutils
    # FEATURES="-selinux" emerge -l selinux-base
    # FEATURES="-selinux -sesandbox" emerge -l selinux-base
    # FEATURES="-selinux -sesandbox" emerge selinux-base-policy

## Emerge the world.

Emerge the first world, we need remove `eudev` too: 
Open a new window with tmux - Ctrl + a + c. 

    # gentoo-chroot /mnt
    # source /etc/profile && env-update 
    # emerge --unmerge eudev
    # emerge --ask --update --deep --newuse @world 

When install finish, delete older packages.

    # emerge -av --depclean
    # eclean -d distfiles

And back to previous window - Ctrl + a + p.

### Trouble 

During world install, if Bash fail to compile because `/lib64/libreadline file format not recognied`, simply reinstall readline.

    # emerge -av sys-libs/readline
    # emerge --ask --update --deep --newuse @world 

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/prepare-system) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/kernel) |
|:--------------------------------|--------------------------------:|
