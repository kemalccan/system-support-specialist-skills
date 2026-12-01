<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › Security Fabric, FortiSwitch ve FortiAP</sub>

# Security Fabric: FortiSwitch ve FortiAP'nin Fortigate ile Yönetimi

Fortinet **Security Fabric**, Fortigate'i merkez alarak FortiSwitch, FortiAP, FortiAnalyzer, FortiClient EMS gibi ürünleri tek ekrandan yönetmeyi ve birbirleriyle haberleşmesini (örn. tehdit tespit edilen cihazı switch portunda karantinaya alma) sağlar. Ayrı bir switch/WLC yönetim ürünü gerekmez.

## FortiSwitch (FortiLink)
FortiSwitch'ler Fortigate'e **FortiLink** arayüzü üzerinden bağlanır ve Fortigate tarafından yönetilir; VLAN'lar Fortigate'te arayüz olarak oluşturulur, switch portlarına atanır.
1. Fortigate'te bir veya iki portu (veya varsayılan `fortilink` aggregate arayüzünü) FortiLink olarak ayırın: **WiFi & Switch Controller → FortiLink Interface** (sürüme göre menü adı değişebilir).
2. FortiSwitch'i bu porta bağlayın (switch fabrika ayarlarında, FortiLink modu varsayılan).
3. **WiFi & Switch Controller → Managed FortiSwitches** → keşfedilen switch'i **Authorize** edin. Firmware gerekirse Fortigate üzerinden güncellenir.
4. **VLAN oluşturma:** Network → Interfaces → Create New → Type: VLAN, Interface: fortilink, VLAN ID: 10, IP: 10.10.10.1/24 (gateway), DHCP Server.
5. **Port atama:** WiFi & Switch Controller → FortiSwitch Ports → portun Native VLAN'ını seçin (access) veya Allowed VLANs (trunk). PoE, STP edge port, LLDP profilleri burada.
6. VLAN'lar arası trafik Fortigate policy'leri ile kontrol edilir (her VLAN Fortigate'te bir arayüzdür).
- Avantajları: Tek arayüzden yönetim, FortiView'da port bazında görünürlük, NAC politikaları, tehdit durumunda otomatik port karantinası.
- `execute switch-controller get-conn-status` --- bağlı FortiSwitch'ler
- `diagnose switch-controller switch-info port-stats <seri>` --- port istatistikleri

## FortiAP (Dahili Wireless Controller)
Fortigate dahili bir **WLC** gibi çalışır; ayrı controller lisansı gerekmez (model başına desteklenen AP sayısı sınırlıdır).
1. AP'nin bağlanacağı arayüzde (veya FortiSwitch portunda) **Administrative Access → Security Fabric Connection** (CAPWAP) açık olmalı; AP bu arayüzün DHCP'sinden IP alır.
2. **WiFi & Switch Controller → Managed FortiAPs** → AP'yi **Authorize** edin.
3. **WiFi & Switch Controller → SSIDs → Create New:**
   - Traffic mode: **Tunnel** (trafik CAPWAP ile Fortigate'e gelir, SSID Fortigate'te bir arayüz olur) veya **Local bridge** (trafik AP'nin bağlı olduğu switch VLAN'ına bırakılır).
   - SSID, Security mode: WPA2/WPA3-Personal veya **WPA2/WPA3-Enterprise** (RADIUS/NPS veya Fortigate kullanıcı grupları), Captive portal (misafir).
   - Tunnel modda SSID için IP ve DHCP sunucusu tanımlayın.
4. **FortiAP Profiles:** Radyo ayarları (bant, kanal, güç, otomatik kanal seçimi DARRP), hangi SSID'lerin yayınlanacağı.
5. SSID trafiği için firewall policy yazın (örn. Misafir SSID → wan, iç ağlara deny).
- İzleme: WiFi & Switch Controller → **FortiAP Status / Client Monitor**, WiFi Health.
- CAPWAP: UDP 5246/5247. AP farklı bir ağdaysa (L3), DHCP Option 138 veya DNS ile Fortigate'in IP'si bildirilir.
- Bulut yönetimi alternatifi: FortiAP Cloud.

## Diğer Fabric Bileşenleri
| Ürün | Görev |
|---|---|
| **FortiAnalyzer** | Merkezi log, rapor, olay yönetimi |
| **FortiManager** | Çok sayıda Fortigate'i merkezi yönetme (policy, firmware, config) |
| **FortiClient + EMS** | Uç nokta ajanı: ZTNA, VPN, uyumluluk (compliance), web filtre |
| **FortiAuthenticator** | RADIUS/LDAP/SAML, MFA, misafir yönetimi |
| **FortiNAC** | Ağ erişim kontrolü (cihaz profilleme) |
| **FortiSandbox** | Şüpheli dosyaları izole ortamda çalıştırma |
| **FortiMail / FortiWeb** | E-posta güvenliği / WAF |

---
<sub>İlgili: [Kablosuz Ağ Temelleri](../01-Network-Temelleri/11-Kablosuz-Ag-WiFi.md) · [Cisco WLC](../02-Cisco/06-Yonetim-ve-Otomasyon/Wireless-WLC.md) · [İlk Kurulum](Ilk-Kurulum.md)</sub>
