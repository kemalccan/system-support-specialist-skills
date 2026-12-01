<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Routing Temelleri</sub>

# 🧭 Routing (Yönlendirme) Temelleri

> **Bu sayfada:** Router ne yapar · Default gateway · Routing tablosu · Longest prefix match · AD ve metric · Static vs dynamic · Routing protokolleri karşılaştırması · First Hop Redundancy

## Router Ne Yapar?
Router, **farklı IP ağlarını** birbirine bağlar ve paketin hedef IP adresine bakarak **en iyi yolu** seçip bir sonraki adıma (next hop) iletir. Her paket için:
1. Hedef IP'yi okur.
2. **Routing tablosunda** en uygun kaydı arar.
3. Paketi ilgili çıkış arayüzüne / next-hop'a gönderir; **TTL**'i 1 azaltır (TTL 0 olursa paket atılır, kaynağa ICMP "Time Exceeded" gönderilir — `tracert` bu mantıkla çalışır).
4. Yeni bir Layer 2 frame oluşturur: **MAC adresleri her hop'ta değişir, IP adresleri (NAT yoksa) değişmez.**

## Default Gateway
Bir bilgisayar paketi göndermeden önce hedefin **kendi ağında** olup olmadığına bakar (kendi IP + subnet mask ile):
- **Aynı ağdaysa:** Hedefin MAC'ini ARP ile bulur, doğrudan gönderir.
- **Farklı ağdaysa:** Paketi **default gateway**'e (router'ın o ağdaki arayüz IP'si) gönderir.
> Gateway yanlış/boşsa: aynı ağdaki cihazlara erişilir ama başka ağlara ve internete erişilemez. Subnet mask yanlışsa cihaz yerel ağdaki bazı cihazları "uzak" sanabilir veya tersi.

## Routing Tablosu
Bir routing kaydı şunları içerir: **hedef ağ/prefix, next-hop veya çıkış arayüzü, kaynak (connected/static/protokol), AD, metric**.

Route kaynakları:
| Kaynak | Açıklama |
|---|---|
| **Connected (C)** | Router'ın kendi arayüzlerindeki ağlar; arayüz up olunca otomatik eklenir |
| **Local (L)** | Arayüzün kendi IP'si (/32) |
| **Static (S)** | Yönetici tarafından elle girilen |
| **Default route (S\* / 0.0.0.0/0)** | Tabloda eşleşme yoksa kullanılan "son çare" yolu (genelde internet) |
| **Dynamic (O, D, R, B...)** | Routing protokolleriyle öğrenilen |

Windows'ta: `route print` · Cisco'da: `show ip route` · Linux'ta: `ip route` · Fortigate: `get router info routing-table all`

## Longest Prefix Match (En Uzun Eşleşme)
Birden fazla kayıt hedefle eşleşirse **en spesifik (en uzun prefix)** olan seçilir. Bu, AD ve metric'ten **önce** uygulanır.

Hedef `10.1.1.50` için tablo:
| Route | Eşleşir mi? |
|---|---|
| `0.0.0.0/0` | ✅ (her şey) |
| `10.0.0.0/8` | ✅ |
| `10.1.0.0/16` | ✅ |
| `10.1.1.0/24` | ✅ ← **seçilir** (en uzun: /24) |
| `10.1.2.0/24` | ❌ |

## Administrative Distance (AD) ve Metric
1. **Longest prefix match** → aynı prefix uzunluğunda birden fazla kaynak varsa:
2. **AD (güvenilirlik):** Düşük olan kazanır (farklı kaynaklar arasında).
3. **Metric (maliyet):** Aynı protokol içinde düşük olan kazanır. Eşitse **ECMP** (eşit maliyetli yük dengeleme).

| Kaynak | Varsayılan AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EIGRP (external) | 170 |
| iBGP | 200 |
| Bilinmeyen / kullanılamaz | 255 |
> **Floating static route:** AD'si yükseltilmiş (örn. 200) yedek static route; ana yol (örn. OSPF, AD 110) kaybolunca devreye girer.

## Static vs Dynamic Routing
| | Static | Dynamic |
|---|---|---|
| Yapılandırma | Elle, her route | Protokol ağları otomatik öğretir |
| Ölçeklenebilirlik | Küçük ağlar | Büyük ağlar |
| Topoloji değişince | Elle güncelleme gerekir | Otomatik yeniden hesaplar |
| Kaynak kullanımı | Yok | CPU/RAM/bant genişliği |
| Güvenlik/öngörülebilirlik | Yüksek | Kimlik doğrulama gerektirir |
| Tipik kullanım | Stub (tek çıkışlı) ağlar, default route, şube | Kampüs, çok yollu WAN, ISS |

## Dinamik Routing Protokolleri
### Sınıflandırma
- **IGP (Interior Gateway Protocol):** Bir kurum/otonom sistem (AS) **içinde**: RIP, EIGRP, OSPF, IS-IS
- **EGP (Exterior Gateway Protocol):** Kurumlar / ISS'ler **arasında** (internetin routing protokolü): **BGP**
- **Distance Vector:** Komşusundan duyduğuna güvenir, "uzaklık + yön" bilir (RIP). EIGRP "advanced distance vector".
- **Link-State:** Her router tüm topolojinin haritasını çıkarır ve en kısa yolu kendisi hesaplar (Dijkstra/SPF): OSPF, IS-IS.
- **Path Vector:** Geçilen AS yolunu taşır: BGP.

### Karşılaştırma
| Protokol | Tür | Metric | AD | Standart | Kullanım |
|---|---|---|---|---|---|
| **RIPv2** | Distance vector | Hop sayısı (max 15) | 120 | Açık (RFC 2453) | Eski/küçük ağlar, lab |
| **EIGRP** | Advanced DV | Bant genişliği + gecikme (composite) | 90 | Cisco (RFC 7868 olarak yayınlandı, pratikte Cisco) | Cisco ağırlıklı kurumlar |
| **OSPF** | Link-state | Cost (bant genişliğine göre) | 110 | Açık (RFC 2328, v3: RFC 5340) | **Kurumsal ağlarda en yaygın IGP** |
| **IS-IS** | Link-state | Cost | 115 | Açık (ISO) | ISS ve büyük omurgalar |
| **BGP** | Path vector | Path attribute'ları (AS-path, local pref...) | 20 / 200 | Açık (RFC 4271) | İnternet, çoklu ISS, büyük WAN, SD-WAN |
> Sistem destek uzmanı olarak en çok **static route**, **default route** ve **OSPF** ile karşılaşırsınız; çift ISS'li şirketlerde **BGP** ve **SD-WAN** görülür.

Uygulama: [Cisco Static Routing](../02-Cisco/03-Routing/Static-Routing.md) · [OSPF](../02-Cisco/03-Routing/OSPF.md) · [EIGRP](../02-Cisco/03-Routing/EIGRP.md)

## Inter-VLAN Routing
VLAN'lar ayrı ağlar olduğu için aralarında routing gerekir: **Router on a Stick** (sub-interface), **Layer 3 switch** (SVI) veya **firewall** (her VLAN bir arayüz, aradaki trafik policy ile kontrol edilir).
→ [Router on a Stick](../02-Cisco/03-Routing/InterVLAN-Router-on-a-Stick.md) · [L3 Switch](../02-Cisco/03-Routing/InterVLAN-Layer3-Switch.md)

## First Hop Redundancy (Gateway Yedekliliği)
İstemcilerin gateway'i tek bir router ise o router çöktüğünde herkes ağ dışına çıkamaz. **FHRP** protokolleri iki/üç router'ı tek bir **sanal IP** (gateway) arkasında birleştirir:
| Protokol | Standart | Not |
|---|---|---|
| **HSRP** | Cisco | Active/Standby → [HSRP](../02-Cisco/03-Routing/HSRP.md) |
| **VRRP** | Açık (RFC 5798) | Çoklu üretici; Fortigate de destekler |
| **GLBP** | Cisco | Yük dengelemeli |
Firewall'larda aynı amaç **HA cluster** ile sağlanır → [Fortigate HA](../04-Fortinet-Fortigate/HA.md)

## NAT ve Routing İlişkisi
Private IP'ler internette yönlendirilmediği için kurum çıkışında **NAT/PAT** yapılır; dönüş trafiği NAT tablosuyla doğru iç cihaza iletilir. → [NAT / PAT](../02-Cisco/03-Routing/NAT-PAT.md)

---
<sub>İlgili: [IP Adresleme](05-IP-Adresleme-ve-Subnetting.md) · [WAN ve SD-WAN](14-WAN-VPN-SD-WAN-ve-Bulut.md) · [Sorun Giderme](16-Sorun-Giderme.md)</sub>
