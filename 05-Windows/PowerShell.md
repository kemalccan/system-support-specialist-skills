<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › PowerShell</sub>

# WINDOWS PowerShell Komutları

> PowerShell'de komutlar `Fiil-İsim` (Verb-Noun) yapısındadır: `Get-Service`, `Stop-Process`, `Set-Item`. Büyük/küçük harf duyarsızdır.

## Temel Kullanım
- `$PSVersionTable.PSVersion` --- PowerShell sürümünü kontrol etme
- `Update-Help` --- yardım dosyalarını güncelleme (yönetici)
- `Update-Help -Verbose -Force -ErrorAction SilentlyContinue` --- `-Verbose` detay bilgi verir, `-Force` zorlar, `-ErrorAction SilentlyContinue` hataları gösterip durmadan geçer
- `Get-Help Get-Service -Examples` --- komutun örnek kullanımları
- `Get-Command *service*` --- içinde "service" geçen tüm komutları getir
- `Get-Member` --- bir nesnenin özelliklerini görme: `Get-Service | Get-Member`
- `|` (pipe) --- bir komutun çıktısını (nesnesini) diğer komuta aktarır
- `Get-ExecutionPolicy` / `Set-ExecutionPolicy RemoteSigned` --- script çalıştırma politikası (yönetici)

## Servisler ve İşlemler
- `Get-Service` --- servisleri görüntüler
- `Get-Service | Where-Object Status -eq "Running"` --- statüsü Running olanları getir (`where` kısaltması da çalışır)
- `Get-Service | Where-Object {$_.Name -like "a*" -and $_.Status -eq "Running"}` --- adı "a" ile başlayan ve çalışan servisler
- `Start-Service Spooler` / `Stop-Service Spooler` / `Restart-Service Spooler`
- `Get-Process | Sort-Object CPU -Descending | Select-Object -First 10` --- en çok CPU kullanan 10 işlem
- `Stop-Process -Name notepad -Force`

## Ağ
- `Get-NetIPConfiguration` --- `ipconfig` karşılığı
- `Get-NetAdapter` --- ağ kartları, hız, durum
- `Test-NetConnection 192.168.1.10 -Port 3389` --- ping + port testi
- `Test-NetConnection google.com -TraceRoute`
- `Resolve-DnsName kemalck.com -Type MX` --- `nslookup` karşılığı
- `Get-NetTCPConnection -State Listen` --- dinleyen portlar
- `Clear-DnsClientCache` --- `ipconfig /flushdns` karşılığı

## Olay Günlükleri (Event Log)
- `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 20` --- son 20 başarılı oturum açma
- `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20` --- başarısız oturum açma denemeleri
- `Get-WinEvent -FilterHashtable @{LogName='System'; Level=2} -MaxEvents 20` --- son 20 sistem hatası
> Eski `Get-EventLog -LogName Security -InstanceId 4624` komutu sadece Windows PowerShell 5.1'de vardır, PowerShell 7'de kaldırılmıştır; `Get-WinEvent` kullanın.

| Event ID | Anlamı |
|---|---|
| 4624 | Başarılı oturum açma |
| 4625 | Başarısız oturum açma |
| 4740 | Hesap kilitlendi |
| 4720 | Kullanıcı hesabı oluşturuldu |
| 4728 / 4732 | Gruba üye eklendi (global / local) |
| 1074 | Sistem yeniden başlatıldı / kapatıldı (kim tarafından) |
| 6008 | Beklenmedik kapanma |

## Active Directory (RSAT / DC üzerinde)
Active Directory komutları için bkz. **[AD PowerShell](../06-Windows-Server/02-Active-Directory/AD-PowerShell.md)**. Kısa örnekler:
- `Get-ADOrganizationalUnit -Filter * | Format-Table Name, DistinguishedName -AutoSize` --- DC'deki tüm OU'lar
- `Get-ADOrganizationalUnit -Filter 'Name -like "*Department*"' | Format-Table Name, DistinguishedName -A` --- adında "Department" geçen OU'lar
- `Get-ADOrganizationalUnit -SearchBase 'OU=IT,OU=Users,OU=KEMALCK,DC=kemalck,DC=com' -SearchScope OneLevel -Filter * | FT Name, DistinguishedName -A` --- IT OU'su altındaki OU'lar
> `OU=IT,OU=Users,OU=KEMALCK,DC=kemalck,DC=com` bir komut değil, bir **Distinguished Name (DN)** örneğidir: kemalck.com domain'i → KEMALCK OU'su → Users OU'su → IT OU'su.

## Kısaltmalar
| Kısaltma | Tam hali |
|---|---|
| `ft` | `Format-Table` (`-A` = `-AutoSize`) |
| `fl` | `Format-List` |
| `where` / `?` | `Where-Object` |
| `select` | `Select-Object` |
| `%` / `foreach` | `ForEach-Object` |
| `gsv` | `Get-Service` |
| `ls` / `dir` / `gci` | `Get-ChildItem` |

---
<sub>İlgili: [Windows CLI](Windows-CLI.md) · [AD PowerShell](../06-Windows-Server/02-Active-Directory/AD-PowerShell.md) · [Ağ İzleme](../03-Network-Security/Ag-Izleme.md)</sub>
