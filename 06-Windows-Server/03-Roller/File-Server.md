<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › File Server</sub>

# File Server (Dosya Sunucusu) - Paylaşım ve NTFS İzinleri

## Kurulum
- **Server Manager → Add Roles and Features → File and Storage Services → File and iSCSI Services → File Server** (temel rol varsayılan olarak kuruludur).
- Opsiyonel: **File Server Resource Manager (FSRM)** --- kota ve dosya türü engelleme; **DFS Namespaces / DFS Replication** --- tek isim altında birden fazla sunucu ve replikasyon.
- Veri için işletim sisteminden **ayrı bir disk** (örn. `D:\Shares`) kullanın.

## Paylaşım (Share) İzinleri vs NTFS İzinleri
| | Share İzinleri | NTFS (Security) İzinleri |
|---|---|---|
| Ne zaman geçerli | Sadece **ağ üzerinden** erişimde | Hem ağdan hem **yerel** erişimde |
| Seviyeler | Read, Change, Full Control | Full Control, Modify, Read & Execute, List Folder Contents, Read, Write (+ özel izinler) |
| Kapsam | Paylaşım klasörünün tamamı | Klasör ve dosya bazında, alt klasörlere miras (inheritance) |

**Etkin izin = Share ve NTFS izinlerinden _en kısıtlayıcı_ olanı.**

> **En iyi uygulama (Microsoft önerisi):** Share izinlerini **Authenticated Users (veya Everyone): Full Control/Change** olarak bırakın, asıl yetkilendirmeyi **NTFS izinleriyle** ve **gruplar** üzerinden yapın. İzinleri asla tek tek kullanıcıya vermeyin → [AGDLP](../02-Active-Directory/AD-PowerShell.md#grup-türleri-ve-kapsamları).
> **Deny** izni Allow'u ezer; mümkün olduğunca kullanmayın.

## Örnek Yapı
```
D:\Shares
├── Ortak          → Domain Users: Modify
├── Finans         → GG_Finans: Modify, GG_Yonetim: Read
├── IK             → GG_IK: Modify
└── IT             → GG_IT: Full Control
```
Adımlar:
1. `D:\Shares\Finans` klasörünü oluşturun.
2. Sağ tık → **Properties → Sharing → Advanced Sharing** → Share this folder → Permissions: `Authenticated Users - Change` (Everyone'ı kaldırın).
   (Server Manager → File and Storage Services → Shares → **New Share → SMB Share - Quick** sihirbazı da kullanılabilir.)
3. **Security** sekmesi → **Advanced** → **Disable inheritance** → "Convert inherited permissions..." → `Users` grubunu kaldırın → `GG_Finans: Modify` ekleyin. `SYSTEM` ve `Administrators: Full Control` kalsın.
4. **Access-Based Enumeration (ABE):** Server Manager → Shares → paylaşım → Properties → Settings → **Enable access-based enumeration** → kullanıcılar yetkisi olmadığı klasörleri görmez.
5. İstemcilere GPO ile ağ sürücüsü eşleyin: User Config → Preferences → Windows Settings → **Drive Maps** → `\\FS01\Finans` → `F:` → Item-level targeting: Security Group = GG_Finans. → [GPO](../02-Active-Directory/GPO.md)

## Gizli Paylaşımlar
- Paylaşım adının sonuna `$` eklenirse ağda listelenmez (`Finans$`). Güvenlik önlemi değildir, sadece gizler.
- Yönetimsel paylaşımlar: `C$`, `ADMIN$`, `IPC$` (sadece yöneticiler erişebilir).

## Gölge Kopyalar (Shadow Copies / Previous Versions)
Diske sağ tık → **Configure Shadow Copies** → Enable. Kullanıcılar silinen/bozulan dosyayı **Önceki Sürümler** sekmesinden kendileri geri getirebilir. **Yedeğin yerini tutmaz** → [Yedekleme](../../08-Yedekleme-Veeam/README.md)

## FSRM ile Kota ve Dosya Engelleme
- **Quota Management:** Klasör başına kota (örn. 10 GB hard/soft limit).
- **File Screening Management:** Belirli uzantıları engelleme (örn. `.mp4`, `.exe`). Ransomware uzantılarını tespit için de kullanılır.

## PowerShell
```powershell
New-SmbShare -Name "Finans" -Path "D:\Shares\Finans" -ChangeAccess "Authenticated Users" -FolderEnumerationMode AccessBased
Get-SmbShare
Get-SmbSession                         # bağlı kullanıcılar
Get-SmbOpenFile | Where Path -like "*rapor.xlsx*" | Close-SmbOpenFile -Force   # kilitli dosyayı kapatma
icacls "D:\Shares\Finans"              # NTFS izinlerini görüntüleme
icacls "D:\Shares\Finans" /grant "KEMALCK\GG_Finans:(OI)(CI)M"   # Modify, alt klasör ve dosyalara miras
```

## Güvenlik
- **SMBv1'i kapatın** (WannaCry vb.): `Get-SmbServerConfiguration | Select EnableSMB1Protocol` → `Set-SmbServerConfiguration -EnableSMB1Protocol $false`
- SMB (TCP 445) asla internete açılmamalı.
- Dosya erişim denetimi için: Advanced Audit Policy → **Object Access → Audit File System** + klasörde Auditing sekmesi.

## Kaynaklar (Video)
- https://www.youtube.com/watch?v=loWrbYQRR3s
- https://www.youtube.com/watch?v=_hjR7bCe9Co
- Microsoft - SMB overview: https://learn.microsoft.com/windows-server/storage/file-server/file-server-smb-overview

---
<sub>İlgili: [AD Kullanıcı/Grup Yönetimi](../02-Active-Directory/AD-PowerShell.md) · [GPO](../02-Active-Directory/GPO.md) · [Windows Server Backup](../04-Yedekleme/Windows-Server-Backup.md)</sub>
