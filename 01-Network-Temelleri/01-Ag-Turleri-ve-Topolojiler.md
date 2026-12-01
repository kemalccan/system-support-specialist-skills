<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Ağ Türleri ve Topolojiler</sub>

# 🗺️ Ağ Türleri, Topolojiler ve Mimariler

> **Bu sayfada:** Ağ nedir · Coğrafi ağ türleri · Fiziksel ve mantıksal topolojiler · Client-server / P2P · Ağ bileşenleri

## Ağ (Network) Nedir?
Birbirine bağlı iki veya daha fazla cihazın **kaynak paylaşmak** (dosya, yazıcı, internet, uygulama) ve **haberleşmek** için oluşturduğu yapıdır. Her ağ üç temel bileşenden oluşur:

| Bileşen | Örnekler |
|---|---|
| **Uç cihazlar (End devices / hosts)** | PC, dizüstü, sunucu, yazıcı, IP telefon, IP kamera, akıllı telefon |
| **Ara cihazlar (Intermediary devices)** | Switch, router, firewall, access point, modem, WLC |
| **İletim ortamı (Media)** | Bakır kablo (UTP), fiber optik, kablosuz (radyo dalgası) |

## Coğrafi Kapsama Göre Ağ Türleri
| Tür | Açılım | Kapsama | Örnek |
|---|---|---|---|
| **PAN** | Personal Area Network | Birkaç metre | Bluetooth kulaklık, telefon-saat |
| **LAN** | Local Area Network | Bina / kampüs | Ofis ağı |
| **WLAN** | Wireless LAN | Bina / kampüs | Ofis Wi-Fi |
| **CAN** | Campus Area Network | Birden fazla bina | Üniversite, fabrika yerleşkesi |
| **MAN** | Metropolitan Area Network | Şehir | Belediye fiber ağı, şehir içi şube bağlantıları |
| **WAN** | Wide Area Network | Şehirler / ülkeler | İstanbul ↔ Kocaeli şube bağlantısı, internet |
| **SAN** | Storage Area Network | Veri merkezi | Sunucuları depolamaya bağlayan ayrı ağ (Fibre Channel, iSCSI) |
| **VPN** | Virtual Private Network | Internet üzerinden | Evden şirkete şifreli tünel → [WAN/VPN](14-WAN-VPN-SD-WAN-ve-Bulut.md) |

> **Internet**, dünya çapındaki ağların ağıdır. **Intranet** şirket içi ağ/portal, **Extranet** iş ortaklarına kontrollü açılan kısımdır.

## Fiziksel Topolojiler
| Topoloji | Yapı | Avantaj | Dezavantaj | Günümüzde |
|---|---|---|---|---|
| **Bus (Ortak yol)** | Tüm cihazlar tek kabloya bağlı | Ucuz | Kablo koparsa tüm ağ çöker, çakışma çok | Kullanılmıyor (eski koaksiyel) |
| **Ring (Halka)** | Her cihaz iki komşusuna bağlı, halka | Düzenli trafik | Bir cihaz/kablo arızası halkayı keser | Bazı metro/endüstriyel ağlarda (çift halka) |
| **Star (Yıldız)** | Tüm cihazlar merkezi switch'e bağlı | Kolay yönetim, bir kablo arızası sadece o cihazı etkiler | Merkez cihaz tek hata noktası | **En yaygın** (Ethernet LAN) |
| **Extended Star / Tree (Ağaç)** | Yıldızların hiyerarşik bağlanması | Ölçeklenebilir | Üst katman arızası alt katmanı etkiler | Kurumsal LAN (core-distribution-access) |
| **Mesh (Örgü)** | Cihazlar birden fazla yolla birbirine bağlı | Çok yüksek yedeklilik | Pahalı, karmaşık | WAN, veri merkezi, Wi-Fi mesh |
| **Partial Mesh** | Sadece kritik noktalar çoklu bağlı | Maliyet / yedeklilik dengesi | - | Şube WAN bağlantıları |
| **Hybrid (Karma)** | Birden fazla topolojinin birleşimi | Esnek | - | Gerçek hayattaki çoğu ağ |

> **Full mesh** bağlantı sayısı formülü: `n × (n − 1) / 2` → 5 lokasyon = 10 bağlantı.

```mermaid
flowchart TB
    subgraph Star["Star (Yıldız)"]
        S((Switch)) --- P1[PC1]
        S --- P2[PC2]
        S --- P3[PC3]
        S --- P4[Yazıcı]
    end
    subgraph Mesh["Partial Mesh (WAN)"]
        R1[Merkez] --- R2[Şube 1]
        R1 --- R3[Şube 2]
        R2 --- R3
        R1 --- R4[DR Site]
    end
```

## Fiziksel vs Mantıksal Topoloji
- **Fiziksel topoloji:** Kabloların ve cihazların gerçekte nasıl bağlandığı (örn. her PC kabinetteki switch'e bağlı → yıldız).
- **Mantıksal topoloji:** Verinin nasıl aktığı; VLAN'lar, IP ağları, routing yolları. Aynı fiziksel switch üzerinde birden fazla mantıksal ağ olabilir → [VLAN](../02-Cisco/02-Switching/VLAN.md).

## Ağ Mimarileri
| Mimari | Açıklama | Örnek |
|---|---|---|
| **Client-Server (İstemci-Sunucu)** | Merkezi sunucu hizmet verir, istemciler talep eder. Merkezi yönetim, güvenlik ve yedekleme kolay. | Active Directory, file server, web sunucusu |
| **Peer-to-Peer (P2P, Eşler arası)** | Her cihaz hem istemci hem sunucu. Küçük ağlarda kolay, ölçeklenmez. | Workgroup (domain'siz Windows ağı), BitTorrent |
| **Cloud / Hybrid** | Hizmetlerin bir kısmı veya tamamı bulutta | Microsoft 365, Azure, hibrit AD → [M365](../11-Microsoft-365/README.md) |

> Windows ortamında **Workgroup** P2P'dir (her bilgisayar kendi kullanıcılarını tutar); **Domain** client-server'dır (kullanıcılar merkezi DC'de) → [Active Directory](../06-Windows-Server/01-Kurulum/Kurulum-ve-AD-DS.md).

## Bant Genişliği, Throughput ve Gecikme
| Terim | Anlamı | Birim |
|---|---|---|
| **Bandwidth (Bant genişliği)** | Hattın teorik maksimum kapasitesi | bps (Mbps, Gbps) |
| **Throughput** | Gerçekte ulaşılan aktarım hızı | bps |
| **Goodput** | Başlıklar hariç, kullanıcı verisinin gerçek hızı | bps |
| **Latency (Gecikme)** | Paketin hedefe ulaşma süresi | ms |
| **Jitter** | Gecikmedeki değişkenlik (ses/görüntüde kritik) | ms |
| **Packet loss** | Kaybolan paket oranı | % |

> ⚠️ **Bit ve Byte farkı:** İnternet hızları **bit** (Mbps), dosya boyutları **byte** (MB) ile ölçülür. 1 Byte = 8 bit → 100 Mbps hat ≈ en fazla 12,5 MB/s indirme.

## Ağ Cihazları (Özet)
| Cihaz | OSI Katmanı | Görev | Detay |
|---|---|---|---|
| Hub | L1 | Sinyali tüm portlara kopyalar | Kullanılmıyor |
| Switch | L2 | MAC adresine göre iletim | [Ethernet ve Switching](04-Ethernet-ve-Switching-Temelleri.md) |
| Router | L3 | Ağlar arası IP yönlendirme | [Routing Temelleri](08-Routing-Temelleri.md) |
| L3 Switch | L2-L3 | Switch + VLAN'lar arası routing | [L3 Switch](../02-Cisco/03-Routing/InterVLAN-Layer3-Switch.md) |
| Firewall | L3-L7 | Güvenlik politikası | [Ağ Güvenliği](12-Ag-Guvenligi-Temelleri.md) |
| Access Point | L1-L2 | Kablosuz erişim | [Wi-Fi](11-Kablosuz-Ag-WiFi.md) |
| Modem / ONT | L1-L2 | ISS hattını (VDSL, fiber) Ethernet'e çevirir | [WAN](14-WAN-VPN-SD-WAN-ve-Bulut.md) |
| Load Balancer | L4-L7 | Trafiği birden fazla sunucuya dağıtır | |
| Proxy | L7 | İstemci adına web isteği yapar, önbellek/filtre | |

---
<sub>İlgili: [OSI ve TCP/IP](02-OSI-ve-TCP-IP.md) · [Kablolama](03-Kablolama-ve-Fiziksel-Katman.md) · [Ağ Tasarımı](17-Ag-Tasarimi.md)</sub>
