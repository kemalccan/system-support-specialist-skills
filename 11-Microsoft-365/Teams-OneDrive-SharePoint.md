<sub>[🏠 Ana Sayfa](../README.md) › [Microsoft 365](README.md) › Teams, OneDrive ve SharePoint</sub>

# Teams, OneDrive ve SharePoint

## Dosyalar Nerede Duruyor?
| Yer | Ne için | Arkada |
|---|---|---|
| **OneDrive** | Kişisel iş dosyaları ("benim belgelerim"); başkasıyla paylaşılabilir | Kişisel SharePoint sitesi |
| **SharePoint sitesi** | Departman/proje ortak dosyaları, intranet sayfaları | SharePoint |
| **Teams kanal dosyaları** | Ekip çalışması | Ekibin **SharePoint** sitesi (her kanal bir klasör; özel/paylaşılan kanallar ayrı site) |
| **Teams sohbet dosyaları** | Birebir/grup sohbetinde paylaşılan dosya | Gönderenin **OneDrive**'ı ("Microsoft Teams Chat Files" klasörü) |
> Kural: **Kişisel → OneDrive**, **ekip/departman → Teams/SharePoint**. Çalışan ayrıldığında OneDrive'ı silinir (yöneticisine devredilebilir), SharePoint/Teams verisi kurumda kalır.

## OneDrive
- **Senkronizasyon istemcisi:** Windows 10/11'de dahili. Durum simgeleri: ☁️ sadece çevrimiçi (Files On-Demand), ✅ cihazda mevcut, 🔄 eşitleniyor, ❌ hata.
- **Known Folder Move (KFM):** Masaüstü, Belgeler, Resimler OneDrive'a taşınır → bilgisayar bozulsa/değişse veri kaybolmaz.
  - GPO (OneDrive ADMX) / Intune Settings catalog: **"Silently move Windows known folders to OneDrive"** (tenant ID ile) ve **"Silently sign in users to the OneDrive sync app with their Windows credentials"**.
- **Sürüm geçmişi ve geri yükleme:** Dosyaya sağ tık → Sürüm geçmişi; tüm OneDrive'ı belirli bir tarihe döndürme: OneDrive web → Ayarlar → **OneDrive'ınızı geri yükleyin** (fidye yazılımı sonrası çok faydalı, son 30 gün).
- **Geri dönüşüm kutusu:** Silinen öğeler varsayılan 93 gün saklanır (kullanıcı ve site koleksiyonu geri dönüşüm kutusu aşamaları).
- Senkronizasyon sorunları: Dosya yolu uzunluğu (400 karakter sınırı), geçersiz karakterler (`" * : < > ? / \ |`), çok büyük dosyalar, açık (kilitli) dosyalar. Sıfırlama: `%localappdata%\Microsoft\OneDrive\onedrive.exe /reset`

## SharePoint
- **Site türleri:** **Team site** (Microsoft 365 grubuna bağlı, işbirliği; her Teams ekibi bir team site'tır) ve **Communication site** (intranet, duyuru, az kişi yayınlar çok kişi okur).
- **İzinler:** Site Owners / Members / Visitors grupları. Mümkün olduğunca izinleri site düzeyinde yönetin, klasör bazında izin kırmaktan (unique permissions) kaçının.
- **Paylaşım ayarları (SharePoint admin center → Policies → Sharing):** Anyone (anonim link), New and existing guests, Existing guests, Only people in your organization. Kurum politikasına göre "Anyone" linklerini kapatın veya süre sınırı koyun.
- Dosya sunucusundan taşıma: **SharePoint Migration Tool (SPMT)** veya **Migration Manager** (ücretsiz).
- Eş zamanlı düzenleme (co-authoring): Office belgeleri aynı anda birden çok kişi tarafından düzenlenebilir (file server'daki "dosya başkası tarafından kullanılıyor" sorununun çözümü).

## Microsoft Teams
### Yönetim (Teams admin center)
- **Teams politikaları:** Kimler ekip oluşturabilir, mesajlaşma, toplantı (kayıt, transkript, lobi), uygulama izinleri.
- **External access (federation):** Diğer kurumlardaki Teams kullanıcılarıyla sohbet. **Guest access:** Dış kişileri ekibinize konuk ekleme.
- Ekip oluşturmayı sınırlama: Microsoft 365 grup oluşturmayı belirli bir güvenlik grubuyla kısıtlayarak (Entra ID ayarı).
- **Teams Phone:** Teams'i santral olarak kullanma (Teams Phone lisansı + Calling Plan veya Direct Routing/Operator Connect ile operatör hattı) → [VoIP](../01-Network-Temelleri/13-QoS-ve-VoIP.md)

### Ağ Gereksinimleri
- Medya trafiği için **UDP 3478-3481** açık olmalı (aksi halde TCP/443'e düşer, kalite bozulur).
- Proxy/SSL inspection'dan Microsoft 365 "Optimize" kategorisi uç noktalarını muaf tutun; Fortigate'te **Internet Service** veritabanında Microsoft-Teams/Office365 objeleri mevcuttur.
- Microsoft 365 URL ve IP listesi: https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges
- Ağ kalitesi testi: https://connectivity.office.com

### Teams Sorun Giderme
| Sorun | Çözüm |
|---|---|
| Teams açılmıyor / takılıyor | Önbelleği temizleyin: Teams'i kapatın → `%localappdata%\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams` içeriğini silin (yeni Teams) → tekrar açın |
| Ses/görüntü kalitesi kötü | Ağ (Wi-Fi, VPN üzerinden mi?), UDP portları, kulaklık/kamera sürücüsü, **Call quality dashboard** (admin) |
| Toplantıya dış kişiler katılamıyor | Anonim katılım ve lobi politikaları |
| Kişi aramada bulunamıyor | Adres defteri senkronu (yeni kullanıcı için 24 saate kadar), external access ayarı |
| Kamera/mikrofon görünmüyor | Windows Gizlilik ayarları → Kamera/Mikrofon erişimi açık mı |

---
<sub>İlgili: [Exchange Online](Exchange-Online.md) · [Kullanıcı Profilleri](../05-Windows/Kullanici-Profilleri.md) · [DFS](../06-Windows-Server/03-Roller/DFS.md)</sub>
