<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › ACL</sub>

# ACL (Access Control List)

ACL'ler trafiği kaynak/hedef IP, protokol ve porta göre **izin verir (permit)** veya **engeller (deny)**. Satırlar yukarıdan aşağıya okunur; ilk eşleşen kural uygulanır ve gerisine bakılmaz. Her ACL'in sonunda görünmeyen bir **`deny any` (implicit deny)** vardır.

| Tür | Numara | Neye bakar | Nereye uygulanır |
|---|---|---|---|
| Standard | 1-99, 1300-1999 | Sadece **kaynak IP** | Hedefe yakın |
| Extended | 100-199, 2000-2699 | Kaynak + hedef IP, protokol, port | Kaynağa yakın |
| Named | İsim | Standard veya extended | - |

## Wildcard Mask
Subnet mask'ın tersidir: `0` = bu bit eşleşmeli, `1` = önemsiz.
- `255.255.255.0` → `0.0.0.255`
- `255.255.255.252` → `0.0.0.3`
- `host 192.168.1.10` = `192.168.1.10 0.0.0.0`
- `any` = `0.0.0.0 255.255.255.255`

## Örnek 1 - Extended ACL (Layer 3 Switch SVI üzerinde)
```
Switch(config)#access-list 100 permit ip 192.168.1.0 0.0.0.255 any
Switch(config)#access-list 100 deny ip any any
Switch(config)#int vlan 10
Switch(config-if)#ip access-group 100 in
```
> VLAN 10'dan gelen trafikte sadece kaynağı 192.168.1.0/24 olanlar geçer. Son satır implicit deny ile aynıdır, ama `deny ip any any log` yazmak engellenenleri loglamak için kullanışlıdır. SVI'a ACL uygulamak için switch'in L3 (`ip routing`) olması gerekir.

## Örnek 2 - Named Extended ACL
HR VLAN'ının (192.168.20.0/24) sunucu ağına (10.10.10.0/24) sadece HTTPS ve DNS ile erişmesi:
```
Router(config)#ip access-list extended HR-TO-SERVERS
Router(config-ext-nacl)#remark HR sadece web ve DNS
Router(config-ext-nacl)#permit tcp 192.168.20.0 0.0.0.255 10.10.10.0 0.0.0.255 eq 443
Router(config-ext-nacl)#permit udp 192.168.20.0 0.0.0.255 host 10.10.10.5 eq 53
Router(config-ext-nacl)#deny ip 192.168.20.0 0.0.0.255 10.10.10.0 0.0.0.255 log
Router(config-ext-nacl)#permit ip any any
Router(config)#interface gi0/0.20
Router(config-subif)#ip access-group HR-TO-SERVERS in
```
Named ACL'de satır numarasıyla araya kural eklenebilir/silinebilir:
```
Router(config)#ip access-list extended HR-TO-SERVERS
Router(config-ext-nacl)#15 permit icmp 192.168.20.0 0.0.0.255 10.10.10.0 0.0.0.255
Router(config-ext-nacl)#no 15
```

## Örnek 3 - Standard ACL ile VTY Koruma
Bkz. [Switch Security › ACL for VTY](SECURITY.md#9-acl-for-vty-interfaces)

## Uygulama Yönü
- `in` --- arayüze **giren** trafik (router işlemeden önce)
- `out` --- arayüzden **çıkan** trafik
- Bir arayüzde, her yön ve her protokol (IPv4/IPv6) için tek ACL olabilir.

## Show Komutları
- `show access-lists` --- tüm ACL'ler ve hit (match) sayıları
- `show ip access-lists HR-TO-SERVERS`
- `show ip interface gi0/0.20 | include access list`
- `clear access-list counters`

---
<sub>İlgili: [Switch Security](SECURITY.md) · [NAT / PAT](../03-Routing/NAT-PAT.md) · [Fortigate Firewall Policy](../../04-Fortinet-Fortigate/Firewall-Policy-NAT-VIP.md)</sub>
