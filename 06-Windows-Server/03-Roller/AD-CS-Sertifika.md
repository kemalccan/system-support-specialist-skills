<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › AD CS (Sertifika Hizmetleri)</sub>

# AD CS (Active Directory Certificate Services) - Kurumsal Sertifika Otoritesi

AD CS, kurum içi bir **CA (Certificate Authority)** kurmanızı sağlar. Domain'deki bilgisayarlar bu CA'ya otomatik güvenir ve sertifikalar GPO ile otomatik dağıtılabilir. Kavramlar: [Kriptografi Temelleri](../../01-Network-Temelleri/12-Ag-Guvenligi-Temelleri.md#kriptografi-temelleri)

## Nerelerde Kullanılır?
| Kullanım | Açıklama |
|---|---|
| **LDAPS** | DC'lerde LDAP over SSL (636); Fortigate, Linux ve uygulamaların AD'yi şifreli sorgulaması |
| **802.1X Wi-Fi / kablolu** | NPS sunucu sertifikası (PEAP) veya istemci sertifikaları (EAP-TLS) → [NPS](NPS-RADIUS.md) |
| **Fortigate SSL Deep Inspection** | Fortigate için alt CA sertifikası (istemciler zaten güvenir) → [Güvenlik Profilleri](../../04-Fortinet-Fortigate/Guvenlik-Profilleri.md) |
| **İç web siteleri** | Intranet, IIS, yönetim arayüzleri (HTTPS, tarayıcı uyarısı olmadan) → [IIS](IIS.md) |
| **RDP / RD Gateway, SSTP/IKEv2 VPN** | Sunucu kimlik doğrulaması |
| **Akıllı kart / Windows Hello for Business, e-posta imzalama (S/MIME), kod imzalama** | |
> İnternete açık siteler için kurum içi CA **değil**, genel geçer bir CA (Let's Encrypt, DigiCert, Sectigo vb.) kullanılır; çünkü dış kullanıcılar kurum CA'nıza güvenmez.

## CA Türleri ve Hiyerarşi
| Tür | Açıklama |
|---|---|
| **Enterprise CA** | AD'ye entegre, sertifika şablonları ve auto-enrollment destekler. Domain üyesi olmalı |
| **Standalone CA** | AD'ye bağımlı değil; genelde çevrimdışı Root CA olarak kullanılır |
| **Root CA** | Güven zincirinin en üstü |
| **Subordinate (Issuing) CA** | Root tarafından imzalanır, kullanıcı/bilgisayarlara sertifika verir |

Önerilen yapı (orta/büyük ortam): **Çevrimdışı Standalone Root CA** (sadece alt CA'yı imzalarken açılır) + **Enterprise Subordinate (Issuing) CA**. Küçük ortamlar ve lab için tek **Enterprise Root CA** yeterli olabilir.
> ⚠️ CA'yı **Domain Controller üzerine kurmayın** (taşıma ve kurtarma zorlaşır; Microsoft önermez). CA sunucusunun adı kurulumdan sonra **değiştirilemez**.

## Kurulum (Enterprise Root CA - Lab/Küçük Ortam)
1. Üye sunucuda **Add Roles and Features → Active Directory Certificate Services** → Role services: **Certification Authority** (+ isteğe bağlı **Certification Authority Web Enrollment**).
2. Bayraktan **Configure Active Directory Certificate Services**:
   - Kimlik bilgisi: Enterprise Admins üyesi
   - Setup type: **Enterprise CA** → CA type: **Root CA** → Create a new private key
   - Kriptografi: RSA **2048** (veya 4096), hash **SHA256**
   - CA adı: örn. `KEMALCK-Root-CA`
   - Geçerlilik: Root için 10+ yıl (varsayılan 5)
3. Yönetim: **Certification Authority** konsolu (`certsrv.msc`) ve **Certificate Templates** (`certtmpl.msc`).
4. Root CA sertifikası Enterprise CA kurulduğunda AD üzerinden **domain bilgisayarlarına otomatik** dağıtılır (Trusted Root). Domain dışı cihazlara (Linux, telefon, Fortigate) elle eklenir.

## Sertifika Şablonları ve Auto-Enrollment
1. `certtmpl.msc` → hazır bir şablonu (örn. **Computer**, **Workstation Authentication**, **Web Server**, **Kerberos Authentication**) **Duplicate Template** ile kopyalayın.
2. Ayarlar: ad (örn. `KEMALCK-Workstation`), geçerlilik süresi, **Security** sekmesi → ilgili grup (Domain Computers) için **Read, Enroll, Autoenroll** izinleri.
3. `certsrv.msc` → **Certificate Templates** → sağ tık → New → **Certificate Template to Issue** → şablonu seçin.
4. GPO: `Computer Configuration → Policies → Windows Settings → Security Settings → Public Key Policies → Certificate Services Client - Auto-Enrollment` → **Enabled** + "Renew expired certificates..." ve "Update certificates that use certificate templates" ✅ (kullanıcı sertifikaları için aynısı User Configuration altında).
5. İstemcide `gpupdate /force` → `certlm.msc` (bilgisayar sertifikaları) / `certmgr.msc` (kullanıcı) ile kontrol.

### LDAPS'i Etkinleştirme
DC'lere Enterprise CA kurulduğunda **Domain Controller Authentication / Kerberos Authentication** şablonuyla otomatik sertifika gelir (auto-enrollment). DC'de sertifika olduğunda LDAPS (636) kendiliğinden çalışmaya başlar.
Test: `ldp.exe` → Connect → DC FQDN, port 636, SSL ✅.

### Web Sunucusu Sertifikası (Elle)
IIS → Server Certificates → **Create Domain Certificate** (Enterprise CA'dan doğrudan) veya `certlm.msc` → Personal → All Tasks → Request New Certificate → Web Server şablonu → **Subject Alternative Name (SAN)** alanına DNS adlarını ekleyin (modern tarayıcılar sadece CN'ye bakmaz, SAN zorunludur).

## CRL ve Bakım
- **CRL (Certificate Revocation List) / AIA** dağıtım noktaları (CDP) istemcilerin erişebileceği bir yerde olmalı (LDAP ve/veya HTTP). Root CA çevrimdışıysa CRL'si süresi dolmadan yenilenip yayınlanmalı; aksi halde tüm sertifika doğrulamaları başarısız olabilir.
- CA yedeği: `certutil -backup C:\CABackup` (anahtarlar dahil) + `certsrv.msc` → All Tasks → Back up CA. Ayrıca Windows Server Backup **System State**.
- Süresi dolan sertifikaları izleyin (Event ID'ler, PKI Health Tool: `pkiview.msc`).

## Komutlar
- `certutil -config - -ping` --- CA erişilebilir mi
- `certutil -verify -urlfetch sertifika.cer` --- zincir ve CRL kontrolü
- `certutil -pulse` --- auto-enrollment'ı tetikle
- `certutil -dsPublish -f rootca.cer RootCA` --- root sertifikasını AD'ye yayınlama
- `pkiview.msc` --- Enterprise PKI sağlık görünümü

## Kaynak
- Microsoft - AD CS overview: https://learn.microsoft.com/windows-server/identity/ad-cs/active-directory-certificate-services-overview

---
<sub>İlgili: [NPS / RADIUS](NPS-RADIUS.md) · [IIS](IIS.md) · [Fortigate Güvenlik Profilleri](../../04-Fortinet-Fortigate/Guvenlik-Profilleri.md) · [Ağ Güvenliği](../../01-Network-Temelleri/12-Ag-Guvenligi-Temelleri.md)</sub>
