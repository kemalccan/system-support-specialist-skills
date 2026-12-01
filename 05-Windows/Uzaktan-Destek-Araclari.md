<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Uzaktan Destek Araçları</sub>

# Uzaktan Destek Araçları

| Araç | Ne zaman | Not |
|---|---|---|
| **Quick Assist (Hızlı Yardım)** | Windows 10/11 dahili, kullanıcının ekranına bağlanma | Microsoft hesabıyla giriş gerekir (destek veren tarafta); Win+Ctrl+Q veya Başlat → "Hızlı Yardım". Ücretsiz |
| **Remote Desktop (RDP)** | Sunuculara ve domain bilgisayarlarına yönetici bağlantısı | Kullanıcının oturumunu **devralır** (kullanıcı ekranı görmez). Konsol: `mstsc` → [RDP](../06-Windows-Server/03-Roller/RDP.md) |
| **Remote Assistance (msra)** | Domain ortamında kullanıcının ekranını görme/kontrol (eski ama dahili) | `msra /offerra` (GPO ile "Offer Remote Assistance" yapılandırılmalı) |
| **Intune Remote Help** | Intune lisanslı kurumlarda, Entra ID kimliğiyle, loglanan uzak yardım | Ek lisans gerektirir |
| **AnyDesk / TeamViewer / Splashtop / RustDesk** | Üçüncü taraf, platformlar arası | **Ticari kullanım lisans gerektirir**; ücretsiz sürüm sadece kişisel kullanım içindir |
| **RMM araçları** (NinjaOne, ManageEngine Endpoint Central, Atera, Datto) | Toplu yönetim + uzaktan erişim + yama + envanter | MSP ve büyük ortamlar |
| **PowerShell Remoting** | Ekran gerekmeden komut çalıştırma | `Enter-PSSession -ComputerName PC01` / `Invoke-Command` (WinRM, TCP 5985) |
| **Computer Management (uzaktan)** | Uzak bilgisayarın servisleri, olay günlükleri, diskleri | `compmgmt.msc` → Başka bir bilgisayara bağlan |
| **SSH** | Linux sunucular, network cihazları; Windows'ta OpenSSH istemcisi dahili | `ssh kullanici@sunucu` |

## Güvenlik Kuralları
- ⚠️ **Sosyal mühendislik:** Dolandırıcılar "Microsoft/IT'den arıyoruz" diyerek kullanıcılara AnyDesk/Quick Assist kurdurur. Kullanıcıları eğitin: IT asla beklenmedik şekilde arayıp bağlantı kodu istemez; şüphede ticket/telefon numarası ile geri arasınlar.
- Uzaktan bağlanmadan önce **kullanıcının onayını** alın, kimliğini ve ticket numarasını doğrulayın.
- Kurumsal ortamda onaylı tek bir araç belirleyin; diğer uzaktan erişim yazılımlarını **Fortigate Application Control** ile engelleyin → [Güvenlik Profilleri](../04-Fortinet-Fortigate/Guvenlik-Profilleri.md#5-application-control)
- Katılımsız (unattended) erişim şifrelerini güçlü yapın, MFA açın, oturumları loglayın.
- RDP'yi internete açmayın; uzaktan erişim VPN veya RD Gateway üzerinden.

## Uzaktan Sık Kullanılan Komutlar
```powershell
Test-Connection PC01 -Count 2                          # erişilebilir mi
Get-CimInstance Win32_OperatingSystem -ComputerName PC01 | Select CSName, Caption, LastBootUpTime
Get-Service -ComputerName PC01 -Name Spooler            # (Windows PowerShell 5.1)
Invoke-Command -ComputerName PC01 { gpupdate /force }
Invoke-Command -ComputerName PC01 { Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" | Select DeviceID, @{n='BosGB';e={[math]::Round($_.FreeSpace/1GB,1)}} }
Restart-Computer -ComputerName PC01 -Force
query user /server:PC01                                 # kimler oturum açmış
```
WinRM'i domain genelinde açmak: GPO → `Computer Configuration → Administrative Templates → Windows Components → Windows Remote Management (WinRM) → WinRM Service → Allow remote server management through WinRM` + WinRM servisini otomatik başlat + firewall kuralı.

---
<sub>İlgili: [RDP](../06-Windows-Server/03-Roller/RDP.md) · [PowerShell](PowerShell.md) · [IT Destek Süreçleri](../Ekler/IT-Destek-Surecleri.md)</sub>
