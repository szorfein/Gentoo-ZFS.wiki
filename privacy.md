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

TOR can be build with minimun use flag: `seccomp` and `tor-hardening`.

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

Install only the version from my repository, that use systemd socket and more.

    # emerge -av dnscrypt-proxy::ninjatools

After, you need found a dns resolver in list `/usr/share/dnscrypt-proxy/dnscrypt-resolvers.cvs`.
Example with the first in the list. It preferrary to choose one in your country or close.

```
adguard-dns-family-ns1,"Adguard DNS Family Protection 1","Adguard DNS with safesearch and adult content blocking","Anycast","",https://adguard.com/en/adguard-dns/overview.html,1,no,yes,no,176.103.130.132:5443,2.dnscrypt.family.ns1.adguard.com,B831:5DD7:B14B:6EE3:20A4:70DC:2ED6:B1AA:398C:C9E5:86F8:5D45:45D6:B8C9:B500:5ABA,pk.family.ns1.adguard.com
```

Edit `/etc/conf.d/dnscrypt-proxy`

    # vim /etc/conf.d/dnscrypt-proxy

```
DNSCRYPT_LOCALIP=127.0.0.1
# Here, choose a port different of 53 (reserved to unbound)
# choose one between 45000-60000
DNSCRYPT_LOCALPORT=50101
DNSCRYPT_USER=dnscrypt
DNSCRYPT_OPTIONS="--ephemeral-keys"
DNSCRYPT_RESOLVER_NAME=adguard-dns-family-ns1
DNSCRYPT_RESOLVERS_LIST=/usr/share/dnscrypt-proxy/dnscrypt-resolvers.csv
```

Edit `/lib/systemd/system/dnscrypt-proxy.socket` for set your localport.

```
[Socket]
ListenStream=127.0.0.1:50101
ListenDatagram=127.0.0.1:50101
```

Service is ready to start: 

    # systemctl enable dnscrypt-proxy
    # systemctl start dnscrypt-proxy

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

## Privoxy 

Install privoxy:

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
