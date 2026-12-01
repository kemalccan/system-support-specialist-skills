<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Static Routing</sub>

# Static Routing

## Topoloji
```
 PC1 192.168.17.100/24                                   PC2 172.16.16.100/24
        |                                                       |
   Gi0/1 192.168.17.1                                    Gi0/1 172.16.16.1
   [Router1] Gi0/0 10.0.0.1/30 ---------- 10.0.0.2/30 Gi0/0 [Router2]
```

## Static Routing Yapılandırılması;
1. Router1 Yapılandırmaları;
    - `Router1(config)# interface Gi0/1`
    - `Router1(config-if)# ip address 192.168.17.1 255.255.255.0`
    - `Router1(config-if)# no shutdown`

    - `Router1(config)# interface Gi0/0`
    - `Router1(config-if)# ip address 10.0.0.1 255.255.255.252`
    - `Router1(config-if)# no shutdown`

    - `Router1(config)# ip route 172.16.16.0 255.255.255.0 10.0.0.2`
    > **ip route komutu:** `ip route [hedef ağ] [subnet maskesi] [next-hop IP veya çıkış arayüzü]` - Yani şunu diyor: 172.16.16.0/24 networküne gitmek için komşum olan 10.0.0.2'ye gönder.
2. Router2 Yapılandırmaları;
    - `Router2(config)# interface Gi0/1`
    - `Router2(config-if)# ip address 172.16.16.1 255.255.255.0`
    - `Router2(config-if)# no shutdown`

    - `Router2(config)# interface Gi0/0`
    - `Router2(config-if)# ip address 10.0.0.2 255.255.255.252`
    - `Router2(config-if)# no shutdown`

    - `Router2(config)# ip route 192.168.17.0 255.255.255.0 10.0.0.1`
    > Hedef olarak **ağ adresi** (192.168.17.0) yazılır, host adresi (192.168.17.1) değil.

3. Test: PC1'den `ping 172.16.16.100` ve `tracert 172.16.16.100`

## Static Route Türleri
- `ip route 172.16.16.0 255.255.255.0 10.0.0.2` --- **Next-hop** ile (en yaygın)
- `ip route 172.16.16.0 255.255.255.0 Gi0/0` --- **Directly attached**: çıkış arayüzü ile. Sadece point-to-point linklerde önerilir; Ethernet'te router her hedef için ARP yapar.
- `ip route 172.16.16.0 255.255.255.0 Gi0/0 10.0.0.2` --- **Fully specified**: arayüz + next-hop
- `ip route 0.0.0.0 0.0.0.0 10.0.0.2` --- **Default route** ("Gateway of last resort"): tabloda eşleşmeyen her şeyi buraya gönder. Genelde internet çıkışı için kullanılır.
- `ip route 172.16.16.0 255.255.255.0 10.0.1.2 10` --- **Floating static route**: sondaki `10` Administrative Distance'tır. Static route'un varsayılan AD'si 1'dir; AD'si yüksek olan route, ana route düşene kadar tabloya girmez (yedek hat).

## Administrative Distance (AD)
Aynı hedefe birden fazla kaynaktan route öğrenilirse **AD'si düşük olan** seçilir.
| Kaynak | AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| RIP | 120 |
| iBGP | 200 |

## "show ip route" Açıklama
Router2 üzerinde:
```
Router2#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/0
L       10.0.0.2/32 is directly connected, GigabitEthernet0/0
     172.16.0.0/16 is variably subnetted, 2 subnets, 2 masks
C       172.16.16.0/24 is directly connected, GigabitEthernet0/1
L       172.16.16.1/32 is directly connected, GigabitEthernet0/1
S    192.168.17.0/24 [1/0] via 10.0.0.1
```
1. **L (Local):** Router'ın kendi arayüzüne atanmış IP adresi (/32).
2. **C (Connected):** Router'ın bir arayüzüne doğrudan bağlı ağ.
3. **S (Static):** Manuel olarak yapılandırılan statik yollar. `[1/0]` = `[AD/Metric]`.
4. **R (RIP), D (EIGRP), O (OSPF):** Dinamik yönlendirme protokolleriyle öğrenilen yollar. Bkz. [OSPF](OSPF.md).
5. **S\*:** Default route (candidate default).

## ROUTER Show Komutları:
- `Router#show ip route` --- route tablosunu görüyoruz
- `Router#show ip route static` --- sadece static route'lar
- `Router#show ip route summary` --- route tablosu özeti
- `Router#show ip route | include ^S` --- sadece S ile başlayan satırlar
- `Router#show ip route 172.16.16.0` --- belirli bir hedefin hangi route ile gittiği
- `Router#show cdp neighbors` --- komşuları görmek
- `Router#show cdp neighbors detail` --- detaylı komşular (IP, IOS sürümü)
- `Router#show ip interface brief`
- `Router#show interfaces gi0/0` --- fiziksel durum, hata sayaçları
- `Router#show ip interface gi0/0` --- L3 detayları (ACL, helper-address)
- `Router#traceroute 172.16.16.100` --- router üzerinden yol izleme
- `tracert 192.168.17.100` --- Windows ile yol izleme

---
<sub>İlgili: [Static Routing + NAT Lab (VMware)](Static-Routing-NAT-Lab.md) · [OSPF](OSPF.md) · [IP & Subnetting](../../01-Network-Temelleri/05-IP-Adresleme-ve-Subnetting.md)</sub>
