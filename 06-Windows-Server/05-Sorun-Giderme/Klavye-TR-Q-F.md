<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Klavye TR-Q / TR-F</sub>

# Windows Server İçin Klavye Düzeni (TR-Q / TR-F / US) Değişikliği

Özellikle oturum açma ekranında (kullanıcı oturum açmadan önce) yanlış klavye düzeni gelirse parola yanlış yazılır. Oturum açma ekranının klavye düzeni **.DEFAULT** profilinden okunur.

## Kayıt Defteri ile
- `HKEY_USERS\.DEFAULT\Keyboard Layout\Preload`
- Altındaki `1` değeri birincil düzendir:
  - `0000041f` → **Türkçe Q**
  - `0001041f` → **Türkçe F**
  - `00000409` → **İngilizce (US)**
- İstediğiniz gibi değiştirip yeniden başlatın.

## Grafik Arayüz ile (Önerilen)
1. Mevcut kullanıcı için klavye düzenini ayarlayın: **Ayarlar → Saat ve dil → Dil ve bölge** (veya `intl.cpl` → Klavyeler).
2. `intl.cpl` → **Yönetimsel (Administrative)** sekmesi → **Ayarları kopyala (Copy settings)** → **Hoş geldiniz ekranı ve sistem hesapları** ile **Yeni kullanıcı hesapları** kutularını işaretleyin → Tamam.

## PowerShell (Windows Server 2022 / Windows 11)
```powershell
Set-WinUserLanguageList -LanguageList tr-TR -Force      # mevcut kullanıcı: Türkçe Q
Copy-UserInternationalSettingsToSystem -WelcomeScreen $true -NewUser $true   # Server 2025 / Win11 22H2+
```
> `Copy-UserInternationalSettingsToSystem` her sürümde yoktur; bulunamazsa grafik arayüz yöntemini kullanın.

- Oturumda düzenler arası geçiş: `Win + Space` veya `Alt + Shift`.

---
<sub>İlgili: [Windows Server README](../README.md)</sub>
