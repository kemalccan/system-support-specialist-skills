<sub>[🏠 Ana Sayfa](../README.md) › [Ekler](README.md) › Kariyer ve Sertifikalar</sub>

# 🎓 Kariyer Yol Haritası ve Sertifikalar

> ⚠️ Sertifika programları sık değişir (sınav kodları, isimler, emeklilik tarihleri). Aşağıdaki bilgiler Aralık 2026 itibarıyladır; sınava kaydolmadan önce üreticinin resmi sayfasını kontrol edin.

## Kariyer Basamakları (Tipik)
```mermaid
flowchart LR
    A[Help Desk / IT Destek L1] --> B[Sistem Destek Uzmanı L2]
    B --> C[Sistem Yöneticisi]
    B --> D[Network Yöneticisi]
    C --> E[Sistem / Bulut Mühendisi]
    D --> F[Network / Güvenlik Mühendisi]
    E --> G[Mimar / Takım Lideri / IT Müdürü]
    F --> G
    C --> H[Siber Güvenlik: SOC Analisti]
    D --> H
```
| Rol | Odak | Bu repoda |
|---|---|---|
| Help Desk (L1) | Kullanıcı desteği, ticket, Windows/Office, parola, yazıcı | [Windows](../05-Windows/README.md), [M365](../11-Microsoft-365/README.md), [IT Süreçleri](IT-Destek-Surecleri.md) |
| Sistem Destek Uzmanı (L2) | Sunucu, AD, ağ temelleri, yedekleme, sahada destek | Tüm bölümler |
| Sistem Yöneticisi | Windows Server, sanallaştırma, M365/Entra, yedekleme, otomasyon (PowerShell) | [Windows Server](../06-Windows-Server/README.md), [Sanallaştırma](../07-Sanallastirma/README.md) |
| Network Yöneticisi | Switch/router, firewall, VPN, Wi-Fi | [Cisco](../02-Cisco/README.md), [Fortigate](../04-Fortinet-Fortigate/README.md) |
| Güvenlik | Hardening, SIEM, olay müdahalesi | [Network Security](../03-Network-Security/README.md) |

## Sertifikalar
### Başlangıç (Üreticiden Bağımsız)
| Sertifika | Sınav | Not |
|---|---|---|
| **CompTIA A+** | 220-1201 (Core 1) + 220-1202 (Core 2), "V15" — Mart 2025'te yayınlandı | Donanım, işletim sistemi, ağ ve güvenlik temelleri; help desk için en bilinen giriş sertifikası |
| **CompTIA Network+** | N10-009 | Ağ temelleri (bu repodaki Network Temelleri bölümüyle örtüşür) |
| **CompTIA Security+** | SY0-701 | Güvenlik temelleri |
| CompTIA Server+ / Linux+ | | Sunucu / Linux |
Kaynak: https://www.comptia.org/certifications

### Cisco
| Sertifika | Not |
|---|---|
| **CCNA** (200-301) | Mevcut sürüm **v1.1**, son sınav tarihi **2 Şubat 2027**. Yeni blueprint **CCNA v2.0** sınavı **3 Şubat 2027**'de başlıyor (sınav kodu aynı: 200-301); otomasyon/Ansible uygulamaları ağırlık kazanıyor |
| CCNP Enterprise | İleri seviye |
- Hazırlık: Cisco Packet Tracer, Cisco Networking Academy, Jeremy's IT Lab (ücretsiz video), bu repodaki [CCNA Yol Haritası](../02-Cisco/CCNA-Yol-Haritasi.md)
- Kaynak: https://learningnetwork.cisco.com/s/ccna

### Microsoft
| Sertifika | Sınav | Not |
|---|---|---|
| **Windows Server Administrator Associate** (eski adı Windows Server Hybrid Administrator) | **AZ-802** (AZ-800 ve AZ-801 **30 Eylül 2026'da emekliye ayrıldı**; daha önce bu iki sınavla alınmış sertifika yıllık yenilemeyle devam eder) | Windows Server, AD, hibrit (Azure Arc) |
| **Endpoint Administrator Associate** | **MD-102** | Intune, Windows dağıtımı, cihaz yönetimi |
| Microsoft 365 Administrator Expert | MS-102 | Microsoft, Haziran 2026'da MS-102'nin Ekim 2026'da emekliye ayrılacağını ve yerini **AB-650** (AI Services Administrator Associate) sınavının alacağını duyurdu; güncel durumu kontrol edin |
| Azure Administrator Associate | AZ-104 | Azure IaaS yönetimi |
| Identity and Access Administrator | SC-300 | Entra ID, Conditional Access |
| Temel (Fundamentals) | AZ-900, MS-900, SC-900 | Giriş seviyesi; bazıları değişiyor |
- Microsoft rol tabanlı sertifikaları her yıl Microsoft Learn'de **ücretsiz online yenileme** sınavıyla yenilenir.
- Kaynak: https://learn.microsoft.com/credentials/ · Emekliye ayrılan sınavlar: https://learn.microsoft.com/credentials/certifications/retired-certification-exams

### Fortinet (NSE Programı)
| Seviye | Sertifika |
|---|---|
| Temel | **FCF** (Fortinet Certified Fundamentals), **FCA** (Fortinet Certified Associate) |
| Profesyonel | **FCP** (örn. FCP in Secure Networking — FortiGate Administrator sınavı) |
| Uzman | **FCSS**, **FCX** (Expert) |
- Fortinet, Ekim 2025'te sınavların ilerleme seviyesini göstermek için **NSE 1-8** numaralandırmasını geri getirdi; sertifika adları FCF/FCA/FCP/FCSS/FCX olarak devam ediyor. Program 2026'da da güncellendi; güncel durum için resmi sayfayı kontrol edin.
- Temel eğitimler (FCF/FCA) **ücretsizdir**: https://training.fortinet.com
- Kaynak: https://www.fortinet.com/training-certification

### Diğer Faydalı Sertifikalar
| Alan | Sertifika |
|---|---|
| Sanallaştırma | VMware VCP-DCV (Broadcom), Proxmox eğitimleri |
| Yedekleme | Veeam VMCE |
| Linux | LPI LPIC-1, Red Hat RHCSA |
| ITSM | **ITIL 4 Foundation** → [IT Destek Süreçleri](IT-Destek-Surecleri.md) |
| Güvenlik | (ISC)² CC (Certified in Cybersecurity, giriş), CompTIA CySA+ |

## Ücretsiz Öğrenme Kaynakları
| Kaynak | İçerik |
|---|---|
| Microsoft Learn | Windows Server, Azure, M365, Intune — ücretsiz eğitim yolları ve sandbox |
| Cisco Networking Academy | Packet Tracer, CCNA eğitimleri |
| Fortinet Training Institute | FCF/FCA ücretsiz kurslar |
| Professor Messer | CompTIA A+/Network+/Security+ ücretsiz videoları |
| Jeremy's IT Lab | CCNA ücretsiz video ve lab |
| Cisco DevNet | Otomasyon sandbox'ları |
| YouTube Türkçe kanallar | ÇözümPark, Bilgiyolu ve benzeri Türkçe teknik içerikler |
| **Kendi lab'iniz** | [Lab Senaryosu](../06-Windows-Server/Lab-Senaryosu-Sirket-IT-Yapisi.md) + [Ücretsiz lab araçları](../00-Baslangic/README.md#lab-ortamı-kurmak-ücretsiz) |

## İş Arama İpuçları
- CV'de sertifikaların yanında **somut deneyimleri** yazın: "AD + DNS + DHCP + WSUS içeren 2 lokasyonlu lab ortamı kurdum", "Fortigate ile site-to-site VPN yapılandırdım".
- **GitHub portföyü:** Bu repo gibi dokümantasyon ve scriptler, mülakatta güçlü bir referanstır.
- LinkedIn'de öğrendiklerinizi kısa yazılarla paylaşın.
- Mülakata hazırlık: [Mülakat Soruları](Mulakat-Sorulari.md)

---
<sub>İlgili: [Başlangıç](../00-Baslangic/README.md) · [Mülakat Soruları](Mulakat-Sorulari.md) · [IT Destek Süreçleri](IT-Destek-Surecleri.md)</sub>
