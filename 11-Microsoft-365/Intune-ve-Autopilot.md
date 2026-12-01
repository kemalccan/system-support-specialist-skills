<sub>[🏠 Ana Sayfa](../README.md) › [Microsoft 365](README.md) › Intune ve Autopilot</sub>

# Microsoft Intune ve Windows Autopilot

**Intune**, bulut tabanlı cihaz ve uygulama yönetimi (MDM/MAM) hizmetidir: Windows, macOS, iOS, Android cihazlara politika, uygulama, güncelleme ve güvenlik ayarlarını internet üzerinden uygular. GPO'nun bulut karşılığı gibi düşünülebilir (ama ondan çok daha fazlasıdır). Yönetim: https://intune.microsoft.com

## Cihaz Kayıt (Enrollment) Yöntemleri
| Yöntem | Ne zaman |
|---|---|
| **Windows Autopilot** | Yeni kurumsal Windows cihazları (sıfır dokunuş) |
| **Entra join sırasında otomatik kayıt** | Ayarlar → Hesaplar → İş veya okula erişim → Bağlan (MDM user scope ayarlı olmalı) |
| **Hibrit cihazlar için GPO ile otomatik kayıt** | Mevcut domain bilgisayarları (Entra hybrid joined + GPO "Enable automatic MDM enrollment using default Azure AD credentials") |
| **Co-management** | Configuration Manager (SCCM) ile birlikte, iş yüklerini kademeli Intune'a taşıma |
| **Apple Business Manager / Automated Device Enrollment** | Kurumsal iPhone/iPad/Mac |
| **Android Enterprise** | Work profile (BYOD) veya fully managed (kurumsal) |
| **App protection (MAM) - kayıtsız** | Kişisel telefonlarda sadece kurumsal uygulama verisini koruma (Outlook/Teams'te kopyala-yapıştır, kaydetme kısıtı) |
> Ön koşullar: Kullanıcıya **Intune lisansı** (Business Premium, E3/E5, EMS), Entra admin center → **Mobility (MDM and MAM) → Microsoft Intune → MDM user scope** = All veya ilgili grup.

## Temel Bileşenler
| Bileşen | Açıklama | Örnek |
|---|---|---|
| **Compliance policies (Uyumluluk)** | Cihaz "uyumlu" sayılmak için ne sağlamalı | BitLocker açık, Defender aktif, minimum OS sürümü, parola/PIN, jailbreak yok |
| **Configuration profiles** | Ayarları uygulama (GPO karşılığı) | **Settings catalog** (binlerce ayar), Wi-Fi/VPN profilleri, sertifikalar, kısıtlamalar, ADMX şablonları |
| **Endpoint security** | Güvenlik odaklı politikalar | Antivirus, Disk encryption (BitLocker), Firewall, ASR, Account protection (LAPS) |
| **Apps** | Uygulama dağıtımı | Microsoft 365 Apps, Store uygulamaları, **Win32 (.intunewin)**, **Enterprise App Catalog**, winget tabanlı Store uygulamaları |
| **Windows Update for Business** | Güncelleme yönetimi | **Update rings** (kalite güncellemesi erteleme), **Feature update** politikaları (Windows 11 sürüm sabitleme), driver güncellemeleri, **Windows Autopatch** |
| **Scripts & Remediations** | PowerShell betikleri, sorun tespit + otomatik düzeltme | |
- **Conditional Access + uyumluluk:** "Sadece uyumlu cihazlar M365'e erişebilir" → [Conditional Access](MFA-ve-Conditional-Access.md)
- Politikaları **gruplara** atayın (kullanıcı veya cihaz grupları); **Filters** ile ince ayar (örn. sadece dizüstüler).

## GPO'dan Intune'a Geçiş
- **Group Policy analytics** (Intune → Devices → Group Policy analytics): Mevcut GPO yedeklerini yükleyip hangilerinin Intune'da karşılığı olduğunu raporlar ve Settings catalog'a taşımaya yardımcı olur.
- Hibrit cihazlarda aynı ayarı hem GPO hem Intune ile yönetmeyin (çakışma). "MDM wins over GPO" politikası ile önceliği Intune'a verebilirsiniz.

## Windows Autopilot
Yeni bir bilgisayar **kutudan çıktığı gibi** kullanıcıya gönderilir; kullanıcı internete bağlanıp kurumsal hesabıyla giriş yapınca cihaz otomatik olarak Entra ID'ye katılır, Intune'a kaydolur, politikalar ve uygulamalar yüklenir. IT'nin imaj hazırlamasına gerek kalmaz.

### Adımlar
1. **Cihaz kaydı (Hardware hash):**
   - Üretici/bayi cihazları doğrudan tenant'ınıza kaydedebilir (önerilen), veya
   - Mevcut cihazdan hash toplama (yönetici PowerShell):
     ```powershell
     Install-Script -Name Get-WindowsAutopilotInfo -Force
     Get-WindowsAutopilotInfo -Online      # doğrudan Intune'a yükler (yönetici girişi ister)
     # veya: Get-WindowsAutopilotInfo -OutputFile C:\autopilot.csv  → Intune'a CSV olarak içe aktarın
     ```
2. **Intune → Devices → Windows → Enrollment → Windows Autopilot → Devices:** Cihazlar listede görünür; grup etiketi (Group Tag) verin.
3. **Deployment profile:** Mod (**User-driven** / Self-deploying / Pre-provisioned), Entra joined veya hybrid joined, OOBE'de gizlenecek ekranlar, kullanıcının yerel admin olup olmayacağı (**Standard user** önerilir), cihaz adlandırma şablonu (`KMLK-%SERIAL%`).
4. **Enrollment Status Page (ESP):** Kullanıcı masaüstüne geçmeden önce kritik uygulamaların ve politikaların yüklenmesini bekletir.
5. Profil ve uygulamaları Autopilot cihaz grubuna atayın.
6. Test: Cihazı sıfırlayın (veya yeni cihaz) → OOBE → kurumsal hesap → otomatik kurulum.
- **Autopilot Reset / Fresh Start / Wipe:** Ayrılan çalışanın cihazını uzaktan sıfırlayıp yeni kullanıcıya hazırlama.
- Hibrit join'li Autopilot şirket içi DC'ye erişim (VPN) ve Intune Connector gerektirir; Microsoft yeni dağıtımlarda **Entra join** önerir.

## Uzaktan İşlemler (Device actions)
Intune → Devices → cihaz: **Sync**, **Restart**, **Remote lock**, **Wipe** (fabrika ayarı), **Retire** (sadece kurumsal veriyi sil - BYOD), **BitLocker key rotation**, **Collect diagnostics**, **Locate device**, Remote Help (lisanslı).

## Sorun Giderme
| Sorun | Kontrol |
|---|---|
| Politika gelmiyor | Cihazda Ayarlar → Hesaplar → İş veya okula erişim → hesap → **Bilgi → Eşitle**; Intune'da cihazın son check-in zamanı; grup ataması/filtre |
| Uygulama yüklenmiyor | Intune → Apps → uygulama → Device install status; cihazda `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\IntuneManagementExtension.log` (CMTrace ile okuyun) |
| Uyumsuz (non-compliant) görünüyor | Intune → cihaz → Device compliance → hangi ayar başarısız |
| Kayıt hatası | MDM user scope, lisans, cihaz limiti (varsayılan kullanıcı başına 5/15), `dsregcmd /status` |
- Cihazda MDM tanılama raporu: Ayarlar → Hesaplar → İş veya okula erişim → **Yönetim günlük dosyalarını dışarı aktar** (`C:\Users\Public\Documents\MDMDiagnostics`).
- Event Viewer → **Applications and Services Logs → Microsoft → Windows → DeviceManagement-Enterprise-Diagnostics-Provider → Admin**.

---
<sub>İlgili: [Windows Kurulum ve İmaj](../05-Windows/Windows-Kurulum-ve-Imaj.md) · [BitLocker ve Defender](../05-Windows/BitLocker-ve-Defender.md) · [Conditional Access](MFA-ve-Conditional-Access.md) · [WSUS](../06-Windows-Server/03-Roller/WSUS.md)</sub>
