<sub>[🏠 Ana Sayfa](../README.md) › [Ekler](README.md) › Donanım ve Depolama</sub>

# 🖥️ Donanım, Depolama, RAID ve Sunucu Bileşenleri

## PC / Sunucu Temel Bileşenleri
| Bileşen | Önemli noktalar |
|---|---|
| **CPU** | Çekirdek/iş parçacığı sayısı, nesil. Sunucularda Intel Xeon / AMD EPYC; sanallaştırma için VT-x/AMD-V |
| **RAM** | DDR4/DDR5; sunucularda **ECC** (hata düzeltmeli) bellek. Slot eşleşmesi (kanal) performansı etkiler |
| **Depolama** | HDD, SATA SSD, NVMe SSD (aşağıda) |
| **Anakart / BIOS-UEFI** | UEFI, Secure Boot, TPM 2.0 (Windows 11 ve BitLocker için) |
| **PSU (Güç kaynağı)** | Sunucularda **yedekli (redundant)** çift PSU; farklı UPS'lere bağlayın |
| **NIC** | 1/10/25 GbE; sunucularda çift port (teaming/LACP) |
| **GPU** | Masaüstünde ekran; sunucuda VDI/AI iş yükleri |

### Sunucu Form Faktörleri
- **Tower:** Küçük ofis, kabinet gerekmez.
- **Rack (1U/2U...):** 19" kabinete monte; veri merkezi standardı.
- **Blade:** Ortak şasi içinde çok sayıda ince sunucu (yüksek yoğunluk).
- **HCI (Hyper-Converged):** Hesaplama + depolama + ağ tek düğümde yazılım tanımlı (Nutanix, VMware vSAN, Azure Local / Storage Spaces Direct).

### Uzaktan Yönetim Kartları (Out-of-Band)
| Üretici | Adı |
|---|---|
| Dell | **iDRAC** |
| HPE | **iLO** |
| Lenovo | **XClarity Controller (XCC)** |
| Supermicro | IPMI / BMC |
Sunucu kapalıyken bile uzaktan **açma/kapama, konsol ekranı (KVM), ISO bağlama, donanım sağlık logları**. Ayrı bir **yönetim VLAN'ında** olmalı, varsayılan parolası değiştirilmeli, internete asla açılmamalı, firmware güncel tutulmalı.

## Depolama Türleri
| Tür | Arayüz | Hız (yaklaşık) | Kullanım |
|---|---|---|---|
| **HDD** (7.2K / 10K / 15K RPM) | SATA / SAS | ~100-250 MB/s, düşük IOPS | Arşiv, yedekleme deposu, büyük kapasite |
| **SATA SSD** | SATA | ~550 MB/s | Genel kullanım |
| **NVMe SSD** | PCIe (M.2, U.2/U.3) | 3.000-14.000 MB/s, çok yüksek IOPS | İşletim sistemi, veritabanı, sanallaştırma |
| **SAS SSD** | SAS | ~1.200-2.400 MB/s | Kurumsal sunucular |
- **IOPS** (saniyedeki giriş/çıkış işlemi) veritabanı ve sanallaştırmada MB/s'den daha önemlidir.
- SSD'lerde **DWPD/TBW** (dayanıklılık) değeri kurumsal kullanımda önemlidir; tüketici SSD'leri sunucuda yoğun yazma altında hızlı yıpranır.
- Disk sağlığı: **S.M.A.R.T.** — `wmic diskdrive get status`, `Get-PhysicalDisk | Get-StorageReliabilityCounter`, CrystalDiskInfo, üretici araçları.

## RAID
Birden fazla diski performans ve/veya **yedeklilik** için birleştirir. **RAID yedekleme değildir!** (silinen dosya, fidye yazılımı, yangın her diskte aynı anda olur.)
| RAID | Min. disk | Kullanılabilir kapasite | Kaç disk arızası tolere eder | Performans | Kullanım |
|---|---|---|---|---|---|
| **RAID 0** (Striping) | 2 | %100 | **0** (bir disk giderse her şey gider) | Okuma/yazma çok hızlı | Geçici veri, asla kritik veri |
| **RAID 1** (Mirroring) | 2 | %50 | 1 | Okuma iyi | İşletim sistemi diski |
| **RAID 5** (Parity) | 3 | (n−1) disk | 1 | Okuma iyi, yazma orta (parity hesaplama) | Dosya sunucusu (büyük HDD'lerde rebuild riski yüksek) |
| **RAID 6** (Çift parity) | 4 | (n−2) disk | 2 | Yazma daha yavaş | Büyük kapasiteli HDD dizileri, yedekleme deposu |
| **RAID 10** (1+0) | 4 | %50 | Her ayna çiftinden 1 (en az 1, şansa göre daha fazla) | **En iyi** okuma/yazma | Veritabanı, sanallaştırma |
- Örnek: 4 × 4 TB disk → RAID 5 = 12 TB, RAID 6 = 8 TB, RAID 10 = 8 TB.
- **Hot spare:** Arızada otomatik devreye giren yedek disk.
- **Rebuild:** Disk değiştikten sonra verinin yeniden oluşturulması; büyük HDD'lerde saatler/günler sürer ve bu sırada ikinci disk arızası riski vardır (RAID 6 / RAID 10 tercih sebebi).
- **Donanım RAID** (kontrolcü kartı: Dell PERC, HPE Smart Array — önbellek ve batarya/flash korumalı) vs **yazılım RAID** (Windows Storage Spaces, Linux mdadm, ZFS).
- Arızalı diski değiştirirken doğru diski çıkardığınızdan emin olun (iDRAC/iLO'da diski "blink" ile yakın).

## Depolama Mimarileri
| Mimari | Açıklama | Protokol |
|---|---|---|
| **DAS** (Direct Attached) | Sunucuya doğrudan bağlı disk | SATA, SAS |
| **NAS** (Network Attached) | Ağ üzerinden **dosya** paylaşımı (Synology, QNAP, NetApp) | SMB, NFS |
| **SAN** (Storage Area Network) | Ağ üzerinden **blok** depolama; sunucu diski yerel disk gibi görür | iSCSI, Fibre Channel, NVMe-oF |
| **Object storage** | Bulut tarzı nesne depolama, sınırsız ölçek | S3 API (yedekleme hedefi, immutable) |
- iSCSI için **ayrı VLAN / ayrı switch**, jumbo frame (9000 MTU uçtan uca), **MPIO** (çoklu yol) önerilir.

## UPS (Kesintisiz Güç Kaynağı)
| Tür | Açıklama | Kullanım |
|---|---|---|
| Offline / Standby | Elektrik kesilince aküye geçer (kısa geçiş süresi) | PC |
| **Line-interactive** | Voltaj düzenleme (AVR) yapar | Küçük sunucu, switch kabineti |
| **Online (Double conversion)** | Cihazlar her zaman aküden/inverterden beslenir, sıfır geçiş süresi | Sistem odası, kritik sunucular |
- Kapasite: **VA** ve **Watt** (yükün toplam Watt'ı UPS Watt değerinin ~%70-80'ini geçmemeli).
- Sunuculara **USB/ağ kartı ile otomatik kapatma** (APC PowerChute, Eaton IPM, NUT) yapılandırın; uzun kesintide sunucular düzgün kapansın.
- Aküler 3-5 yılda bir değiştirilmeli; periyodik **akü testi** yapın.

## Sistem Odası Temelleri
- Sıcaklık ~18-27 °C (ASHRAE önerisi), nem kontrolü, sıcaklık/su sensörü ve alarm.
- Soğuk koridor / sıcak koridor düzeni; kabinette boş U'lara körleme paneli.
- Yangın söndürme (gazlı sistem), erişim kontrolü (kartlı geçiş, kamera).
- Kablo düzeni ve etiketleme → [Kablolama](../01-Network-Temelleri/03-Kablolama-ve-Fiziksel-Katman.md#yapısal-kablolama-structured-cabling)

## Garanti ve Destek
- Sunucu ve ağ cihazlarında **garanti/destek bitiş tarihlerini** envanterde takip edin (Dell/HPE/Lenovo seri no ile garanti sorgulama siteleri).
- Kritik sistemlerde "Next Business Day" yerine **4 saat yerinde müdahale** desteği.
- Cihazların **EoL / EoS** (End of Life / End of Support) tarihlerini takip edin; desteği biten cihaz güvenlik güncellemesi almaz.

---
<sub>İlgili: [Yedekleme (3-2-1)](../08-Yedekleme-Veeam/README.md) · [Sanallaştırma](../07-Sanallastirma/README.md) · [IT Destek Süreçleri](IT-Destek-Surecleri.md)</sub>
