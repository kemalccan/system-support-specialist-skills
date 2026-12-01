<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › BitLocker ve Microsoft Defender</sub>

# BitLocker ve Microsoft Defender

## BitLocker (Disk Şifreleme)
Dizüstü bilgisayar çalındığında veya disk söküldüğünde verilerin okunmasını engeller. **TPM** ile çalışır; kullanıcı açılışta ek bir şey girmeden (TPM-only) veya PIN ile kullanılabilir. Windows Pro/Enterprise/Education'da bulunur (Home'da "Device Encryption" vardır).

### Kurtarma Anahtarı (Recovery Key) - En Kritik Nokta
BIOS güncellemesi, anakart değişimi, TPM sıfırlama, Secure Boot değişikliği veya disk başka cihaza takılması gibi durumlarda BitLocker **48 haneli kurtarma anahtarı** ister. Anahtar kaybolursa **veri kurtarılamaz**.
Anahtarın saklanacağı yerler:
| Ortam | Yöntem |
|---|---|
| **Active Directory** | GPO ile otomatik yedekleme (aşağıda) → ADUC'ta bilgisayar nesnesi → **BitLocker Recovery** sekmesi (RSAT "BitLocker Recovery Password Viewer" özelliği gerekir) |
| **Entra ID / Intune** | Entra admin center → Devices → cihaz → BitLocker keys; Intune → Devices → Recovery keys |
| Microsoft hesabı | Bireysel cihazlar: https://account.microsoft.com/devices/recoverykey |
| Dosya / çıktı | Son çare; güvenli bir yerde |

### GPO ile BitLocker ve AD'ye Anahtar Yedekleme
`Computer Configuration → Policies → Administrative Templates → Windows Components → BitLocker Drive Encryption → Operating System Drives`
- **Choose how BitLocker-protected operating system drives can be recovered** → Enabled → ✅ *Save BitLocker recovery information to AD DS* → ✅ *Do not enable BitLocker until recovery information is stored to AD DS*
- **Require additional authentication at startup** → TPM ayarları (TPM-only veya TPM + PIN)
- Şifreleme yöntemi: **Choose drive encryption method and cipher strength** → XTS-AES 128/256
> Mevcut şifreli bir cihazın anahtarını AD'ye sonradan yedeklemek için:
> `manage-bde -protectors -get C:` (ID'yi alın) → `manage-bde -protectors -adbackup C: -id {ID}`
> PowerShell: `$kp = (Get-BitLockerVolume C:).KeyProtector | Where-Object KeyProtectorType -eq 'RecoveryPassword'; Backup-BitLockerKeyProtector -MountPoint C: -KeyProtectorId $kp.KeyProtectorId`

### Komutlar
- `manage-bde -status` --- tüm disklerin şifreleme durumu
- `manage-bde -on C: -RecoveryPassword` --- şifrelemeyi başlat
- `manage-bde -protectors -get C:` --- koruyucular ve kurtarma anahtarı
- `manage-bde -protectors -disable C: -RebootCount 1` --- **BIOS güncellemesinden önce** BitLocker'ı bir yeniden başlatma için askıya al (kurtarma ekranını önler)
- `Suspend-BitLocker -MountPoint C: -RebootCount 1` --- aynı işlem (PowerShell)
- `manage-bde -unlock D: -RecoveryPassword <anahtar>` --- başka diski açma
- `Get-BitLockerVolume`

> ⚠️ Kullanıcı "Mavi ekranda BitLocker anahtarı istiyor" diye aradığında: Ekrandaki **Key ID**'nin ilk 8 hanesini sorun, AD/Entra'da bu ID ile eşleşen anahtarı bulun, kimliğini doğruladıktan sonra okuyun. Anahtar kullanıldıktan sonra yenilenmesi (rotate) iyi bir pratiktir.

## Microsoft Defender Antivirus
Windows 10/11 ve Server'da dahili antivirüs. Kurumsal ortamda **Microsoft Defender for Endpoint** (EDR, lisanslı) ile genişletilir.
### Temel Komutlar (PowerShell, yönetici)
```powershell
Get-MpComputerStatus                       # koruma durumu, imza sürümü, son tarama
Update-MpSignature                         # imza güncelleme
Start-MpScan -ScanType QuickScan           # hızlı tarama (FullScan: tam tarama)
Start-MpScan -ScanType CustomScan -ScanPath "D:\Indirilenler"
Get-MpThreatDetection                      # tespit edilen tehditler
Get-MpPreference | Select ExclusionPath    # istisnalar
Add-MpPreference -ExclusionPath "D:\Uygulama\Veri"   # istisna ekleme (dikkatli!)
```
Komut satırı: `"%ProgramFiles%\Windows Defender\MpCmdRun.exe" -Scan -ScanType 1`
### Yönetim
- **GPO:** `Computer Configuration → Administrative Templates → Windows Components → Microsoft Defender Antivirus`
- **Intune:** Endpoint security → Antivirus politikaları
- **Tamper Protection:** Zararlı yazılımların Defender'ı kapatmasını engeller (Intune / Defender portalından yönetilir) — açık tutun.
- **Attack Surface Reduction (ASR) kuralları:** Office makrolarının alt işlem başlatmasını engelleme, e-postadan gelen çalıştırılabilir içerik engeli vb.
- **Controlled Folder Access:** Fidye yazılımına karşı belirli klasörlere sadece izinli uygulamaların yazması.
> Üçüncü taraf bir antivirüs kurulduğunda Defender pasif moda geçer. İki antivirüsü aynı anda aktif çalıştırmayın.

## Windows Defender Firewall
- `wf.msc` --- gelişmiş arayüz; profiller: **Domain / Private / Public**
- `Get-NetFirewallProfile | Select Name, Enabled`
- `New-NetFirewallRule -DisplayName "Uygulama 8080" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow -Profile Domain`
- `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`
- Ping'e izin: `Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In` (File and Printer Sharing Echo Request)
- Kurumsal yönetim GPO veya Intune ile; firewall'u **kapatmak yerine** gerekli kuralı açın.

## Diğer Güvenlik Özellikleri
| Özellik | Açıklama |
|---|---|
| **Windows Hello for Business** | Parola yerine PIN/biyometrik + cihaza bağlı anahtar |
| **Credential Guard** | Kimlik bilgilerini VBS ile izole eder (pass-the-hash saldırılarına karşı) |
| **SmartScreen** | Zararlı site ve indirme uyarısı |
| **LAPS** | Yerel admin parolalarının otomatik yönetimi → [Parola Sıfırlama](../06-Windows-Server/05-Sorun-Giderme/Sifre-Sifirlama.md#4-üye-sunucu--i̇stemcinin-yerel-administrator-parolası--windows-laps) |
| **AppLocker / App Control for Business** | Sadece izinli uygulamaların çalışması |
| **Standart kullanıcı** | Kullanıcılara günlük işte **yerel admin yetkisi vermeyin**; yetki yükseltme gerektiğinde ayrı hesap veya LAPS |

---
<sub>İlgili: [GPO](../06-Windows-Server/02-Active-Directory/GPO.md) · [Intune](../11-Microsoft-365/Intune-ve-Autopilot.md) · [Ağ Güvenliği Temelleri](../01-Network-Temelleri/12-Ag-Guvenligi-Temelleri.md)</sub>
