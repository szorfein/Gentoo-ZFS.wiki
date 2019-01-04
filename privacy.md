Unfortunately, this is a big subject, i can't abord all features of privacy tools, i just talk about the minimun to enable.

## Randomize mac address

Install `macchanger`, after it, we create a systemd service.

    # emerge -av macchanger
    # vim /etc/systemd/system/macspoof@.service

```
[Unit]
Description=macchanger on %I
Wants=network-pre.target
Before=network-pre.target
BindsTo=sys-subsystem-net-devices-%i.device
After=sys-subsystem-net-devices-%i.device

[Service]
ExecStart=/usr/bin/macchanger -r %I
Type=oneshot

[Install]
WantedBy=multi-user.target
```

Now, you can enable service for network cards (wifi and/or ethernet). `ip a|grep BROAD|awk '{print $2}'` to find them. You will have a new random MAC address on each boot.

    # systemctl enable macspoof@eth0.service
    # systemctl enable macspoof@wlp2s0.service

## TOR

TOR can be build with minimun use flag: `seccomp` and `tor-hardening`, don't compile `asm` with openssl, that add bad algo NIST on tor, detail on [stribika](https://stribika.github.io/2015/01/04/secure-secure-shell.html).

    # echo "net-vpn/tor seccomp tor-hardening" > /etc/portage/package.use/tor
    # emerge -av tor
   
You need `obfs4proxy` too.

    # emerge -av obfs4proxy

So, you need a bridge [here](https://bridges.torproject.org/options), choice in advanced option, pluggable transport -\> obfs4 then `Get Brigdes`.

You receive a list like this:

```
obfs4 12.11.33.133:9443 65B5BCEIJFIJIE333JIJ3I3J38C20A252F2ABBB2 cert=iJMOEGJiej+jgoijeEIGJi/gjII/gjiOIJRGjmozjmogjzoiOIJMOIZJGBOZIGOZIOOIii iat-mode=0
obfs4 211.255.244.77:9443 01OIJFOJ1OI444O2I4O24IO4I22O2O2O2J3JO2I0 cert=E1/GieoigIEigjiEIJGIEOIoemieiogOMIHZHGIHihgh/oijmIJIEELEL+THIELljil/qa iat-mode=0
obfs4 33.123.14.133:33746 1OI1OIJ4IJFOIJGOI2JOGJ2OII4OGJ4O2JGO4IO2 cert=AIojoirjgIIRJGORIJGOppijg+jgOIJoirgiJOIj/ijgorjOJGRJirmgjmahabbaOAII21 iat-mode=1
```

Edit `/etc/tor/torrc` and just prefix each lines with `Bridge`.

```
Bridge obfs4 12.11.33.133:9443 65B5BCEIJFIJIE333JIJ3I3J38C20A252F2ABBB2 cert=iJMOEGJiej+jgoijeEIGJi/gjII/gjiOIJRGjmozjmogjzoiOIJMOIZJGBOZIGOZIOOIii iat-mode=0
Bridge obfs4 211.255.244.77:9443 01OIJFOJ1OI444O2I4O24IO4I22O2O2O2J3JO2I0 cert=E1/GieoigIEigjiEIJGIEOIoemieiogOMIHZHGIHihgh/oijmIJIEELEL+THIELljil/qa iat-mode=0
Bridge obfs4 33.123.14.133:33746 1OI1OIJ4IJFOIJGOI2JOGJ2OII4OGJ4O2JGO4IO2 cert=AIojoirjgIIRJGORIJGOppijg+jgOIJoirgiJOIj/ijgorjOJGRJirmgjmahabbaOAII21 iat-mode=1
```
You must add too:

```
UseBridges 1
ClientTransportPlugin obfs4 exec /usr/bin/obfs4proxy
Sandbox 0 # don't work with ClientTransportPlugin
```

Others options, look my [torrc](https://raw.githubusercontent.com/szorfein/dotfiles/master/etc/tor/torrc)

Enable service

    # systemctl enable tor

If you want to know more about configure tor, look on [gentoo](https://wiki.gentoo.org/wiki/Tor)

## Dnscrypt-proxy

    # echo "net-dns/dnscrypt-proxy filecaps" > /etc/portage/package.use/dnscrypt-proxy
    # emerge -av dnscrypt-proxy

Edit the `resolv.conf`

    # vim /etc/resolv.conf

```
nameserver 127.0.0.1
nameserver ::1
options edns0 single-request-reopen
```

Edit the config too to support DNSSEC:

    # vim /etc/dnscrypt-proxy/dnscrypt-proxy.toml

```
require_dnssec = true
require_nolog = true
require_nofilter = true
```

Set a fallback resolver

```txt
fallback_resolver = '1.1.1.1:53'
```
The proxy under tor:

```txt
proxy = "socks5://127.0.0.1:9050"
```

Service is ready to start: 

    # systemctl enable dnscrypt-proxy
    # systemctl start dnscrypt-proxy

<!--
## Unbound

Start emerge unbound.

    # emerge -av unbound

For resolve DNS query for localhost, edit `/etc/resolvconf.conf` and uncomment `name_server=127.0.0.1`.

    # vim /etc/resolvconf.conf
      name_server=127.0.0.1

Donwload last root hint and adserver list:

    # curl -o /etc/unbound/root.hints https://www.internic.net/domain/named.cache
    # curl -o /etc/unbound/adserver https://pgl.yoyo.org/adservers/serverlist.php?hostformat=unbound&showintro=0&startdate%5Bday%5D=&startdate%5Bmonth%5D=&startdate%5Byear%5D=&mimetype=plaintext

Include theses files in config under `server`:

    # vim /etc/unbound/unbound.conf
      server:
        root-hints: "/etc/unbound/root.hints"
        include: "/etc/unbound/adservers"

Add dnscrypt-proxy in `forward-zone` with localport configure in the previous chapter:

    # vim /etc/unbound/unbound.conf
      server:
        do-not-query-localhost: no
      forward-zone: 
        name: "."
        forward-zone: 127.0.0.1@50101

If you have follow this wiki from scratch, you use netctl as network setting. We should add a line for point dns query to localhost. Add on last line:

    # vim /etc/netctl/<interface>-<AP>
      ...
      DNS=('127.0.0.1')

Start service:

    # systemctl enable unbound
    # systemctl start unbound

Additionnal settings, see also:
+ [archlinux](https://wiki.archlinux.org/index.php/Unbound#Forwarding_queries)
+ [calomel](https://calomel.org/unbound_dns.html)
-->
## Privoxy 

Install privoxy:

    # echo "net-proxy/privoxy fast-redirects client-tags threads" > /etc/portage/package.use/privoxy
    # emerge -av privoxy

Download my custom script privoxy-blocklist.sh.

    # curl https://raw.githubusercontent.com/szorfein/dotfiles/master/bin/privoxy-blocklist.sh
    # chmod +x privoxy-blocklist.sh
    # ./privoxy-blocklist.sh

Files are downloaded and converted into `/tmp/privoxy` and need to move at `/etc/privoxy`.

    # mv /tmp/privoxy/*.{action,filter} /etc/privoxy

Edit `/etc/privoxy/config` to enable theses files:

    # vim /etc/privoxy/config

```
actionsfile easyprivacy_thirdparty.script.action
actionsfile fanboy-social.script.action
actionsfile fanboy-annoyance.script.action
actionsfile easyprivacy.script.action
actionsfile easylist.script.action

filterfile easyprivacy_thirdparty.script.filter
filterfile fanboy-social.script.filter
filterfile fanboy-annoyance.script.filter
filterfile easyprivacy.script.filter
filterfile easylist.script.filter
```

To enable tor:

```
forward-socks4a / 127.0.0.1:9150 .
```

Start/enable privoxy:

    # systemctl enable privoxy
    # systemctl start privoxy

Config files for privoxy can be found on my [dots](https://github.com/szorfein/dotfiles/etc/privoxy)

## Secure Shell

Last chapter with ssh, we configure ssh here and use it as a tunnel to encrypt local traffic with `autossh` (yes you can replace this part with a VPN).

Emerge it, i recommend you of drop support for X and minimal as set bellow.

    # echo "net-misc/openssh -X bindist" > /etc/portage/package.use/ssh
    # emerge -av openssh
    # emerge -av socat
    # emerge -av autossh

Next, configurations, i recommand u to use theses files:
+ [sshd\_config](https://raw.githubusercontent.com/szorfein/dotfiles/master/etc/ssh/sshd_config)
+ [ssh\_config](https://raw.githubusercontent.com/szorfein/dotfiles/master/etc/ssh/ssh_config)

Generate keys:

    # cd /etc/ssh
    # rm ssh_host_*key*
    # ssh-keygen -t ed25519 -f ssh_host_ed25519_key -N "" < /dev/null
    # ssh-keygen -t rsa -b 4096 -f ssh_host_rsa_key -N "" < /dev/null

Into user directory, execute as normal user:

    $ ssh-keygen -t ed25519 -o -a 100
    $ ssh-keygen -t rsa -b 4096 -o -a 100
    
Add new group:

    # groupadd ssh-user
    # usermod -aG ssh-user ninja

As ever, launch service:

    # systemctl enable sshd
    # systemctl start sshd

Verify than ssh work for normal user.

    $ ssh username@hostname
    $ exit

If you have permission error, you should add the public key to `~/.ssh/authorized_keys`.

    $ cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys

And ssh should work.
Permission should be controlled too:

    $ chmod 700 ~/.ssh
    $ chmod 600 ~/.ssh/*
    $ chmod 400 ~/.ssh/authorized_keys

Last step is to write a little script for start `autossh` when we log.

    $ vim autossh.sh

```sh
#!/bin/sh

autosshBin="/usr/bin/autossh"
host=$(uname -n)
proxy="127.0.0.1:8118"

ssh="${USER:?}@${host:?}"

# choose port between 45000-60000
portWeb=46000

${autosshBin} -M -0 -NL ${portWeb}:${proxy} -o TCPKeepAlive=yes ${ssh} & # web
```

`portWeb` will be your new port for join the proxy, set proxy for shell environment.

    $ vim ~/.zprofile

```sh
# replace hostname with the your.
export http_proxy="http://hostname:46000/"
export https_proxy=${http_proxy}
export ftp_proxy=${http_proxy}
export rsync_proxy=${http_proxy}
export HTTP_PROXY=${http_proxy}
export HTTPS_PROXY=${http_proxy}
```

    $ chmod +x autossh.sh
    $ vim ~/.xinitrc
      ...
      . /home/user/autossh.sh &

See also:
+ [stribika](https://stribika.github.io/2015/01/04/secure-secure-shell.html)

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/after) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/AppArmor) |
|:--------------------------------|--------------------------------:|
