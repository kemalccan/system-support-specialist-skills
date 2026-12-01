<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Show Komutları</sub>

# Cisco Show Komutları (Cheat Sheet)

| Komut | Ne gösterir |
|---|---|
| `show running-config` | Çalışan config |
| `show startup-config` | Kayıtlı config |
| `show version` | IOS sürümü, uptime, model, config-register |
| `show ip interface brief` | Arayüzler, IP, up/down |
| `show interfaces <int>` | Fiziksel durum, hız, duplex, hata sayaçları |
| `show interfaces status` | Switch portları, VLAN, hız |
| `show interfaces status err-disabled` | Kapanmış portlar ve sebepleri |
| `show mac address-table` | MAC tablosu |
| `show vlan brief` | VLAN'lar ve portları |
| `show interfaces trunk` | Trunk portlar, allowed/native VLAN |
| `show vtp status` | VTP domain, mod, revision |
| `show spanning-tree` | STP root, port rolleri |
| `show etherchannel summary` | EtherChannel durumu |
| `show ip route` | Routing tablosu |
| `show ip protocols` | Dinamik routing protokolleri |
| `show ip ospf neighbor` | OSPF komşuları |
| `show ip nat translations` | NAT tablosu |
| `show access-lists` | ACL'ler ve hit sayıları |
| `show ip dhcp binding` | DHCP dağıtılan IP'ler |
| `show ip dhcp snooping binding` | Snooping binding tablosu |
| `show port-security` | Port security durumu |
| `show cdp neighbors detail` | Komşu cihazlar, IP, model |
| `show lldp neighbors` | LLDP komşuları |
| `show arp` / `show ip arp` | ARP tablosu |
| `show ip ssh` | SSH durumu |
| `show users` | Bağlı kullanıcılar |
| `show logging` | Log kayıtları |
| `show clock` / `show ntp status` | Saat / NTP |
| `show processes cpu sorted` | CPU kullanımı |
| `show environment` | Sıcaklık, fan, PSU (destekleyen modellerde) |
| `show inventory` | Modüller ve seri numaraları |

## Çıktıyı Filtreleme
- `show running-config | include username` --- sadece eşleşen satırlar
- `show running-config | section interface` --- bölüm halinde
- `show running-config | begin line vty` --- eşleşen satırdan itibaren
- `show ip interface brief | exclude unassigned` --- eşleşmeyenler
- `terminal length 0` --- çıktıyı sayfalamadan tek seferde ver (yedek alırken)

> Windows tarafındaki ağ komutları (`arp -a`, `netstat -r`, `nslookup` vb.) için: [Windows CLI](../../05-Windows/Windows-CLI.md)

---
<sub>İlgili: [VLAN Troubleshooting](VLAN-Troubleshooting.md) · [Temel Yapılandırma](../01-Temel-Yapilandirma/SW-BASIC-CONFIG.md)</sub>
