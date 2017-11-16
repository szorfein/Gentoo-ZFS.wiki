# In build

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

TOR can be build with minimun use flag: `script` and `tor-hardening`.

    # echo "net-vpn/tor scrypt tor-hardening" > /etc/portage/package.use/tor
    # emerge -av tor
   
You need `obfs4proxy` too.

    # emerge -av obfs4proxy

So, you need a bridge [here](https://bridges.torproject.org/options), choice in advanced option, pluggable transport -\> obfs4 then `Get Brigdes`.

You receive a list like this:

```
obfs4 5.150.254.232:9443 A442C6D323C381AFFD7F42199F4A8249965BBF99 cert=CBYAkenbe9V1UcwqrQCb6hPnW9u9Jui5cOkiU95IRmgsagCqvWsVLUDrORrpXcTtDnU+Iw iat-mode=0
obfs4 62.198.174.65:38537 B0845EAD019EC543D27951CFBC03622F4626F671 cert=tq4Pmy+Vls0auLsWorYtpzFrY4LT0P4Ib7fhx5bu0EFiD+LikvlyF/9Eb//KRFIIWYiVEA iat-mode=0
obfs4 144.217.20.138:40927 FB70B257C162BF1038CA669D568D76F5B7F0BABB cert=vYIV5MgrghGQvZPIi1tJwnzorMgqgmlKaB77Y3Z9Q/v94wZBOAXkW+fdx4aSxLVnKO+xNw iat-mode=0
```

Edit `/etc/tor/torrc`, prefix line with `bridge ` and remove part with `cert`.

```
bridge obfs4 5.150.254.232:9443 A442C6D323C381AFFD7F42199F4A8249965BBF99
bridge obfs4 62.198.174.65:38537 B0845EAD019EC543D27951CFBC03622F4626F671
bridge obfs4 144.217.20.138:40927 FB70B257C162BF1038CA669D568D76F5B7F0BABB
```

Others options:

```
CircuitBuildTimeout 30
NumEntryGuards 6
KeepalivePeriod 60
NewCircuitPeriod 15

# Performance
AvoidDiskWrites 1
NumCPUs 2

# More protection 
Sandbox 1
```

Try to change bridge all week.

Enable service

    # systemctl enable tor

If you want to know more about configure tor, look on [gentoo](https://wiki.gentoo.org/wiki/Tor)

## Privoxy 

## Dnscrypt-proxy

## Unbound

## Secure Shell

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/Xorg) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/AppArmor) |
|:--------------------------------|--------------------------------:|
