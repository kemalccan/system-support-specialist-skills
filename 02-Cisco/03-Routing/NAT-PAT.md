<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › NAT / PAT</sub>

# NAT / PAT (Network Address Translation)

Private IP adresleri (RFC 1918) internette yönlendirilmez. NAT, iç ağdaki private adresleri router'ın public adresine çevirir.

| Terim | Anlamı |
|---|---|
| Inside Local | İç cihazın gerçek (private) IP'si, örn. 192.168.10.5 |
| Inside Global | İç cihazın dışarıda göründüğü (public) IP |
| Outside Global | Dış hedefin gerçek IP'si, örn. 8.8.8.8 |
| `ip nat inside` | LAN'a bakan arayüz |
| `ip nat outside` | WAN/internete bakan arayüz |

## 1. Static NAT (1'e 1) - İçerideki sunucuyu dışarı açmak
```
Router(config)# ip nat inside source static 192.168.10.10 203.0.113.10
```
Port bazlı (port forwarding):
```
Router(config)# ip nat inside source static tcp 192.168.10.10 443 interface Gi0/0 443
```

## 2. Dynamic NAT (Havuzdan)
```
Router(config)# ip nat pool PUBLIC-POOL 203.0.113.20 203.0.113.30 netmask 255.255.255.0
Router(config)# access-list 1 permit 192.168.10.0 0.0.0.255
Router(config)# ip nat inside source list 1 pool PUBLIC-POOL
```

## 3. PAT / NAT Overload (En yaygın - Çoğu'na 1)
Tüm iç ağ tek bir public IP'nin farklı portlarıyla çıkar.
```
Router(config)# interface Gi0/1
Router(config-if)# ip nat inside
Router(config)# interface Gi0/0
Router(config-if)# ip nat outside
Router(config)# access-list 1 permit 192.168.10.0 0.0.0.255
Router(config)# ip nat inside source list 1 interface Gi0/0 overload
```

## Doğrulama
- `show ip nat translations` --- çeviri tablosu
- `show ip nat statistics` --- hit sayıları, inside/outside arayüzler
- `clear ip nat translation *` --- dinamik çevirileri temizler
- `debug ip nat` --- (lab)

## Sık Hatalar
- `ip nat inside` / `outside` arayüzlere yazılmamış.
- ACL yanlış wildcard ile yazılmış (`0.0.0.255` yerine `255.255.255.0`).
- Default route yok → paket çevrilir ama dışarı çıkamaz.

---
<sub>İlgili: [Static Routing + NAT Lab](Static-Routing-NAT-Lab.md) · [ACL](../04-Guvenlik/ACL.md) · [Fortigate Policy & NAT](../../04-Fortinet-Fortigate/Firewall-Policy-NAT-VIP.md)</sub>
