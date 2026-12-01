<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › DNS</sub>

# DNS (Domain Name System) - DNS Manager

DNS, isimleri IP adreslerine (ve tersini) çevirir. Active Directory tamamen DNS'e bağımlıdır: istemciler DC'leri DNS'teki **SRV kayıtları** ile bulur. DNS kavramları için: [DNS ve DHCP Temelleri](../../01-Network-Temelleri/10-DNS-DHCP-ARP-NTP.md)

- Kısayol: `dnsmgmt.msc`
- DC kurulurken "DNS Server" seçilirse otomatik kurulur ve **AD-integrated** zone oluşturulur (zone verisi AD ile replike olur).

## DNS Manager Yapısı
- **Forward Lookup Zones:** İsimden IP'ye çözümleme (Name → IP). Örn. `ad.kemalck.com` zone'u.
- **Reverse Lookup Zones:** IP'den isme çözümleme (IP → Name). Örn. `10.168.192.in-addr.arpa` (192.168.10.0/24 için). Varsayılan olarak oluşmaz, elle oluşturulmalı; bazı uygulamalar ve `nslookup` çıktısı için gereklidir.
- **Conditional Forwarders:** Belirli bir domain için sorguları belirli bir DNS'e yönlendirir (örn. partner şirketin domaini veya ikinci bir orman).
- **Forwarders** (sunucu özellikleri): Bizim zone'larımızda olmayan (internet) sorguları gönderdiğimiz dış DNS sunucuları.
- **Root Hints:** Forwarder yoksa veya cevap vermezse, sorgu internetin kök DNS sunucularına (13 root server) gönderilir.

## Kayıt Türleri
| Kayıt | Açıklama | Örnek |
|---|---|---|
| **A** | İsim → IPv4 | `dc01` → `192.168.10.10` |
| **AAAA** | İsim → IPv6 | `dc01` → `fd00::10` |
| **CNAME** | Takma ad (alias): bir ismi başka bir **isme** yönlendirir | `www` → `web01.ad.kemalck.com` |
| **PTR** | IP → İsim (reverse zone'da) | `192.168.10.10` → `dc01.ad.kemalck.com` |
| **MX** | Domainin e-posta sunucusu (öncelik değeriyle) | `kemalck.com` → `10 mail.kemalck.com` |
| **NS** | Zone'un yetkili DNS sunucuları | |
| **SOA** | Zone ile ilgili yetki bilgileri (birincil sunucu, seri numarası, yenileme süreleri) | |
| **SRV** | Bir servisi sağlayan sunucu ve port (AD için kritik) | `_ldap._tcp.dc._msdcs.ad.kemalck.com` |
| **TXT** | Serbest metin (SPF, DKIM, domain doğrulama) | `v=spf1 include:... -all` |

> `www` bir kayıt türü değildir; genellikle bir **A** veya **CNAME** kaydının **host adıdır**.

## Forwarders
DNS Manager → sunucuya sağ tık → **Properties** → **Forwarders** → Edit → dış DNS IP'leri (örn. ISS'nin DNS'i, `1.1.1.1`, `8.8.8.8`, veya Fortigate).
> İstemcilerin DNS ayarında **8.8.8.8 yazılmaz**; istemciler her zaman DC'yi gösterir, DC internet sorgularını forwarder'a iletir. Aksi halde istemciler domaini bulamaz.

## Kayıt Ekleme
- DNS Manager → Forward Lookup Zones → zone'a sağ tık → **New Host (A or AAAA)** → "Create associated pointer (PTR) record" seçilirse reverse kayıt da oluşur.
- PowerShell:
```powershell
Add-DnsServerResourceRecordA -ZoneName "ad.kemalck.com" -Name "web01" -IPv4Address "192.168.10.20" -CreatePtr
Add-DnsServerResourceRecordCName -ZoneName "ad.kemalck.com" -Name "intranet" -HostNameAlias "web01.ad.kemalck.com"
Add-DnsServerPrimaryZone -NetworkId "192.168.10.0/24" -ReplicationScope Forest     # reverse zone
Get-DnsServerResourceRecord -ZoneName "ad.kemalck.com"
```

## Scavenging (Eski Kayıt Temizliği)
DHCP ile IP alan istemcilerin eski dinamik kayıtları birikebilir. Sunucu Properties → **Advanced → Enable automatic scavenging of stale records** + zone Properties → **Aging**. (Varsayılan 7 + 7 gün.)

## Komutlar
- `ipconfig /all` --- istemcinin kullandığı DNS sunucuları
- `ipconfig /flushdns` --- istemci DNS önbelleğini temizle
- `ipconfig /registerdns` --- istemcinin kaydını DNS'e yeniden yaz
- `dnscmd /clearcache` veya `Clear-DnsServerCache` --- sunucu tarafı DNS önbelleğini temizler
- `nslookup dc01.ad.kemalck.com` / `Resolve-DnsName dc01`
- `nslookup -type=srv _ldap._tcp.dc._msdcs.ad.kemalck.com` --- DC'lerin SRV kayıtları
- `dcdiag /test:dns` --- AD DNS sağlık testi
- `nltest /dsgetdc:ad.kemalck.com` --- istemcinin bulduğu DC

## Sık Sorunlar
- Bir makine domain'de ise DC'nin DNS servisi o makineyi (dinamik kayıt ile) tanır. Kayıt yoksa `ipconfig /registerdns`.
- **Ping atılamıyor ama isim çözülüyor:** Hedefte Windows Defender Firewall ICMP'yi engelliyor olabilir (Windows varsayılan olarak ping'e cevap vermez). Bu DNS sorunu değildir; `Test-NetConnection -Port` ile servis portunu test edin.
- **İsim çözülmüyor:** İstemci DNS'i yanlış (DC yerine modem/8.8.8.8), zone'da kayıt yok veya forwarder çalışmıyor.

---
<sub>İlgili: [DHCP](DHCP.md) · [Kurulum ve AD DS](../01-Kurulum/Kurulum-ve-AD-DS.md) · [IIS (DNS kaydı ile site yayınlama)](IIS.md)</sub>
