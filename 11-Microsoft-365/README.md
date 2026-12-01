<sub>[🏠 Ana Sayfa](../README.md) › Microsoft 365</sub>

# ☁️ Microsoft 365, Entra ID ve Intune

Günümüzde sistem destek işinin büyük bölümü bulut kimlik, e-posta ve cihaz yönetimi etrafında döner. Bu bölüm Microsoft 365 yönetiminin temellerini ve help desk'te en sık karşılaşılan işlemleri kapsar.

| Sayfa | Konu |
|---|---|
| [Entra ID ve Hibrit Kimlik](Entra-ID-ve-Hibrit-Kimlik.md) | Kullanıcı/grup/lisans, Entra Connect / Cloud Sync, hibrit kimlik, cihaz join türleri, SSPR |
| [MFA ve Conditional Access](MFA-ve-Conditional-Access.md) | Security defaults, MFA yöntemleri, Conditional Access politikaları, break-glass hesap |
| [Exchange Online](Exchange-Online.md) | Posta kutuları, shared mailbox, dağıtım grupları, DNS kayıtları (MX, SPF, DKIM, DMARC), SMTP relay, mesaj izleme |
| [Intune ve Autopilot](Intune-ve-Autopilot.md) | Cihaz kaydı, uyumluluk, yapılandırma profilleri, uygulama dağıtımı, Windows Update ring'leri, Autopilot |
| [Teams, OneDrive ve SharePoint](Teams-OneDrive-SharePoint.md) | Dosya depolama mantığı, paylaşım, OneDrive KFM, Teams yönetimi ve sorun giderme |

## Yönetim Portalları
| Portal | Adres | Ne için |
|---|---|---|
| Microsoft 365 admin center | https://admin.microsoft.com | Kullanıcı, lisans, faturalama, servis durumu |
| Microsoft Entra admin center | https://entra.microsoft.com | Kimlik, gruplar, Conditional Access, cihazlar |
| Exchange admin center | https://admin.exchange.microsoft.com | Posta kutuları, kurallar, mesaj izleme |
| Intune admin center | https://intune.microsoft.com | Cihaz ve uygulama yönetimi |
| Microsoft Defender portal | https://security.microsoft.com | Güvenlik, e-posta tehditleri, karantina |
| Microsoft Purview | https://purview.microsoft.com | Uyumluluk, DLP, eDiscovery, saklama |
| Teams admin center | https://admin.teams.microsoft.com | Teams politikaları, toplantılar, telefon |
| SharePoint admin center | https://admin.microsoft.com/sharepoint | Siteler, paylaşım ayarları |
> Microsoft, Azure portalı, Entra ve Intune admin center gibi yönetim portallarına girişte **MFA'yı zorunlu** hale getirmiştir; yönetici hesaplarında MFA yoksa portala erişilemez.

## Lisanslar (Genel Bakış)
| Plan | Öne çıkanlar |
|---|---|
| **Business Basic** | Exchange Online, Teams, OneDrive, SharePoint, web/mobil Office (masaüstü Office yok) |
| **Business Standard** | + Masaüstü Office uygulamaları |
| **Business Premium** | + **Intune**, **Entra ID P1** (Conditional Access), Defender for Business, Purview temel özellikler — KOBİ'ler için güvenlik açısından önerilen |
| **E3 / E5** (Office 365 veya Microsoft 365) | Kurumsal; kullanıcı sınırı yok, gelişmiş uyumluluk ve (E5) gelişmiş güvenlik |
| **F1 / F3** | Saha/ön cephe çalışanları |
> Business planları en fazla **300 kullanıcı** ile sınırlıdır. Lisans içerikleri ve isimleri sık değişir; güncel karşılaştırma için Microsoft'un sitesini kontrol edin.

## PowerShell Modülleri
| Modül | Kurulum | Bağlanma |
|---|---|---|
| Microsoft Graph | `Install-Module Microsoft.Graph -Scope CurrentUser` | `Connect-MgGraph -Scopes "User.ReadWrite.All","Group.ReadWrite.All"` |
| Exchange Online | `Install-Module ExchangeOnlineManagement` | `Connect-ExchangeOnline -UserPrincipalName admin@kemalck.com` |
| Microsoft Teams | `Install-Module MicrosoftTeams` | `Connect-MicrosoftTeams` |
> Eski **MSOnline** ve **AzureAD** PowerShell modülleri kullanımdan kaldırılmıştır; yerine **Microsoft Graph PowerShell** kullanılır.

## Servis Durumu ve Destek
- **Service health:** M365 admin center → Health → Service health (kesinti var mı? önce buraya bakın)
- **Message center:** Yaklaşan değişiklikler ve emekliye ayrılan özellikler
- Destek talebi: M365 admin center → **Support → New service request**

---
<p align="center">
<a href="../10-Git-GitHub/README.md"><img src="https://img.shields.io/badge/%C3%96nceki-Git_%26_GitHub-24292f?style=flat-square" alt="Önceki Git & GitHub"></a>
<a href="../README.md"><img src="https://img.shields.io/badge/Ana-Sayfa-24292f?style=flat-square" alt="Ana Sayfa"></a>
<a href="../Ekler/README.md"><img src="https://img.shields.io/badge/Sonraki-Ekler-57606a?style=flat-square" alt="Sonraki Ekler"></a>
</p>
