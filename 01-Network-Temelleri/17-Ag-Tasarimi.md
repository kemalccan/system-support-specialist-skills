<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Ağ Tasarımı</sub>

# 🏗️ Ağ Tasarımı: Hiyerarşik Model, IP/VLAN Planı ve Yedeklilik

> **Bu sayfada:** Hiyerarşik ağ modeli · Collapsed core · Spine-leaf · Segmentasyon ve VLAN planı · IP planlama · Yedeklilik · Örnek KOBİ tasarımı · Kontrol listesi

## Hiyerarşik (3 Katmanlı) Ağ Modeli
| Katman | Görev | Cihaz | Özellikler |
|---|---|---|---|
| **Core (Çekirdek)** | Yüksek hızlı omurga, dağıtım katmanlarını birbirine bağlar | Yüksek kapasiteli L3 switch | Hız ve yedeklilik; politika/ACL uygulanmaz |
| **Distribution (Dağıtım)** | Erişim switch'lerini toplar, **VLAN'lar arası routing**, politika, FHRP | L3 switch | ACL, QoS, route özetleme, HSRP/VRRP |
| **Access (Erişim)** | Uç cihazların bağlandığı katman | L2 switch (PoE) | Port security, 802.1X, PortFast/BPDU Guard, Voice VLAN |

```mermaid
flowchart TB
    FW[Firewall / Internet] --- C1[Core 1] & C2[Core 2]
    C1 --- D1[Dist 1] & D2[Dist 2]
    C2 --- D1 & D2
    D1 --- A1[Access Kat 1] & A2[Access Kat 2]
    D2 --- A1 & A2
    A1 --- U1[PC / Telefon / AP]
    A2 --- U2[PC / Yazıcı / Kamera]
```

### Collapsed Core (2 Katman)
KOBİ ve orta ölçekli ağlarda **core ve distribution tek katmanda** birleştirilir: 2 adet (stack veya yedekli) L3 core switch + kat başına erişim switch'leri. En yaygın kurumsal tasarımdır.

### Spine-Leaf (Veri Merkezi)
Her **leaf** switch her **spine** switch'e bağlıdır; sunucular leaf'lere bağlanır. Herhangi iki sunucu arası her zaman eşit hop sayısı (öngörülebilir gecikme), ECMP ile yük dengeleme. Doğu-batı (sunucu-sunucu) trafiğinin yoğun olduğu veri merkezleri için.

## Segmentasyon ve VLAN Planı
Ağı güvenlik ve yönetim amacıyla bölün; VLAN'lar arası trafiği **firewall veya L3 switch ACL'leri** ile kontrol edin.

Örnek plan (lokasyon kodu + işlev mantığı):
| VLAN | Ad | Subnet | Gateway | Not |
|---|---|---|---|---|
| 10 | KULLANICI | 10.10.10.0/24 | .1 | Çalışan PC'leri |
| 20 | SUNUCU | 10.10.20.0/24 | .1 | DC, file server, uygulama sunucuları |
| 30 | YAZICI | 10.10.30.0/24 | .1 | Yazıcı/tarayıcılar |
| 40 | SES | 10.10.40.0/24 | .1 | IP telefonlar (Voice VLAN) |
| 50 | KAMERA | 10.10.50.0/24 | .1 | IP kamera / NVR (internete kapalı) |
| 60 | MISAFIR | 10.10.60.0/24 | .1 | Sadece internet, iç ağa erişim yok |
| 70 | IOT | 10.10.70.0/24 | .1 | Kartlı geçiş, klima, akıllı cihazlar |
| 99 | YONETIM | 10.10.99.0/24 | .1 | Switch/AP/UPS yönetim IP'leri; sadece IT erişebilir |
| 999 | BLACKHOLE | - | - | Kullanılmayan portlar |
| - | NATIVE (örn. 998) | - | - | Trunk native VLAN, kullanıcı yok |

**İpuçları**
- VLAN numarasını IP'nin 3. oktetiyle eşleştirmek (VLAN 20 → 10.10.**20**.0) ezberi ve sorun gidermeyi kolaylaştırır.
- Büyüme payı bırakın: 50 cihaz için /24 kullanmak sorun değil (private alan bol), ama çok büyük broadcast domain'lerden (örn. /16 tek VLAN) kaçının.
- Gateway için tutarlı bir kural (her zaman `.1` veya `.254`).
- Statik IP'ler (sunucu, yazıcı, ağ cihazı) için aralık ayırın (örn. .1-.20 statik/exclusion, .21-.250 DHCP).

## IP Planlama
- Lokasyon bazlı blok ayırın: İstanbul `10.10.0.0/16`, Kocaeli `10.20.0.0/16`, VPN istemcileri `10.250.0.0/24`. Böylece lokasyonlar arası route özetlenebilir.
- **Ev ağlarıyla çakışmayın:** `192.168.0.0/24` ve `192.168.1.0/24` ev modemlerinin varsayılanıdır; şirket ağında bunları kullanırsanız VPN kullanıcılarında çakışma yaşanır. `10.x` veya `172.16-31.x` tercih edin.
- Ofisler arası birleşme/satın alma ihtimalini düşünün; tamamen rastgele değil, planlı bloklar.
- Planı **IPAM**'da tutun → [Ağ Yönetimi](15-Ag-Yonetimi-ve-Izleme.md#ipam-ve-dokümantasyon)
- Subnet hesapları: [IP Adresleme](05-IP-Adresleme-ve-Subnetting.md) · [Alıştırmalar](06-Subnetting-Alistirmalari.md)

## Yedeklilik (Redundancy)
| Katman | Yöntem |
|---|---|
| İnternet | Çift ISS (farklı altyapı: fiber + LTE/farklı operatör) + SD-WAN |
| Firewall | HA cluster (Active-Passive) → [Fortigate HA](../04-Fortinet-Fortigate/HA.md) |
| Core switch | Stack / VSS / StackWise Virtual / MC-LAG, çift güç kaynağı |
| Gateway | HSRP/VRRP veya stack'li L3 switch → [HSRP](../02-Cisco/03-Routing/HSRP.md) |
| Uplink'ler | Her erişim switch'inden core'a 2 bağlantı (LACP EtherChannel), STP ile döngü koruması |
| Sunucular | Çift NIC (teaming), çift PSU, RAID, sanallaştırma cluster'ı |
| Servisler | 2 DC (AD + DNS), DHCP failover |
| Güç | UPS, mümkünse jeneratör; kritik cihazlarda çift PSU farklı UPS'lere |
| Veri | Yedekleme (3-2-1), felaket kurtarma (DR) planı → [Yedekleme](../08-Yedekleme-Veeam/README.md) |
> **Tek hata noktası (SPOF)** analizi yapın: "Bu cihaz/kablo/hat bozulursa ne olur?" sorusunu tüm topoloji için sorun.

## Örnek: 50-150 Kullanıcılı KOBİ Tasarımı
```
           [ISS-1 Fiber]   [ISS-2 / LTE]
                 \             /
           [Fortigate HA çifti (SD-WAN, VPN, UTM)]
                       |  (LACP)
          [Core L3 Switch Stack (2 adet) — inter-VLAN routing veya firewall'da routing]
           /      |         |         \
   [Kat-1 PoE]  [Kat-2 PoE]  [Sunucu Switch]  [Kamera Switch]
     |   |         |   |        |
   PC  AP/Telefon  PC  Yazıcı  [Hyper-V/VMware Host'lar + NAS/Yedek]
```
- **Routing nerede yapılmalı?** Güvenlik öncelikliyse VLAN'lar arası trafik **firewall**'da (her VLAN için policy, loglama); performans öncelikliyse **core L3 switch**'te (ACL ile) yapılır. KOBİ'lerde genelde sunucu, misafir, kamera gibi kritik ayrımlar firewall'dan geçirilir.
- Wi-Fi: Controller tabanlı veya bulut yönetimli AP'ler; kurumsal SSID (802.1X) + misafir SSID.
- Yönetim: Ayrı yönetim VLAN'ı, merkezi log (syslog/FortiAnalyzer), izleme (PRTG/Zabbix), config yedeği.

## Tasarım Kontrol Listesi
- [ ] Gereksinimler: kullanıcı/cihaz sayısı, büyüme (3-5 yıl), uygulamalar (ses, video, bulut), lokasyonlar
- [ ] Topoloji (collapsed core / 3 katman), kabinet ve kablolama planı (Cat6a, fiber omurga)
- [ ] VLAN ve IP planı, DHCP/DNS tasarımı
- [ ] Routing (static/OSPF), internet çıkışı, NAT, VPN
- [ ] Güvenlik: segmentasyon, firewall policy, 802.1X/NAC, hardening, misafir izolasyonu
- [ ] Wi-Fi: survey, kapasite, SSID/VLAN eşleşmesi
- [ ] Yedeklilik ve SPOF analizi
- [ ] QoS (ses/görüntü)
- [ ] Yönetim: NTP, syslog, SNMPv3, izleme, config yedeği, dokümantasyon
- [ ] Bütçe, lisans ve destek süreleri (EoL/EoS tarihleri)

---
<sub>İlgili: [Ağ Türleri ve Topolojiler](01-Ag-Turleri-ve-Topolojiler.md) · [CCNA Yol Haritası](../02-Cisco/CCNA-Yol-Haritasi.md) · [Lab Senaryosu](../06-Windows-Server/Lab-Senaryosu-Sirket-IT-Yapisi.md)</sub>
