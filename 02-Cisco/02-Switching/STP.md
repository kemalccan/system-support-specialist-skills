<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › STP</sub>

# STP (Spanning Tree Protocol)

## Neden STP?
Switch'ler arasında yedeklilik (redundancy) için birden fazla bağlantı kurulduğunda Layer 2'de **döngü (loop)** oluşur. Ethernet frame'lerinde TTL olmadığı için broadcast'ler sonsuza kadar döner (**broadcast storm**), MAC tablosu sürekli değişir ve ağ çöker. STP (IEEE 802.1D) bazı portları **blocking** durumuna alarak döngüsüz bir ağaç topolojisi oluşturur.

## STP Nasıl Çalışır?
1. **Root Bridge Seçimi:** Tüm switch'ler arasında **en düşük Bridge ID**'ye sahip olan switch root bridge olur. Bridge ID iki bileşenden oluşur:
    - **Bridge Priority** (varsayılan 32768; PVST+'da VLAN numarası eklenir → VLAN 1 için 32769)
    - **MAC Adresi**
    - Önce priority karşılaştırılır; eşitse **MAC adresi en düşük olan kazanır** (root olur).
2. **Root Port (RP):** Root olmayan her switch'te root'a en düşük maliyetle (path cost) giden port.
3. **Designated Port (DP):** Her segmentte root'a en yakın port. Root bridge'in tüm portları DP'dir.
4. **Blocked / Alternate Port:** Kalan portlar trafiği bloklar, sadece BPDU dinler.

### Port Cost (Kısa yöntem, 802.1D-1998)
| Hız | Cost |
|---|---|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

### Port Durumları (802.1D)
Blocking (20 sn Max Age) → Listening (15 sn) → Learning (15 sn) → Forwarding. Bu yüzden klasik STP'de topoloji değişince yakınsama **30-50 saniye** sürebilir.

## STP Türleri
| Tür | Standart | Açıklama |
|---|---|---|
| STP | 802.1D | Tüm VLAN'lar için tek ağaç, yavaş |
| PVST+ | Cisco | Her VLAN için ayrı STP (Cisco varsayılanı) |
| RSTP | 802.1w | Hızlı yakınsama (genelde birkaç saniyenin altında) |
| Rapid PVST+ | Cisco | Her VLAN için ayrı RSTP |
| MSTP | 802.1s | VLAN'ları gruplayıp az sayıda instance'a eşler |

## STP Root Bridge Yapılandırılması (İstenilen Switch'i Root Olarak Yapılandırma)
- `Switch(config)#spanning-tree vlan 1 root primary` --- root belirleme (priority'yi otomatik olarak 24576'ya veya mevcut root'tan düşüğe çeker)
- `Switch(config)#spanning-tree vlan 1 root secondary` --- root'tan sonra gelecek yedek cihaz (priority 28672)

Normalde gerçek hayatta değer elle verilir:
- `Switch(config)#spanning-tree vlan 1 priority 0` --- (core switch)
- `Switch(config)#spanning-tree vlan 1 priority 4096` --- (yedek core)
> Priority 0-61440 arasında ve **4096'nın katları** olmalıdır.
> Root switch kapanıp tekrar online olduğunda, Bridge ID'si hâlâ en düşük olduğu için root'luğu **tekrar alır** (bu sırada kısa bir kesinti yaşanabilir).

## RSTP Yapılandırılması:
- `Switch(config)#spanning-tree mode rapid-pvst` --- Klasik STP'de bir bağlantı koptuğunda 30-50 saniyelik gecikme yaşanabiliyor; Rapid PVST+'da yakınsama çok daha hızlıdır.

## Portfast VE BPDU Guard
- `Switch(config)#interface fastEthernet 0/10` --- interface seçtik
- `Switch(config-if)#spanning-tree portfast` --- portu Listening/Learning aşamalarını atlayıp direkt Forwarding'e alır
- `Switch(config-if)#spanning-tree bpduguard enable` --- porta BPDU gelirse portu kapatır (err-disabled)
> Klasik STP'de porta PC takıldığında port ~30 saniye Listening/Learning'de bekler; PC DHCP'den IP alamayabilir. **PortFast** bu bekleme süresini atlar. PortFast **sadece son kullanıcı (PC, yazıcı, sunucu) portlarında** kullanılır, switch-switch portlarında asla kullanılmaz.
> PortFast açık bir porta birisi switch/hub takarsa loop oluşabilir; **BPDU Guard** bu porttan BPDU geldiğinde portu `err-disabled` yaparak kapatır.

Global olarak tüm PortFast portlarında BPDU Guard:
- `Switch(config)#spanning-tree portfast default`
- `Switch(config)#spanning-tree portfast bpduguard default`

Port err-disabled olduğunda portu tekrar açmak için (önce sebebi ortadan kaldırın, yani takılan switch'i çıkarın):
- `Switch(config)#int fa0/10`
- `Switch(config-if)#shutdown`
- `Switch(config-if)#no shutdown`

Otomatik kurtarma (opsiyonel):
- `Switch(config)#errdisable recovery cause bpduguard`
- `Switch(config)#errdisable recovery interval 300`

## Root Guard
- `Switch(config-if)#spanning-tree guard root` --- Bu porttan daha üstün BPDU gelirse (biri root olmaya çalışırsa) portu `root-inconsistent` durumuna alır. Erişim katmanına bakan dağıtım portlarında kullanılır.

## SHOW Komutları
- `Switch#show spanning-tree` --- STP görüntüleme, root switch hangisi, port rolleri
- `Switch#show spanning-tree vlan 10`
- `Switch#show spanning-tree summary` --- mod, portfast/bpduguard varsayılanları
- `Switch#show spanning-tree root`
- `Switch#show interfaces status err-disabled`

---
<sub>İlgili: [EtherChannel](ETHERCHANNEL.md) · [Switch Security](../04-Guvenlik/SECURITY.md) · [Network Hardening](../../03-Network-Security/Network-Hardening.md)</sub>
