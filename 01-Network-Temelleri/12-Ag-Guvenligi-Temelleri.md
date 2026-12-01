<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Ağ Güvenliği Temelleri</sub>

# 🔐 Ağ Güvenliği Temelleri

> **Bu sayfada:** CIA üçlüsü · Temel kavramlar · Saldırı türleri ve önlemleri · Güvenlik kontrolleri (firewall, IDS/IPS, AAA, 802.1X, VPN) · Defense in depth · Zero Trust · Kriptografi temelleri

## CIA Üçlüsü
| İlke | Anlamı | Örnek önlem |
|---|---|---|
| **Confidentiality (Gizlilik)** | Veriye sadece yetkililer erişebilmeli | Şifreleme, erişim kontrolü, MFA |
| **Integrity (Bütünlük)** | Veri izinsiz değiştirilmemeli | Hash, dijital imza, değişiklik logları |
| **Availability (Erişilebilirlik)** | Sistem ihtiyaç duyulduğunda çalışmalı | Yedeklilik, yedekleme, DDoS koruması, UPS |
Ek olarak **AAA**: Authentication (kimsin?), Authorization (ne yapabilirsin?), Accounting (ne yaptın? - loglama).

## Temel Kavramlar
| Terim | Anlamı |
|---|---|
| **Vulnerability (Zafiyet)** | Sistemdeki zayıflık (yamasız yazılım, varsayılan parola) |
| **Threat (Tehdit)** | Zafiyeti kullanabilecek olay/kişi |
| **Exploit** | Zafiyeti kullanan kod/yöntem |
| **Risk** | Tehdidin gerçekleşme olasılığı × etkisi |
| **Attack surface** | Saldırıya açık noktaların toplamı (açık portlar, internete açık servisler) |
| **Zero-day** | Henüz yaması olmayan zafiyet |
| **CVE** | Zafiyetlerin ortak kimlik numarası (örn. CVE-2024-xxxx); CVSS skoru 0-10 kritiklik |
| **Least privilege** | Herkese sadece ihtiyacı kadar yetki |

## Saldırı Türleri ve Önlemleri
| Saldırı | Açıklama | Önlem |
|---|---|---|
| **Phishing / Spear phishing** | Sahte e-posta/site ile kimlik bilgisi çalma | Kullanıcı eğitimi, e-posta filtresi, **MFA**, SPF/DKIM/DMARC |
| **Malware** (virüs, trojan, worm, spyware) | Zararlı yazılım | EDR/antivirüs, güncelleme, uygulama kısıtlama |
| **Ransomware** | Verileri şifreleyip fidye isteme | **Offline/immutable yedek** (3-2-1-1-0), segmentasyon, yama, RDP'yi internete açmamak |
| **DoS / DDoS** | Hizmeti trafikle boğma | ISS/bulut DDoS koruması, firewall DoS policy, rate limiting |
| **Brute force / Password spraying** | Parola deneme | Hesap kilitleme, güçlü parola, MFA, `login block-for` |
| **MITM (Man-in-the-Middle)** | Araya girip trafiği dinleme/değiştirme | Şifreleme (TLS, VPN), DAI, 802.1X |
| **ARP spoofing / poisoning** | Sahte ARP ile trafiği üzerine çekme | **Dynamic ARP Inspection** |
| **Rogue DHCP** | Sahte DHCP sunucusu (sahte gateway/DNS) | **DHCP Snooping** |
| **MAC flooding** | Switch CAM tablosunu doldurup hub gibi davranmaya zorlama | **Port Security** |
| **VLAN hopping** | Başka VLAN'a sızma (switch spoofing, double tagging) | DTP kapatma, native VLAN ≠ 1 |
| **DNS spoofing / poisoning** | Sahte DNS cevabı | DNSSEC, güvenilir DNS, DNS filtreleme |
| **Rogue AP / Evil twin** | Sahte kablosuz erişim noktası | WIPS, 802.1X sertifika doğrulama |
| **Social engineering** | Kullanıcıyı kandırma (telefonla "IT'den arıyorum") | Prosedür (kimlik doğrulama), farkındalık eğitimi |
| **Insider threat** | Kurum içinden kötüye kullanım | Least privilege, loglama, DLP |
| **SQL injection / XSS** | Web uygulama saldırıları | Güvenli kod, WAF |
Uygulamalar: [Cisco Switch Security](../02-Cisco/04-Guvenlik/SECURITY.md) · [Network Hardening](../03-Network-Security/Network-Hardening.md)

## Güvenlik Kontrolleri
### Firewall Türleri
| Tür | Açıklama |
|---|---|
| **Packet filter (stateless)** | Sadece IP/port'a bakar, bağlantı durumunu bilmez (ACL) |
| **Stateful firewall** | Bağlantı durumunu (session) tutar; dönüş trafiğine otomatik izin verir |
| **NGFW / UTM** | Uygulama tanıma (L7), IPS, AV, web filtre, SSL inspection, kullanıcı bazlı policy → [Fortigate](../04-Fortinet-Fortigate/README.md) |
| **WAF** | Web uygulamalarını korur (SQLi, XSS) |
| **Host-based firewall** | İşletim sistemi üzerinde (Windows Defender Firewall) |

### IDS / IPS
- **IDS:** Tespit eder, uyarır (pasif). **IPS:** Tespit eder ve engeller (inline).
- Yöntemler: **İmza tabanlı** (bilinen saldırılar) ve **anomali/davranış tabanlı**.
- False positive (yanlış alarm) / false negative (kaçırılan saldırı) dengesi ayarlanmalı.

### Diğer Kontroller
| Kontrol | Açıklama |
|---|---|
| **802.1X / NAC** | Ağa bağlanan cihaz/kullanıcıyı porta erişim vermeden önce RADIUS ile doğrular |
| **VPN** | Şifreli tünel (IPsec, SSL/TLS) → [WAN/VPN](14-WAN-VPN-SD-WAN-ve-Bulut.md) |
| **Segmentasyon** | VLAN + firewall ile ağları ayırma (kullanıcı, sunucu, yönetim, misafir, IoT/kamera, OT) |
| **DMZ** | İnternete hizmet veren sunucuların iç ağdan ayrı bölgesi |
| **MFA** | Parola + ikinci faktör (uygulama, token, biyometrik). Kimlik saldırılarını büyük ölçüde engeller |
| **EDR / XDR** | Uç noktada davranış izleme ve müdahale (Microsoft Defender for Endpoint vb.) |
| **SIEM** | Logları merkezde toplayıp ilişkilendirme ve alarm (Microsoft Sentinel, Splunk, Wazuh, FortiSIEM) |
| **DLP** | Hassas verinin dışarı çıkışını önleme |
| **Patch management** | Düzenli yama (WSUS, Intune) → [WSUS](../06-Windows-Server/03-Roller/WSUS.md) |
| **Yedekleme** | Fidye yazılımına karşı son savunma → [3-2-1](../08-Yedekleme-Veeam/README.md#3-2-1-yedekleme-kuralı) |

## Defense in Depth (Katmanlı Savunma)
```
Politika & eğitim → Fiziksel güvenlik → Ağ çevresi (firewall, IPS) → İç ağ (VLAN, NAC, segmentasyon)
→ Uç nokta (EDR, yama, BitLocker) → Uygulama → Veri (şifreleme, yedek, DLP)
```
Tek bir önlem yeterli değildir; bir katman aşılırsa diğeri devreye girer.

## Zero Trust
"**Asla güvenme, her zaman doğrula.**" İç ağda olmak güvenilir olmak anlamına gelmez.
- Her erişimde kimlik + cihaz durumu + bağlam doğrulanır (Conditional Access).
- Least privilege, mikro segmentasyon, sürekli izleme.
- Uygulama: Entra ID Conditional Access, ZTNA (VPN yerine uygulama bazlı erişim), Intune uyumluluk politikaları → [MFA ve Conditional Access](../11-Microsoft-365/MFA-ve-Conditional-Access.md)

## Kriptografi Temelleri
| Kavram | Açıklama | Örnek |
|---|---|---|
| **Simetrik şifreleme** | Aynı anahtar ile şifreleme/çözme; hızlı | AES-128/256 |
| **Asimetrik şifreleme** | Açık (public) / gizli (private) anahtar çifti | RSA, ECC |
| **Hash** | Veriden sabit uzunlukta özet; geri döndürülemez, bütünlük kontrolü | SHA-256 (MD5 ve SHA-1 artık güvensiz) |
| **Dijital imza** | Private key ile imzalama, public key ile doğrulama | Kod imzalama, e-posta |
| **Sertifika (X.509)** | Public key'in kime ait olduğunu bir **CA** (sertifika otoritesi) onaylar | HTTPS, LDAPS, VPN → [AD CS](../06-Windows-Server/03-Roller/AD-CS-Sertifika.md) |
| **PKI** | CA, sertifikalar, iptal listeleri (CRL/OCSP) altyapısı | |
> TLS'te asimetrik şifreleme anahtar değişimi için, simetrik şifreleme veri aktarımı için kullanılır (hız).

## Güvenlik Standartları ve Çerçeveler
- **ISO/IEC 27001:** Bilgi güvenliği yönetim sistemi.
- **NIST Cybersecurity Framework (CSF 2.0):** Govern, Identify, Protect, Detect, Respond, Recover.
- **CIS Controls / CIS Benchmarks:** Pratik sıkılaştırma listeleri → https://www.cisecurity.org
- **KVKK:** Türkiye'de kişisel verilerin korunması kanunu; kişisel veri işleyen sistemlerde erişim kontrolü, loglama ve ihlal bildirimi yükümlülükleri.

---
<sub>İlgili: [Network Hardening](../03-Network-Security/Network-Hardening.md) · [Fortigate](../04-Fortinet-Fortigate/README.md) · [Kablosuz Ağ Güvenliği](11-Kablosuz-Ag-WiFi.md#güvenlik)</sub>
