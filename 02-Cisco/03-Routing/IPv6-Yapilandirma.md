<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › IPv6 Yapılandırması</sub>

# Cisco Üzerinde IPv6 Yapılandırması

Kavramlar için: [IPv6](../../01-Network-Temelleri/07-IPv6.md)

## Temel Yapılandırma
```
Router(config)# ipv6 unicast-routing                          --- IPv6 routing'i açar (varsayılan kapalı!)
Router(config)# interface gi0/0
Router(config-if)# ipv6 address 2001:db8:acad:10::1/64         --- statik GUA
Router(config-if)# ipv6 address fe80::1 link-local             --- (opsiyonel) okunabilir link-local
Router(config-if)# no shutdown
Router(config)# interface gi0/1
Router(config-if)# ipv6 address 2001:db8:acad:20::/64 eui-64   --- interface ID'yi MAC'ten üret
```
> `ipv6 unicast-routing` açıldığında router, arayüzlerden **RA (Router Advertisement)** göndermeye başlar; istemciler SLAAC ile otomatik adres alır.

## İstemci Adres Atama (SLAAC / DHCPv6)
### Stateless DHCPv6 (adres SLAAC, DNS DHCPv6'dan)
```
Router(config)# ipv6 dhcp pool STATELESS
Router(config-dhcpv6)# dns-server 2001:db8:acad:20::53
Router(config-dhcpv6)# domain-name kemalck.local
Router(config)# interface gi0/1
Router(config-if)# ipv6 nd other-config-flag                   --- RA'da O flag = 1
Router(config-if)# ipv6 dhcp server STATELESS
```
### Stateful DHCPv6 (adres de DHCPv6'dan)
```
Router(config)# ipv6 dhcp pool STATEFUL
Router(config-dhcpv6)# address prefix 2001:db8:acad:30::/64
Router(config-dhcpv6)# dns-server 2001:db8:acad:20::53
Router(config)# interface gi0/2
Router(config-if)# ipv6 nd managed-config-flag                 --- RA'da M flag = 1
Router(config-if)# ipv6 nd prefix default no-autoconfig        --- SLAAC'ı kapat (A flag = 0)
Router(config-if)# ipv6 dhcp server STATEFUL
```
DHCPv6 relay: `ipv6 dhcp relay destination 2001:db8:acad:20::10`

## IPv6 Static Route
```
Router(config)# ipv6 route 2001:db8:acad:40::/64 2001:db8:acad:12::2     --- next-hop GUA
Router(config)# ipv6 route 2001:db8:acad:40::/64 gi0/0 fe80::2           --- link-local next-hop (arayüz zorunlu)
Router(config)# ipv6 route ::/0 2001:db8:acad:12::2                       --- default route
```

## OSPFv3
```
Router(config)# ipv6 router ospf 10
Router(config-rtr)# router-id 1.1.1.1                          --- IPv4 adresi yoksa zorunlu
Router(config)# interface gi0/0
Router(config-if)# ipv6 ospf 10 area 0
```

## IPv6 ACL
```
Router(config)# ipv6 access-list BLOCK-TELNET
Router(config-ipv6-acl)# deny tcp any any eq telnet
Router(config-ipv6-acl)# permit ipv6 any any
Router(config)# interface gi0/0
Router(config-if)# ipv6 traffic-filter BLOCK-TELNET in
```
> IPv6 ACL'lerinin sonunda implicit deny'dan önce NDP'ye izin veren gizli kurallar (`permit icmp any any nd-na`, `nd-ns`) vardır; kendi `deny ipv6 any any` satırınızı eklerseniz NDP'yi açıkça izin verin.

## Doğrulama
- `show ipv6 interface brief`
- `show ipv6 route`
- `show ipv6 neighbors` --- NDP tablosu (ARP karşılığı)
- `show ipv6 dhcp pool` / `show ipv6 dhcp binding`
- `ping 2001:db8:acad:20::10` / `traceroute ipv6 ...`

---
<sub>İlgili: [IPv6 Temelleri](../../01-Network-Temelleri/07-IPv6.md) · [OSPF](OSPF.md) · [Static Routing](Static-Routing.md)</sub>
