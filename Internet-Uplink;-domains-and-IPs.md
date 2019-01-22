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

## Domain names

Cloyne owns the following domain names:

* `cloyne.org`
* `cloyne.net`
* `savecloyne.com`

In the past, `cloyne.net` was used for things accessible only inside the local network, and `cloyne.org` for thing accessible publicly, but that lead to the confusion by members. So now we are using `cloyne.org` for everything and `cloyne.net` is just a redirect to `cloyne.org` for things which were before there.

To configure DNS entries for domain names, one has to just edit [configuration files in our Docker image](https://github.com/cloyne/docker-powerdns-master/tree/master/etc/powerdns/bind). Configuration for reverse DNS entries for our public IP range is available there as well. Once configuration is changed, Docker image is automatically rebuild [by Docker Hub](https://hub.docker.com/r/cloyne/powerdns-master/). And after that it is only necessary to push the new image to server2. server1 will automatically pull new changes from server2.

## Servers

### server1 ###
    External IP: 64.62.133.43 (eth0)
    Hostname:    server1.cloyne.org
    Login:       username cloyne + sudo su for root 

### server2 ###
    External IP: 64.62.133.44 (eth0)
    Hostname:    server2.cloyne.org
    Internal IP: 10.20.32.10 (eth1)
    Login:       username cloyne + sudo su for root 

### server3 ###

    External IP: 64.62.133.45 (p1p1)
    Hostname:    server3.cloyne.org
    Internal IP: 10.20.32.11 (p1p2)
    Internal IP: 172.16.0.103 (p1p3)
    Login:       username cloyne + sudo su for root 

## Printers

### printer1 (Brother MFC-9330CDW) ###

    Internal IP:  10.20.32.90
    Hostname:     printer1.cloyne.org
    Location:     Pool/Mail room
    Wired MAC:    30:05:5C:A8:CD:68
    Wireless MAC: 44-1c-a8-38-ea-2b

### label printer (Brother QL-710W) ###

    Internal IP: 10.20.32.91
    MAC:         00:80:92:CF:09:B1

### Makerspace printer (Canon MX870) ###

    Internal IP: 10.20.32.92
    Hostname:    printer2.cloyne.org
    Location:    W0B (Makerspace)
    MAC:         00:1E:8F:98:3B:1E

## APs

 * [10.20.32.40](http://10.20.32.40) - FamilyRoom, 04:18:d6:20:60:44, Ubiquiti UniFi AP Pro, channel 6, 48
 * [10.20.32.41](http://10.20.32.41) - W3J, e8:94:f6:68:87:51, TP-LINK TL-WR1043ND v2, channel 11
 * [10.20.32.42](http://10.20.32.42) - E2J, 04:18:d6:20:58:df, Ubiquiti UniFi AP Pro, channel 6, 132
 * [10.20.32.43](http://10.20.32.43) - W2C, 04:18:d6:20:5c:fe, Ubiquiti UniFi AP Pro, channel 6, 124
 * [10.20.32.44](http://10.20.32.44) - W3A, c0:4a:00:5d:c3:f3, TP-LINK TL-WR1043ND v2, channel 1
 * [10.20.32.45](http://10.20.32.45) - W0B, c0:4a:00:40:e3:61, TP-LINK TL-WR1043ND v2, channel 1
 * [10.20.32.46](http://10.20.32.46) - E3AB, e8:94:f6:68:84:78, TP-LINK TL-WR1043ND v2, channel 1
 * [10.20.32.47](http://10.20.32.47) - GreatHall, 04:18:d6:20:59:c8, Ubiquiti UniFi AP Pro, channel 1, 116
 * [10.20.32.48](http://10.20.32.48) - E2D, 04:18:d6:20:5a:1f, Ubiquiti UniFi AP Pro, channel 11, 108
 * [10.20.32.49](http://10.20.32.49) - W2H, 04:18:d6:20:59:c7, Ubiquiti UniFi AP Pro, channel 1, 100
 * [10.20.32.50](http://10.20.32.50) - C2P, 04:18:d6:20:58:e4, Ubiquiti UniFi AP Pro, channel 11, 64
 * [10.20.32.51](http://10.20.32.51) - C2C, 04:18:d6:20:5f:e6, Ubiquiti UniFi AP Pro, channel 1, 56
 * [10.20.32.52](http://10.20.32.52) - W1E, 90:f6:52:ea:05:ec, TP-LINK TL-WR1043ND, channel 11
 * [10.20.32.53](http://10.20.32.53) - C3K, 90:F6:52:2A:08:54, TP-LINK TL-WR1043ND, channel 6

### Kingman

Temporary configured to this IP range until Kingman gets its own router.

 * 10.20.35.220 - Study Room,      80:2a:a8:13:4b:ed, Ubiquiti UniFi AP-AC-Pro, channel 11, 44
 * 10.20.35.221 - Network Closet,  80:2a:a8:13:4a:19, Ubiquiti UniFi AP-AC-Pro, channel 1, 149
 * 10.20.35.222 - Dining Room,     80:2a:a8:13:4b:bb, Ubiquiti UniFi AP-AC-Pro, channel 1, 36
 * 10.20.35.223 - 2nd Floor North, 80:2a:a8:13:4b:c5, Ubiquiti UniFi AP-AC-Pro, channel 6, 161

### Other

Old (not in used by stored in storage, we keep this information to know how to connect to a device if we will want to reuse it):

 * [192.168.0.42](http://192.168.0.42) - C2K, a0:f3:c1:ff:2a:94, TP-Link, channel 11
 * [192.168.0.43](http://192.168.0.43) - FamilyRoom, a0:f3:c1:ff:14:70,  TP-Link, channel 11
 * [192.168.0.46](http://192.168.0.46) - E3J, 04:18:d6:20:5d:20, Ubiquiti UniFi AP Pro, channel 6
 * [192.168.0.59](http://192.168.0.59) - QuietStudyRoom, c0:4a:00:40:e4:4d, TP-Link, channel 11

## Switches

 * [10.20.32.20](http://10.20.32.20) - Network Room 2, fc:75:16:68:b4:49
 * [10.20.32.21](http://10.20.32.21) - C2K, 14:d6:4d:1e:4:16
 * [10.20.32.22](http://10.20.32.22) - E2SC, fc:75:16:68:bb:f9
 * [10.20.32.23](http://10.20.32.23) - C3L, fc:75:16:68:bb:c9
 * [10.20.32.24](http://10.20.32.24) - E3SB, fc:75:16:68:b4:19
 * [10.20.32.25](http://10.20.32.25) - Mail Room, 14:d6:4d:1e:03:e6
 * [10.20.32.26](http://10.20.32.26) - W2SB, fc:75:16:68:b4:a9
 * [10.20.32.27](http://10.20.32.27) - Network Room 1, fc:75:16:68:bb:99
 * [10.20.32.28](http://10.20.32.28) - W3SB, fc:75:16:68:b4:79

We use Dlink Smart Console Utility to manage IP allocations of switches. Switches have web interface to manage their ports. The default gateway port is port 1 and DHCP traffic is only allowed through that port. To change this, edit the security settings in the switch's web configuration by going to security -> dhcp screening. 

## Mesh

 * [10.20.35.210](http://10.20.35.210) – Cloyne-Kingman, 24:A4:3C:9C:F6:AD
 * [10.20.35.211](http://10.20.35.211) – Cloyne-Euclid, 04:18:D6:A4:84:77
 * [10.20.35.212](http://10.20.35.212) – Kingman-Cloyne, 24:A4:3C:BE:4E:A0 (temporary moved from 10.20.99.210 until Kingman gets its own router)
 * [10.20.35.240](http://10.20.35.240) – Cloyne-Euclid KORUZA, B8:27:EB:7A:6A:BB
 * [10.20.35.241](http://10.20.35.241) – Euclid-Cloyne KORUZA, B8:27:EB:23:21:E7
