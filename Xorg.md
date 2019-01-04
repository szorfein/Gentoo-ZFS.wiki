## Mesa

You need add flags supported by your graphic card for compile mesa.
+ [nouveau](https://nouveau.freedesktop.org/wiki/InstallNouveau/#recompilation)
+ [intel](https://wiki.gentoo.org/wiki/Intel)

Examples:
+ old nvidia GT8600 (yaa), i could add `gallium gles1 gles2 llvm dri vdpau osmesa egl gbm`.
+ Intel Z36xxx/Z37xxx (gen7/7.5): `dri3 d3d9 gles2 gallium llvm vulkan opencl egl vaapi gbm`

You should do some research here, add compile flags and reinstall `mesa`.

## Xorg [ref](https://wiki.gentoo.org/wiki/Non_root_Xorg)

Add somes global use flags to `/etc/portage/make.conf`.

    $ sudo vim /etc/portage/make.conf
      USE="... xcb xkb X"

Install xorg-server

    $ sudo emerge -uDNav xorg-server

Once emerge finish, change some permission:

    $ sudo chown -v :input /usr/bin/Xorg
    $ sudo chmod -v g+s /usr/bin/Xorg

Add our user to group video:

    $ sudo usermod -a -G video ninja

## Desktop manager

Install your favorite desktop manager. `i3-gaps` for me.

    $ sudo emerge -av i3-gaps i3lock xhost

Procedure with my [dots](https://github.com/szorfein/dotfiles/wiki/i3-gaps)

## Configs

Like we use libinput, you have to copy one file:

    # cp /usr/share/X11/xorg.conf.d/40-libinput.conf /etc/X11/xorg.conf.d/

You can write somes config file into `/etc/X11/xorg.conf.d/`, i put just somes example:

### French keyboard

Automaticaly if `systemd` is compiled with `xkb`:

    # setxkbmap fr

Or manually:

    # vim /etc/X11/xorg.conf.d/00-keyboard.conf
      Section "InputClass"
        Identifier "system-keyboard"
        MatchIsKeyboard "on"
        Option "KkbLayout" "fr"
        Option "XkbModel" "pc105"
        Option "XkbVariant" "latin9_suneadkeys"
      EndSection

### Video card (intel):

    # vim 20-modesetting.conf
      Section "Device"
        Identifier "Intel Graphics"
        Driver "modesetting"
        Option "AccelMethod" "glamor"
        Option "DRI" "3"
        BusID "PCI:0:2:0"
      EndSection

### Touchpad for laptop

Install too:

    # emerge --ask x11-misc/xdotool x11-misc/wmctrl

And edit `40-libinput.conf` where you found keyword `touchpad`:

    # vim /etc/X11/xorg.conf.d/40-libinput.conf
      Section "InputClass"
        Identifier "libinput touchpad catchall"
        MatchIsTouchpad "on"
        MatchDevicePath "/dev/input/event*"
        Driver "libinput"
	    Option "Tapping" "True"
	    Option "TappingDrag" "True"
      EndSection

## Start

To start xorg, switch on a normal user if it's not alrealy the case:

    # su ninja

Create a little file `~/.xinitrc`:

    $ echo "exec i3" >> ~/.xinitrc

And xorg should start with `startx`.

## Troubleshooting

### Xorg refuse to start.

    # tail -n 15 ~/.local/share/xorg/Xorg.1.log
      (EE) modeset(0): drmSetMaster failed: Permission denied

Xorg try to load a wrong driver, you need configs files into `/etc/X11/xorg.conf.d/`, at least for a `Device section`.  

### Undefined symbol with intel, modesetting driver

You have to write a little file:

    # vim /etc/X11/xorg.conf.d/01modules.conf
    Section "Module"
      Load "fb"
      Load "vbe"
      Load "shadow"
      Load "glamoregl"
    EndSection

`startx` should work.

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/configure) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/after) |
|:--------------------------------|--------------------------------:|
