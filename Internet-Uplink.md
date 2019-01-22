## Internet uplink

Through [Hurricane Electric](https://he.net/).

    64.62.133.40/29 
    Network:              64.62.133.40
    Netmask:              255.255.255.248
    Broadcast:            64.62.133.47
    DNS:                  216.218.196.2
    Usable address range: 64.62.133.41 - 64.62.133.46 (6 addresses)

    2001:470:104::/48
    Network:              2001:470:104::
    DNS:                  2001:470:0:473::473

    64.62.214.116/30 (point to point connection)
    HE:                   64.62.214.117
    Cloyne:               64.62.214.118

    2001:470:1:1c5::/126 (point to point connection)
    HE:                   2001:470:1:1c5::1
    Cloyne:               2001:470:1:1c5::2

Bandwidth limit is 100 Mbit/s.


## HE router

    External IP:       64.62.133.41
    Netmask:           255.255.255.248 (/29)
    Hostname:          he.cloyne.org
    Other IP:          64.62.214.118

It is a [Mikrotik RouterBoard 2011UiAS-RM](http://routerboard.com/RB2011UiAS-RM).

## Main router

    External IP:       64.62.133.42
    Internal IP:       10.20.32.1
    Netmask:           255.255.255.248 (/29)
    Hostname:          router.cloyne.org
    DHCP client range: 10.20.32.100 - 10.20.35.190 (859 addresses)

It is a [Mikrotik RouterBoard 450G](http://routerboard.com/RB450G).