<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Yazıcı Yönetimi</sub>

# Yazıcı Yönetimi ve Sorun Giderme (İstemci Tarafı)

Sunucu tarafı (Print Server, GPO ile dağıtım): [Print Server](../06-Windows-Server/03-Roller/Print-Server.md)

## Yazıcı Bağlantı Türleri
| Tür | Açıklama | Öneri |
|---|---|---|
| **USB (yerel)** | Tek bilgisayara bağlı | Sadece kişisel kullanım |
| **Doğrudan IP (TCP/IP port)** | Her PC yazıcının IP'sine doğrudan bağlanır | Küçük ofis |
| **Print Server üzerinden paylaşım** | Sürücüler ve kuyruk merkezi; `\\PRINTSRV01\Kat2-Renkli` | Kurumsal (merkezi yönetim) |
| **Universal Print / bulut** | Microsoft 365 bulut yazdırma, print server gerektirmez | Bulut odaklı kurumlar |
- Yazıcıya **DHCP rezervasyonu** veya statik IP verin (IP değişirse herkesin yazıcısı bozulur) ve DNS kaydı oluşturun (`yazici-kat2.ad.kemalck.com`).
- Yazıcı web arayüzünün varsayılan admin parolasını değiştirin, gereksiz protokolleri (Telnet, FTP, SNMPv1 public) kapatın.

## Yazıcı Ekleme
- GUI: **Ayarlar → Bluetooth ve cihazlar → Yazıcılar ve tarayıcılar → Cihaz ekle** → "İstediğim yazıcı listede yok" → TCP/IP adresi.
- Paylaşımlı: `\\PRINTSRV01\Kat2-Renkli` (Çalıştır'a yazıp çift tıklayın).
- PowerShell:
```powershell
Add-PrinterPort -Name "IP_10.10.30.20" -PrinterHostAddress "10.10.30.20"
Add-PrinterDriver -Name "HP Universal Printing PCL 6"      # sürücü önceden yüklü/DriverStore'da olmalı
Add-Printer -Name "Kat2-Renkli" -DriverName "HP Universal Printing PCL 6" -PortName "IP_10.10.30.20"
Add-Printer -ConnectionName "\\PRINTSRV01\Kat2-Renkli"    # paylaşımlı yazıcı
Get-Printer | Format-Table Name, DriverName, PortName, Shared
Remove-Printer -Name "Eski-Yazici"
```
- Varsayılan yazıcı: Windows 10/11'de "Windows'un varsayılan yazıcımı yönetmesine izin ver" ayarı kapatılmazsa son kullanılan yazıcı varsayılan olur.

## Sürücüler
- Üreticinin **Universal** sürücüleri (HP UPD, Canon UFR II Generic, Kyocera KX, Xerox Global Print Driver) çoklu modelde çalışır ve yönetimi kolaylaştırır.
- **Type 3** (klasik) ve **Type 4** (yeni, sınıf tabanlı) sürücüler vardır; paylaşımda Type 4 istemciye sürücü kopyalamayı kolaylaştırır.
- Sürücü kaldırma (bozuk sürücüde): **Yazdırma Yönetimi** (`printmanagement.msc`) → Sürücüler → Sürücü paketini kaldır. Veya `printui /s /t2`.

## Sık Sorunlar
| Sorun | Çözüm |
|---|---|
| **Kuyruk takıldı / belge silinmiyor** | Print Spooler'ı durdur → `C:\Windows\System32\spool\PRINTERS\` içini boşalt → başlat (aşağıda) |
| Yazıcı "Çevrimdışı" | IP'ye ping, IP değişmiş mi, SNMP durum algılama sorunu (port ayarlarında "SNMP Status Enabled" kapatmayı deneyin), yazıcı uyku modu |
| Yazdırıyor ama anlamsız karakterler | Yanlış sürücü (PCL/PostScript uyumsuzluğu) |
| "Erişim engellendi" / paylaşıma bağlanamıyor | Point and Print kısıtlamaları (aşağıda), kullanıcı izinleri, print server erişimi |
| Taramada "Klasöre gönder" çalışmıyor | SMB sürümü (yazıcı SMBv1 istiyor olabilir — **firmware güncelleyin**, SMBv1 açmayın), paylaşım izni, kullanıcı parolası değişti |
| Taramada "E-postaya gönder" çalışmıyor | SMTP ayarı; M365'te Basic Auth SMTP kısıtları → [Exchange Online](../11-Microsoft-365/Exchange-Online.md#yazıcı--uygulama-e-posta-gönderimi-smtp-relay) |

Spooler sıfırlama:
```powershell
Stop-Service Spooler -Force
Remove-Item "C:\Windows\System32\spool\PRINTERS\*" -Force
Start-Service Spooler
```

## PrintNightmare ve Point and Print
2021'deki **PrintNightmare** (CVE-2021-34527) güvenlik açığından sonra Microsoft, standart kullanıcıların print server'dan **sürücü yüklemesini** varsayılan olarak yönetici yetkisine bağladı (`RestrictDriverInstallationToAdministrators = 1`). Sonuç: "Bu yazıcıyı yüklemek için yönetici gerekiyor" uyarısı.
Doğru çözüm:
- Sürücüleri istemcilere **önceden** dağıtın (Intune, SCCM, imaj veya yönetici yetkisiyle bir kez kurulum).
- GPO: `Computer Configuration → Administrative Templates → Printers → Point and Print Restrictions` ile **sadece kendi print server'larınızı** "Users can only point and print to these servers" listesine ekleyin.
- Kısıtlamayı tamamen kaldırmak (`RestrictDriverInstallationToAdministrators = 0`) güvenlik açığını yeniden açar; **önerilmez**.
- Print server'larda Print Spooler gerekli; **DC'lerde ve yazdırma yapmayan sunucularda Print Spooler servisini kapatın**.

---
<sub>İlgili: [Print Server](../06-Windows-Server/03-Roller/Print-Server.md) · [Sorun Giderme](Sorun-Giderme.md) · [GPO](../06-Windows-Server/02-Active-Directory/GPO.md)</sub>
