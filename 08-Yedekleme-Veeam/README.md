[🏠 Ana Sayfa](../README.md) › Yedekleme - Veeam

# 💾 Yedekleme ve Veeam Backup

| Sayfa | Konu |
|---|---|
| [Veeam Backup & Replication](Veeam-Backup-Replication.md) | Kurulum, ortam ekleme (vCenter / fiziksel), repository, job, restore türleri |
| [Veeam PowerShell](Veeam-PowerShell.md) | Job ve servis yönetimi komutları |
| [Windows Server Backup](../06-Windows-Server/04-Yedekleme/Windows-Server-Backup.md) | wbadmin, DC System State |

## 3-2-1 Yedekleme Kuralı
- **3** kopya veri (1 canlı + 2 yedek)
- **2** farklı ortam/medya (örn. disk + teyp/bulut/NAS)
- **1** kopya **site dışında** (offsite / bulut)

Günümüzde fidye yazılımlarına (ransomware) karşı **3-2-1-1-0** olarak genişletilmiştir:
- **1** kopya **offline / air-gapped veya immutable** (değiştirilemez; örn. Veeam Hardened Linux Repository, S3 Object Lock)
- **0** hata: Yedekler düzenli olarak **geri yükleme testinden** geçirilmeli (Veeam SureBackup).

## Temel Kavramlar
- **RPO (Recovery Point Objective):** En fazla ne kadar veri kaybını göze alabiliriz? (Günde 1 yedek → RPO 24 saat)
- **RTO (Recovery Time Objective):** Sistem ne kadar sürede tekrar çalışmalı?
- **Full / Incremental / Differential:** Tam yedek / son yedekten bu yana değişenler / son tam yedekten bu yana değişenler.
- **Retention:** Kaç geri dönüş noktası (restore point) veya gün saklanacağı. GFS (Grandfather-Father-Son) ile haftalık/aylık/yıllık uzun dönem yedek.
- **Snapshot ≠ Yedek; RAID ≠ Yedek; Senkronizasyon (OneDrive) ≠ Yedek.**

---
Önceki: [☁️ Sanallaştırma](../07-Sanallastirma/README.md) · Sonraki: [🐧 Linux](../09-Linux/README.md)
