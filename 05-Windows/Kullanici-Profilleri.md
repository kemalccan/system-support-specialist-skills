<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Kullanıcı Profilleri</sub>

# Windows Kullanıcı Profilleri

Kullanıcı profili, kullanıcının masaüstü, belgeler, uygulama ayarları ve kayıt defteri (`NTUSER.DAT` → `HKEY_CURRENT_USER`) verilerini içerir. Konum: `C:\Users\<kullanıcı>`.

## Profil Türleri
| Tür | Açıklama |
|---|---|
| **Local (yerel)** | Bilgisayarda tutulur (varsayılan) |
| **Roaming** | Sunucudaki paylaşımda tutulur, oturum açıp kapatırken senkronize edilir. Yavaş ve sorunludur; günümüzde nadiren önerilir |
| **Mandatory** | Salt okunur roaming profil (`NTUSER.MAN`); oturum kapatınca değişiklikler silinir (kiosk, sınıf) |
| **Temporary (geçici)** | Profil yüklenemediğinde Windows geçici profil açar; değişiklikler kaybolur — **bir sorun belirtisidir** |
| **FSLogix** | Profil bir VHDX diskinde tutulur; RDS / Azure Virtual Desktop / Citrix ortamlarında standart |

## Klasör Yeniden Yönlendirme (Folder Redirection) ve OneDrive
- **Folder Redirection (GPO):** Belgeler/Masaüstü gibi klasörleri file server'daki bir paylaşıma yönlendirir: `User Configuration → Policies → Windows Settings → Folder Redirection`. Veriler sunucuda olur ve yedeklenir.
- **OneDrive Known Folder Move (KFM):** Masaüstü, Belgeler, Resimler klasörlerini OneDrive'a taşır/senkronize eder. Bulut kullanan kurumlarda Folder Redirection yerine önerilir. GPO/Intune ile sessizce açılabilir → [OneDrive](../11-Microsoft-365/Teams-OneDrive-SharePoint.md#onedrive)

## Sık Sorunlar ve Çözümleri
### 1. "Geçici profille oturum açtınız" (Temporary profile)
Sebep: Profil bozuk, `NTUSER.DAT` kilitli veya kayıt defterindeki profil kaydı hatalı.
1. Kullanıcı oturumunu kapatın, **başka bir yönetici** hesabıyla girin.
2. `regedit` → `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`
3. Kullanıcının SID'ini bulun (`whoami /user` ile veya `ProfileImagePath` değerine bakarak). Sonu **`.bak`** ile biten ve bitmeyen iki anahtar varsa:
   - `.bak`'sız (geçici) olanı silin veya yeniden adlandırın, `.bak`'lı olanın adından `.bak`'ı kaldırın.
   - `State` değerini `0`, varsa `RefCount` değerini `0` yapın.
4. Yeniden başlatıp kullanıcıyla oturum açın.
5. Düzelmezse: **profili yeniden oluşturun** (aşağıda).

### 2. Profili Sıfırlama / Yeniden Oluşturma (Veri Korunarak)
1. Kullanıcı oturumunu kapatın, yönetici olarak girin.
2. `C:\Users\kullanici` klasörünü `kullanici.old` olarak yeniden adlandırın.
3. **Sistem Özellikleri → Gelişmiş → Kullanıcı Profilleri → Ayarlar** (`sysdm.cpl`) → profili silin (bu, ProfileList kaydını temizler). Klasörü yeniden adlandırdığınız için veri silinmez.
4. Kullanıcı tekrar oturum açınca yeni profil oluşur.
5. Verileri `kullanici.old`'dan taşıyın: Masaüstü, Belgeler, İndirilenler, Resimler, tarayıcı yer imleri, Outlook imzaları (`AppData\Roaming\Microsoft\Signatures`), yerel PST dosyaları, Sticky Notes. **Tüm `AppData`'yı kopyalamayın** (bozukluğu geri taşıyabilirsiniz).
> PowerShell ile profil silme: `Get-CimInstance Win32_UserProfile | Where-Object LocalPath -like "*kullanici*" | Remove-CimInstance`

### 3. Disk Doldu / Eski Profiller
- Kullanılmayan profiller disk doldurur. Temizlik: `sysdm.cpl` → Kullanıcı Profilleri, veya GPO: `Computer Configuration → Administrative Templates → System → User Profiles → Delete user profiles older than a specified number of days on system restart`.
- Profil boyutlarını görmek: `Get-ChildItem C:\Users | ForEach-Object { "{0}: {1:N1} GB" -f $_.Name, ((Get-ChildItem $_.FullName -Recurse -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum / 1GB) }`

### 4. Oturum Açma Çok Yavaş
- GPO işleme süresi: `gpresult /h rapor.html` → "Component Status" süreleri.
- Roaming profil boyutu, ağ sürücüsü eşleme (erişilemeyen sunucu), oturum açma scriptleri, DNS (istemci DC'yi bulamıyor), çok sayıda başlangıç uygulaması.
- Event Viewer → **Applications and Services Logs → Microsoft → Windows → User Profile Service** ve **GroupPolicy → Operational**.

### 5. Kullanıcı Adı Değişti (Evlilik vb.)
AD'de ad değişikliği profil klasörünün adını **değiştirmez** (SID aynı kalır, sorun yoktur). Klasör adını elle değiştirmeyin; gerekirse yeni profil oluşturup veri taşıyın.

## Faydalı Bilgiler
- `whoami /user` --- kullanıcının SID'i
- `%USERPROFILE%`, `%APPDATA%` (Roaming), `%LOCALAPPDATA%` (Local) ortam değişkenleri
- **Default profil:** `C:\Users\Default` — yeni oluşan her profil bunun kopyasıdır.

---
<sub>İlgili: [Sorun Giderme](Sorun-Giderme.md) · [GPO](../06-Windows-Server/02-Active-Directory/GPO.md) · [File Server](../06-Windows-Server/03-Roller/File-Server.md)</sub>
