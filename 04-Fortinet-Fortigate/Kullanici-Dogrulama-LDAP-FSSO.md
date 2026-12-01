<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › Kullanıcı Doğrulama (LDAP / FSSO)</sub>

# Fortigate Kullanıcı Doğrulama: LDAP, Active Directory ve FSSO

Amaç: Policy'leri IP adresine göre değil, **kullanıcıya / AD grubuna** göre yazmak (örn. "Muhasebe grubu bankacılık sitelerine erişebilir", "IT grubu RDP yapabilir"), VPN girişlerini AD hesaplarıyla yapmak ve loglarda IP yerine **kullanıcı adı** görmek.

## 1. LDAP Sunucusu Ekleme (Active Directory)
**User & Authentication → LDAP Servers → Create New**
| Alan | Örnek | Açıklama |
|---|---|---|
| Name | `AD-DC01` | |
| Server IP/Name | `192.168.10.10` | DC'nin IP'si (ikinci DC için "Secondary Server") |
| Server Port | 389 (LDAP) / **636 (LDAPS)** | LDAPS önerilir (DC'de sertifika gerekir → [AD CS](../06-Windows-Server/03-Roller/AD-CS-Sertifika.md)) |
| Common Name Identifier | `sAMAccountName` | Kullanıcının `ali.yilmaz` şeklinde giriş yapması için (varsayılan `cn` değil) |
| Distinguished Name | `DC=ad,DC=kemalck,DC=com` | Arama başlangıç noktası (Browse ile seçilebilir) |
| Bind Type | **Regular** | |
| Username | `svc_fortigate@ad.kemalck.com` | AD'de sadece okuma yetkili **servis hesabı** (domain admin kullanmayın!) |
| Password | | Servis hesabının parolası (süresi dolmayacak şekilde ve güçlü) |
| Secure Connection | LDAPS / STARTTLS | |
- **Test Connectivity** ve **Test User Credentials** ile doğrulayın.
- CLI'da test: `diagnose test authserver ldap AD-DC01 ali.yilmaz Parola123`

## 2. Kullanıcı Grubu Oluşturma
**User & Authentication → User Groups → Create New**
- Type: **Firewall**
- Remote Groups → **Add** → LDAP sunucusunu seçin → AD grubunu bulun (örn. `GG_Muhasebe`) → Add Selected.
- Bu Fortigate grubu artık policy'lerde ve VPN'de kullanılabilir.

## 3. Kullanıcı Bazlı Policy
Firewall Policy'de **Source** alanına adres ile birlikte **User/Group** eklenir. Kullanıcının kim olduğunun bilinmesi gerekir; bunun iki yolu vardır:
| Yöntem | Kullanıcı deneyimi | Açıklama |
|---|---|---|
| **Explicit / Captive portal** | Kullanıcı tarayıcıda giriş ekranı görür | Misafir ağları, domain dışı cihazlar |
| **FSSO (Fortinet Single Sign-On)** | **Şeffaf** — kullanıcı Windows'a giriş yaptığı an Fortigate kimin hangi IP'de olduğunu bilir | Kurumsal domain ortamı için önerilen |

## 4. FSSO (Fortinet Single Sign-On)
FSSO, DC'lerdeki oturum açma olaylarını (Security log) izleyerek **kullanıcı ↔ IP** eşleşmesini Fortigate'e bildirir.

### Seçenek A: Collector Agent (önerilen, büyük ortamlar)
1. Fortinet Support sitesinden **FSSO Collector Agent**'ı indirip bir üye sunucuya veya DC'ye kurun (Fortigate'in firmware sürümüyle uyumlu sürüm).
2. Kurulumda **Polling mode** (DC'leri uzaktan WMI/Event Log ile sorgular, DC'ye ajan gerekmez) veya **DC Agent mode** (her DC'ye küçük ajan kurulur) seçilir.
3. Collector Agent ayarlarında izlenecek DC'leri ve grupları seçin; Fortigate ile iletişim için parola belirleyin.
4. Fortigate: **Security Fabric → External Connectors → Create New → FSSO Agent on Windows AD** → Collector Agent IP, port (**TCP 8000**), parola → Apply & Refresh → grupları seçin.

### Seçenek B: Agentless Polling (küçük ortamlar)
**Security Fabric → External Connectors → Create New → Poll Active Directory Server** → DC IP, servis hesabı, LDAP sunucusu. Fortigate DC'nin olay günlüğünü doğrudan okur. Ek yazılım gerektirmez ama ölçeklenebilirliği sınırlıdır.

### AD Tarafında Gereksinimler
- DC'lerde başarılı oturum açma olaylarının denetimi açık olmalı: **Audit Logon** ve **Audit Kerberos Authentication Service** (Advanced Audit Policy). Fortigate/Collector bu olayları (örn. 4624, 4768, 4769) okur.
- Servis hesabının DC olay günlüklerini okuma yetkisi olmalı (**Event Log Readers** grubu).
- İstemcilerin DNS kayıtları doğru olmalı (IP ↔ isim eşleşmesi için).

### Doğrulama
- Fortigate: **Dashboard → Users & Devices** veya `diagnose debug authd fsso list` → aktif kullanıcı-IP listesi.
- Loglarda (Forward Traffic) "User" sütununda kullanıcı adları görünmelidir.
- Sorunlar: Saat farkı, Collector Agent servisinin durumu, TCP 8000 firewall'u, terminal sunucularında (RDS) birden fazla kullanıcının aynı IP'yi paylaşması (→ **TS Agent** gerekir).

## 5. VPN'de AD Kullanıcıları
IPsec remote access (XAuth) veya Agentless VPN'de kullanıcı grubu olarak yukarıdaki AD grubunu seçin → [VPN](VPN.md). MFA için FortiToken veya RADIUS üzerinden (NPS + Entra MFA eklentisi) ikinci faktör eklenebilir.

## 6. RADIUS ile Doğrulama (Alternatif)
**User & Authentication → RADIUS Servers**: Windows **NPS** veya FortiAuthenticator. MFA ve grup bazlı yetkilendirme için kullanışlıdır → [NPS / RADIUS](../06-Windows-Server/03-Roller/NPS-RADIUS.md)

---
<sub>İlgili: [Güvenlik Profilleri](Guvenlik-Profilleri.md) · [VPN](VPN.md) · [Active Directory](../06-Windows-Server/02-Active-Directory/AD-PowerShell.md)</sub>
