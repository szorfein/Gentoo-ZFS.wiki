# Introduction

About this wiki, i assume than:  

+ You have boot on my custom iso and we're ready to start else look on [start page]((https://github.com/szorfein/Gentoo-ZFS).
+ You have a little knowledge of linux or you must are very VERY motivated for have a clean system :).
+ And you must have somes time, follow this tutorial takes a few hours.

### Prepare the ground.

Ok, we start on a black screen and the shell awaits us :).  

### Keyboard.

For non english, change your keyboard layout.

    # loadkeys fr

### Network.

Control that network work with a little `ping`.

    # ping -c 2 gentoo.org
        PING gentoo.org
        64 bytes from www.gentoo.org
        ...
        2 packets transmitted, 2 received, 0% packet loss, time 1001ms
    

If you have 100% packet loss,  
it will be necessary to identify your network card. This command line will help you: `

    # ip a
        1: lo <LOOPBACK,UP,LOWER_UP> ...
        ...
        2: enp3s0
        ...
        3: wlp5s2

Ethernet card start with enpXXX and wifi wlpXXX.  
In my case, my ethernet card has name enp3s0 and wifi card: wlp5s2.

For Ethernet card, try with dhcpcd:

    # dhcpcd enp3s0

Or manually with ip tools:

    # ip link set enp3s0 up
    # ip addr add 192.168.1.2/24 broadcast 192.168.1.255 dev enp3s0
    # ip route add default via 192.168.1.1

For wifi:

    # wifi-menu wlp2s0
---
Your absolutly need a working connection for the next chapters, if you don't, post an [issue](https://github.com/szorfein/Gentoo-ZFS/issues).

### Date.

For than download work, the system date must be up to date.

    # date

If the date is not exact, it must be done manually.  
date has format MMDDhhmmYYYY

    # date 091811482017

If you have changed the date, you must restart tor service.

   # systemctl restart tor

| [< Home](https://github.com/szorfein/Gentoo-ZFS/wiki) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/part-2-device-management) |
|:--------------------------------|--------------------------------:|
