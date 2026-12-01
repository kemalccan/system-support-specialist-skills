<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › Güvenlik Profilleri</sub>

# Fortigate Güvenlik Profilleri (Adım Adım)

Kavramlar (AV, IPS, DLP vb. nedir?): [Fortigate README](README.md#güvenlik-özellikleri)

> **Önemli:** Güvenlik profilleri tek başına bir şey yapmaz; bir **Firewall Policy**'ye uygulanmaları gerekir. Policy → **Security Profiles** bölümünde ilgili profiller seçilir.
> Bazı menüler varsayılan olarak gizlidir: **System → Feature Visibility** üzerinden açılır (örn. DNS Filter, DoS Policy, Multiple Interface Policies).
> İmza tabanlı özellikler (AV, IPS, Web Filter kategorileri, App Control) için geçerli **FortiGuard** lisansı gerekir.

## Inspection Mode: Flow-based vs Proxy-based
| | Flow-based | Proxy-based |
|---|---|---|
| Çalışma | Paketler akarken incelenir | Dosya/oturum tamponlanıp tamamı incelenir |
| Performans | Hızlı, düşük gecikme | Daha fazla kaynak |
| Özellik | Çoğu ihtiyaç için yeterli | Bazı ileri özellikler (ör. içerik değiştirme, bazı DLP/web filtre seçenekleri) |
FortiOS 7.x'te inspection mode **policy bazında** seçilir. Varsayılan ve çoğu ortam için önerilen: **flow-based**.

## 1. SSL/SSH Inspection (Diğer profillerin ön koşulu)
Trafiğin büyük çoğunluğu HTTPS olduğu için diğer profillerin etkinliği bu ayara bağlıdır.
| Profil | Ne yapar | Ne zaman |
|---|---|---|
| **certificate-inspection** | Sadece sertifika/SNI'daki alan adına bakar, içeriği açmaz | Web Filter (kategori) ve App Control için çoğu zaman yeterli; sertifika dağıtımı gerekmez |
| **deep-inspection** | Trafiği açıp inceler (man-in-the-middle) | AV, IPS (tam), DLP, dosya engelleme için gerekli |

Deep inspection için:
1. **Security Profiles → SSL/SSH Inspection → deep-inspection** (veya kopyalayıp özelleştirin).
2. **Download Certificate** → Fortigate CA sertifikasını (`Fortinet_CA_SSL`) indirin.
3. Sertifikayı tüm istemcilere **GPO ile dağıtın**: `Computer Configuration → Policies → Windows Settings → Security Settings → Public Key Policies → Trusted Root Certification Authorities` → Import. → [GPO](../06-Windows-Server/02-Active-Directory/GPO.md)
   > Kurumsal CA (AD CS) varsa Fortigate için o CA'dan **alt CA (subordinate) sertifikası** almak daha profesyonel bir yöntemdir → [AD CS](../06-Windows-Server/03-Roller/AD-CS-Sertifika.md)
4. **Exempt (muafiyet) listesi:** Bankacılık, sağlık, devlet (e-Devlet), sertifika sabitlemesi (pinning) yapan uygulamalar (Windows Update, bazı mobil uygulamalar) muaf tutulmalı. Fortigate'in hazır muafiyet listesi vardır; ek kategori/adres ekleyin.
5. Firefox kendi sertifika deposunu kullanabilir (`security.enterprise_roots.enabled` politikası ile Windows deposuna güvenmesi sağlanır).

## 2. Antivirus
**Security Profiles → AntiVirus** → `default` profilini kullanın veya yeni oluşturun:
- Inspected protocols: HTTP, SMTP, POP3, IMAP, FTP, CIFS (SMB)
- **Block** (engelle) veya Monitor (sadece logla)
- **Treat Windows executables in email attachments as viruses** (e-postadaki .exe'leri engelle) — önerilen
- FortiSandbox / FortiGuard Outbreak Prevention (lisansa bağlı)
> Firewall AV'si uç nokta antivirüsünün (Defender/EDR) **yerini tutmaz**; ek bir katmandır.

## 3. Web Filter
**Security Profiles → Web Filter**:
- **FortiGuard Category Based Filter:** Kategorilere göre Allow / Monitor / Block / Warning / Authenticate.
  - Mutlaka engelleyin: *Security Risk* (Malicious Websites, Phishing, Spam URLs, Newly Observed Domain), *Adult/Mature Content*, *Potentially Liable* (gerekiyorsa).
  - Kurum politikasına göre: Sosyal medya, oyun, video akışı, kumar, P2P.
- **Static URL Filter:** Tek site engelleme/izin (örn. `*.example.com` Block, wildcard veya regex).
- **Safe Search** zorlama (Google/Bing/YouTube kısıtlı mod).
- **Rating Overrides:** Yanlış kategorilenmiş bir siteyi kendi kategorinize taşıma.
- **Schedule** ile mesai saati dışında sosyal medyaya izin veren ayrı policy.
> "Site açılmıyor" şikayetinde: **Log & Report → Security Events → Web Filter** → URL ve engelleyen kategori. Site yanlış kategorideyse FortiGuard'a yeniden değerlendirme isteği gönderin: https://www.fortiguard.com/webfilter

## 4. DNS Filter
**Security Profiles → DNS Filter**: Kategorileri DNS sorgusu aşamasında engeller (daha hafif, HTTPS'i açmadan çalışır). Botnet C&C domain engelleme. Policy'de DNS trafiğinin Fortigate'ten geçmesi veya Fortigate'in DNS sunucusu olarak kullanılması gerekir.

## 5. Application Control
**Security Profiles → Application Control**:
- Kategori bazında (P2P, Proxy, Remote Access, Game, Video/Audio) Allow / Monitor / Block / Quarantine.
- **Application Overrides:** Tek uygulama (örn. TeamViewer, AnyDesk, BitTorrent, Tor) engelleme veya izin.
- Proxy/VPN uygulamalarını (web filtresini atlatmak için kullanılır) engelleyin.
- **Traffic shaping** ile uygulamaya bant genişliği sınırı (örn. YouTube 20 Mbps).
> Port'tan bağımsız tanır: TeamViewer 443'ten de çalışsa tanınır.

## 6. Intrusion Prevention (IPS)
**Security Profiles → Intrusion Prevention**:
- Hazır sensörler: `default`, `high_security`, `protect_client`, `protect_http_server`, `protect_email_server`...
- İmzaları kritiklik (Critical/High/Medium), hedef (client/server), işletim sistemine göre filtreleyip **Block** veya **Monitor**.
- **Botnet C&C** engelleme açın.
- İnternete açık sunucular (VIP policy'leri) için mutlaka IPS uygulayın.
- İlk devreye almada **Monitor** ile başlayıp false positive'leri gözlemledikten sonra Block'a geçmek iyi bir pratiktir.

## 7. Data Leak Prevention (DLP)
**Security Profiles → Data Loss Prevention** (bazı sürümlerde Feature Visibility'den açılır): Hazır veri tipleri (kredi kartı, SSN) veya kendi regex/sözlük tanımlarınız (örn. TC kimlik no deseni), dosya türü/boyutu kuralları → Block veya Log.

## 8. Diğer Profiller
- **File Filter:** Dosya türüne göre engelleme (örn. web'den `.exe`, `.msi`, `.bat` indirmeyi engelle).
- **Email Filter (AntiSpam):** SMTP/POP3/IMAP trafiğinde spam filtresi (kurumsal postada genelde M365/FortiMail kullanılır).
- **Video Filter:** YouTube kanal/kategori filtresi (7.0+).

## Örnek Policy Kombinasyonu (LAN → Internet)
| Ayar | Değer |
|---|---|
| Inspection mode | Flow-based |
| AntiVirus | default |
| Web Filter | Kurumsal-WF (kategori engelleri) |
| DNS Filter | default |
| Application Control | Kurumsal-AppCtrl (P2P, proxy engelli) |
| IPS | default (veya protect_client) |
| File Filter | Çalıştırılabilir indirme engeli |
| SSL Inspection | certificate-inspection (başlangıç) → deep-inspection (sertifika dağıtıldıktan sonra) |
| Log Allowed Traffic | Security Events / All Sessions |

## İzleme
- **Dashboard → FortiView** (sürüme göre "FortiView Sources/Destinations/Applications/Websites"): Kim ne kullanıyor, en çok bant genişliği.
- **Log & Report → Security Events:** AV, Web Filter, App Control, IPS olayları.
- `diagnose autoupdate versions` --- imza sürümleri ve lisans durumu.

---
<sub>İlgili: [Firewall Policy, NAT ve VIP](Firewall-Policy-NAT-VIP.md) · [Kullanıcı Doğrulama (LDAP/FSSO)](Kullanici-Dogrulama-LDAP-FSSO.md) · [Troubleshooting](Troubleshooting.md)</sub>
