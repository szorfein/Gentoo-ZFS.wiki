# In build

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

Now, you can enable service for network cards (wifi and/or ethernet). `ip a|grep BROAD|awk '{print $2}` to find them. You will have a new random MAC address on each boot.

    # systemctl enable macspoof@eth0.service
    # systemctl enable macspoof@wlp2s0.service

## VPN

## TOR

## Dnscrypt-proxy

## Unbound

| [< Previous](https://github.com/szorfein/Gentoo-ZFS/wiki/Xorg) | [Next Step >](https://github.com/szorfein/Gentoo-ZFS/wiki/AppArmor) |
|:--------------------------------|--------------------------------:|
