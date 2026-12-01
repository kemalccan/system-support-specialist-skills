<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › EIGRP</sub>

# EIGRP (Enhanced Interior Gateway Routing Protocol)

Cisco tarafından geliştirilen "advanced distance vector" (hibrit) routing protokolü. Hızlı yakınsama (DUAL algoritması), kolay yapılandırma ve eşit olmayan maliyetli yük dengeleme desteği vardır. RFC 7868 ile bilgi amaçlı yayınlanmıştır ama pratikte Cisco ortamlarında kullanılır; çoklu üretici ortamında [OSPF](OSPF.md) tercih edilir.
> CCNA 200-301 sınavında EIGRP yapılandırması yoktur, ancak sahada Cisco ağırlıklı kurumlarda sık görülür.

| Özellik | Değer |
|---|---|
| AD | 90 (internal), 170 (external), 5 (summary) |
| Metric | Varsayılan **bant genişliği + gecikme** (K1, K3) |
| Multicast | 224.0.0.10 |
| Komşuluk için eşleşmesi gerekenler | AS numarası, K değerleri, subnet, (varsa) authentication |
| Terimler | **Successor** (en iyi yol), **Feasible Successor** (döngüsüz yedek yol, anında devreye girer) |

## Yapılandırma (Klasik)
```
Router1(config)# router eigrp 100                    --- 100 = AS numarası (iki tarafta aynı olmalı!)
Router1(config-router)# network 192.168.17.0 0.0.0.255
Router1(config-router)# network 10.0.0.0 0.0.0.3
Router1(config-router)# passive-interface gi0/1
Router1(config-router)# no auto-summary              --- eski IOS'larda gerekli; 15.x'te varsayılan kapalı
Router1(config-router)# eigrp router-id 1.1.1.1
```

## Yapılandırma (Named Mode - önerilen yeni yöntem)
```
Router1(config)# router eigrp KEMALCK
Router1(config-router)# address-family ipv4 unicast autonomous-system 100
Router1(config-router-af)# network 192.168.17.0 0.0.0.255
Router1(config-router-af)# network 10.0.0.0 0.0.0.3
Router1(config-router-af)# af-interface gi0/1
Router1(config-router-af-interface)# passive-interface
```

## Doğrulama
- `show ip eigrp neighbors` --- komşular
- `show ip route eigrp` --- `D` kodlu route'lar
- `show ip eigrp topology` --- successor ve feasible successor'lar
- `show ip protocols`

---
<sub>İlgili: [OSPF](OSPF.md) · [Static Routing](Static-Routing.md) · [Routing Temelleri](../../01-Network-Temelleri/08-Routing-Temelleri.md)</sub>
