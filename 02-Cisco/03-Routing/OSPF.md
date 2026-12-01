<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › OSPF</sub>

# OSPF (Open Shortest Path First) - Single Area

OSPF, açık standart (RFC 2328) bir **link-state** dinamik yönlendirme protokolüdür. Static routing'de her ağı elle yazmak gerekirken OSPF ile router'lar ağlarını birbirine otomatik öğretir; bir link düşerse alternatif yolu kendisi hesaplar (Dijkstra / SPF algoritması).

| Özellik | Değer |
|---|---|
| Administrative Distance | 110 |
| Metric | Cost = Reference bandwidth (varsayılan 100 Mbps) / arayüz bant genişliği |
| Hello / Dead timer | 10 / 40 sn (broadcast ve point-to-point ağlarda) |
| Multicast | 224.0.0.5 (tüm OSPF router'lar), 224.0.0.6 (DR/BDR) |
| Area | Area 0 = Backbone; diğer tüm area'lar Area 0'a bağlanmalı |

## Router ID Seçimi
1. `router-id` komutuyla elle verilen değer
2. Yoksa en yüksek **loopback** IP'si
3. Yoksa en yüksek aktif fiziksel arayüz IP'si

## Yapılandırma (Static Routing topolojisinin OSPF hali)
```
Router1(config)#router ospf 1                              --- 1 = process ID (lokal, komşuda farklı olabilir)
Router1(config-router)#router-id 1.1.1.1
Router1(config-router)#network 192.168.17.0 0.0.0.255 area 0   --- wildcard mask kullanılır
Router1(config-router)#network 10.0.0.0 0.0.0.3 area 0
Router1(config-router)#passive-interface gi0/1                 --- LAN'a hello gönderme (güvenlik)
Router1(config-router)#auto-cost reference-bandwidth 10000     --- 10G'ye kadar doğru cost (tüm router'larda aynı olmalı)

Router2(config)#router ospf 1
Router2(config-router)#router-id 2.2.2.2
Router2(config-router)#network 172.16.16.0 0.0.0.255 area 0
Router2(config-router)#network 10.0.0.0 0.0.0.3 area 0
Router2(config-router)#passive-interface gi0/1
Router2(config-router)#auto-cost reference-bandwidth 10000
```
Alternatif (arayüz altında):
```
Router1(config)#interface gi0/0
Router1(config-if)#ip ospf 1 area 0
```
Default route'u OSPF ile dağıtmak (internet çıkışı olan router'da):
```
Router1(config-router)#default-information originate
```

## Komşuluk (Adjacency) Kurulması İçin Eşleşmesi Gerekenler
- Aynı subnet ve subnet mask
- Aynı Area ID
- Aynı Hello/Dead timer
- Aynı authentication (varsa)
- MTU uyumu
- Arayüz passive olmamalı

## Show Komutları
- `show ip ospf neighbor` --- komşular; `FULL` durumu = komşuluk tamam
- `show ip route ospf` --- OSPF ile öğrenilen route'lar (`O`)
- `show ip ospf interface brief`
- `show ip protocols` --- router-id, network'ler, passive arayüzler
- `show ip ospf database`

---
<sub>İlgili: [Static Routing](Static-Routing.md) · [IP & Subnetting (wildcard mask)](../../01-Network-Temelleri/05-IP-Adresleme-ve-Subnetting.md)</sub>
