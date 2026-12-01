<sub>[🏠 Ana Sayfa](../README.md) › [Microsoft 365](README.md) › Entra ID ve Hibrit Kimlik</sub>

# Microsoft Entra ID (eski adı Azure AD) ve Hibrit Kimlik

## Entra ID vs Active Directory
| | Active Directory (AD DS) | Microsoft Entra ID |
|---|---|---|
| Konum | Şirket içi DC'ler | Bulut (Microsoft yönetir) |
| Protokoller | Kerberos, NTLM, LDAP | SAML, OAuth 2.0, OpenID Connect |
| Yapı | Forest/domain, OU, GPO | Tenant, gruplar, administrative unit; OU ve GPO **yok** (yerine Intune politikaları) |
| Cihaz yönetimi | GPO | Intune |
| Kullanım | Şirket içi sunucular, dosya paylaşımı, eski uygulamalar | M365, SaaS uygulamaları, Conditional Access, SSO |
> Entra ID, AD'nin buluta taşınmış hali **değildir**; farklı amaçlı bir kimlik hizmetidir. Çoğu kurum ikisini **hibrit** olarak birlikte kullanır.

## Kullanıcı, Grup ve Lisans İşlemleri
### Kullanıcı Oluşturma (M365 admin center)
**Users → Active users → Add a user** → ad, kullanıcı adı (`ali.yilmaz@kemalck.com`), parola (ilk girişte değiştir), **lisans atama**, roller (varsayılan: kullanıcı).
> Hibrit ortamda (Entra Connect ile senkronize) kullanıcılar **şirket içi AD'de** oluşturulur ve buluta senkronize olur; bulutta düzenlenemez.

### Grup Türleri
| Tür | Kullanım |
|---|---|
| **Microsoft 365 Group** | Ortak posta kutusu + takvim + SharePoint sitesi + (opsiyonel) Teams; işbirliği |
| **Security group** | Uygulama erişimi, lisans atama, Intune ve Conditional Access hedefleme |
| **Mail-enabled security group** | Hem yetki hem e-posta |
| **Distribution list** | Sadece e-posta dağıtımı |
| **Dynamic group** (Entra ID P1) | Üyelik kurala göre otomatik (örn. `department -eq "Muhasebe"`) |

### Lisans Yönetimi
- Grup tabanlı lisanslama (Entra ID P1): Lisansı gruba atayın, gruba eklenen kullanıcıya otomatik lisans verilir.
- Ayrılan çalışan: Hesabı **engelle** (block sign-in) → oturumları sonlandır → parola sıfırla → posta kutusunu **shared mailbox**'a çevir (lisanssız, 50 GB'a kadar) → OneDrive verilerini yöneticisine devret → lisansı kaldır → sonra silin (silinen kullanıcı 30 gün geri alınabilir).

### Graph PowerShell Örnekleri
```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All","Group.ReadWrite.All","Organization.Read.All"
Get-MgUser -All -Property DisplayName,UserPrincipalName,AccountEnabled | Select DisplayName,UserPrincipalName,AccountEnabled
Get-MgSubscribedSku | Select SkuPartNumber, ConsumedUnits, @{n='Toplam';e={$_.PrepaidUnits.Enabled}}   # lisans kullanımı
Update-MgUser -UserId ali.yilmaz@kemalck.com -AccountEnabled:$false                                 # oturum açmayı engelle
Revoke-MgUserSignInSession -UserId ali.yilmaz@kemalck.com                                           # tüm oturumları sonlandır
```

## Hibrit Kimlik: AD ile Entra ID Senkronizasyonu
| Araç | Açıklama |
|---|---|
| **Microsoft Entra Connect Sync** (eski Azure AD Connect) | Şirket içi bir sunucuya kurulan senkronizasyon motoru; gelişmiş senaryolar (çoklu forest, özel kurallar, pass-through auth, cihaz yazma vb.) |
| **Microsoft Entra Cloud Sync** | Hafif ajan, yapılandırma buluttan yönetilir; birden fazla ajan ile yedeklilik. Microsoft'un **stratejik yönü** |
> **Güncel durum:** Microsoft Nisan 2026'da Entra Connect Sync'ten **Cloud Sync'e kademeli geçiş** planını duyurdu ve Temmuz 2026'dan itibaren müşterileri geçiş takvimleri hakkında bilgilendirmeye başladı. Ayrıca Entra Connect Sync kurulumlarının arka uç güvenlik değişikliği nedeniyle **2.5.79.0 veya üstü** sürümde olması gerekiyordu (son tarih 30 Eylül 2026; eski sürümlerde senkronizasyon durur). Yeni kurulumlarda Cloud Sync'in ihtiyaçlarınızı karşılayıp karşılamadığını Microsoft'un karşılaştırma tablosundan kontrol edin: https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/connect-to-cloud-sync-decision-guide

### Kimlik Doğrulama Yöntemleri
| Yöntem | Açıklama | Öneri |
|---|---|---|
| **Password Hash Sync (PHS)** | Parola hash'inin hash'i buluta senkronize edilir; kullanıcı bulutta doğrulanır | **Önerilen** (en basit, şirket içi arızadan etkilenmez, sızdırılmış parola tespiti) |
| **Pass-through Authentication (PTA)** | Doğrulama şirket içi ajanlar üzerinden DC'ye sorulur | Parolanın bulutta olmaması zorunluysa |
| **Federation (AD FS)** | Kimlik doğrulama şirket içi AD FS sunucularında | Eski/karmaşık; Microsoft PHS/PTA'ya geçişi öneriyor |
- **Seamless SSO:** Domain'e katılmış cihazlarda kullanıcının tekrar parola girmeden M365'e girmesi.

### Hazırlık Kontrol Listesi
- [ ] UPN suffix: Kullanıcıların UPN'i (`ali.yilmaz@ad.kemalck.local`) ile e-posta adresi (`ali.yilmaz@kemalck.com`) **eşleşmeli** → AD Domains and Trusts'ta `kemalck.com` UPN suffix ekleyip kullanıcılarda değiştirin.
- [ ] Yinelenen `proxyAddresses` / `UserPrincipalName` yok (Microsoft'un **IdFix** aracı).
- [ ] Senkronize edilecek OU'ları seçin (servis hesapları, devre dışı kullanıcılar dışarıda kalsın).
- [ ] Domain M365'te doğrulanmış (TXT kaydı).

Komutlar (Entra Connect sunucusunda):
```powershell
Start-ADSyncSyncCycle -PolicyType Delta      # değişiklikleri hemen senkronize et
Start-ADSyncSyncCycle -PolicyType Initial    # tam senkronizasyon
Get-ADSyncScheduler                          # senkronizasyon zamanlayıcı (varsayılan 30 dk)
```

## Cihaz Kimliği (Join Türleri)
| Tür | Açıklama | Ne zaman |
|---|---|---|
| **Microsoft Entra registered** | Kişisel cihaz (BYOD) iş hesabı ekler | Kişisel telefon/PC |
| **Microsoft Entra joined** | Cihaz doğrudan Entra ID'ye katılır (şirket içi AD yok) | Bulut odaklı yeni cihazlar, Autopilot |
| **Microsoft Entra hybrid joined** | Cihaz hem şirket içi AD'de hem Entra ID'de | Mevcut domain cihazları, GPO'ya hâlâ ihtiyaç var |
- Durum kontrolü: `dsregcmd /status` → `AzureAdJoined`, `DomainJoined`, `AzureAdPrt` (Primary Refresh Token, SSO için) değerleri.

## Self-Service Password Reset (SSPR)
Kullanıcıların parolasını kendisinin sıfırlaması (help desk çağrılarının önemli bir kısmını azaltır).
- Entra admin center → **Protection → Password reset** → hedef grup, yöntemler (Authenticator, telefon, e-posta), kayıt zorunluluğu.
- Hibrit ortamda **Password writeback** (Entra Connect/Cloud Sync) açılmalı ki bulutta değiştirilen parola şirket içi AD'ye yazılsın (Entra ID P1).
- Kullanıcı adresi: https://aka.ms/sspr

## Yönetici Rolleri (Least Privilege)
Herkese **Global Administrator** vermeyin. Görev bazlı roller: **User Administrator**, **Helpdesk Administrator** (parola sıfırlama), **Exchange Administrator**, **Intune Administrator**, **License Administrator**, **Global Reader** (sadece okuma). Entra ID P2 ile **PIM** (Privileged Identity Management): yetkiyi sadece ihtiyaç anında, süreli verme.

---
<sub>İlgili: [MFA ve Conditional Access](MFA-ve-Conditional-Access.md) · [Active Directory](../06-Windows-Server/02-Active-Directory/AD-PowerShell.md) · [Intune](Intune-ve-Autopilot.md)</sub>
