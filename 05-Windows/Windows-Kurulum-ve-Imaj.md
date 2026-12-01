<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Kurulum ve İmaj Dağıtımı</sub>

# Windows Kurulumu, İmaj Alma ve Toplu Dağıtım

## 1. Kurulum Medyası Hazırlama
- **Media Creation Tool** veya ISO: https://www.microsoft.com/software-download/windows11
- Kurumsal sürümler (Enterprise, LTSC): Microsoft 365 Admin Center / Volume Licensing (VLSC yerini Microsoft 365 admin center'a bıraktı) veya Evaluation Center.
- Önyüklenebilir USB: **Rufus** (https://rufus.ie) veya Media Creation Tool. **Ventoy** ile tek USB'ye birden fazla ISO koyabilirsiniz.
- BIOS/UEFI: Windows 11 için **UEFI + Secure Boot + TPM 2.0** açık; disk **GPT** olmalı. → [Windows 11 Geçişi](Windows-11-Gecisi.md)
- Sürücüler: Özellikle yeni dizüstülerde kurulumda disk görünmüyorsa (Intel VMD/RST) üreticinin "F6" depolama sürücüsünü USB'ye ekleyin.

## 2. Temiz Kurulum Adımları (Kurumsal)
1. USB'den boot (Dell F12, HP F9, Lenovo F12 / Novo button).
2. Dil, klavye (Türkçe Q) → **Şimdi yükle** → sürüm seçimi (lisansa uygun: Pro/Enterprise) → **Özel: Yalnızca Windows'u yükle**.
3. Disk: eski bölümleri silip ayrılmamış alana kurun (bölümler otomatik oluşur: EFI, MSR, Windows, Recovery).
4. OOBE: Kurumsal cihazda **"İş veya okul için ayarla"** (Entra ID join / Autopilot) veya yerel hesapla kurup sonra domain'e alma.
   > `oobe\bypassnro` yeni sürümlerde kaldırıldı → [Windows CLI](Windows-CLI.md#windows-11-kurulumunda-microsoft-hesabı--i̇nternet-olmadan-devam-etme)
5. Kurulum sonrası kontrol listesi:
   - [ ] Bilgisayar adı (isimlendirme standardı, örn. `IST-NB-0123`)
   - [ ] Sürücüler (üretici aracı: Dell Command Update, HP Image Assistant / Support Assistant, Lenovo Vantage/System Update)
   - [ ] Windows Update / WSUS / Intune
   - [ ] Domain'e alma veya Entra ID join → doğru OU
   - [ ] BitLocker → [BitLocker ve Defender](BitLocker-ve-Defender.md)
   - [ ] Standart yazılımlar (Office/M365 Apps, PDF okuyucu, tarayıcı, VPN istemcisi, uzaktan destek ajanı)
   - [ ] Envanter kaydı (seri no, kullanıcı, zimmet) → [IT Destek Süreçleri](../Ekler/IT-Destek-Surecleri.md#varlık-envanter-ve-zimmet-yönetimi)

## 3. Yazılım Kurulumunu Otomatikleştirme: winget
Windows'ta dahili paket yöneticisi:
```powershell
winget search 7zip
winget install --id 7zip.7zip -e --silent
winget install --id Google.Chrome -e --silent
winget install --id Adobe.Acrobat.Reader.64-bit -e --silent
winget upgrade --all --silent              # yüklü uygulamaları güncelle
winget export -o uygulamalar.json          # mevcut uygulama listesini dışa aktar
winget import -i uygulamalar.json          # başka bilgisayara toplu kur
```

## 4. İmaj Alma ve Sysprep
Aynı yapılandırmayı birçok bilgisayara dağıtmak için "referans" (golden) imaj hazırlanır.
1. Referans makineyi (tercihen sanal makinede) kurun, güncelleyin, ortak yazılımları yükleyin. Kullanıcıya özel veri bırakmayın.
2. Kurulum sırasında **Audit Mode**'a geçmek için OOBE ekranında `Ctrl + Shift + F3`.
3. **Sysprep** (`C:\Windows\System32\Sysprep\sysprep.exe`) ile genelleştirme:
```
sysprep /generalize /oobe /shutdown
```
   - `/generalize`: SID, bilgisayar adı ve donanıma özel bilgileri sıfırlar (aynı imajdan çoğaltılan makinelerin kimlik çakışmasını önler). Klonlanan sanal makinelerde de gereklidir.
   - Store uygulaması kullanıcı bazlı kuruluysa sysprep hata verebilir (`C:\Windows\System32\Sysprep\Panther\setupact.log`).
4. WinPE ile boot edip imajı yakalayın:
```
DISM /Capture-Image /ImageFile:D:\Images\Win11-Kurumsal.wim /CaptureDir:C:\ /Name:"Win11 Kurumsal"
```
5. Uygulama: `DISM /Apply-Image /ImageFile:D:\Images\Win11-Kurumsal.wim /Index:1 /ApplyDir:W:\` + `bcdboot W:\Windows`
- **Autounattend.xml / unattend.xml:** Kurulum sorularını otomatik yanıtlar (dil, disk, bilgisayar adı, domain join). Oluşturmak için Windows ADK içindeki **Windows System Image Manager (SIM)**.
- **Windows ADK + WinPE add-on:** DISM, WinPE ve SIM araçları için: https://learn.microsoft.com/windows-hardware/get-started/adk-install

> **Modern öneri:** Mümkünse "altın imaj" yerine üreticinin temiz imajı üzerine **Autopilot + Intune** ile yapılandırma uygulamak (driver ve güncelleme yükü azalır).

## 5. Toplu Dağıtım Araçları
| Araç | Durum | Not |
|---|---|---|
| **Windows Autopilot + Intune** | Microsoft'un önerdiği modern yöntem | Cihaz kutudan çıktığı gibi kullanıcıya gider, internetle kendini yapılandırır → [Intune ve Autopilot](../11-Microsoft-365/Intune-ve-Autopilot.md) |
| **Configuration Manager (SCCM / MECM) OSD** | Destekleniyor | Büyük, şirket içi ortamlar; görev dizileri (task sequence) |
| **WDS (Windows Deployment Services)** | Windows Server rolü; PXE boot | `boot.wim` ile işletim sistemi dağıtımı Windows Server 2022'den itibaren **deprecated**; PXE önyükleme için kullanılmaya devam edebilir |
| **MDT (Microsoft Deployment Toolkit)** | ❌ **Ocak 2026'da emekliye ayrıldı** | Güncelleme/destek yok, mevcut kurulumlar çalışır ama Microsoft geçiş öneriyor |
| Üçüncü taraf | FOG Project (açık kaynak), ManageEngine OS Deployer, Acronis/Macrium imaj | |

## 6. Kullanıcı Verisi Taşıma (Yeni Bilgisayara Geçiş)
- **OneDrive Known Folder Move:** Masaüstü, Belgeler, Resimler OneDrive'a yedeklenir → yeni cihazda oturum açınca gelir (en kolay yöntem) → [OneDrive](../11-Microsoft-365/Teams-OneDrive-SharePoint.md)
- **USMT** (User State Migration Tool, ADK içinde): `scanstate` / `loadstate` ile profil ve ayar taşıma.
- Elle: Masaüstü, Belgeler, İndirilenler, tarayıcı yer imleri, Outlook imzaları (`%appdata%\Microsoft\Signatures`), yerel PST dosyaları, kayıtlı yazıcılar.

---
<sub>İlgili: [Windows 11 Geçişi](Windows-11-Gecisi.md) · [BitLocker ve Defender](BitLocker-ve-Defender.md) · [Intune ve Autopilot](../11-Microsoft-365/Intune-ve-Autopilot.md)</sub>
