<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Kablolama ve Fiziksel Katman</sub>

# 🔌 Kablolama ve Fiziksel Katman (Layer 1)

> **Bu sayfada:** Bakır kablo kategorileri · T568A/B ve kablo türleri · Fiber optik · SFP modülleri · PoE · Yapısal kablolama · Fiziksel katman sorunları

## Bakır Kablo: UTP / STP
Ethernet'te en çok kullanılan kablo **twisted pair** (bükümlü çift) kablodur: 4 çift, 8 tel. Bükümler elektromanyetik paraziti (EMI) ve karışmayı (crosstalk) azaltır.

| Tür | Açıklama |
|---|---|
| **UTP** (Unshielded Twisted Pair) | Ekransız, en yaygın, ofis ortamı |
| **STP / FTP / S/FTP** | Ekranlı (folyo/örgü). Fabrika, parazitli ortamlar. Topraklama doğru yapılmalı |

### Kategoriler
| Kategori | Maks. hız | Frekans | Maks. mesafe | Not |
|---|---|---|---|---|
| Cat5e | 1 Gbps | 100 MHz | 100 m | Eski kurulumlarda yaygın, minimum kabul edilen |
| **Cat6** | 1 Gbps (10 Gbps ≈ 37-55 m) | 250 MHz | 100 m | Günümüz ofis standardı |
| **Cat6a** | 10 Gbps | 500 MHz | 100 m | Yeni kurulumlar, Wi-Fi 6/7 AP'ler, PoE++ için önerilen |
| Cat7 / 7a | 10 Gbps | 600 / 1000 MHz | 100 m | ISO standardı, TIA tarafından tanınmaz; GG45/TERA konnektör |
| Cat8 | 25 / 40 Gbps | 2000 MHz | 30 m | Veri merkezi (switch-sunucu kısa mesafe) |

> **100 metre kuralı:** Bakır Ethernet'te bir kanal (link) en fazla **100 m**'dir: 90 m sabit (horizontal) kablo + toplam 10 m patch kablo. Daha uzun mesafe için switch veya fiber gerekir.
> **Solid vs Stranded:** Duvar içi (sabit) kablolar **solid** (tek telli, daha iyi performans), patch kablolar **stranded** (çok telli, esnek) olur.

### T568A ve T568B Renk Sıralaması (RJ-45)
| Pin | T568A | T568B |
|---|---|---|
| 1 | Beyaz-Yeşil | **Beyaz-Turuncu** |
| 2 | Yeşil | **Turuncu** |
| 3 | Beyaz-Turuncu | **Beyaz-Yeşil** |
| 4 | Mavi | Mavi |
| 5 | Beyaz-Mavi | Beyaz-Mavi |
| 6 | Turuncu | **Yeşil** |
| 7 | Beyaz-Kahverengi | Beyaz-Kahverengi |
| 8 | Kahverengi | Kahverengi |
> Türkiye'de ve çoğu kurumda **T568B** kullanılır. Önemli olan bir binada **tek standardın** tutarlı kullanılmasıdır.

### Kablo Türleri
| Tür | Uçlar | Kullanım |
|---|---|---|
| **Düz (Straight-through)** | İki uç aynı (B-B) | Farklı tür cihazlar: PC → Switch, Switch → Router |
| **Çapraz (Crossover)** | Bir uç A, diğer uç B | Aynı tür cihazlar: PC → PC, Switch → Switch (eski cihazlarda) |
| **Rollover / Console** | Pin sırası tamamen ters | PC → Cisco console portu (RJ-45 veya USB-console) |
> **Auto-MDIX:** Günümüz switch ve ağ kartlarının çoğu kablo tipini otomatik algılar; düz kablo her durumda çalışır. 1000BASE-T standardı zaten 4 çiftin hepsini iki yönlü kullanır.

## Fiber Optik
Veriyi **ışık** ile taşır. Elektromanyetik parazitten etkilenmez, çok uzun mesafe ve yüksek hız sağlar; binalar arası ve omurga (backbone) bağlantılarında kullanılır.

| | Single-mode (SMF / Tek mod) | Multi-mode (MMF / Çok mod) |
|---|---|---|
| Çekirdek çapı | ~9 µm | 50 µm (veya eski 62.5 µm) |
| Işık kaynağı | Lazer (1310 / 1550 nm) | LED/VCSEL (850 nm) |
| Mesafe | Kilometrelerce (10-80+ km) | Yüzlerce metre (10G'de OM3 ~300 m, OM4 ~400 m) |
| Dış kılıf rengi (genelde) | Sarı | Turkuaz/Aqua (OM3/OM4), Lime yeşili (OM5), Turuncu (OM1/OM2) |
| Kullanım | Binalar arası, kampüs, ISS, WAN | Bina içi omurga, veri merkezi |

### Konnektörler
| Konnektör | Açıklama |
|---|---|
| **LC** | Küçük, kare, çift (duplex). SFP modüllerinde **en yaygın** |
| **SC** | Kare, büyük. Patch panel, ISS / GPON (genelde yeşil APC) |
| **ST** | Yuvarlak, bayonet kilitli. Eski kurulumlar |
| **MPO/MTP** | Çok fiberli tek konnektör (12/24 fiber). 40/100G veri merkezi |
> **UPC (mavi)** ve **APC (yeşil, açılı)** cilalı konnektörler birbirine **takılmamalıdır**, kayıp yaşanır.
> ⚠️ Fiber ucuna veya optik modüle **asla doğrudan bakmayın**; lazer ışığı görünmez ve göze zarar verir.

## SFP / Transceiver Modülleri
Switch ve firewall'lardaki boş yuvalara takılan, fiber veya bakır bağlantı sağlayan modüller.
| Modül | Hız | Örnek tip |
|---|---|---|
| SFP | 1 Gbps | 1000BASE-SX (MMF, ~550 m), 1000BASE-LX (SMF, 10 km), 1000BASE-T (bakır RJ-45) |
| SFP+ | 10 Gbps | 10GBASE-SR (MMF, 300-400 m), 10GBASE-LR (SMF, 10 km) |
| SFP28 | 25 Gbps | Veri merkezi sunucu bağlantıları |
| QSFP+ / QSFP28 | 40 / 100 Gbps | Omurga, spine-leaf |
| DAC / AOC | 10-100 Gbps | Hazır kablolu modül, raf içi kısa mesafe (DAC bakır, AOC aktif optik) |
- İki uçtaki modüllerin **dalga boyu ve tipi aynı** olmalıdır (SR ↔ SR, LR ↔ LR). **BiDi** modüller tek fiberle çalışır ve çift olarak (farklı dalga boyu) kullanılır.
- Bazı üreticiler sadece kendi (veya onaylı) modüllerini kabul eder. Cisco'da üçüncü taraf modül: `service unsupported-transceiver` (desteklenmez, sorumluluk sizde).
- Modül ve ışık seviyesi kontrolü: Cisco `show interfaces transceiver detail`, Fortigate `get system interface transceiver`.

## Ethernet Fiziksel Standartları
| Standart | Hız | Ortam | Mesafe |
|---|---|---|---|
| 100BASE-TX (Fast Ethernet) | 100 Mbps | Cat5 UTP | 100 m |
| **1000BASE-T** | 1 Gbps | Cat5e/6 UTP | 100 m |
| 1000BASE-SX / LX | 1 Gbps | MMF / SMF | 550 m / 10 km |
| 2.5GBASE-T / 5GBASE-T | 2.5 / 5 Gbps | Cat5e / Cat6 | 100 m (Wi-Fi 6/7 AP uplink'leri) |
| **10GBASE-T** | 10 Gbps | Cat6a | 100 m |
| 10GBASE-SR / LR | 10 Gbps | MMF / SMF | 300-400 m / 10 km |
> İsimlendirme: `[hız]BASE-[ortam]` → **BASE** = baseband, **T** = twisted pair, **S** = short (kısa dalga), **L** = long (uzun dalga).

## PoE (Power over Ethernet)
Ağ kablosu üzerinden cihaza **elektrik** verir: IP telefon, access point, IP kamera, kartlı geçiş okuyucu.
| Standart | Ad | Switch portu çıkışı (PSE) | Cihaza ulaşan (PD) |
|---|---|---|---|
| IEEE 802.3af | PoE | 15,4 W | 12,95 W |
| IEEE 802.3at | PoE+ | 30 W | 25,5 W |
| IEEE 802.3bt Type 3 | PoE++ / 4PPoE | 60 W | 51 W |
| IEEE 802.3bt Type 4 | PoE++ | 90 W | 71,3 W |
- Switch'in **toplam PoE bütçesi** (power budget) sınırlıdır; örn. 370 W'lık 48 portlu bir switch tüm portlara aynı anda 30 W veremez. Kontrol: Cisco `show power inline`.
- PoE switch yoksa **PoE injector** kullanılabilir.
- Uzun kablo ve kalitesiz (CCA - bakır kaplı alüminyum) kablolarda PoE sorunları yaşanır; **saf bakır** kablo kullanın.

## Yapısal Kablolama (Structured Cabling)
```
[Kullanıcı] —patch— [Duvar prizi] ===sabit kablo (≤90 m)=== [Patch panel] —patch— [Switch]   (Kat dağıtım odası / IDF)
                                                                                     ║ fiber omurga
                                                                              [Ana dağıtım odası / MDF] — [Core switch, Firewall, ISS]
```
- **MDF** (Main Distribution Frame): Ana sistem odası; ISS hattı, core switch, sunucular.
- **IDF** (Intermediate Distribution Frame): Kat dağıtım kabinetleri.
- **Patch panel:** Duvardaki kabloların kabinette sonlandırıldığı panel; switch'e kısa patch kablolarla bağlanır.
- **Etiketleme:** Her priz ve patch panel portu aynı numarayla etiketlenmeli (örn. `K2-P024` = 2. kat, 24 numaralı port). İyi etiketleme arıza süresini dramatik kısaltır.
- **Kabinet (Rack):** 19 inç standart; yükseklik **U** ile ölçülür (1U = 4,445 cm). Havalandırma, kablo düzenleyici (cable manager) ve topraklama önemlidir.
- **UPS:** Kabinetteki switch ve firewall'lar kesintisiz güç kaynağına bağlanmalı → [Donanım ve Depolama](../Ekler/Donanim-ve-Depolama.md)

## Fiziksel Katman Sorunları ve Belirtileri
| Belirti | Olası sebep | Kontrol |
|---|---|---|
| Port ışığı yanmıyor / link yok | Kablo kopuk, priz/patch hatalı, port kapalı | Kablo test cihazı, farklı port/kablo, `show interfaces status` |
| Link 100 Mbps'te kalıyor | Kablonun bir çifti kopuk/hatalı sonlandırılmış | Kablo test cihazı (wire map), yeniden konnektör |
| CRC / input error artıyor | Hasarlı kablo, EMI, duplex uyumsuzluğu | `show interfaces` hata sayaçları |
| Late collision | Duplex mismatch (bir taraf full, diğeri half) | İki tarafı da `auto` veya aynı sabit değer |
| Fiber link yok | Tx/Rx ters, kirli konnektör, yanlış modül tipi | Tx/Rx değiştir, fiber temizleme kalemi, ışık seviyesi |

Araçlar: **Kablo test cihazı** (wire map, uzunluk), **Toner & probe** (kablonun hangi porta gittiğini bulma), **Sertifikasyon cihazı** (Fluke DSX, Cat6a performans testi), **OTDR** (fiberde kopukluk mesafesi), **Optik güç ölçer**. → [Sorun Giderme](16-Sorun-Giderme.md)

---
<sub>İlgili: [Ethernet ve Switching](04-Ethernet-ve-Switching-Temelleri.md) · [Ağ Tasarımı](17-Ag-Tasarimi.md) · [Kablosuz Ağ](11-Kablosuz-Ag-WiFi.md)</sub>
