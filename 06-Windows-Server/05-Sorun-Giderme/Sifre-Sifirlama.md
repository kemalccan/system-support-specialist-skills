<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Parola Sıfırlama</sub>

# Windows Server Parola Sıfırlama (Desteklenen Yöntemler)

Hangi hesabın parolasının unutulduğuna göre yöntem değişir.

## 1. Domain Kullanıcısının Parolası
Yetkili bir yönetici:
- **ADUC** (`dsa.msc`) → kullanıcıya sağ tık → **Reset Password** → "User must change password at next logon" + gerekiyorsa **Unlock**.
- PowerShell:
```powershell
Set-ADAccountPassword -Identity ali.yilmaz -Reset -NewPassword (Read-Host -AsSecureString "Yeni parola")
Unlock-ADAccount ali.yilmaz
```
> Self-servis parola sıfırlama için: Microsoft Entra ID SSPR (hibrit ortam) veya üçüncü taraf çözümler.

## 2. Domain Admin Parolası Unutuldu
- Domain Admins grubunda **başka bir yönetici** hesabı varsa onunla ADUC'tan sıfırlayın. Bu yüzden her ortamda en az 2 yönetici hesabı ve güvenli bir **"break-glass" (acil durum) hesabı** bulunmalı, parolası kasada saklanmalıdır.
- Hiçbir yönetici hesabına erişim yoksa: AD'yi **yedekten geri yükleme** (DSRM ile) veya Microsoft Destek.

## 3. DSRM (Directory Services Restore Mode) Parolası
DC kurulurken belirlenen yerel kurtarma parolasıdır. Unutulduysa (DC'de yönetici olarak):
```
ntdsutil
set dsrm password
reset password on server null
(yeni parolayı iki kez girin)
quit
quit
```

## 4. Üye Sunucu / İstemcinin Yerel Administrator Parolası → Windows LAPS
**Windows LAPS** (Local Administrator Password Solution), domaindeki bilgisayarların yerel admin parolalarını otomatik değiştirir ve AD'de (veya Entra ID'de) güvenli şekilde saklar. Windows Server 2019+ ve Windows 10/11'e Nisan 2023 güncellemeleriyle dahili olarak geldi.
- Kurulum (bir kez): `Update-LapsADSchema` → `Set-LapsADComputerSelfPermission -Identity "OU=Servers,OU=KEMALCK,DC=ad,DC=kemalck,DC=com"`
- GPO: `Computer Config → Policies → Administrative Templates → System → LAPS` → **Configure password backup directory = Active Directory**
- Parolayı görme: `Get-LapsADPassword -Identity SRV01 -AsPlainText` veya ADUC → bilgisayar → **LAPS** sekmesi
- Hemen değiştirme: `Reset-LapsPassword` (bilgisayarın kendisinde)

Domain'e katılmış bir bilgisayarın yerel admin parolası unutulduysa ve LAPS yoksa: **domain admin** ile oturum açıp `lusrmgr.msc` veya `net user Administrator *` ile sıfırlayın.

## 5. Domain'de Olmayan (Workgroup) Sunucu
- Başka bir yerel yönetici hesabı varsa onunla `net user Administrator *`.
- Hiçbir yönetici hesabına erişim yoksa: sunucuyu **yedekten geri yükleme**, sanal makine ise snapshot'a dönme. Microsoft'un çevrimdışı parola sıfırlama için desteklenen bir aracı yoktur; bu durumda en güvenli yol yedekten dönüş veya yeniden kurulumdur.

> Bu yüzden: Yedekleme ([Veeam](../../08-Yedekleme-Veeam/README.md) / [Windows Server Backup](../04-Yedekleme/Windows-Server-Backup.md)), LAPS ve kasada saklanan break-glass hesabı kurulumun ilk günlerinde yapılmalıdır.

## Kaynaklar
- Microsoft - Windows LAPS overview: https://learn.microsoft.com/windows-server/identity/laps/laps-overview
- Microsoft - Reset DSRM administrator password: https://learn.microsoft.com/troubleshoot/windows-server/active-directory/reset-directory-services-restore-mode-admin-pwd

---
<sub>İlgili: [AD PowerShell](../02-Active-Directory/AD-PowerShell.md) · [FSMO ve ADC](../02-Active-Directory/FSMO-ve-ADC.md) · [Disk Harf Atama](Disk-Harf-Atama.md)</sub>
