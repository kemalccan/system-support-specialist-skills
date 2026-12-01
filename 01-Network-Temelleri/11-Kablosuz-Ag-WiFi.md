<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Kablosuz Ağ (Wi-Fi)</sub>

# 📶 Kablosuz Ağ (Wi-Fi / WLAN)

> **Bu sayfada:** 802.11 nesilleri · Frekans bantları ve kanallar · SSID/BSSID · Güvenlik (WPA2/WPA3/802.1X) · AP mimarileri · Roaming · Site survey · Sorun giderme

## Wi-Fi Nesilleri
| Wi-Fi adı | IEEE standardı | Yıl | Bant | Not |
|---|---|---|---|---|
| - | 802.11b | 1999 | 2.4 GHz | 11 Mbps, eski |
| - | 802.11a | 1999 | 5 GHz | 54 Mbps |
| - | 802.11g | 2003 | 2.4 GHz | 54 Mbps |
| **Wi-Fi 4** | 802.11n | 2009 | 2.4 / 5 GHz | MIMO, 600 Mbps'e kadar |
| **Wi-Fi 5** | 802.11ac | 2013 | 5 GHz | MU-MIMO (downlink), 80/160 MHz kanal |
| **Wi-Fi 6** | 802.11ax | 2019-2021 | 2.4 / 5 GHz | OFDMA, yoğun ortamlarda verim, WPA3 zorunlu |
| **Wi-Fi 6E** | 802.11ax | 2021 | + **6 GHz** | 6 GHz bandını ekler, temiz spektrum |
| **Wi-Fi 7** | 802.11be | 2024 (IEEE yayını Temmuz 2025) | 2.4 / 5 / 6 GHz | **MLO** (çoklu bantta aynı anda bağlantı), 320 MHz kanal, 4096-QAM |
> Belirtilen hızlar teoriktir; gerçek throughput genelde yarısının altındadır ve istemci, mesafe, parazit ve kullanıcı sayısına bağlıdır.
> 6 GHz bandının kullanımı ülkeden ülkeye düzenlemeye tabidir; cihaz/AP'nin ülke ayarı doğru yapılmalıdır.

## Frekans Bantları
| | 2.4 GHz | 5 GHz | 6 GHz |
|---|---|---|---|
| Menzil / duvar geçişi | En iyi | Orta | En kısa |
| Hız | Düşük | Yüksek | En yüksek |
| Parazit | Çok (Bluetooth, mikrodalga, komşu ağlar) | Az | En az (sadece Wi-Fi 6E/7 cihazlar) |
| Örtüşmeyen kanal | **1, 6, 11** (sadece 3) | 20+ kanal (DFS kanalları dahil) | Çok sayıda |
| Kullanım | IoT, eski cihazlar, uzak noktalar | Ofis istemcileri | Yeni cihazlar, yüksek yoğunluk |
- **2.4 GHz'te sadece 1, 6, 11** kullanın; araya kanal (örn. 3) koymak hem 1 hem 6 ile parazit yaratır.
- **Kanal genişliği:** 20 MHz (2.4 GHz'te her zaman), ofiste 5 GHz için 20/40 MHz önerilir; 80/160 MHz yüksek hız sağlar ama yoğun ortamda kanal sayısını azaltır.
- **DFS (Dynamic Frequency Selection):** Bazı 5 GHz kanalları radarla paylaşılır; radar algılanırsa AP kanal değiştirmek zorundadır (kısa kesinti).
- **Band steering:** Çift bantlı istemcileri 5 GHz'e yönlendirir.

## Temel Kavramlar
| Terim | Anlamı |
|---|---|
| **SSID** | Kablosuz ağın adı (örn. `KEMALCK-Kurumsal`) |
| **BSSID** | AP radyosunun MAC adresi (her AP/radyo/SSID için farklı) |
| **ESS** | Aynı SSID'yi yayınlayan birden fazla AP (roaming yapılabilen ağ) |
| **RSSI** | Alınan sinyal gücü (dBm). **-67 dBm veya daha iyisi** ses/görüntü için hedef; -70'in altı zayıf, -80 kullanılamaz |
| **SNR** | Sinyal / gürültü oranı (dB). 25 dB+ iyi |
| **Airtime** | Kanal paylaşımlıdır; yavaş/eski bir istemci herkesi yavaşlatır |
| **Hidden SSID** | SSID yayınlanmaz; güvenlik sağlamaz, sadece görünmez yapar |

## Güvenlik
| Yöntem | Durum |
|---|---|
| Open (şifresiz) | Sadece captive portal'lı misafir ağında; trafik şifresiz (OWE/Enhanced Open tercih edin) |
| WEP | ❌ Kırılmış, kullanmayın |
| WPA (TKIP) | ❌ Güvensiz |
| **WPA2-Personal (PSK, AES/CCMP)** | Küçük ofis/ev; tek ortak parola (çalışan ayrıldığında değiştirilmeli) |
| **WPA2-Enterprise (802.1X)** | Kurumsal: her kullanıcı kendi AD hesabı veya sertifikasıyla, **RADIUS** üzerinden doğrulanır |
| **WPA3-Personal (SAE)** | WPA2-PSK'nın yerine; sözlük saldırısına dayanıklı |
| **WPA3-Enterprise** | Kurumsal, isteğe bağlı 192-bit mod |
- Kurumsal öneri: Çalışanlar için **WPA2/WPA3-Enterprise + 802.1X (PEAP-MSCHAPv2 veya EAP-TLS sertifika)** → RADIUS olarak [NPS](../06-Windows-Server/03-Roller/NPS-RADIUS.md); misafirler için **ayrı SSID + ayrı VLAN + sadece internet** (firewall policy ile iç ağa erişim yasak), captive portal ve client isolation.
- **WPS'i kapatın** (PIN saldırısına açık).
- **Rogue AP:** İzinsiz takılmış AP'ler; WLC/WIPS ile tespit edilir. Switch'te 802.1X ve port security yardımcı olur.

## AP Mimarileri
| Mimari | Açıklama | Örnek |
|---|---|---|
| **Autonomous (Bağımsız)** | Her AP ayrı ayrı yönetilir | Ev router'ı, küçük ofis |
| **Controller-based (Lightweight AP + WLC)** | AP'ler merkezi **Wireless LAN Controller**'a bağlanır (Cisco'da CAPWAP tüneli); merkezi config, RF yönetimi, roaming | Cisco Catalyst 9800, Fortinet (FortiGate WiFi Controller + FortiAP), Aruba |
| **Cloud-managed** | Yönetim buluttan | Cisco Meraki, Aruba Central, Ubiquiti UniFi |
| **Mesh** | AP'ler birbirine kablosuz bağlanır (kablo çekilemeyen yerler) | Depo, açık alan |
- AP'yi besleyen switch portu: genelde **trunk** (birden fazla SSID → VLAN) ve **PoE+** (Wi-Fi 6/7 AP'ler için çoğu zaman PoE+ veya PoE++).
- Detay: [Cisco Wireless/WLC](../02-Cisco/06-Yonetim-ve-Otomasyon/Wireless-WLC.md) · [Fortigate Security Fabric (FortiAP)](../04-Fortinet-Fortigate/Security-Fabric-FortiSwitch-FortiAP.md)

## Roaming
İstemcinin bağlantı kopmadan bir AP'den diğerine geçmesi. Karar **istemcide**dir.
- AP kapsama alanları %15-20 örtüşmeli, aynı SSID/güvenlik ayarı olmalı.
- **802.11k** (komşu AP listesi), **802.11v** (yönlendirme önerisi), **802.11r** (Fast BSS Transition, hızlı kimlik doğrulama) roaming'i iyileştirir; eski istemcilerle uyumsuzluk yaratabilir, test edin.
- "Sticky client": İstemci zayıf sinyale rağmen eski AP'de kalır → AP gücünü düşürmek ve minimum RSSI ayarı yardımcı olur.

## Site Survey (Saha Keşfi)
Kurulumdan önce ve sonra kapsama ölçümü:
- **Predictive:** Kat planı üzerinde yazılımla (Ekahau, Hamina) planlama.
- **Passive/Active survey:** Sahada dolaşarak sinyal, SNR, kanal kullanımı ölçümü.
- Kapasiteye göre planlayın (kişi/cihaz sayısı), sadece kapsamaya göre değil. AP'ler genelde **tavana**, kullanıcıların bulunduğu alana yerleştirilir.
- Engeller: Beton, metal raf, cam (metal kaplı), asansör, su (akvaryum, insan kalabalığı) sinyali zayıflatır.

## Wi-Fi Sorun Giderme
| Sorun | Kontrol |
|---|---|
| Bağlanıyor ama internet yok | IP aldı mı (`ipconfig`), DHCP scope dolu mu, VLAN/trunk doğru mu, captive portal |
| Sık kopma | Sinyal (RSSI), parazit, kanal çakışması, roaming ayarları, sürücü güncelliği, güç tasarrufu ayarları |
| Yavaş | Kanal yoğunluğu, 2.4 GHz'e bağlı, eski istemci, AP uplink hızı, ISS hattı |
| Kimlik doğrulama hatası (Enterprise) | NPS logları (Event 6273), sertifika güveni, kullanıcı grup üyeliği, saat |
| Belirli bölgede sorun | Kapsama boşluğu → survey, AP ekleme/taşıma |
Araçlar:
- Windows: `netsh wlan show interfaces` (sinyal %, kanal, BSSID, hız) · `netsh wlan show networks mode=bssid` (çevredeki ağlar ve kanalları) · `netsh wlan show wlanreport` (HTML bağlantı raporu)
- Uygulamalar: WiFi Analyzer (Microsoft Store / Android), inSSIDer, Ekahau
- Kayıtlı Wi-Fi parolası: `netsh wlan show profile name="SSID" key=clear` (yönetici)

---
<sub>İlgili: [Ağ Güvenliği Temelleri](12-Ag-Guvenligi-Temelleri.md) · [NPS / RADIUS](../06-Windows-Server/03-Roller/NPS-RADIUS.md) · [Kablolama ve PoE](03-Kablolama-ve-Fiziksel-Katman.md#poe-power-over-ethernet)</sub>
