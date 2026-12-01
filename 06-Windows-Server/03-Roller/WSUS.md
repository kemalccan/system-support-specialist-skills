<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › WSUS</sub>

# WSUS (Windows Server Update Services) Kurulum ve Yapılandırılması

WSUS, Microsoft güncellemelerini merkezi olarak indirip onaylamanızı ve istemcilere iç ağdan dağıtmanızı sağlar. İnternet bant genişliğini korur ve hangi güncellemenin ne zaman yükleneceğini kontrol etmenizi sağlar.

> [!NOTE]
> Microsoft, **20 Eylül 2024**'te WSUS'u **deprecated** (kullanımdan kaldırılacak / geliştirilmeyecek) olarak ilan etti. WSUS çalışmaya ve desteklenmeye devam ediyor, **Windows Server 2025'te de mevcut**; ancak yeni özellik gelmeyecek. Ayrıca WSUS üzerinden **sürücü (driver) senkronizasyonu 18 Nisan 2025'te sona erdi**. Microsoft yeni kurulumlar için istemcilerde **Windows Autopatch / Intune**, sunucularda **Azure Update Manager** öneriyor.
> Kaynak: https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-server-update-services-wsus-deprecation/4250436

## İçindekiler
1. [Kurulum](#1-kurulum-add-roles-and-features)
2. [WSUS VersionCheck.sql Güncellenmesi](#wsus-versionchecksql-güncellenmesi)
3. [İstemciler için GPO](#4-i̇stemciler-için-gpo-ayarlanması)
4. [WSUS %0 Sync Hatası](#wsus-0-sync-hatası)
5. [WSUS Manuel Import](#wsus-manuel-import)
6. [Post-deployment Failed Hatası](#wsus-kurulumu-sonrası-post-deployment-configuration-failed)
7. [WSUS Kaldırılması](#wsus-kaldırılması)
8. [Bakım ve Temizlik](#bakım-ve-temizlik)

## Kurulum Öncesi
- WSUS için **ayrı bir üye sunucu** önerilir (DC'ye ve başka IIS sitelerinin olduğu sunucuya kurmayın; WSUS kendi IIS sitesini kullanır).
- Güncellemeler için ayrı bir disk/klasör (örn. `D:\WSUS`), en az 100-200 GB (seçilen ürün ve dillere göre artar).
- Veritabanı: **WID** (Windows Internal Database, varsayılan) veya SQL Server.
- Portlar: HTTP **8530**, HTTPS **8531**.

## 1. Kurulum (Add Roles and Features)
1. DNS ayarlarının doğru olduğundan ve sunucunun internete (Microsoft Update) erişebildiğinden emin olun. (Orijinal notumda DNS Manager'a 8.8.8.8 forwarder ekledik → [DNS › Forwarders](DNS.md#forwarders))
2. **Add Roles and Features → Windows Server Update Services** → Role services: **WID Connectivity** + **WSUS Services** → Content location: `D:\WSUS`.
3. Windows Server 2022'de deployment hatası almamak için, **post-deployment'ı çalıştırmadan önce** aşağıdaki "[WSUS VersionCheck.sql Güncellenmesi](#wsus-versionchecksql-güncellenmesi)" adımını uygulayın.
   > Kurulum tamamlandı; yukarıdaki script çalıştırılmadan post-deployment çalıştırılırsa bizim ortamımızda yapılandırma bozuldu. Bu sorun Server 2022'nin bazı sürümlerinde görülen bilinen bir hatadır; sorun yaşamazsanız bu adımı atlayabilirsiniz.
4. Server Manager bayrağından **Launch Post-Installation tasks**.
5. **WSUS Configuration Wizard** bizi karşılıyor:
   - Upstream server: **Synchronize from Microsoft Update**
   - Proxy (varsa)
   - **Start Connecting** → Microsoft'tan ürün/kategori listesi indirilir
   - Languages: sadece ihtiyaç duyulanlar (örn. English, Turkish)
   - Products: ortamdaki ürünler (örn. Windows 11, Windows Server 2022, Microsoft Defender Antivirus)
   - Classifications: **Critical Updates, Security Updates, Definition Updates, Update Rollups** (Drivers seçmeyin)
   - Sync schedule: otomatik, günde 1 kez
6. **Computer Groups:** Update Services → Computers → Add Computer Group (örn. `Test`, `Istemciler`, `Sunucular`). Önce test grubuna onaylayıp sonra yaygınlaştırın.

## WSUS VersionCheck.sql Güncellenmesi
1. Yönetici olarak ("Run as administrator") PowerShell açıyoruz ve aşağıdaki kodu çalıştırıyoruz:
```powershell
Start-Process takeown.exe -ArgumentList '/f "C:\Program Files\Update Services\Database\VersionCheck.sql"' -Wait
Start-Process icacls.exe -ArgumentList '"C:\Program Files\Update Services\Database\VersionCheck.sql" /grant "administrator:(F)"' -Wait
(Get-Content "C:\Program Files\Update Services\Database\VersionCheck.sql") -replace "(^DECLARE @scriptMinorVersion\s+ int = \(11\)$)","DECLARE @scriptMinorVersion int = (51)" | Set-Content "C:\Program Files\Update Services\Database\VersionCheck.sql"
```
2. `C:\Program Files\Update Services\Database\VersionCheck.sql` dosyasındaki
```
DECLARE @scriptMinorVersion     int = (11)
```
satırının değerinin `51` ile değiştiğini görüyoruz.
> `icacls` komutundaki `administrator` hesabı farklı adlandırılmışsa (veya Türkçe sistemde) kendi yönetici hesabınızı yazın.

Kaynaklar:
- https://www.ajtek.ca/wsus/wsus-post-deployment-configuration-failed-windows-server-2022/
- https://learn.microsoft.com/en-us/answers/questions/754982/windows-server-2022-wsus-fatal-error-the-schema-ve

## 4. İstemciler için GPO Ayarlanması
İstemcilerin bulunduğu OU'ya yeni bir GPO linkleyin (örn. `GPO-WSUS-Istemciler`):
`Computer Configuration → Policies → Administrative Templates → Windows Components → Windows Update` (Windows 11 / güncel ADMX'lerde alt klasörler: **Manage end user experience** ve **Manage updates offered from Windows Server Update Service**)
1. **Configure Automatic Updates** → Enabled → `4 - Auto download and schedule the install`, kurulum günü/saati.
2. **Specify intranet Microsoft update service location** → Enabled:
   - Set the intranet update service: `http://wsus.ad.kemalck.com:8530`
   - Set the intranet statistics server: `http://wsus.ad.kemalck.com:8530`
3. **Automatic Updates detection frequency** → istemcilerin güncellemeleri hangi aralıkta kontrol edeceği (örn. 6 saat).
4. **Enable client-side targeting** → istemcinin hangi WSUS bilgisayar grubuna düşeceği (örn. `Istemciler`). WSUS'ta Options → Computers → "Use Group Policy or registry settings on computers" seçilmeli.
5. **Always automatically restart at the scheduled time** / **Configure auto-restart...** → kullanıcıların yeniden başlatmayı erteleme davranışı.
6. `Computer Configuration → Policies → Administrative Templates → System` → **Specify settings for optional component installation and component repair** → "Download repair content and optional features directly from Windows Update instead of WSUS" seçeneği. (.NET 3.5 gibi özelliklerin WSUS ortamında kurulabilmesi için.)

İstemcide kontrol:
- `gpupdate /force` → `gpresult /r` (GPO uygulandı mı?)
- `reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` → WUServer değeri
- İstemcinin WSUS konsolunda görünmesi zaman alabilir; Windows 10/11'de `usoclient StartScan` veya Ayarlar → Windows Update → Güncellemeleri denetle.

## WSUS %0 Sync Hatası
1. WSUS kurulumundan sonra **Update Services → WSUS** ana ekranında senkronizasyon %0'da kalıyordu, yaptığım işlemleri not alıyorum.
2. Güvenlik duvarını kapatıp test ettim. (Kalıcı çözüm olarak firewall'u kapatmak yerine WSUS'un dışarıya HTTPS/HTTP erişimini ve 8530/8531 portlarını açın.)
3. **Server Manager → WSUS → Services** altında **WSUS Certificate Server** ve **WSUS Service** (WsusService) servislerini başlatıyoruz. IIS'te **WsusPool** uygulama havuzunun çalıştığını kontrol edin.
4. Microsoft Update'e erişim: proxy, Fortigate'te Web Filter/SSL inspection engeli olmamalı.

## WSUS MANUEL IMPORT
Microsoft Update Catalog'daki bir güncellemeyi WSUS'a elle aktarmak (örn. senkronizasyonla gelmeyen bir güncelleme):
1. **Microsoft Update Catalog** sitesinden indirilecek güncellemenin **UpdateID**'sini buluyoruz (güncelleme detay sayfasında).
2. Yönetici olarak PowerShell ISE'yi açıyoruz.
3. [ImportUpdateToWSUS.ps1](../Scripts/ImportUpdateToWSUS.ps1) dosyasını indirip `C:\` altına koyuyoruz.
4. Çalıştırıyoruz: `C:\ImportUpdateToWSUS.ps1 -UpdateId b0d64413-23af-486a-b29e-c02480fc871f`
5. Import sırasında bağlantı (TLS) hatası alırsak, .NET'in güçlü şifreleme (TLS 1.2) kullanmasını sağlıyoruz:
```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Value 1 -Type DWord
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Value 1 -Type DWord
Restart-Computer
```
6. Güncelleme WSUS ekranına geliyor, onaylanması (Approve) gerekiyor.

Kaynaklar:
- Yönergeler: https://learn.microsoft.com/windows-server/administration/windows-server-update-services/manage/wsus-and-the-catalog-site
- Microsoft Update Catalog: https://www.catalog.update.microsoft.com/Home.aspx
- Import hatası çözümü: https://www.butsch.ch/post/wsus-importupdatetowsus-ps1-march-2024-security-update-dc-fails-srv-2019-and-2022-how-to-fix-all-steps/
- WSUS Manuel Update (ÇözümPark): https://www.cozumpark.com/powershell-ile-wsusa-guncelleme-paketi-yukleme/

## WSUS Kurulumu Sonrası "Post-deployment Configuration Failed"
**"Fatal Error: failed to start and configure the WSUS service"**
1. Post-deployment'ta hata alırsak, Server Manager'daki bağlantıdan veya `%temp%` klasöründeki `tmpXXXX.tmp` log dosyasına bakıyoruz.
2. Log'da "The schema version of the database is from a newer version of WSUS" görülüyorsa → [VersionCheck.sql](#wsus-versionchecksql-güncellenmesi) adımı.
3. IIS'ten **WsusPool** uygulama havuzunu ve **WSUS Administration** sitesini silip post-deployment'ı tekrar çalıştırıyoruz.
4. Hâlâ başarısızsa [WSUS'u tamamen kaldırıp](#wsus-kaldırılması) yeniden kurun.

## WSUS Kaldırılması
1. **Remove Roles and Features** üzerinden **Windows Server Update Services** ve **Windows Internal Database (WID)** kaldırdık.
2. `C:\Windows\WID` klasörünü kaldırın (özellikle `C:\Windows\WID\Data` içindeki `SUSDB.mdf` ve `SUSDB_log.ldf`). Yeniden yüklemede WID rolünü ve dosyalarını kaldırmazsanız WSUS **aynı veritabanına yeniden bağlanır**.
3. `C:\Program Files\Update Services` klasörünü silin.
4. IIS'de hâlâ mevcutsa **WSUS Administration** web sitesini ve **WsusPool** uygulama havuzunu kaldırın.
5. Kontrol: `Get-WindowsFeature *UpdateServices*` → hepsi "Available" (kurulu değil) görünmeli. Kalan varsa: `Uninstall-WindowsFeature -Name UpdateServices,UpdateServices-WidDB,UpdateServices-Services,UpdateServices-RSAT -IncludeManagementTools`
6. İçerik klasörünü (örn. `D:\WSUS`) silin.
7. Sunucuyu yeniden başlatın.
> Not: Benim ilk denememde bu kaldırma tek başına işe yaramadı; sorun yaşarsanız adımları sırasıyla tekrarlayıp yeniden başlattıktan sonra tekrar kurun.

## Bakım ve Temizlik
WSUS veritabanı zamanla şişer ve konsol yavaşlar:
- **Update Services → Options → Server Cleanup Wizard**: süresi dolmuş/yerini başka güncellemeye bırakmış (superseded) güncellemeleri ve eski bilgisayarları temizler. Ayda bir çalıştırın.
- **Declined** edin: Superseded olan ve kullanılmayan ürün/dil güncellemelerini.
- [WSUS-Cleanup.ps1](../Scripts/WSUS-Cleanup.ps1) (samersultan/wsus-cleanup): süresi dolmuş ve superseded güncellemeleri decline eder, eski bilgisayarları siler, veritabanı indekslerini yeniden oluşturur. **WSUS kuruluyken** yönetici olarak çalıştırılır; Görev Zamanlayıcı ile aylık çalıştırılabilir. *(Kaldırma işlemi için değil, bakım içindir.)*
- PowerShell: `Invoke-WsusServerCleanup -CleanupObsoleteUpdates -CleanupUnneededContentFiles -DeclineSupersededUpdates -DeclineExpiredUpdates`

## Videolar ve Kaynaklar
- WSUS Video 1: https://www.youtube.com/watch?v=GSdK1fc8BfM
- WSUS Video 2: https://www.youtube.com/watch?v=VTCzszyiFz4
- Microsoft - WSUS deployment: https://learn.microsoft.com/windows-server/administration/windows-server-update-services/deploy/deploy-windows-server-update-services

---
<sub>İlgili: [GPO](../02-Active-Directory/GPO.md) · [Scripts](../Scripts/README.md) · [IIS](IIS.md) · [Hosts ile Update Engelleme](../../05-Windows/Hosts-Engelleme-Listesi.md)</sub>
