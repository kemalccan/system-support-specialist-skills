<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › NPS / RADIUS</sub>

# NPS (Network Policy Server) - RADIUS Sunucusu

NPS, Microsoft'un **RADIUS** sunucusudur. Ağ cihazlarına (Wi-Fi controller, switch, VPN/firewall) gelen kimlik doğrulama isteklerini **Active Directory** hesaplarıyla doğrular ve grup üyeliğine göre erişim verir.

Kullanım alanları:
- **WPA2/WPA3-Enterprise Wi-Fi (802.1X):** Kullanıcılar AD hesabı/sertifikasıyla Wi-Fi'ye bağlanır → [Kablosuz Ağ](../../01-Network-Temelleri/11-Kablosuz-Ag-WiFi.md#güvenlik)
- **VPN kimlik doğrulama:** Fortigate, RRAS, diğer VPN'ler → [Fortigate LDAP/RADIUS](../../04-Fortinet-Fortigate/Kullanici-Dogrulama-LDAP-FSSO.md#6-radius-ile-doğrulama-alternatif)
- **Kablolu 802.1X (NAC):** Switch portuna bağlanan bilgisayarın doğrulanması
- **Network cihazlarına yönetici girişi:** Switch/router/firewall'a AD hesabıyla giriş → [Cisco AAA](../../02-Cisco/06-Yonetim-ve-Otomasyon/Cihaz-Yonetimi.md#aaa-ve-merkezi-kimlik-doğrulama-tacacsradius)
- **MFA:** NPS Extension for Microsoft Entra MFA ile VPN/RADIUS girişlerine ikinci faktör

## RADIUS Terimleri
| Terim | Anlamı |
|---|---|
| **Supplicant** | Bağlanmak isteyen istemci (laptop, telefon) |
| **Authenticator / RADIUS Client** | Ağ cihazı: AP/WLC, switch, firewall. NPS'te "RADIUS Client" olarak tanımlanır |
| **Authentication Server** | NPS |
| **Shared Secret** | RADIUS client ile NPS arasındaki ortak parola |
| Portlar | UDP **1812** (authentication), **1813** (accounting) |

## Kurulum
1. **Add Roles and Features → Network Policy and Access Services**. Konsol: `nps.msc`
2. NPS'e sağ tık → **Register server in Active Directory** (kullanıcıların dial-in özelliklerini okuyabilmesi için; NPS sunucusu "RAS and IAS Servers" grubuna eklenir).
3. 802.1X (PEAP) için NPS sunucusunda bir **sunucu sertifikası** olmalı (istemcilerin güvendiği bir CA'dan; kurumsal CA ile kolay) → [AD CS](AD-CS-Sertifika.md)

## Örnek: Kurumsal Wi-Fi (WPA2-Enterprise, PEAP-MSCHAPv2)
### 1. RADIUS Client ekleme
`NPS → RADIUS Clients and Servers → RADIUS Clients → New`
- Friendly name: `WLC-01` (veya Fortigate, AP)
- Address: Cihazın IP'si (NPS'e isteği gönderen IP)
- Shared secret: Güçlü, uzun bir parola (cihazda da aynısı girilir)

### 2. Network Policy
`Policies → Network Policies → New` (veya NPS ana ekranında **"RADIUS server for 802.1X Wireless or Wired Connections" → Configure 802.1X** sihirbazı)
- **Conditions:** Windows Groups = `KEMALCK\GG_WiFi_Kullanicilar` (ve/veya Domain Computers), NAS Port Type = **Wireless - IEEE 802.11**
- **Access Permission:** Access granted
- **Authentication Methods:** EAP Types → **Microsoft: Protected EAP (PEAP)** → Edit → sunucu sertifikasını seçin, iç yöntem **EAP-MSCHAP v2**. Güvensiz yöntemleri (PAP, CHAP, MS-CHAP) işaretlemeyin.
- **Settings:** (opsiyonel) VLAN atama için RADIUS attribute'ları (`Tunnel-Type=VLAN`, `Tunnel-Medium-Type=802`, `Tunnel-Pvt-Group-ID=<VLAN ID>`) — gruba göre dinamik VLAN.
- Policy sırası önemlidir (yukarıdan aşağı, ilk eşleşen).

### 3. İstemci tarafı
GPO ile kablosuz profil dağıtın: `Computer Configuration → Policies → Windows Settings → Security Settings → Wireless Network (IEEE 802.11) Policies` → SSID, WPA2-Enterprise, PEAP, **"Verify the server's identity by validating the certificate"** ✅ + kök CA + NPS sunucu adı (sahte AP saldırılarına karşı kritik).
> **Daha güvenli:** Parola yerine **EAP-TLS** (bilgisayar/kullanıcı sertifikası, AD CS auto-enrollment ile otomatik dağıtım). Windows 11'de Credential Guard açıkken **PEAP-MSCHAPv2 ile kayıtlı kimlik bilgisi (SSO) kullanılamaz**; Microsoft sertifika tabanlı kimlik doğrulamaya geçişi önerir.

## Yedeklilik
İkinci bir NPS sunucusu kurun; ayarları dışa/içe aktarın: `netsh nps export filename="C:\nps.xml" exportPSK=YES` → diğer sunucuda `netsh nps import filename="C:\nps.xml"`. Ağ cihazlarına iki RADIUS sunucusu tanımlayın.

## Sorun Giderme
- Event Viewer → **Custom Views → Server Roles → Network Policy and Access Services** veya Security log:
  - **6272:** Erişim verildi
  - **6273:** Erişim reddedildi → **Reason Code** ve hangi policy'nin eşleştiği yazar (örn. 16 = yanlış parola, 48 = hiçbir policy eşleşmedi, 65 = dial-in izni yok, 22 = EAP türü uyuşmuyor)
- Log dosyaları: `C:\Windows\System32\LogFiles\` (Accounting → Log File Properties).
- Sık sebepler: Shared secret uyuşmazlığı, RADIUS client IP'si yanlış (NAT/farklı arayüz), kullanıcı gruba üye değil, sertifika süresi dolmuş/istemci güvenmiyor, NPS AD'ye kayıtlı değil, saat farkı.

---
<sub>İlgili: [AD CS](AD-CS-Sertifika.md) · [Kablosuz Ağ](../../01-Network-Temelleri/11-Kablosuz-Ag-WiFi.md) · [Cisco WLC](../../02-Cisco/06-Yonetim-ve-Otomasyon/Wireless-WLC.md) · [VPN Client-to-Site](VPN-Client-to-Site.md)</sub>
