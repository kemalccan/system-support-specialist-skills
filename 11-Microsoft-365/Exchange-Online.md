<sub>[🏠 Ana Sayfa](../README.md) › [Microsoft 365](README.md) › Exchange Online</sub>

# Exchange Online ve E-posta Yönetimi

## Alıcı (Recipient) Türleri
| Tür | Açıklama | Lisans |
|---|---|---|
| **User mailbox** | Kişisel posta kutusu | Gerekir |
| **Shared mailbox** | Ortak kutu (`info@`, `muhasebe@`); kullanıcılara Full Access / Send As izni verilir, doğrudan oturum açılmaz | **50 GB'a kadar lisanssız** (arşiv/litigation hold veya 50 GB üstü için lisans) |
| **Microsoft 365 Group** | Ortak posta + takvim + SharePoint + Teams | - |
| **Distribution list** | Dağıtım listesi (`tum-personel@`) | - |
| **Room / Equipment mailbox** | Toplantı odası, projeksiyon rezervasyonu | Lisanssız |
| **Mail contact / mail user** | Dış kişi (adres defterinde görünsün) | - |

## Sık Yapılan İşlemler (Exchange admin center veya PowerShell)
```powershell
Connect-ExchangeOnline -UserPrincipalName admin@kemalck.com

# Shared mailbox oluşturma ve izin
New-Mailbox -Shared -Name "Muhasebe" -PrimarySmtpAddress muhasebe@kemalck.com
Add-MailboxPermission -Identity muhasebe@kemalck.com -User ali.yilmaz@kemalck.com -AccessRights FullAccess -AutoMapping $true
Add-RecipientPermission -Identity muhasebe@kemalck.com -Trustee ali.yilmaz@kemalck.com -AccessRights SendAs -Confirm:$false

# Ayrılan çalışanın kutusunu shared'a çevirme (lisans sonra kaldırılır)
Set-Mailbox -Identity eski.calisan@kemalck.com -Type Shared

# Ek e-posta adresi (alias)
Set-Mailbox ali.yilmaz@kemalck.com -EmailAddresses @{Add="a.yilmaz@kemalck.com"}

# Otomatik yanıt (izin)
Set-MailboxAutoReplyConfiguration -Identity ali.yilmaz@kemalck.com -AutoReplyState Enabled -InternalMessage "Izindeyim." -ExternalMessage "Izindeyim."

# Yönlendirme (dışarıya yönlendirme varsayılan olarak engellidir - güvenlik)
Set-Mailbox ali.yilmaz@kemalck.com -ForwardingSmtpAddress ayse.demir@kemalck.com -DeliverToMailboxAndForward $true

# Takvim izni
Add-MailboxFolderPermission -Identity "ali.yilmaz@kemalck.com:\Calendar" -User ayse.demir@kemalck.com -AccessRights Editor
# (Türkçe dil ayarlı kutularda klasör adı "Takvim" olabilir: Get-MailboxFolderStatistics ile kontrol edin)

# Posta kutusu boyutu
Get-EXOMailboxStatistics ali.yilmaz@kemalck.com | Select DisplayName, TotalItemSize, ItemCount

# Şüpheli gelen kutusu kuralları (ele geçirilmiş hesap kontrolü)
Get-InboxRule -Mailbox ali.yilmaz@kemalck.com | Select Name, Enabled, ForwardTo, RedirectTo, DeleteMessage
```

## Mesaj İzleme (Message Trace)
"E-postam gelmedi / gitmedi" şikayetinin ilk adımı.
- Exchange admin center → **Mail flow → Message trace** → gönderen, alıcı, tarih aralığı.
- Durumlar: Delivered, Failed, Pending, **Quarantined**, Filtered as spam.
- Karantina: **Microsoft Defender portal → Email & collaboration → Review → Quarantine** (yönetici serbest bırakabilir; kullanıcılara karantina bildirimi politikası ayarlanabilir).
- PowerShell: `Get-MessageTraceV2 -SenderAddress dis@ornek.com -StartDate (Get-Date).AddDays(-2) -EndDate (Get-Date)` (eski `Get-MessageTrace` cmdlet'inin yerini alır).

## E-posta DNS Kayıtları ve Güvenliği (SPF, DKIM, DMARC)
Domain'iniz adına sahte e-posta gönderilmesini (spoofing) önler ve postalarınızın spam'e düşmemesini sağlar. Google, Yahoo ve Microsoft (Outlook.com) toplu gönderenler için SPF, DKIM ve DMARC'ı zorunlu hale getirmiştir.

| Kayıt | Tür | Örnek (Microsoft 365) | Açıklama |
|---|---|---|---|
| **MX** | MX | `kemalck-com.mail.protection.outlook.com` (öncelik 0) | Gelen postanın hangi sunucuya teslim edileceği |
| **Autodiscover** | CNAME | `autodiscover` → `autodiscover.outlook.com` | Outlook'un otomatik yapılandırması |
| **SPF** | TXT | `v=spf1 include:spf.protection.outlook.com -all` | Domain adına hangi sunucuların posta gönderebileceği |
| **DKIM** | CNAME (2 adet) | `selector1._domainkey` → M365'in verdiği değer | Postaların dijital imzası |
| **DMARC** | TXT | `_dmarc` → `v=DMARC1; p=none; rua=mailto:dmarc@kemalck.com` | SPF/DKIM başarısız olursa ne yapılacağı + raporlama |

**SPF kuralları**
- Domain başına **tek bir SPF kaydı** olmalı; ek gönderenler aynı kayda eklenir (örn. bülten servisi: `include:servis.com`).
- En fazla **10 DNS sorgusu** (include) sınırı vardır; aşılırsa SPF "permerror" verir.
- `-all` (hard fail) veya `~all` (soft fail).

**DKIM:** Microsoft Defender portal → **Email & collaboration → Policies → Threat policies → Email authentication settings → DKIM** → domain → CNAME kayıtlarını DNS'e ekledikten sonra **Enable**.

**DMARC aşamalı geçiş:** `p=none` (sadece rapor, birkaç hafta izleyin) → `p=quarantine` → `p=reject`. Raporları okumak için ücretsiz analiz araçları (dmarcian, Postmark, EasyDMARC) kullanılabilir.

Kontrol araçları: `nslookup -type=txt kemalck.com` · `nslookup -type=txt _dmarc.kemalck.com` · https://mxtoolbox.com · Microsoft Remote Connectivity Analyzer: https://testconnectivity.microsoft.com

## Yazıcı / Uygulama E-posta Gönderimi (SMTP Relay)
Tarayıcı/yazıcı (scan to email), ERP, izleme sistemleri gibi cihazların M365 üzerinden posta göndermesi için seçenekler:
| Yöntem | Sunucu / Port | Kimlik doğrulama | Not |
|---|---|---|---|
| **SMTP AUTH (Client Submission)** | `smtp.office365.com:587` (STARTTLS) | Kullanıcı adı/parola (Basic) veya OAuth | Lisanslı bir posta kutusu gerekir; posta kutusunda SMTP AUTH açık olmalı. **Basic auth kaldırılacak**: Microsoft kademeli kapatma planını ertelemiştir ve kesin kaldırma tarihini 2027'nin ikinci yarısında duyuracağını açıklamıştır; uygulamaları **OAuth**'a geçirmeyi planlayın |
| **SMTP Relay (Connector)** | `kemalck-com.mail.protection.outlook.com:25` | Ofisin **statik public IP'si** (Exchange'te inbound connector) | Kimlik bilgisi gerekmez; iç ve dış alıcılara gönderebilir. SPF kaydına ofis IP'sini ekleyin |
| **Direct Send** | MX adresi, port 25 | Yok | Sadece **kendi domain'inizdeki** alıcılara. Kötüye kullanıldığı için Microsoft, Direct Send'i engelleme seçeneği (Reject Direct Send) sunmuştur |
| Alternatifler | High Volume Email (iç alıcılar), Azure Communication Services Email, üçüncü taraf SMTP servisi | | |
Kaynak: https://techcommunity.microsoft.com/blog/Exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835

## Outlook Sorun Giderme
| Sorun | Çözüm |
|---|---|
| Sürekli parola soruyor | Kimlik Bilgileri Yöneticisi'nden (`control keymgr.dll`) Office kayıtlarını silin; `dsregcmd /status`; Office'i güncelleyin |
| Profil bozuk / açılmıyor | Denetim Masası → Mail (`outlook.exe /profiles` veya `control mlcfg32.cpl`) → yeni profil oluşturun |
| OST çok büyük / yavaş | Önbellek moduyla sadece son 6-12 ayı senkronize edin; OST'yi silip yeniden oluşturun (`%localappdata%\Microsoft\Outlook`) |
| Güvenli modda açma | `outlook.exe /safe` (eklenti sorunları) |
| Paylaşılan kutu görünmüyor | AutoMapping zaman alabilir; Outlook'u yeniden başlatın veya hesap ayarlarından elle ekleyin |
| Office onarım | Ayarlar → Uygulamalar → Microsoft 365 → Değiştir → Hızlı / Çevrimiçi onarım |
| Microsoft destek aracı | **Microsoft Support and Recovery Assistant (SaRA)** / **Get Help** uygulaması |

## Saklama ve Arşiv
- **Online Archive:** Kullanıcıya ek arşiv kutusu (lisansa göre).
- **Retention policies (Purview):** Belirli süre saklama/silme.
- **Litigation hold:** Yasal süreçte hiçbir şeyin silinmemesi.
- Silinen öğeler: Kullanıcı "Silinmiş Öğeleri Kurtar" ile varsayılan **14 gün** (30 güne çıkarılabilir) geri getirebilir.
> Microsoft 365 verileri için ayrı bir **yedekleme çözümü** (Veeam Backup for Microsoft 365, Microsoft 365 Backup vb.) önerilir; saklama politikaları yedek değildir → [Yedekleme](../08-Yedekleme-Veeam/README.md)

---
<sub>İlgili: [Entra ID](Entra-ID-ve-Hibrit-Kimlik.md) · [DNS](../06-Windows-Server/03-Roller/DNS.md) · [Portlar ve Protokoller › E-posta](../01-Network-Temelleri/09-Portlar-ve-Protokoller.md#e-posta)</sub>
