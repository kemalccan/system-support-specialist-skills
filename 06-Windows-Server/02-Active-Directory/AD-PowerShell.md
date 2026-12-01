<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › AD Kullanıcı Yönetimi ve PowerShell</sub>

# Active Directory Kullanıcı / Grup Yönetimi ve PowerShell

## GUI Araçları
| Konsol | Kısayol | Ne için |
|---|---|---|
| Active Directory Users and Computers (ADUC) | `dsa.msc` | Kullanıcı, grup, bilgisayar, OU yönetimi |
| Active Directory Administrative Center | `dsac.exe` | ADUC'un yeni hali, AD Recycle Bin, Fine-Grained Password Policy |
| Active Directory Sites and Services | `dssite.msc` | Site, subnet, replikasyon |
| Active Directory Domains and Trusts | `domain.msc` | Trust ilişkileri, UPN suffix |
| Group Policy Management | `gpmc.msc` | GPO |
| DNS Manager | `dnsmgmt.msc` | DNS |

> ADUC'ta **View → Advanced Features** açılırsa nesnelerin "Attribute Editor" sekmesi görünür.
> İstemciden yönetmek için **RSAT** (Ayarlar → Sistem → İsteğe bağlı özellikler → RSAT: Active Directory Domain Services and Lightweight Directory Services Tools).

## OU ve Grup Yapısı (Örnek)
```
ad.kemalck.com
└── KEMALCK
    ├── Istanbul
    │   ├── Users      (IT, HR, Finance, Sales alt OU'ları)
    │   ├── Computers
    │   └── Groups
    ├── Kocaeli
    │   ├── Users
    │   └── Computers
    ├── Servers
    └── Service Accounts
```
- Varsayılan **Users** ve **Computers** kapsayıcıları (container) OU değildir, GPO linklenemez. Nesneleri kendi OU'larınıza taşıyın. Yeni bilgisayarların varsayılan olarak bir OU'ya düşmesi için: `redircmp "OU=Computers,OU=Istanbul,OU=KEMALCK,DC=ad,DC=kemalck,DC=com"`
- OU'ları "Protect from accidental deletion" ile koruyun.

### Grup Türleri ve Kapsamları
- **Security** grupları yetki vermek için, **Distribution** grupları sadece e-posta listesi için.
- Kapsam: **Domain Local** (kaynağa izin verilir), **Global** (kullanıcılar toplanır), **Universal** (ormanda).
- Önerilen yöntem **AGDLP**: **A**ccount → **G**lobal grup → **D**omain **L**ocal grup → **P**ermission. Örn: Kullanıcılar → `GG_Finans` → `DL_FinansKlasoru_RW` → klasöre Modify izni.

## Temel PowerShell (ActiveDirectory modülü)
```powershell
Import-Module ActiveDirectory     # DC'de veya RSAT kurulu istemcide
```
### Kullanıcı
```powershell
# Yeni kullanıcı
New-ADUser -Name "Ali Yilmaz" -GivenName Ali -Surname Yilmaz `
  -SamAccountName ali.yilmaz -UserPrincipalName ali.yilmaz@kemalck.com `
  -Path "OU=IT,OU=Users,OU=Istanbul,OU=KEMALCK,DC=ad,DC=kemalck,DC=com" `
  -AccountPassword (Read-Host -AsSecureString "Parola") `
  -ChangePasswordAtLogon $true -Enabled $true

Get-ADUser ali.yilmaz -Properties *                     # tüm özellikler
Get-ADUser -Filter * -SearchBase "OU=IT,OU=Users,OU=Istanbul,OU=KEMALCK,DC=ad,DC=kemalck,DC=com"
Set-ADAccountPassword ali.yilmaz -Reset -NewPassword (Read-Host -AsSecureString "Yeni parola")
Unlock-ADAccount ali.yilmaz
Disable-ADAccount ali.yilmaz
Search-ADAccount -LockedOut                              # kilitli hesaplar
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -UsersOnly   # 90 gündür giriş yapmayanlar
Get-ADUser -Filter {Enabled -eq $false}                  # devre dışı hesaplar
```
### Grup
```powershell
New-ADGroup -Name "GG_IT" -GroupScope Global -GroupCategory Security -Path "OU=Groups,OU=Istanbul,OU=KEMALCK,DC=ad,DC=kemalck,DC=com"
Add-ADGroupMember -Identity "GG_IT" -Members ali.yilmaz
Get-ADGroupMember "Domain Admins"
Get-ADPrincipalGroupMembership ali.yilmaz | Select Name
```
### OU
```powershell
New-ADOrganizationalUnit -Name "IT" -Path "OU=Users,OU=Istanbul,OU=KEMALCK,DC=ad,DC=kemalck,DC=com"
Get-ADOrganizationalUnit -Filter * | Format-Table Name, DistinguishedName -AutoSize      # tüm OU'lar
Get-ADOrganizationalUnit -Filter 'Name -like "*Department*"' | FT Name, DistinguishedName -A
Get-ADOrganizationalUnit -SearchBase 'OU=Users,OU=Istanbul,OU=KEMALCK,DC=ad,DC=kemalck,DC=com' -SearchScope OneLevel -Filter * | FT Name, DistinguishedName -A
```
### Bilgisayar
```powershell
Get-ADComputer -Filter * -Properties OperatingSystem, LastLogonDate | Select Name, OperatingSystem, LastLogonDate
Get-ADComputer -Filter {OperatingSystem -like "*Server*"}
```

## Toplu Kullanıcı Oluşturma (CSV)
`kullanicilar.csv`:
```csv
Ad,Soyad,Kullanici,Departman
Ali,Yilmaz,ali.yilmaz,IT
Ayse,Demir,ayse.demir,HR
```
Script:
```powershell
$domain = "kemalck.com"
$parola = Read-Host -AsSecureString "Ilk parola"
Import-Csv "C:\kullanicilar.csv" -Encoding UTF8 | ForEach-Object {
    $ou = "OU=$($_.Departman),OU=Users,OU=Istanbul,OU=KEMALCK,DC=ad,DC=kemalck,DC=com"
    New-ADUser -Name "$($_.Ad) $($_.Soyad)" -GivenName $_.Ad -Surname $_.Soyad `
        -SamAccountName $_.Kullanici -UserPrincipalName "$($_.Kullanici)@$domain" `
        -Department $_.Departman -Path $ou -AccountPassword $parola `
        -ChangePasswordAtLogon $true -Enabled $true
    Write-Host "Olusturuldu: $($_.Kullanici)"
}
```
> SamAccountName'de Türkçe karakter (ç, ğ, ı, ö, ş, ü) kullanmayın; bazı uygulamalarda sorun çıkarır. Önce bir test OU'sunda deneyin.

## AD Recycle Bin
Silinen nesneleri tüm özellikleriyle geri getirmek için (bir kez açılır, geri kapatılamaz; forest functional level 2008 R2+):
```powershell
Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target ad.kemalck.com
Get-ADObject -Filter 'samaccountname -eq "ali.yilmaz"' -IncludeDeletedObjects | Restore-ADObject
```

## Event ID'leri (DC Security log)
| ID | Olay |
|---|---|
| 4720 | Kullanıcı oluşturuldu |
| 4726 | Kullanıcı silindi |
| 4740 | Hesap kilitlendi (hangi bilgisayardan: "Caller Computer Name") |
| 4767 | Hesap kilidi açıldı |
| 4724 | Parola sıfırlandı |
| 4728 / 4729 | Global gruba üye eklendi / çıkarıldı |
| 4771 | Kerberos ön doğrulama başarısız (yanlış parola) |

## Kaynak
- Microsoft - ActiveDirectory PowerShell modülü: https://learn.microsoft.com/powershell/module/activedirectory/

---
<sub>İlgili: [GPO](GPO.md) · [FSMO ve ADC](FSMO-ve-ADC.md) · [PowerShell (Temel)](../../05-Windows/PowerShell.md) · [File Server](../03-Roller/File-Server.md)</sub>
