<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Windows Server Backup</sub>

# Windows Server Backup ve DC Yedekleme

> Bizim yapımızda tüm yapıyı kurduktan sonra yedekleme için **Windows Server Backup yerine Veeam Backup & Replication** kullanacağız → [Veeam Backup](../../08-Yedekleme-Veeam/Veeam-Backup-Replication.md). Yine de Windows Server Backup'ı bilmek, küçük ortamlar ve DC'nin **System State** yedeği için faydalıdır.
> Veeam 12 eğitim serisi: https://www.youtube.com/watch?v=TRGeVpfRTKc&list=PLx9CclV47ioiUfzngSqZEb5nrM8WL7-Sq

## Kurulum
- **Add Roles and Features → Features → Windows Server Backup**
- PowerShell: `Install-WindowsFeature Windows-Server-Backup`
- Konsol: `wbadmin.msc`

## Yedek Türleri
- **Full Server (Bare Metal Recovery):** Tüm sunucu; donanım çöktüğünde sıfırdan geri dönüş.
- **System State:** AD veritabanı (NTDS.dit), SYSVOL, registry, boot dosyaları. **Domain Controller için kritik.**
- **Custom:** Belirli volume/klasörler.
- Hedef: Ayrı bir disk (önerilen), ağ paylaşımı (`\\NAS\Backup`, sadece son yedeği tutar) veya volume.

## Zamanlanmış Yedek
`wbadmin.msc` → **Backup Schedule** → Full server veya Custom → günde 1 veya birden fazla saat → hedef disk.

## Komutlar
```
wbadmin start systemstatebackup -backupTarget:E:              --- DC System State yedeği
wbadmin start backup -backupTarget:E: -include:C:,D: -allCritical -quiet
wbadmin get versions                                           --- mevcut yedekler
wbadmin get items -version:12/01/2026-02:00                    --- yedeğin içeriği
```

## Active Directory Geri Yükleme
- **Non-authoritative restore:** DC'yi yedekten döndürür; diğer DC'lerden güncel değişiklikleri replikasyonla alır. (Tek DC bozulduğunda.)
- **Authoritative restore:** Yanlışlıkla silinen bir OU/nesneyi geri getirip diğer DC'lere "bu doğru" diye yaydırma (`ntdsutil` → `authoritative restore`).
- İkisi de **DSRM** modunda yapılır: `msconfig` → Önyükleme → Güvenli önyükleme → **Active Directory onarımı** (veya açılışta F8) → DSRM parolası ile giriş → `wbadmin start systemstaterecovery -version:<sürüm>`
- Tek bir silinen kullanıcı için **AD Recycle Bin** çok daha pratiktir → [AD PowerShell › Recycle Bin](../02-Active-Directory/AD-PowerShell.md#ad-recycle-bin)

> ⚠️ DC'leri sanal makine **snapshot**'ından geri döndürmek eski hipervizör/OS sürümlerinde **USN rollback**'e yol açabilir. Desteklenen yedekleme yöntemleri (System State, AD-aware Veeam yedeği) kullanın.

## Kaynak
- Microsoft - wbadmin: https://learn.microsoft.com/windows-server/administration/windows-commands/wbadmin

---
<sub>İlgili: [Veeam Backup](../../08-Yedekleme-Veeam/README.md) · [File Server › Shadow Copies](../03-Roller/File-Server.md#gölge-kopyalar-shadow-copies--previous-versions) · [Şifre Sıfırlama › DSRM](../05-Sorun-Giderme/Sifre-Sifirlama.md#3-dsrm-directory-services-restore-mode-parolası)</sub>
