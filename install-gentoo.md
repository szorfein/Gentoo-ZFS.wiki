## CPU flags [ref](https://wiki.gentoo.org/wiki/GCC_optimization)
The full list of supported flags can be found with cat /proc/cpuinfo but we have to install app-portage/cpuid2cpuflags to find those used by gentoo:

    # emerge -av app-portage/cpuid2cpuflags
    # cpuid2cpuflags
      CPU_FLAGS_X86: mmx mmxext sse sse2 sse3 sse4_1 ssse3

And add the result to /etc/portage/make.conf

    # echo 'CPU_FLAGS_X86="mmx mmxext sse sse2 sse3 sse4_1 ssse3"' >> /etc/portage/make.conf

## CFLAGS and other options - [ref](https://wiki.gentoo.org/wiki/Safe_CFLAGS) 
Find the arch of your cpu.

    # gcc -c -Q -march=native --help=target | grep march
        -march=     silvermont

Create two files, they will serve us to find the good options.

    # touch native.cc march.cc
    # gcc -fverbose-asm -march=native native.cc -S

Compile them, replace `march` with the result above.
 
    # gcc -fverbose-asm -march=silvermont march.cc -S
    # sed -i 1,/options\ enabled/d march.s
    # sed -i 1,/options\ enabled/d native.s
    # diff march.s native.s
     
```txt
< # -maccumulate-outgoing-args -maes -malign-stringops -mcx16
---
> # -maccumulate-outgoing-args -malign-stringops -mcx16 -mfancy-math-387
```

We compare the two lines, look `-maes` on the first line. Not present on second line, we need disable it, replace `-m` with `-mno-`.  We do it until the ouput return nothing.

    # gcc -fverbose-asm -march=silvermont -mno-aes march.cc -S
    # sed -i 1,/options\ enabled/d march.s
    # diff march.s native.s

```txt
< # -mpclmul -mpopcnt -mpush-args -mred-zone -msahf -msse -msse2 -msse3
- - -
> # -mpclmul -mpopcnt -mprfchw -mpush-args -mrdrnd -mred-zone -msahf -msse
```

The intruder is `-mprfchw` on second line which is enable, we add on a first line.

    # gcc -fverbose-asm -march=silvermont -mno-aes -mprfchw march.cc -S
    # sed -i 1,/options\ enabled/d march.s
    # diff march.s native.s

```txt
< # -mpclmul -mpopcnt -mprfchw -mpush-args -mred-zone -msahf -msse -msse2
- - -
> # -mpclmul -mpopcnt -mprfchw -mpush-args -mrdrnd -mred-zone -msahf -msse
```

Now, this is `-mrdrnd`...

    # gcc -fverbose-asm -march=silvermont -mno-aes -mprfchw -mrdrnd march.cc -S
    # sed -i 1,/options\ enabled/d march.s
    # diff march.s native.s

If output return nothing, gratz, you have finally found !!!

I'll add result to the `/etc/portage/make.conf` with `-O2 -pipe` always.

    # echo 'COMMON_FLAGS="-march=silvermont -mno-aes -mprfchw -mrdrnd -O2 -pipe"' >> /etc/portage/make.conf

Voila, the cpu is now correctly configured.

## Others CFlags

GCC need additionnal tricks, especially to limit the behavior of [Meltown & Spectre](https://meltdownattack.com/), or limit attack based on the stack, etc...

According this [post](https://developers.redhat.com/blog/2018/03/21/compiler-and-linker-flags-gcc/). We can add some **SAFE** (tested) flags to gcc like:
+ `-D_FORTIFY_SOURCE=2` run-time buffer overflow detection
+ `-fstack-protector-strong`, stack smashing protector
+ `-Wl,-z,defs`, detect and reject underlinking
+ `-Wl,-z,now`, disable lazy binding

But do not enable all the flags of the earth, some may make the system unstable. Do not add `-fpie -Wl,-pie` globally too, many packages wont compile with this enable.  
Enable a flags is an experimental feature.  

So in my case, the CFLAGS line is like this:

```sh
COMMON_FLAGS="-march=silvermont -mno-aes -mprfchw -mrdrnd -O2 -pipe -fstack-protector-strong -fno-plt -Wl,-z,now"
```

## Gentoolkit

Install gentoolkit, it's going to help us very soon:

    # emerge -av gentoolkit

We will add some use flags with this tool:

**If use cryptsetup**, add the cryptsetup use flag:

    # euse -E cryptsetup

**For all**:

    # euse -E urandom pie audit

## Choose the right profile

You can install my custom repository [ninjatools](https://github.com/szorfein/ninjatools), i've combine hardened and systemd profile if you whish use it.

    # mkdir -p /usr/local/ninjatools
    # wget -P /etc/portage/repos.conf/ https://raw.githubusercontent.com/szorfein/ninjatools/master/ninjatools.conf

Next, we need `git` with `curl` support, be proud with `>` or `>>` symbols, there are differents :).

    # euse -p dev-vcs/git -E curl
    # echo 'CURL_SSL="openssl"' >> /etc/portage/make.conf
    # emerge -av dev-vcs/git

And we sync our repository:

    # emaint sync --repo ninjatools
    # eselect profile list
      [46]  ninjatools:hardened/17.0/no-multilib/systemd (stable) *
      [47]  ninjatools:hardened/17.0/systemd (stable) 

Activate a profile with (nomultilib here):

    # eselect profile set 46

## Gentoo sources

Install the kernel source with `symlink`:

    # echo "sys-kernel/gentoo-sources symlink" > /etc/portage/package.use/gentoo-sources
    # emerge -av --oneshot sys-kernel/gentoo-sources

## Add RAM to help compile

If you own more than 4G of RAM (like 8G, it's a good start), we will use one part for compile, it will go more fast.

    # vim /etc/fstab
        tmpfs /var/tmp/portage tmpfs size=4G,uid=portage,gid=portage,mode=755,noatime 0 0

    # mount /var/tmp/portage

Next, we create a `notmpfs` directory to compile programs which consume many time AND memory on the disk.

    # mkdir /etc/portage/env
    # echo 'PORTAGE_TMPDIR="/var/tmp/notmpfs"' > /etc/portage/env/notmpfs.conf
    # mkdir /var/tmp/notmpfs
    # chown portage:portage /var/tmp/notmpfs
    # chmod 775 /var/tmp/notmpfs

And we add some big program to the list:

    # echo 'www-client/chromium notmpfs.conf' >> /etc/portage/package.env
    # echo 'sys-devel/gcc notmpfs.conf' >> /etc/portage/package.env
    # echo 'sys-devel/llvm notmpfs.conf' >> /etc/portage/package.env
    # echo 'sys-devel/clang notmpfs.conf' >> /etc/portage/package.env
    # echo 'media-libs/mesa notmpfs.conf' >> /etc/portage/package.env

Later, you will add firefox or chromium here too... Generaly, if a program compile during more than 30 min, he go in the list.

## Emerge the world.

Emerge the first world, i recommend you to use tmux here:

    # tmux

And press Ctrl + a + c, it will create a new tab.  

    # gentoo-chroot /mnt
    # source /etc/profile && env-update 
    # emerge --ask --update --deep --newuse --with-bdeps=y @world 

Back to previous tab - Ctrl + a + p.  
When install finish (it takes some time), delete older packages with:

    # emerge -av --depclean
    # eclean -d distfiles

On the next step, we going to compile the kernel :)

## Troubleshouting 

During world install, if Bash fail to compile because `/lib64/libreadline file format not recognied`, simply reinstall readline.

    # emerge -av sys-libs/readline
    # emerge --ask --update --deep --newuse @world 

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/prepare-system) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/kernel) |
|:--------------------------------|--------------------------------:|
