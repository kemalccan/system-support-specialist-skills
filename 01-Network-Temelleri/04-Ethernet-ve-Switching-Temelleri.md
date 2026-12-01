<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Ethernet ve Switching</sub>

# 🔀 Ethernet ve Switching Temelleri (Layer 2)

> **Bu sayfada:** Ethernet frame · MAC adresi · Switch nasıl çalışır · Collision / broadcast domain · Duplex · MTU · VLAN, trunk, STP ve EtherChannel kavramları

## Ethernet Frame Yapısı (Ethernet II)
| Alan | Boyut | Açıklama |
|---|---|---|
| Preamble + SFD | 8 byte | Senkronizasyon (Layer 1, frame'e dahil sayılmaz) |
| **Destination MAC** | 6 byte | Hedef MAC adresi |
| **Source MAC** | 6 byte | Kaynak MAC adresi |
| 802.1Q Tag (opsiyonel) | 4 byte | VLAN ID (12 bit → 4094 VLAN) + öncelik (CoS, 3 bit) |
| **EtherType** | 2 byte | İçerideki protokol: `0x0800` IPv4, `0x86DD` IPv6, `0x0806` ARP |
| **Payload (Data)** | 46 - 1500 byte | Taşınan paket (IP) |
| **FCS** | 4 byte | Hata kontrolü (CRC). Bozuk frame atılır → "CRC error" |
- Ethernet frame: minimum **64 byte**, maksimum **1518 byte** (802.1Q tag ile 1522).
- **MTU** (Maximum Transmission Unit): Taşınabilecek en büyük paket (payload) = **1500 byte**. **Jumbo frame** (9000 byte) iSCSI/vMotion gibi depolama ağlarında kullanılır; yol üzerindeki **tüm cihazlarda** aynı olmalıdır.

## MAC Adresi
- 48 bit, örn. `00:1A:2B:3C:4D:5E` (Windows `00-1A-2B-3C-4D-5E`, Cisco `001a.2b3c.4d5e`).
- İlk 24 bit **OUI** (üretici), son 24 bit üreticinin verdiği seri. OUI sorgulama: https://maclookup.app
- **Unicast:** Tek cihaz · **Broadcast:** `FF:FF:FF:FF:FF:FF` (herkese) · **Multicast:** İlk byte'ın en düşük biti 1 (örn. `01:00:5E:...`)
- Windows: `getmac /v`, `ipconfig /all` · Cisco: `show interfaces` · Linux: `ip link`
> Telefon ve Windows 10/11'de Wi-Fi için **rastgele MAC** (private MAC) özelliği vardır; MAC tabanlı DHCP rezervasyonu veya filtreleme yapıyorsanız bunu dikkate alın.

## Switch Nasıl Çalışır?
Switch, **MAC adres tablosu** (CAM table) tutarak frame'leri sadece ilgili porta gönderir.
1. **Learning (Öğrenme):** Frame geldiğinde **kaynak MAC** ve geldiği port tabloya yazılır.
2. **Forwarding (İletme):** **Hedef MAC** tabloda varsa frame sadece o porta gönderilir.
3. **Flooding (Taşırma):** Hedef MAC tabloda yoksa (unknown unicast), broadcast veya multicast ise frame geldiği port hariç **tüm portlara** gönderilir.
4. **Filtering:** Hedef aynı porttaysa frame atılır.
5. **Aging:** Kullanılmayan kayıtlar varsayılan **300 saniye** sonra silinir.

```
SW# show mac address-table
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  10    001a.2b3c.4d5e    DYNAMIC     Gi0/1
  10    0050.56aa.bb01    DYNAMIC     Gi0/5
```

### Switching Yöntemleri
| Yöntem | Açıklama |
|---|---|
| **Store-and-forward** | Frame'in tamamı alınır, FCS kontrol edilir, sonra iletilir. Hatalı frame yayılmaz. Çoğu kurumsal switch |
| **Cut-through** | Hedef MAC okunur okunmaz iletilir. Çok düşük gecikme (veri merkezi), hatalı frame'ler de iletilebilir |

## Collision Domain ve Broadcast Domain
| | Collision Domain | Broadcast Domain |
|---|---|---|
| Tanım | Aynı anda veri gönderilince çakışmanın olabileceği alan | Bir broadcast'in ulaştığı tüm cihazlar |
| Hub | Tüm portlar tek collision domain | Tek broadcast domain |
| Switch | **Her port ayrı** collision domain | Tüm portlar tek broadcast domain (**VLAN'lar ile bölünür**) |
| Router | Her port ayrı | **Her arayüz ayrı** broadcast domain |
> Full-duplex switch portlarında çakışma (collision) olmaz; CSMA/CD sadece half-duplex (hub) ortamında gerekir.
> Çok büyük bir broadcast domain (örn. tek VLAN'da 1000+ cihaz) gereksiz broadcast trafiği ve güvenlik riski yaratır → VLAN'larla bölün.

## Duplex ve Speed
- **Half-duplex:** Aynı anda ya gönderir ya alır (telsiz gibi). Hub dönemi.
- **Full-duplex:** Aynı anda hem gönderir hem alır. Modern switch portları.
- **Auto-negotiation:** İki uç en yüksek ortak hız ve duplex'te anlaşır. **Bir taraf sabit, diğeri auto** olursa duplex uyuşmazlığı oluşabilir → yavaşlık, late collision, CRC hataları. Kural: **İki taraf da auto** veya **iki taraf da aynı sabit değer**.
- Cisco: `speed 1000`, `duplex full`, `show interfaces status`

## VLAN (Kavramsal)
- **VLAN**, fiziksel switch'i mantıksal olarak ayrı ağlara (broadcast domain) böler. Örn. IT, Muhasebe, Misafir, IP Telefon, Kamera VLAN'ları.
- Farklı VLAN'lar birbirleriyle ancak **Layer 3 cihaz** (router, L3 switch, firewall) üzerinden haberleşir.
- **Access port:** Tek VLAN, uç cihaz bağlantısı. **Trunk port:** Çok VLAN, **802.1Q tag** ile, switch-switch / switch-router / switch-hypervisor bağlantısı.
- **Native VLAN:** Trunk'ta tag'siz taşınan VLAN (varsayılan 1).
- Faydaları: Güvenlik (segmentasyon), performans (küçük broadcast domain), yönetim kolaylığı.
- Uygulama: [Cisco VLAN](../02-Cisco/02-Switching/VLAN.md)

## STP (Kavramsal)
Yedeklilik için switch'ler arasında birden fazla kablo bağlandığında **Layer 2 döngüsü** oluşur; broadcast'ler sonsuz döner (**broadcast storm**) ve ağ dakikalar içinde çöker. **Spanning Tree Protocol**, bazı portları bloklayarak döngüyü önler; ana yol koparsa bloklu portu açar.
- Bir **root bridge** seçilir (en düşük Bridge ID), diğer switch'ler root'a en iyi yolu seçer.
- **RSTP (802.1w)** hızlı yakınsama sağlar. Uç cihaz portlarında **PortFast + BPDU Guard**.
- Uygulama: [Cisco STP](../02-Cisco/02-Switching/STP.md)

## Link Aggregation / EtherChannel (Kavramsal)
Birden fazla fiziksel bağlantıyı tek mantıksal bağlantı gibi kullanır (bant genişliği + yedeklilik). Standart protokol **LACP (802.1AX)**; sunucu NIC teaming, switch-switch, switch-firewall bağlantılarında kullanılır.
- Uygulama: [Cisco EtherChannel](../02-Cisco/02-Switching/ETHERCHANNEL.md)

## Switch Türleri
| Tür | Özellik | Kullanım |
|---|---|---|
| **Unmanaged** | Ayar yok, tak-çalıştır, VLAN yok | Ev, küçük masa altı genişletme |
| **Smart / Web managed** | Web arayüzü, temel VLAN, QoS | Küçük ofis |
| **Managed (L2)** | CLI, VLAN, STP, port security, SNMP | Kurumsal erişim katmanı |
| **L3 / Multilayer** | Routing, SVI, ACL | Dağıtım/core katmanı |
| **Stackable** | Birden fazla switch tek cihaz gibi yönetilir (StackWise, VSF) | Kabinette yedeklilik ve kolay yönetim |
| **PoE switch** | Port üzerinden elektrik | AP, IP telefon, kamera |

## Diğer Layer 2 Protokolleri
| Protokol | Görev |
|---|---|
| **ARP** | IP → MAC çözümleme → [DNS/DHCP/ARP](10-DNS-DHCP-ARP-NTP.md#arp-address-resolution-protocol) |
| **CDP / LLDP** | Komşu cihaz keşfi (model, port, IP). LLDP standart (802.1AB), CDP Cisco'ya özel. LLDP-MED IP telefonlara Voice VLAN bildirir |
| **802.1X** | Porta bağlanan cihazın kimlik doğrulaması (NAC) → [Ağ Güvenliği](12-Ag-Guvenligi-Temelleri.md) |
| **DTP / VTP** | Cisco'ya özel otomatik trunk ve VLAN dağıtımı → [VLAN](../02-Cisco/02-Switching/VLAN.md) |

---
<sub>İlgili: [Kablolama](03-Kablolama-ve-Fiziksel-Katman.md) · [IP Adresleme](05-IP-Adresleme-ve-Subnetting.md) · [Routing Temelleri](08-Routing-Temelleri.md) · [Switch Security](../02-Cisco/04-Guvenlik/SECURITY.md)</sub>
