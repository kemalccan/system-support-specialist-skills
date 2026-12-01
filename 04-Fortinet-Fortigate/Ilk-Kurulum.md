<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › İlk Kurulum</sub>

# Fortigate İlk Kurulum ve Sonrası Yapılacaklar

## Cihaza İlk Erişim
- Varsayılan yönetim IP'si çoğu modelde `192.168.1.99` (MGMT veya internal/LAN portu), HTTPS ile: `https://192.168.1.99`
- Kullanıcı: `admin`, parola: **boş**. İlk girişte (ve fabrika sıfırlaması / yeni imaj sonrası) parola değiştirmeniz **zorunlu** tutulur. FortiOS 7.6.5 ve sonrasında parola politikası varsayılan olarak zorunludur.
- Console kablosu ile de bağlanılabilir (9600 baud, 8N1).
- Bilgisayarınıza `192.168.1.0/24` aralığından statik IP verin (örn. 192.168.1.10).

## İlk Kurulum Sonrası Yapılacaklar Listesi
1. **Network → Interfaces** --- Portların IP yapılandırmalarını yaptık. LAN ve WAN interface'lerini belirleyip (Role) IP'lerini veriyoruz.
2. **Network → Static Routes** --- Firewall/UTM cihazımızı internete çıkarmak için default route yazıyoruz. Bu sadece Fortigate'in kendisini internete çıkarır; client'lar için ayrıca **policy** yazmamız lazım. (WAN IP'si DHCP/PPPoE ile alınıyorsa default route otomatik gelebilir.)
3. **Network → DNS** --- Fortigate'in kullanacağı DNS sunucuları (FortiGuard DNS veya kendi DC'niz).
4. **Policy & Objects → Firewall Policy** --- LAN → WAN policy yazarak client'ları internete çıkarmak (NAT açık).
5. **System → Administrators** --- `admin` hesabının parolasını değiştirdik, **2 faktörlü (2FA)** girişi etkinleştirdik. Mümkünse kişiye özel admin hesapları açıp `admin`'i pasif yapın.
6. **System → Administrators → Trusted Hosts** --- Yönetim arayüzüne sadece belirli IP'lerden girilebilmesi.
7. **System → Settings → Host name** --- cihaz ismini değiştirelim.
8. **System → Settings → System Time** --- NTP kullanımı, saat dilimi (Istanbul) ve saatin güncelliği. Loglar ve VPN sertifikaları için doğru saat **kritik**tir.
9. **System → Settings → Administration Settings** --- HTTP/HTTPS ve SSH yönetim portlarını değiştirmek (örn. HTTPS 443 → 8443). Not: Port değiştirmek tek başına güvenlik önlemi değildir, ek bir zorlaştırmadır.
10. **WAN interface'i için yönetim erişimini kapatma** --- WAN'da `PING, HTTP, HTTPS, SSH, FMG-Access` kapatılmalı; dışarıdan biri firewall cihazının yönetim arayüzüne erişemesin. Uzaktan yönetim gerekiyorsa VPN üzerinden yapılmalı.
11. **Network → Interfaces → LAN → DHCP Server** --- client tarafı DHCP ayarlarını yaptık (ortamda Windows DHCP varsa kapalı kalmalı).
12. **System → Firmware** --- Fortinet'in önerdiği kararlı sürüme yükseltme (Upgrade Path aracıyla). Otomatik firmware yükseltme ayarını kontrol edin (FortiOS 7.4.5 / 7.6.1'den itibaren bazı modellerde varsayılan açık gelir).
13. **Config yedeği** --- `Admin menüsü (sağ üst) → Configuration → Backup` (şifreli yedek önerilir).

## NELER Öğrendik
- Interface yapılandırmaları
- Static Routes - firewall'ın internete çıkması
- Firewall backup alma, geri yükleme
- NTP yapılandırılması
- Firewall Policy - IPv4 Policy - trafiğe izin verme/engelleme kuralları
- **Addresses** - belirli IP'lere, IP gruplarına, FQDN'lere yetki verme
- **Services** - servis (port) bazlı izin vermek
- **Schedules** - zaman bazlı kısıtlamalar (örn. mesai saatleri dışında sosyal medya serbest)
- **Virtual IPs (VIP)** - dışarıdan gelen trafiği içerideki bir sunucuya yönlendirme (**DNAT / port forwarding**). → [Firewall Policy, NAT ve VIP](Firewall-Policy-NAT-VIP.md#virtual-ip-vip---port-forwarding--dnat)
- **Antivirüs** - zararlı dosya engellemeleri
- **Web Filter** - belirli kategorideki siteleri engelleme, URL Filter ile tek site engelleme
- **IPS** - policy'den geçen trafikte saldırı imzalarını tespit edip engelleme

## YAPILANDIRMALAR

### Network → Interfaces → Role
- **LAN** - İçerisi, güvenli alan
- **WAN** - Dışarısı, interneti aldığımız yer
- **DMZ** - Dışarıya hizmet veren sunucuların (web, mail) bulunduğu ayrı bölge
- **Estimated Bandwidth (Tahmini Bant Genişliği)** - WAN için hattın gerçek upload/download hızı; SD-WAN ve trafik izleme ekranlarında kullanılır.

### Network → Static Routes (Fortigate cihazımızı internete çıkardık)
- **Destination** - `0.0.0.0/0.0.0.0` - gideceğimiz tüm adresler (default route)
- **Interface** - WAN bacağımız
- **Gateway Address** - WAN interface'inin default gateway'i (örn. modem 192.168.1.1)

### Policy & Objects → Firewall Policy
- **Name** - Kuralın adı
- **Incoming Interface** - Trafiğin **geldiği** port (örn. LAN)
- **Outgoing Interface** - Trafiğin **çıkacağı** port (örn. WAN)
- **Source** - Kaynak adres(ler) (örn. LAN subnet veya `all`)
- **Destination** - Hedef adres(ler) (internet için `all`)
- **Schedule** - Zaman kısıtlaması (`always`)
- **Service** - Kuralın geçerli olduğu servisler (port/protokol) (`ALL` veya HTTP, HTTPS, DNS...)
- **Action** - `ACCEPT` (izin ver) veya `DENY` (engelle)
- **NAT** - LAN → WAN için açık olmalı (iç IP'ler WAN IP'sine çevrilir)
- **Security Profiles** - AV, Web Filter, IPS, App Control, SSL Inspection
- **Log Allowed Traffic** - `All Sessions` veya `Security Events`

> Policy'ler **yukarıdan aşağıya** okunur, ilk eşleşen uygulanır. En altta görünmeyen bir **Implicit Deny** vardır.

---
<sub>İlgili: [Firewall Policy, NAT ve VIP](Firewall-Policy-NAT-VIP.md) · [CLI](CLI.md) · [Network Hardening](../03-Network-Security/Network-Hardening.md)</sub>
