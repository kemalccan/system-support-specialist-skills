<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Başlat Menüsü Web Aramasını Kapatma</sub>

# Windows Başlat Menüsü / Arama Çubuğundaki Web (Bing) Sonuçlarını Kapatma

## Kayıt Defteri ile (Tek Kullanıcı)
1. Kayıt Defteri Düzenleyicisi'ni (`regedit`) açın ve şu yola gidin:
   `HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\Windows\Explorer`
   (Explorer anahtarı yoksa `Windows` anahtarına sağ tıklayıp **Yeni → Anahtar** ile oluşturun.)
2. Sağ tarafta boş alana sağ tıklayın → **Yeni → DWORD (32 bit) Değeri**
3. Adını `DisableSearchBoxSuggestions` yazın.
4. Çift tıklayın, değeri `1` olarak ayarlayın.
5. Oturumu kapatıp açın veya Explorer'ı yeniden başlatın.

Tek satırda (CMD):
```
reg add "HKCU\SOFTWARE\Policies\Microsoft\Windows\Explorer" /v DisableSearchBoxSuggestions /t REG_DWORD /d 1 /f
```

## GPO ile (Tüm Domain Kullanıcıları)
`User Configuration → Policies → Administrative Templates → Windows Components → File Explorer` → **"Turn off display of recent search entries in the File Explorer search box"** = Enabled
> Bu politika yukarıdaki `DisableSearchBoxSuggestions` kayıt değerini yazar. Detay: [GPO](../06-Windows-Server/02-Active-Directory/GPO.md)

> Not: Windows 11'in bazı güncel sürümlerinde Microsoft arama davranışını değiştirebilmektedir; değer çalışmazsa sürümünüze özel güncel Microsoft dokümanını kontrol edin.

## Kaynak
- Microsoft Topluluk: https://answers.microsoft.com/tr-tr/windows/forum/all/arama-%C3%A7ubu%C4%9Fundaki-web/f4fc90ff-b0df-49bf-92e1-a47a2e57e762

---
<sub>İlgili: [Windows CLI](Windows-CLI.md) · [GPO](../06-Windows-Server/02-Active-Directory/GPO.md)</sub>
