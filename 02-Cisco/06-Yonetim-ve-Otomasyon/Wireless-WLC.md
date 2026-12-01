<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Wireless / WLC</sub>

# Cisco Wireless: WLC ve Lightweight AP Temelleri

Kavramlar (Wi-Fi standartları, kanallar, güvenlik): [Kablosuz Ağ](../../01-Network-Temelleri/11-Kablosuz-Ag-WiFi.md)

## Mimari
| Bileşen | Görev |
|---|---|
| **Lightweight AP (LAP)** | Radyo işlevleri; yönetim ve config WLC'den gelir |
| **WLC (Wireless LAN Controller)** | Merkezi yönetim: SSID/WLAN, güvenlik, RF (kanal/güç), roaming, istemci takibi. Güncel platform: **Catalyst 9800** (donanım, sanal 9800-CL veya switch üzerinde embedded) |
| **CAPWAP** | AP ile WLC arasındaki tünel protokolü: UDP **5246** (kontrol, DTLS şifreli), UDP **5247** (veri) |
| **Mobility Express / EWC** | WLC'nin AP içinde çalıştığı küçük ortam çözümü (Embedded Wireless Controller) |
| **Meraki** | Bulut yönetimli Cisco Wi-Fi (WLC yok) |

### AP Modları
- **Local:** Varsayılan; istemci trafiği CAPWAP ile WLC'ye taşınır (central switching).
- **FlexConnect:** Şubelerde; trafik yerelde switch'e bırakılır, WLC'ye bağlantı koparsa bile çalışmaya devam eder.
- **Monitor / Sniffer / Bridge (mesh):** İzleme, paket yakalama, kablosuz köprü.

## AP'nin WLC'ye Katılması (Join Süreci)
1. AP PoE ile açılır, **DHCP**'den IP alır.
2. WLC'yi şu yöntemlerle bulur: önceden kayıtlı WLC, **DHCP Option 43** (WLC IP'si), **DNS** (`CISCO-CAPWAP-CONTROLLER.<domain>` A kaydı), aynı subnet'te broadcast.
3. CAPWAP tüneli kurulur, gerekirse AP yazılımı WLC sürümüne güncellenir, config indirilir.

AP'nin bağlı olduğu switch portu:
```
Switch(config)# interface gi1/0/10
Switch(config-if)# description AP-KAT1-01
! Local mod: AP sadece yönetim VLAN'ında, access port yeterli
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 99
! FlexConnect (yerel switching): trunk + SSID VLAN'ları
! Switch(config-if)# switchport mode trunk
! Switch(config-if)# switchport trunk native vlan 99
! Switch(config-if)# switchport trunk allowed vlan 10,60,99
Switch(config-if)# spanning-tree portfast
Switch(config-if)# power inline auto
```
> Windows DHCP'de Option 43: Cisco AP'ler için değer **hex** formatında (`f1` + uzunluk + WLC IP'leri) girilir; üretici dokümanına göre hesaplayın.

## Catalyst 9800'de WLAN Oluşturma (Özet)
9800 yapılandırma modeli "**profil + tag**" mantığındadır:
1. **WLAN Profile:** SSID adı, güvenlik (WPA2/WPA3, PSK veya 802.1X + AAA sunucusu).
2. **Policy Profile:** VLAN, QoS, central/local switching.
3. **Policy Tag:** WLAN Profile ↔ Policy Profile eşleşmesi.
4. **Site Tag / RF Tag:** AP'nin bulunduğu yer (Local/FlexConnect) ve RF ayarları.
5. Tag'leri AP'lere atayın (Configuration → Wireless Setup → Advanced veya AP bazında).
GUI: **Configuration → Tags & Profiles**. Yeni başlayanlar için **Wireless Setup → Basic** sihirbazı.

## 802.1X (WPA2/WPA3-Enterprise) için
- WLC'de **AAA → RADIUS sunucusu** ekleyin (Windows NPS veya Cisco ISE), shared secret.
- WLAN güvenliğinde 802.1X ve AAA method list'i seçin.
- NPS tarafında WLC'yi **RADIUS client** olarak ekleyip kablosuz için network policy oluşturun → [NPS / RADIUS](../../06-Windows-Server/03-Roller/NPS-RADIUS.md)

## Doğrulama ve Sorun Giderme
- `show ap summary` --- katılmış AP'ler
- `show wlan summary` --- WLAN/SSID'ler
- `show wireless client summary` --- bağlı istemciler
- `show ap dot11 5ghz summary` --- kanal ve güç
- AP katılmıyorsa: PoE yeterli mi, AP IP aldı mı, WLC'ye UDP 5246/5247 açık mı, Option 43/DNS doğru mu, ülke kodu ve sürüm uyumu, saat (sertifika doğrulaması için NTP).

---
<sub>İlgili: [Kablosuz Ağ Temelleri](../../01-Network-Temelleri/11-Kablosuz-Ag-WiFi.md) · [Fortigate FortiAP](../../04-Fortinet-Fortigate/Security-Fabric-FortiSwitch-FortiAP.md) · [NPS](../../06-Windows-Server/03-Roller/NPS-RADIUS.md)</sub>
