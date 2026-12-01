<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › SD-WAN</sub>

# Fortigate SD-WAN (Çift İnternet Hattı, Yük Dengeleme ve Yedeklilik)

Kavram: [WAN ve SD-WAN](../01-Network-Temelleri/14-WAN-VPN-SD-WAN-ve-Bulut.md#sd-wan-software-defined-wan). Fortigate'te SD-WAN ek lisans gerektirmeyen dahili bir özelliktir.

## Senaryo
- `wan1`: Fiber, 500 Mbps, gateway 192.168.1.1
- `wan2`: Yedek hat / LTE, 50 Mbps, gateway 192.168.2.1
- Hedef: Normalde trafik wan1'den; wan1 bozulur veya kalitesi düşerse otomatik wan2'ye geçiş. Ses/Teams trafiği her zaman en kaliteli hattan.

## 1. Ön Hazırlık
Bir arayüzü SD-WAN'a üye yapabilmek için **üzerinde referans olmamalıdır** (o arayüzü kullanan static route, firewall policy, DHCP vb.). Önce mevcut wan1 policy'lerini ve default route'u silin/düzenleyin (yedek alın!). Arayüzü kullanan referansları görmek için: Network → Interfaces → arayüzün "Ref." sütunu.

## 2. SD-WAN Zone ve Üyeler
**Network → SD-WAN → SD-WAN Zones**
- Varsayılan zone: `virtual-wan-link` (veya yeni zone oluşturun, örn. `INTERNET`).
- **Create New → SD-WAN Member:**
  - Interface: `wan1`, Gateway: `192.168.1.1`, Cost: 0, Priority/Status
  - Interface: `wan2`, Gateway: `192.168.2.1`, Cost: 10
- Arayüz DHCP/PPPoE ise gateway dinamik olarak alınır.

## 3. Default Route
**Network → Static Routes → Create New**
- Destination: `0.0.0.0/0`
- Interface: **SD-WAN zone** (`virtual-wan-link`) — tek tek wan1/wan2 değil.

## 4. Firewall Policy
LAN → Internet policy'sinde **Outgoing Interface = SD-WAN zone**, NAT açık.

## 5. Performance SLA (Hat Kalitesi Ölçümü)
**Network → SD-WAN → Performance SLAs → Create New**
| Alan | Örnek |
|---|---|
| Name | `Internet-SLA` |
| Protocol | Ping (veya HTTP / DNS) |
| Servers | `8.8.8.8`, `1.1.1.1` (iki farklı hedef) |
| Participants | wan1, wan2 |
| SLA Target | Latency ≤ 150 ms, Jitter ≤ 30 ms, Packet loss ≤ %2 |
| Link status | Check interval 500 ms, failures before inactive: 5, restore link after: 5 |
| Update static route | ✅ (hat ölünce route'u kaldır) |
> Hazır **Fortinet SaaS SLA'ları** (Microsoft 365, Google, AWS, Zoom) seçilebilir.

## 6. SD-WAN Rules (Trafik Yönlendirme Kuralları)
**Network → SD-WAN → SD-WAN Rules → Create New** (yukarıdan aşağı değerlendirilir; hiçbiri eşleşmezse **implicit rule** varsayılan olarak "source-ip based" yük dengeleme yapar)

| Kural | Kaynak/Hedef | Strateji | Açıklama |
|---|---|---|---|
| Ses-Teams | Uygulama: Microsoft Teams, SIP | **Best Quality** (jitter) | En düşük jitter'lı hat |
| Yedekleme | Hedef: Bulut yedek adresi | **Manual** → wan2 | Ucuz/ikincil hat |
| Genel | all | **Lowest Cost (SLA)** | SLA'yı sağlayan hatlardan en ucuzu (cost 0 → wan1); wan1 SLA dışına çıkarsa wan2 |

Stratejiler:
- **Manual:** Sabit arayüz.
- **Best Quality:** Seçilen metriğe (latency, jitter, loss, bandwidth) göre en iyi hat.
- **Lowest Cost (SLA):** SLA'yı karşılayan en düşük maliyetli hat (yedeklilik için en yaygın).
- **Maximize Bandwidth (SLA):** SLA'yı karşılayan tüm hatlarda yük dengeleme.

## Doğrulama
- **Network → SD-WAN** → Performance SLAs sekmesinde her hattın gecikme/jitter/kayıp grafiği.
- `diagnose sys sdwan health-check` --- SLA durumu
- `diagnose sys sdwan member` --- üyeler
- `diagnose sys sdwan service` --- kurallar ve seçilen hat
- Test: wan1 kablosunu çıkarın veya SLA hedefini engelleyin; sürekli ping ile geçiş süresini gözlemleyin.

## Dikkat Edilecekler
- Mevcut oturumlar (session) hat değişince hemen taşınmayabilir; `config system settings` → `set snat-route-change enable` ile NAT'lı oturumların yeni hatta geçmesi sağlanır (varsayılan kapalı).
- Site-to-site VPN'ler SD-WAN ile her iki hat üzerinden kurulup VPN trafiği için de kural yazılabilir (overlay).
- Inbound (dışarıdan gelen VIP) trafiği SD-WAN kurallarından etkilenmez; hangi hattan geliyorsa o hattan cevaplanır.

---
<sub>İlgili: [HA](HA.md) · [Firewall Policy](Firewall-Policy-NAT-VIP.md) · [VPN](VPN.md)</sub>
