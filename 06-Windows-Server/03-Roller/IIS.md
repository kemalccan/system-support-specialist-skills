<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › IIS</sub>

# IIS (Internet Information Services) - Web Sunucusu

## Kurulum
- **Server Manager → Add Roles and Features → Web Server (IIS)** (gerekirse ASP.NET, FTP Server rol hizmetlerini seçin).
- PowerShell: `Install-WindowsFeature Web-Server -IncludeManagementTools`
- Yönetim: **IIS Manager** (`inetmgr`). Varsayılan site klasörü: `C:\inetpub\wwwroot`.
- Test: sunucuda tarayıcıdan `http://localhost` → IIS karşılama sayfası.

> ⚠️ IIS'i **Domain Controller** veya **WSUS** sunucusuna kurmayın. WSUS kendi IIS sitesini (port 8530/8531) kullanır; aynı sunucuda başka web siteleri çakışma ve performans sorunu yaratır. Ayrı bir üye sunucu kullanın.

## Yeni Site Yayınlama
1. `D:\Sites\intranet` klasörünü oluşturup `index.html` koyun.
2. IIS Manager → **Sites → Add Website**
   - Site name: `intranet`
   - Physical path: `D:\Sites\intranet`
   - Binding: http, IP: All Unassigned, Port 80, **Host name: `intranet.ad.kemalck.com`**
3. **DNS kaydı:** Host name'in istemcilerde çözülmesi için DNS'te kayıt gerekir → DNS Manager → `ad.kemalck.com` zone → **New Host (A)**: `intranet` → IIS sunucusunun IP'si (örn. `192.168.16.12`). → [DNS](DNS.md)
4. İstemciden `http://intranet.ad.kemalck.com` ile test edin.

> **Orijinal notumdaki sorun:** DNS'te domain kökü (`kemalck.com`, "same as parent folder" kaydı) IIS sunucusunun IP'sine (192.168.16.12) yönlendirildiği halde site açılmıyordu. Muhtemel sebep: AD-integrated zone'da kök kayıt (`(same as parent)` A kaydı) **DC'lerin IP'lerini** gösterir ve DC'ler bu kaydı sürekli yeniden yazar; kök domaini bir web sunucusuna yönlendirmek AD'yi bozar. Çözüm: **ayrı bir host adı** (`www`, `intranet`) için A/CNAME kaydı oluşturmak ve IIS binding'ine bu host adını yazmak. "ns1" gibi ayrı bir DNS sunucusu kurmaya gerek yoktur.

## HTTPS (SSL Sertifikası)
1. IIS Manager → sunucu → **Server Certificates** → iç ortamda AD CS (kurumsal CA) üzerinden **Create Domain Certificate** veya dış siteler için genel bir CA'dan sertifika.
2. Site → **Bindings → Add** → https, port 443, host name, sertifikayı seçin.
3. HTTP'den HTTPS'e yönlendirme için **URL Rewrite** modülü.

## Sık Kullanılan Ayarlar
- **Application Pools:** Her site kendi uygulama havuzunda çalışmalı (izolasyon). Site çöktüğünde ilk bakılacak yer.
- **Default Document:** `index.html`, `default.aspx` sırası.
- **Authentication:** Anonymous / Windows Authentication (intranet'te domain kullanıcılarıyla otomatik giriş).
- **Logs:** `C:\inetpub\logs\LogFiles` — HTTP hata kodları (403 yetki, 404 bulunamadı, 500 sunucu hatası, 503 app pool durmuş).
- `iisreset` --- IIS servislerini yeniden başlatır.

## Kaynak
- Video: https://www.youtube.com/watch?v=aT5Sh6YPpzk
- Microsoft - IIS: https://learn.microsoft.com/iis/

---
<sub>İlgili: [DNS](DNS.md) · [WSUS](WSUS.md) · [Fortigate VIP (siteyi dışarı açmak)](../../04-Fortinet-Fortigate/Firewall-Policy-NAT-VIP.md#virtual-ip-vip---port-forwarding--dnat)</sub>
