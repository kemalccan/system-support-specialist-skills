<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › DFS</sub>

# DFS (Distributed File System): Namespace ve Replication

File server temelleri (paylaşım, NTFS izinleri): [File Server](File-Server.md)

## DFS Namespaces (DFS-N)
Farklı sunuculardaki paylaşımları **tek bir isim altında** toplar. Kullanıcılar sunucu adını bilmez; sunucu değişse bile yol aynı kalır.
```
\\ad.kemalck.com\Dosyalar\Finans     → \\FS01\Finans
\\ad.kemalck.com\Dosyalar\IK         → \\FS02\IK
\\ad.kemalck.com\Dosyalar\Ortak      → \\FS01\Ortak  +  \\FS-KOC\Ortak (iki hedef)
```
- **Domain-based namespace** (`\\domain\Namespace`): AD'de saklanır, yedekli namespace sunucusu kurulabilir. **Önerilen.**
- **Standalone namespace** (`\\sunucu\Namespace`): Tek sunucuya bağlı.
- Bir klasörün birden fazla **hedefi** (folder target) olabilir; istemci **kendi AD site'ındaki** hedefe yönlendirilir (Kocaeli kullanıcısı Kocaeli sunucusuna) → [AD Sites](../02-Active-Directory/AD-Sites-ve-Trust.md)

### Kurulum
1. **Add Roles and Features → File and Storage Services → File and iSCSI Services → DFS Namespaces** (ve gerekiyorsa **DFS Replication**).
2. **DFS Management** (`dfsmgmt.msc`) → Namespaces → **New Namespace** → namespace sunucusu → ad (`Dosyalar`) → **Domain-based namespace**.
3. Namespace'e sağ tık → **New Folder** → `Finans` → Add folder target → `\\FS01\Finans`.
4. GPO Drive Maps ile kullanıcılara `\\ad.kemalck.com\Dosyalar` yolunu eşleyin.
5. Yedeklilik için namespace'e ikinci bir namespace sunucusu ekleyin (Add Namespace Server).

## DFS Replication (DFS-R)
Klasörleri sunucular arasında **çok yönlü (multi-master)** senkronize eder; sadece değişen blokları gönderir (Remote Differential Compression). Şubeler arası dosya kopyası ve yedeklilik için.
1. DFS Management → **Replication → New Replication Group** → Multipurpose → sunucular (FS01, FS-KOC) → topoloji (Full mesh / Hub and spoke) → bant genişliği zamanlaması (mesai saatinde sınırlı) → **Primary member** (ilk senkronda yetkili veri kaynağı) → klasör yolları.
2. **Staging quota:** Büyük dosyalar için yeterli olmalı (en büyük 32 dosyanın toplam boyutu kadar önerilir; varsayılan 4 GB).
- ⚠️ DFS-R **dosya kilitleme yapmaz**: İki lokasyonda aynı anda aynı dosya düzenlenirse son kaydeden kazanır, diğer sürüm `ConflictAndDeleted` klasörüne gider. Aynı dosyanın birden çok yerde eş zamanlı düzenlendiği senaryolar için uygun değildir.
- DFS-R yedekleme **değildir** (silinen dosya her yerden silinir).
- **SYSVOL** replikasyonu da (2008 ve sonrası domain'lerde) DFS-R kullanır; eski FRS'den geçiş: `dfsrmig`.

## Komutlar
- `dfsutil /pktinfo` --- istemcinin DFS önbelleği (hangi hedefe gidiyor)
- `dfsutil cache referral flush` --- önbelleği temizle
- `Get-DfsnRoot` / `Get-DfsnFolderTarget -Path "\\ad.kemalck.com\Dosyalar\Finans"`
- `Get-DfsrBacklog -GroupName "Ortak" -FolderName "Ortak" -SourceComputerName FS01 -DestinationComputerName FS-KOC` --- bekleyen (replike edilmemiş) dosyalar
- `dfsrdiag backlog ...` / DFS Management → **Create Diagnostic Report**
- Event Viewer → **Applications and Services Logs → DFS Replication**

## Alternatifler
- **Azure File Sync:** Şirket içi file server'ları Azure Files ile senkronize eder (bulut katmanlama).
- **SharePoint / OneDrive:** Eş zamanlı düzenleme gereken ofis belgeleri için → [SharePoint](../../11-Microsoft-365/Teams-OneDrive-SharePoint.md)

---
<sub>İlgili: [File Server](File-Server.md) · [AD Sites ve Trust](../02-Active-Directory/AD-Sites-ve-Trust.md) · [GPO](../02-Active-Directory/GPO.md)</sub>
