[🏠 Ana Sayfa](../README.md) › Başlangıç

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
    F --> G[07 Sanallaştırma]
    G --> H[08 Yedekleme]
    F --> I[09 Linux]
    H --> J[10 Git & GitHub]
```
1. **[Network Temelleri](../01-Network-Temelleri/README.md)** — OSI, IP, subnetting, portlar. Her şeyin temeli.
2. **[Cisco](../02-Cisco/README.md)** — Switch/router yapılandırma, VLAN, STP, routing. ([CCNA Yol Haritası](../02-Cisco/CCNA-Yol-Haritasi.md))
3. **[Network Security](../03-Network-Security/README.md)** — Hardening, izleme, tarama.
4. **[Fortinet Fortigate](../04-Fortinet-Fortigate/README.md)** — Firewall policy, NAT, VPN.
5. **[Windows](../05-Windows/README.md)** — İstemci komutları ve sorun giderme.
6. **[Windows Server](../06-Windows-Server/README.md)** — AD, DNS, DHCP, GPO, WSUS. ([Lab Senaryosu](../06-Windows-Server/Lab-Senaryosu-Sirket-IT-Yapisi.md))
7. **[Sanallaştırma](../07-Sanallastirma/README.md)** — VMware ESXi, Hyper-V.
8. **[Yedekleme - Veeam](../08-Yedekleme-Veeam/README.md)** — 3-2-1, Veeam B&R.
9. **[Linux](../09-Linux/README.md)** — Temel komutlar, AlmaLinux.
10. **[Git & GitHub](../10-Git-GitHub/README.md)** — Kendi notlarını ve script'lerini sürümlü sakla.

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
Sonraki: [🌐 Network Temelleri](../01-Network-Temelleri/README.md)
