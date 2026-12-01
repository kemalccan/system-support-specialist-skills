<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › Yönetim, Firmware ve Loglama</sub>

# Fortigate Yönetim: Firmware, Admin Yetkileri, Yönetim Erişimi, DoS ve Loglama

## Firmware Güncelleme
1. **Hedef sürümü belirleyin:** Fortinet'in önerdiği kararlı sürüm (genelde bir önceki ana sürümün son yaması) üretim için daha güvenlidir. Release notes'taki "Known Issues" ve kaldırılan özellikleri okuyun (örn. 7.6.3'te SSL VPN tunnel mode kaldırıldı → [VPN](VPN.md)).
2. **Upgrade Path aracı:** Mevcut sürümden hedefe hangi ara sürümlerden geçilmesi gerektiğini gösterir: https://docs.fortinet.com/upgrade-tool — ara sürümleri **atlamayın**.
3. **Config yedeği alın** (şifreli) ve mevcut firmware imajını saklayın.
4. **System → Firmware & Registration** (sürüme göre "System → Firmware") → FortiGuard'dan seçin veya Fortinet Support portalından indirdiğiniz imajı yükleyin.
5. Cihaz yeniden başlar; doğrulama: `get system status`, policy'ler, VPN'ler, SD-WAN, HA senkronu.

Otomatik firmware yükseltme (bazı model ve sürümlerde varsayılan açık gelebilir) kontrolü:
```
config system fortiguard
    set auto-firmware-upgrade disable
end
```
> Üretim ortamında kontrolsüz otomatik yükseltme yerine planlı bakım penceresi önerilir; ancak kritik güvenlik yamalarını geciktirmeyin (Fortinet PSIRT duyurularını takip edin: https://www.fortiguard.com/psirt).

## Yönetici Hesapları ve Yetkileri
**System → Administrators** ve **System → Admin Profiles**
- Herkese kişisel admin hesabı açın; ortak `admin` hesabını kullanmayın (yeniden adlandırın veya pasifleştirin, önce başka bir super_admin oluşturun).
- **Admin Profiles:** `super_admin` (tam yetki), `prof_admin` veya özel profiller (örn. sadece log okuma, sadece policy düzenleme).
- **Trusted Hosts:** Admin hesabının sadece belirli IP'lerden girebilmesi.
- **2FA:** FortiToken (mobil uygulama) veya e-posta ile iki faktör.
- AD ile yönetici girişi: Remote admin (LDAP/RADIUS grubu) → [LDAP/FSSO](Kullanici-Dogrulama-LDAP-FSSO.md)
- Parola politikası: **System → Settings → Password Policy** (FortiOS 7.6.5+ varsayılan zorunlu).
- Oturum zaman aşımı: `config system global` → `set admintimeout 10` (dakika).

## Yönetim Erişimini Kısıtlama
1. **Interface → Administrative Access:** WAN'da HTTPS/SSH/PING/HTTP kapalı. Sadece iç/yönetim arayüzünde açık.
2. **Yönetim portlarını değiştirme:** `config system global` → `set admin-sport 8443` / `set admin-ssh-port 2222`.
3. **Local-in policy:** Fortigate'in **kendisine** gelen trafiği (yönetim, SSL VPN portalı, BGP vb.) kaynağa göre kısıtlar. Normal firewall policy'leri cihazın kendisine gelen trafiği kapsamaz.
```
config firewall address
    edit "YONETIM-PC"
        set subnet 192.168.99.10 255.255.255.255
    next
end
config firewall local-in-policy
    edit 1
        set intf "wan1"
        set srcaddr "all"
        set dstaddr "all"
        set service "HTTPS" "SSH"
        set schedule "always"
        set action deny
    next
end
```
4. **Geo-IP:** Dışarıya açık servisleri (VPN) sadece Türkiye IP'lerine açmak için Address tipi **Geography** ile kaynak kısıtlama.

## DoS Policy
**Policy & Objects → IPv4 DoS Policy** (görünmüyorsa System → Feature Visibility → DoS Policy): WAN arayüzüne gelen SYN flood, UDP flood, ICMP flood, port scan gibi anomalilere eşik (threshold) değerleri tanımlanır; aksiyon Block/Monitor. Önce **Monitor** ile normal trafik seviyesini öğrenip eşikleri ona göre ayarlayın.

## Loglama ve Raporlama
**Log & Report → Log Settings**
| Hedef | Açıklama |
|---|---|
| **Local disk / memory** | Diski olan modellerde yerel log; diski olmayanlarda sınırlı bellek |
| **FortiAnalyzer** | Fortinet'in merkezi log ve raporlama ürünü; uzun süreli saklama, raporlar, olay korelasyonu |
| **FortiGate Cloud** | Bulut tabanlı log (ücretsiz katmanda kısa süreli saklama, abonelikle uzun) |
| **Syslog** | Mevcut SIEM / log sunucusuna (Graylog, Wazuh, Sentinel) → `config log syslogd setting` |
- Policy bazında **Log Allowed Traffic: All Sessions** (tüm trafik) veya **Security Events** (sadece güvenlik olayları). Disk/analyzer kapasitesine göre seçin.
- **Event logs:** Admin girişleri, config değişiklikleri, VPN olayları, HA olayları (Log & Report → System Events).
- Yasal yükümlülükler: Türkiye'de 5651 sayılı kanun kapsamında toplu internet erişimi sağlayan yerlerde (ör. misafir Wi-Fi) erişim kayıtlarının saklanması ve zaman damgası gereklilikleri vardır; güncel mevzuatı ve kurumunuzun hukuk birimini kontrol edin.

Syslog örneği:
```
config log syslogd setting
    set status enable
    set server "192.168.1.50"
    set mode udp
    set port 514
    set facility local7
end
```

## Otomasyon ve Bildirim
**Security Fabric → Automation:** Tetikleyici (örn. admin girişi, HA failover, belirli log, compromised host) → Aksiyon (e-posta, Teams/Slack webhook, script, IP karantina). Örn. "HA failover olunca IT ekibine e-posta".
E-posta için: **System → Settings → Email Service** (SMTP sunucusu).

## Config Yedekleme
- GUI: sağ üst admin menüsü → **Configuration → Backup** (Encryption ✅).
- Otomatik: Automation stitch ile periyodik yedek, FortiManager veya `execute backup config` scriptleri → [CLI](CLI.md#yedekleme-ve-geri-yükleme)
- **Revisions:** Configuration → Revisions ile cihaz üzerinde config sürümleri tutulabilir.

---
<sub>İlgili: [İlk Kurulum](Ilk-Kurulum.md) · [HA](HA.md) · [Network Hardening](../03-Network-Security/Network-Hardening.md) · [Ağ Yönetimi](../01-Network-Temelleri/15-Ag-Yonetimi-ve-Izleme.md)</sub>
