<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Router DHCP</sub>

# Cisco Router / L3 Switch Üzerinde DHCP Server

Küçük ağlarda ayrı bir Windows DHCP sunucusu yerine router veya L3 switch DHCP verebilir. Kurumsal ortamda genelde [Windows Server DHCP](../../06-Windows-Server/03-Roller/DHCP.md) kullanılır ve router'da sadece `ip helper-address` (relay) yapılır.

## DHCP Havuzu Oluşturma
```
Router(config)#ip dhcp excluded-address 192.168.10.1 192.168.10.20   --- dağıtılmayacak IP'ler (gateway, sunucu, yazıcı)
Router(config)#ip dhcp pool VLAN10-POOL
Router(dhcp-config)#network 192.168.10.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.10.1
Router(dhcp-config)#dns-server 192.168.10.5 8.8.8.8
Router(dhcp-config)#domain-name kemalck.local
Router(dhcp-config)#lease 7                                           --- kira süresi: 7 gün (varsayılan 1 gün)
Router(dhcp-config)#exit
```
> `excluded-address` komutu pool'dan **önce** yazılmalıdır; yoksa router bu IP'leri dağıtmaya başlayabilir.

Router on a Stick ile birden fazla VLAN için her VLAN'a ayrı pool:
```
Router(config)#ip dhcp excluded-address 172.16.20.1 172.16.20.10
Router(config)#ip dhcp pool VLAN20-POOL
Router(dhcp-config)#network 172.16.20.0 255.255.255.0
Router(dhcp-config)#default-router 172.16.20.1
Router(dhcp-config)#dns-server 8.8.8.8
```

## DHCP Relay (ip helper-address)
DHCP Discover bir **broadcast**'tir ve router'dan geçmez. DHCP sunucusu farklı bir ağdaysa, istemcilerin gateway arayüzüne relay yazılır:
```
Router(config)#interface gi0/0.10
Router(config-subif)#ip helper-address 192.168.1.10     --- DHCP sunucusunun IP'si
```

## Static Rezervasyon (MAC'e sabit IP)
```
Router(config)#ip dhcp pool YAZICI
Router(dhcp-config)#host 192.168.10.50 255.255.255.0
Router(dhcp-config)#client-identifier 0100.1122.3344.55   --- "01" + MAC (Windows istemciler için)
Router(dhcp-config)#default-router 192.168.10.1
```

## Show / Troubleshooting
- `show ip dhcp binding` --- dağıtılan IP'ler ve MAC'ler
- `show ip dhcp pool` --- havuz kullanımı
- `show ip dhcp conflict` --- çakışan IP'ler
- `clear ip dhcp binding *`
- `debug ip dhcp server events`
- İstemci (Windows): `ipconfig /release` → `ipconfig /renew`

---
<sub>İlgili: [DHCP Temelleri (DORA)](../../01-Network-Temelleri/10-DNS-DHCP-ARP-NTP.md) · [Windows Server DHCP](../../06-Windows-Server/03-Roller/DHCP.md) · [DHCP Snooping](../04-Guvenlik/SECURITY.md#5-dhcp-snooping)</sub>
