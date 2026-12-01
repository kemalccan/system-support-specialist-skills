<sub>[🏠 Ana Sayfa](../README.md) › Fortinet Fortigate</sub>

# 🔥 Fortinet FortiGate - UTM / NGFW

## Bu Bölümdeki Sayfalar
| Sayfa | Konu |
|---|---|
| [İlk Kurulum](Ilk-Kurulum.md) | İlk kurulum sonrası yapılacaklar listesi, interface, static route, policy, sıkılaştırma |
| [Firewall Policy, NAT ve VIP](Firewall-Policy-NAT-VIP.md) | Policy mantığı, address/service objeleri, SNAT, Virtual IP (port forwarding) |
| [Güvenlik Profilleri](Guvenlik-Profilleri.md) | SSL inspection, AV, Web/DNS Filter, App Control, IPS, DLP adım adım |
| [Kullanıcı Doğrulama (LDAP / FSSO)](Kullanici-Dogrulama-LDAP-FSSO.md) | AD entegrasyonu, kullanıcı/grup bazlı policy, FSSO |
| [VPN](VPN.md) | IPsec Site-to-Site, Remote Access (dial-up IPsec), FortiOS 7.6.3 SSL VPN değişikliği |
| [SD-WAN](SD-WAN.md) | Çift hat, Performance SLA, SD-WAN kuralları |
| [HA](HA.md) | Active-Passive cluster, heartbeat, failover testi |
| [Yönetim, Firmware ve Loglama](Yonetim-Firmware-Log.md) | Firmware upgrade path, admin profilleri, local-in policy, DoS policy, syslog/FortiAnalyzer |
| [Security Fabric (FortiSwitch / FortiAP)](Security-Fabric-FortiSwitch-FortiAP.md) | FortiLink ile switch yönetimi, dahili WLC ile FortiAP |
| [CLI](CLI.md) | Port yapılandırma, sistem bilgisi, yedekleme, NTP |
| [Troubleshooting](Troubleshooting.md) | `diagnose sniffer packet`, `debug flow`, session tablosu |

# UTM Cihazları ve Güvenlik Özellikleri

Fortigate gibi günümüz firewall'ları aslında **UTM** ("Unified Threat Management") / **NGFW** ("Next-Generation Firewall") cihazlarıdır. Geleneksel firewall'lar sadece IP ve port bazlı (Layer 3-4) karar verirken, UTM/NGFW cihazları uygulama tanıma (Layer 7) ve ağ güvenliği için bir dizi entegre hizmet sunar.

## Güvenlik Özellikleri
1. **Virüs Koruması (Antivirus)**
2. **Anti Spam**
3. **Data Loss Prevention (DLP)**
4. **Intrusion Prevention System (IPS)**
5. **Intrusion Detection System (IDS)**
6. **Web Filtering / DNS Filtering**
7. **Application Control**
8. **SSL/SSH Inspection** (şifreli trafiğin incelenmesi)

> Bu özelliklerin imza güncellemeleri (FortiGuard) için cihazda geçerli **lisans/abonelik** gerekir. Lisans yoksa firewall policy ve VPN çalışır, ama AV/IPS/Web Filter imzaları güncellenmez.

## Neler Yapabiliyoruz?
- **VPN**: Güvenli sanal özel ağlar (Site-to-Site ve Remote Access) oluşturabiliyoruz. → [VPN](VPN.md)
- **Bandwidth Management (Traffic Shaping)**: Bant genişliğini düzenliyoruz.
- **Internet Load Balance (SD-WAN)**: Birden fazla internet hattı arasında yük dengeleme ve yedeklilik yapabiliyoruz.
- **Web Filtering**: Web sitelerini kategorize ederek (FortiGuard kategorileri) yasaklama işlemi yapabiliyoruz.
- **Log Raporlama**: Client bazlı loglama yapabiliyoruz (FortiAnalyzer / FortiCloud ile uzun süreli).
- **High Availability (HA)**: İki cihazı Active-Passive veya Active-Active çalıştırabiliyoruz.

---

### Virüs Koruması (Antivirus)
**Açıklama**: Ağ trafiğinde zararlı yazılımları (virüs, solucan, trojan vb.) tespit eden ve engelleyen bir güvenlik hizmetidir.

**Nasıl Çalışır**: Fortigate, policy'de AV profili uygulanan trafiği tarar ve bilinen zararlı yazılımları tespit etmek için imza tabanlı tarama kullanır. Bilinmeyen tehditler için davranış analizi ve sandbox (FortiSandbox) gibi gelişmiş teknikler de kullanılabilir. **HTTPS trafiğinin içeriğini tarayabilmek için Deep (full) SSL Inspection gerekir.**

---

### Anti Spam
**Açıklama**: İstenmeyen ve zararlı e-postaların (spam) kullanıcıların posta kutularına ulaşmasını engelleyen bir güvenlik önlemidir.

**Nasıl Çalışır**: Fortigate, e-posta trafiğini (SMTP/POP3/IMAP) analiz eder; kara liste kontrolü, IP itibar sorgusu, içerik analizi ve gönderici doğrulama gibi tekniklerle spam'i tespit eder. Kurumsal ortamda genelde ayrı bir e-posta güvenlik ürünü (FortiMail, Exchange Online Protection vb.) tercih edilir.

---

### Data Loss Prevention (DLP)
**Açıklama**: Hassas verilerin izinsiz şekilde ağdan çıkmasını engelleyen bir güvenlik stratejisidir.

**Nasıl Çalışır**: Fortigate, belirlenen veri türlerini (örneğin kredi kartı numaraları, TC kimlik numarası, belirli dosya türleri) tanımlar ve bu verilerin ağ dışına çıkışını izler. Kural bazlı politikalarla gönderim engellenir veya loglanır.

---

### Intrusion Prevention System (IPS)
**Açıklama**: Saldırı önleme sistemi (IPS), ağdaki zararlı aktiviteleri tespit eden ve **engelleyen** bir güvenlik mekanizmasıdır. Trafiğin akış yolu üzerinde (inline) çalışır.

**Nasıl Çalışır**: Fortigate, ağ trafiğini gerçek zamanlı analiz eder; zafiyet istismarları, botnet trafiği ve saldırı kalıplarını tespit etmek için imza tabanlı ve anomali tabanlı algılama yöntemlerini kullanır. Tespit edilen tehditler, IPS sensöründeki aksiyona göre (block / monitor / reset) işlenir.

---

### Intrusion Detection System (IDS)
**Açıklama**: Saldırı tespit sistemi (IDS), ağdaki zararlı aktiviteleri tespit eden ancak otomatik olarak **engellemeyen** bir güvenlik mekanizmasıdır.

**Nasıl Çalışır**: Trafiği izler (genelde trafiğin bir kopyası üzerinden), tespit edilen tehditler hakkında uyarı ve rapor oluşturur; müdahale yöneticiye bırakılır. Fortigate'te IPS sensöründe aksiyonu **Monitor** yapmak veya bir arayüzü "one-arm sniffer" modunda kullanmak IDS gibi çalışmasını sağlar.

---

### Web Filter ve Application Control
- **Web Filter**: Siteleri FortiGuard kategorilerine (kumar, sosyal medya, zararlı siteler vb.) göre engeller; **URL Filter** ile tek bir site engellenebilir/izin verilebilir.
- **DNS Filter**: Kategori engellemeyi DNS sorgusu aşamasında yapar, daha hafiftir.
- **Application Control**: Port'tan bağımsız olarak uygulamayı tanır (örn. BitTorrent, TeamViewer, WhatsApp) ve engeller/sınırlar.

### SSL Inspection
- **Certificate Inspection**: Sadece sertifikadaki/SNI'daki alan adına bakar. Web filter için yeterli, içerik taranmaz.
- **Deep Inspection**: Trafiği açıp inceler (AV, IPS, DLP için gerekli). İstemcilere Fortigate'in CA sertifikasının **GPO ile dağıtılması** gerekir; yoksa tarayıcılar sertifika hatası verir. Bankacılık/sağlık siteleri genelde muaf tutulur.

## Resmi Kaynaklar
- FortiOS Administration Guide: https://docs.fortinet.com/product/fortigate
- Fortinet NSE / Fortinet Training Institute (ücretsiz eğitimler): https://training.fortinet.com
- Fortinet Community (Technical Tips): https://community.fortinet.com

---
<p align="center">
<a href="../03-Network-Security/README.md"><img src="https://img.shields.io/badge/%C3%96nceki-Network_Security-8250df?style=flat-square" alt="Önceki Network Security"></a>
<a href="../README.md"><img src="https://img.shields.io/badge/Ana-Sayfa-24292f?style=flat-square" alt="Ana Sayfa"></a>
<a href="../05-Windows/README.md"><img src="https://img.shields.io/badge/Sonraki-Windows-0078d4?style=flat-square" alt="Sonraki Windows"></a>
</p>
