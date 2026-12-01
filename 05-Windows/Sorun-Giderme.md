<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Sorun Giderme</sub>

# Windows İstemci Sorun Giderme (Help Desk Kontrol Listesi)

Sistem destek uzmanının en sık karşılaştığı sorunlar ve sırasıyla kontrol edilecekler.

## 1. "İnternet Yok" / Ağa Erişemiyorum
1. **Fiziksel:** Kablo takılı mı, ağ kartı ışığı yanıyor mu? Wi-Fi bağlı mı? `ncpa.cpl` → adaptör devre dışı mı?
2. **IP aldı mı?** `ipconfig /all`
   - `169.254.x.x` (APIPA) → DHCP'ye ulaşamıyor: kablo/switch portu/VLAN/DHCP sunucusu kontrolü → `ipconfig /release` + `ipconfig /renew`
   - IP doğru ağda mı? Gateway ve DNS dolu mu?
3. **Gateway'e ping:** `ping <gateway>` → cevap yoksa yerel ağ sorunu.
4. **Dışarıya IP ile ping:** `ping 8.8.8.8` → cevap var ama siteler açılmıyorsa **DNS sorunu**.
5. **DNS:** `nslookup google.com` → hata veriyorsa DNS sunucusunu kontrol edin, `ipconfig /flushdns`.
6. **Proxy / Firewall:** Tarayıcıda proxy ayarı, Fortigate'te engelleme (Web Filter logları).
7. Son çare: `netsh winsock reset` + `netsh int ip reset` + yeniden başlatma.

## 2. Domain'e Giriş Yapamıyorum
- **"The trust relationship between this workstation and the primary domain failed"** → Bilgisayar hesabının parolası DC ile uyuşmuyor. Yerel admin ile girip PowerShell (yönetici): `Test-ComputerSecureChannel -Repair -Credential kemalck\admin` veya bilgisayarı domain'den çıkarıp tekrar alın.
- **Saat farkı:** Kerberos, istemci ile DC arasında varsayılan olarak **5 dakikadan** fazla saat farkına izin vermez. `w32tm /query /status`, `w32tm /resync`.
- **DNS:** İstemcinin DNS'i **DC'yi** göstermeli (8.8.8.8 değil!). `nslookup kemalck.local`
- **Hesap kilitli/süresi dolmuş:** ADUC'ta kullanıcıya bakın (Account → Unlock). PowerShell: `Search-ADAccount -LockedOut`
- `echo %logonserver%` --- kullanıcının hangi DC'den doğrulandığı.

## 3. Yazıcı Sorunları
- Kuyruk takıldı: `services.msc` → **Print Spooler** durdur → `C:\Windows\System32\spool\PRINTERS` içini boşalt → başlat.
  PowerShell: `Stop-Service Spooler -Force; Remove-Item C:\Windows\System32\spool\PRINTERS\* -Force; Start-Service Spooler`
- Yazıcı IP'sine ping atılıyor mu? Yazıcıya DHCP rezervasyonu veya statik IP verilmeli.
- Sürücü: üreticinin güncel "Universal" sürücüsü.

## 4. Bilgisayar Yavaş
1. Görev Yöneticisi → CPU / Bellek / Disk %100 olan işlem hangisi?
2. Başlangıç uygulamaları: Görev Yöneticisi → Başlangıç uygulamaları.
3. Disk doluluğu: `cleanmgr`, `%temp%` temizliği. Disk HDD ise SSD önerisi.
4. Sistem dosyaları: `DISM /Online /Cleanup-Image /RestoreHealth` → `sfc /scannow`
5. Disk sağlığı: `wmic diskdrive get status` veya üretici aracı / CrystalDiskInfo.
6. Zararlı yazılım taraması (Defender tam tarama).
7. Güç planı: [Yüksek Performans](Guc-Plani-Yuksek-Performans.md)

## 5. Mavi Ekran (BSOD) / Beklenmedik Kapanma
- `eventvwr.msc` → Windows Logs → System: **Event ID 41** (Kernel-Power), **6008**, **1001** (BugCheck).
- Dump dosyaları: `C:\Windows\Minidump` → WinDbg veya BlueScreenView ile analiz.
- Son yüklenen sürücü/güncellemeyi geri alın; RAM testi: `mdsched`.

## 6. Windows Update Hataları
- `Ayarlar → Windows Update → Gelişmiş → Kurtarma`; sorun gidericiyi çalıştırın.
- Bileşen sıfırlama (yönetici CMD):
```
net stop wuauserv
net stop bits
net stop cryptsvc
ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
ren C:\Windows\System32\catroot2 catroot2.old
net start cryptsvc
net start bits
net start wuauserv
```
- WinRE kaynaklı **0x80070643** hatası: [KB5034439 çözümü](../06-Windows-Server/05-Sorun-Giderme/KB5034439-WinRE.md)
- Kurumsal ortamda istemciler WSUS'u görüyor mu: `gpresult /r` ve [WSUS](../06-Windows-Server/03-Roller/WSUS.md)

## 7. Uzak Masaüstü (RDP) Bağlanmıyor
- Hedefte RDP açık mı: `sysdm.cpl` → Uzak.
- Port açık mı: `Test-NetConnection <hedef> -Port 3389`
- Kullanıcı "Remote Desktop Users" grubunda mı? Detay: [RDP](../06-Windows-Server/03-Roller/RDP.md)

## 8. Olay Görüntüleyicisi (Event Viewer) Kullanımı
- **Windows Logs → System**: sürücü, servis, kapanma hataları
- **Windows Logs → Application**: uygulama çökmeleri (Event ID 1000)
- **Windows Logs → Security**: oturum açma (4624/4625), hesap kilitlenme (4740)
- Sağ panel → **Filter Current Log** ile Event ID'ye göre filtreleyin.

---
<sub>İlgili: [Windows CLI](Windows-CLI.md) · [PowerShell](PowerShell.md) · [Network Temelleri › Sorun Giderme Metodolojisi](../01-Network-Temelleri/README.md#sorun-giderme-metodolojisi)</sub>
