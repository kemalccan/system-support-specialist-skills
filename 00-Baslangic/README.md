<sub>[🏠 Ana Sayfa](../README.md) › Başlangıç</sub>

# 🚀 Başlangıç: Bu Rehber Nasıl Kullanılır?

## Kimler İçin?
- Sistem destek uzmanı / IT help desk / sistem-ağ yöneticisi olmak isteyenler
- CCNA, Microsoft (AZ-800/801) veya Fortinet (NSE) sertifikalarına hazırlananlar
- Günlük işinde hızlı komut ve adım listesine ihtiyaç duyan IT çalışanları

## Önerilen Öğrenme Yolu
```mermaid
flowchart LR
    A[01 Network Temelleri] --> B[02 Cisco]
    B --> C[03 Network Security]
    C --> D[04 Fortigate]
    A --> E[05 Windows]
    E --> F[06 Windows Server]
    F --> K[11 Microsoft 365]
    F --> G[07 Sanallaştırma]
    G --> H[08 Yedekleme]
    F --> I[09 Linux]
    H --> J[10 Git & GitHub]
    K --> L[Ekler: Süreçler, Mülakat, Kariyer]
    J --> L
```
| # | Bölüm | Ne öğrenirsiniz? |
|:-:|---|---|
| 01 | **[Network Temelleri](../01-Network-Temelleri/README.md)** | OSI, kablolama, Ethernet, IP/subnetting, IPv6, routing, Wi-Fi, güvenlik, QoS, WAN/bulut, sorun giderme, ağ tasarımı — her şeyin temeli |
| 02 | **[Cisco](../02-Cisco/README.md)** | Switch/router yapılandırma, VLAN, STP, routing, HSRP, güvenlik, yönetim ve otomasyon ([CCNA Yol Haritası](../02-Cisco/CCNA-Yol-Haritasi.md)) |
| 03 | **[Network Security](../03-Network-Security/README.md)** | Hardening, ağ izleme, Nmap, hping |
| 04 | **[Fortinet Fortigate](../04-Fortinet-Fortigate/README.md)** | Policy, NAT/VIP, güvenlik profilleri, LDAP/FSSO, VPN, SD-WAN, HA |
| 05 | **[Windows](../05-Windows/README.md)** | Komutlar, sorun giderme, kurulum/imaj, Windows 11, BitLocker, profiller, yazıcılar |
| 06 | **[Windows Server](../06-Windows-Server/README.md)** | AD, DNS, DHCP, GPO, File Server, DFS, NPS, AD CS, WSUS ([Lab Senaryosu](../06-Windows-Server/Lab-Senaryosu-Sirket-IT-Yapisi.md)) |
| 07 | **[Sanallaştırma](../07-Sanallastirma/README.md)** | VMware ESXi, Hyper-V, lisanslama |
| 08 | **[Yedekleme - Veeam](../08-Yedekleme-Veeam/README.md)** | 3-2-1, Veeam B&R |
| 09 | **[Linux](../09-Linux/README.md)** | Temel komutlar, AlmaLinux |
| 10 | **[Git & GitHub](../10-Git-GitHub/README.md)** | Notlarınızı ve scriptlerinizi sürümlü saklamak |
| 11 | **[Microsoft 365](../11-Microsoft-365/README.md)** | Entra ID, MFA/Conditional Access, Exchange Online, Intune/Autopilot, Teams/OneDrive |
| 📚 | **[Ekler](../Ekler/README.md)** | IT destek süreçleri (ITIL), donanım/RAID, mülakat soruları, kariyer ve sertifikalar, sözlük |

### Role Göre Kısa Yol
| Hedef rol | Önce | Sonra |
|---|---|---|
| **Help Desk (L1)** | 01 (01-10, 16) · 05 · 11 · [IT Süreçleri](../Ekler/IT-Destek-Surecleri.md) | 06 (AD kullanıcı, GPO, DNS, DHCP) |
| **Sistem Destek (L2)** | 01 · 05 · 06 · 11 | 02 · 04 · 07 · 08 |
| **Network** | 01 (tamamı) · 02 · 03 | 04 · 11-14 (Wi-Fi, güvenlik, QoS, WAN) |

## Lab Ortamı Kurmak (Ücretsiz)
| İhtiyaç | Araç | Not |
|---|---|---|
| Sanallaştırma (masaüstü) | **VMware Workstation Pro** (Kasım 2024'ten beri herkese ücretsiz) veya **Hyper-V** (Windows Pro) / VirtualBox | [VMware Lisanslama](../07-Sanallastirma/VMware-Lisanslama.md) |
| Windows Server | **Evaluation** ISO (180 gün) | https://www.microsoft.com/evalcenter |
| Windows 10/11 Enterprise | Evaluation ISO (90 gün) | Aynı adres |
| Cisco simülasyonu | **Cisco Packet Tracer** (ücretsiz, NetAcad hesabı) | https://www.netacad.com/cisco-packet-tracer |
| Cisco emülasyonu (gerçek IOS) | GNS3 / EVE-NG Community | IOS imajları lisans gerektirir |
| Fortigate | FortiGate VM (sınırlı ücretsiz değerlendirme lisansı) | Fortinet Support portalı |
| ESXi | ESXi 8.0U3e ücretsiz sürüm (nested) | [VMware ESXi](../07-Sanallastirma/VMware-ESXi.md) |
| Yedekleme | Veeam Backup & Replication **Community Edition** (10 iş yüküne kadar ücretsiz) | [Veeam](../08-Yedekleme-Veeam/Veeam-Backup-Replication.md) |
| Linux | AlmaLinux, Ubuntu Server | Ücretsiz |

**Önerilen minimum lab bilgisayarı:** 4+ çekirdek CPU (VT-x/AMD-V açık), **32 GB RAM**, 500 GB+ SSD.

## Sayfalardaki Yazım Kuralları
- `Switch(config)#komut` --- komutun yazıldığı mod/prompt ile birlikte verilir.
- `komut --- açıklama` --- `---` sonrası açıklamadır, komuta dahil değildir.
- `<değer>` --- kendi değerinizle değiştirin (köşeli parantezleri yazmayın).
- ⚡ --- yönetici (Administrator / root) yetkisi gerekir.
- ⚠️ --- dikkat: veri kaybı, kesinti veya güvenlik riski.
- Örneklerdeki IP adresleri, domain (`kemalck.com`, `ad.kemalck.com`) ve parolalar **örnektir**; kendi ortamınıza göre değiştirin. Gerçek ortamda örnek parolaları (`cisco`, `Cisco123!`) **asla** kullanmayın.
- Her sayfanın üstünde konum (breadcrumb), altında **İlgili** sayfalar bulunur.

## Uyarı
> Bu repo kişisel öğrenme notlarından oluşturulmuş bir rehberdir. Komutları **önce lab ortamında** deneyin. Üretim ortamında değişiklik yapmadan önce yedek alın ve kurumunuzun değişiklik yönetimi süreçlerine uyun. Ürün sürümleri değiştikçe menü adları ve komutlar farklılık gösterebilir; her sayfanın sonundaki resmi kaynakları kontrol edin.

---
<p align="center">
<a href="../README.md"><img src="https://img.shields.io/badge/Ana-Sayfa-24292f?style=flat-square" alt="Ana Sayfa"></a>
<a href="../01-Network-Temelleri/README.md"><img src="https://img.shields.io/badge/Sonraki-Network_Temelleri-0969da?style=flat-square" alt="Sonraki Network Temelleri"></a>
</p>
