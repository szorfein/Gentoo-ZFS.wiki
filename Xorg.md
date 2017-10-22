## Mesa

You need add flags supported by your graphic card for compile mesa.
+ [nouveau](https://nouveau.freedesktop.org/wiki/InstallNouveau/#recompilation)
+ [intel](https://wiki.gentoo.org/wiki/Intel)

Examples:
+ old nvidia GT8600 (yaa), i could add `gallium gles1 gles2 llvm dri vdpau osmesa egl gbm`.
+ Intel Z36xxx/Z37xxx (gen7/7.5): `dri3 d3d9 gles2 gallium llvm vulkan opencl egl vaapi gbm`

You should do some research here, add compile flags and reinstall `mesa`.

## Xorg [ref](https://wiki.gentoo.org/wiki/Non_root_Xorg)

Xorg must be compile with `suid` for work with selinux.

    # echo "x11-base/xorg-server suid" >> /etc/portage/package.use/xorg-server

Add somes global use flags to `/etc/portage/make.conf`.

    $ sudo vim /etc/portage/make.conf
      USE="... xcb xkb X truetype"

Add driver for **your** video card into `/etc/portage/package.accept_keywords/system`.

    $ sudo vim /etc/portage/package.accept_keywords/system
      x11-drivers/xf86-video-nouveau
      x11-drivers/xf86-video-intel

    $ sudo emerge -uDNav xorg-server

Add linux user to group `input`, `video`.

    $ sudo usermod -a -G input,video ninja

Relauch an `emerge world` for new use flags.

    $ sudo emerge -avDN @world

The last command has normally install `sec-policy/selinux-xserver` but if the module is not automatically install...

    $ sudo semodule -i /usr/share/selinux/targeted/xserver.pp
    $ sudo semodule -i /usr/share/selinux/targeted/wm.pp

This module install new boolean too, look `semanage boolean -l |grep X`, we'll enable somes.

    $ sudo setsebool -P allow_polyinstantiation on
    $ sudo setsebool -P xserver_object_manager on
    $ sudo setsebool -P xserver_sysadm_login on
    $ sudo setsebool -P user_direct_mouse on

Relabel the system, boolean have enable new types.

    $ sudo rlpkg -a -r -v

## Desktop manager

**I3 dont work with Selinux for now with normal user, it work as root only, i look for write a custom policy**

**Gnome is probably the best supported wm for selinux (is the case on Fedora, Red Hat at least)**

Install your favorite desktop manager. `i3-gaps` for me.

    $ sudo emerge -av i3-gaps i3lock xhost

Procedure with my [dots](https://github.com/szorfein/dotfiles/wiki/i3-gaps)

## Configs

You can write somes config file into `/etc/X11/xorg.conf.d/`, i put just somes example:

French keyboard:

    # vim 00-keyboard.conf
      Section "InputClass"
        Identifier "system-keyboard"
        MatchIsKeyboard "on"
        Option "KkbLayout" "fr"
        Option "XkbModel" "pc105"
        Option "XkbVariant" "latin9_suneadkeys"
      EndSection

Video card (intel):

    # vim 20-modesetting.conf
      Section "Device"
        Identifier "Intel Graphics"
        Driver "modesetting"
        Option "AccelMethod" "glamor"
        Option "DRI" "3"
        BusID "PCI:0:2:0"
      EndSection

Touchpad for laptop:

    # vim 50-synaptics.conf
      Section "InputClass"
        Identifier "touchpad catchall"
        Driver "synaptics"
        MatchIsTouchpad "on"
        MatchDevicePath "/dev/input/event*"
        Option "TapButton1" "1"
        Option "TapButton2" "3"
        Option "TapButton3" "2"
        Option "VertEdgeScroll" "on"
        Option "VertTwoFingerScroll" "on"
        Option "HorizEdgeScroll" "on"
        Option "CoastingSpeed" "0"
      EndSection

Or you can test automatic configuration if it doesn\'t work:

    # X -configure
    # mv /root/xorg.conf.new /etc/X11/xorg.conf

## Troubleshooting

### Xorg refuse to start.

    # tail -n 15 ~/.local/share/xorg/Xorg.1.log
      (EE) modeset(0): drmSetMaster failed: Permission denied

Xorg try to load a wrong driver, you need configs files into `/etc/X11/xorg.conf.d/`, at least for a `Device section`.  

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/SELinux) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/after) |
|:--------------------------------|--------------------------------:|
