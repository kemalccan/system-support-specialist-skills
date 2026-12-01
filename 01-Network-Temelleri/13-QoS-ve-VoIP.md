<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › QoS ve VoIP</sub>

# 📞 QoS (Quality of Service) ve VoIP

> **Bu sayfada:** Neden QoS · Gecikme, jitter, kayıp · Sınıflandırma ve işaretleme (DSCP/CoS) · Kuyruklama, policing, shaping · VoIP bileşenleri ve SIP · Voice VLAN · Kod çözücüler ve bant genişliği

## Neden QoS?
Ağ tıkandığında tüm paketler eşit muamele görürse ses ve görüntü bozulur (dosya indirmesi biraz yavaşlarsa kimse fark etmez, ama sesteki 300 ms gecikme fark edilir). QoS, trafiği **önceliklendirerek** kritik uygulamaların tıkanıklıkta bile düzgün çalışmasını sağlar.
> QoS bant genişliği **yaratmaz**; olanı akıllıca dağıtır. Sürekli dolu bir hat için çözüm hattı büyütmektir.

## Kalite Metrikleri
| Metrik | Ses/görüntü için hedef (ITU-T G.114 ve yaygın öneriler) |
|---|---|
| **Gecikme (latency, tek yön)** | ≤ 150 ms |
| **Jitter** (gecikme değişkenliği) | ≤ 30 ms |
| **Paket kaybı** | ≤ %1 |
| **MOS** (Mean Opinion Score) | 1-5 arası algılanan kalite; 4+ iyi |

## QoS Araçları
### 1. Sınıflandırma ve İşaretleme (Classification & Marking)
Trafik türü tanınır ve pakete öncelik etiketi yazılır; sonraki cihazlar bu etikete göre davranır.
| İşaret | Katman | Alan | Değerler |
|---|---|---|---|
| **CoS** (802.1p) | L2 | 802.1Q tag (3 bit) | 0-7 (ses: 5) |
| **DSCP** | L3 | IP başlığı (6 bit) | 0-63 |

Yaygın DSCP değerleri:
| Trafik | DSCP | Ondalık |
|---|---|---|
| Ses (voice payload) | **EF** (Expedited Forwarding) | 46 |
| Görüntülü görüşme | AF41 | 34 |
| Sinyalleşme (SIP) | CS3 | 24 |
| Kritik iş uygulamaları | AF21 / AF31 | 18 / 26 |
| Varsayılan (best effort) | DF / CS0 | 0 |
| Düşük öncelik (yedekleme, güncelleme) | CS1 (scavenger) | 8 |
- **Trust boundary:** İşaretlere hangi noktadan itibaren güvenileceği. Genelde IP telefonun bağlı olduğu erişim switch portu; kullanıcı PC'lerinin kendi işaretlerine güvenilmez.

### 2. Kuyruklama (Queuing / Congestion Management)
| Yöntem | Açıklama |
|---|---|
| FIFO | İlk gelen ilk çıkar (QoS yok) |
| **LLQ** (Low Latency Queuing) | Ses için **öncelikli (strict priority)** kuyruk + diğer sınıflara garanti bant genişliği (CBWFQ). Kurumsal standart |
| WRED | Kuyruk dolmadan bazı düşük öncelikli TCP paketlerini düşürerek tıkanıklığı önler |

### 3. Policing ve Shaping
- **Policing:** Limiti aşan trafiği **düşürür** veya işaretini düşürür (ISS'lerin giriş noktasında).
- **Shaping:** Limiti aşan trafiği **tamponlayıp geciktirir**, düzgün akış sağlar (WAN çıkışında, hattın gerçek hızına göre).
> WAN'da QoS'un işe yaraması için çıkış arayüzü hattın **gerçek** hızına shape edilmelidir (örn. 1 Gbps port, 100 Mbps ISS hattı → 100 Mbps shaping), yoksa tıkanıklık ISS tarafında oluşur ve sizin kuyruklarınız hiç devreye girmez.
> İnternet üzerinde (ISS'ler arası) DSCP işaretleri genelde korunmaz; uçtan uca QoS sadece MPLS/kontrollü WAN'da garanti edilebilir. SD-WAN ise en iyi yolu seçerek kaliteyi artırır.

Fortigate'te karşılığı: **Traffic Shaping** (shared/per-IP shaper, traffic shaping policy) → [Fortigate](../04-Fortinet-Fortigate/README.md)

## VoIP (Voice over IP)
### Bileşenler
| Bileşen | Görev |
|---|---|
| **IP telefon / softphone** | Uç cihaz (masaüstü telefon, Teams, Zoiper) |
| **IP PBX / Call manager** | Çağrı kontrolü, dahili numaralar (Asterisk/Issabel, 3CX, Cisco CUCM, Teams Phone) |
| **SIP Trunk** | Operatörle IP üzerinden dış hat bağlantısı |
| **Voice Gateway** | Analog/PRI hatlarını IP'ye çevirir |
| **SBC** (Session Border Controller) | SIP trunk sınırında güvenlik ve NAT çözümü |

### Protokoller
| Protokol | Görev | Port |
|---|---|---|
| **SIP** | Çağrı kurma/sonlandırma (sinyalleşme) | UDP/TCP 5060, TLS 5061 |
| **RTP** | Ses/görüntü verisinin taşınması | UDP, dinamik aralık (genelde 10000-20000, üreticiye göre değişir) |
| **SRTP** | Şifreli RTP | |
| SCCP (Skinny) | Cisco'ya özel telefon protokolü (eski) | TCP 2000 |
> ⚠️ Firewall/router'larda **SIP ALG** özelliği çoğu zaman tek yönlü ses, çağrı düşmesi ve kayıt sorunlarına yol açar; IP santral üreticileri genelde kapatılmasını önerir. Fortigate'te SIP varsayılan olarak SIP ALG ile işlenir; kapatmak için `config system settings` → `set default-voip-alg-mode kernel-helper-based` ve `config system session-helper` altındaki `sip` girdisinin silinmesi gerekir (Fortinet'in "Disabling SIP ALG" dokümanını kendi sürümünüz için kontrol edin, değişiklik sonrası mevcut oturumlar temizlenmelidir).

### Kod Çözücüler (Codec) ve Bant Genişliği
| Codec | Bit hızı | IP/UDP/RTP dahil yaklaşık (tek yön, Ethernet) | Not |
|---|---|---|---|
| **G.711** (a-law Avrupa/TR, µ-law ABD) | 64 kbps | ~87 kbps | Sıkıştırmasız, en iyi kalite, LAN |
| **G.729** | 8 kbps | ~31 kbps | Sıkıştırılmış, düşük bant genişliği WAN |
| G.722 | 64 kbps | ~87 kbps | HD ses (geniş bant) |
| Opus | 6-510 kbps (değişken) | değişken | Teams, WebRTC, modern softphone |

### Voice VLAN
IP telefon + arkasına bağlı PC tek switch portunu paylaşır: telefon trafiği **Voice VLAN**'da (tag'li, CoS 5), PC trafiği data VLAN'da (tag'siz) taşınır. Telefon Voice VLAN bilgisini **CDP veya LLDP-MED** ile öğrenir; port PoE ile telefonu besler.
```
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# switchport voice vlan 110
Switch(config-if)# mls qos trust device cisco-phone   --- (platforma göre değişir; yeni IOS-XE'de "trust device cisco-phone")
Switch(config-if)# spanning-tree portfast
```
→ [Cisco VLAN › Voice VLAN](../02-Cisco/02-Switching/VLAN.md)

## VoIP Sorunları
| Belirti | Olası sebep |
|---|---|
| Tek yönlü ses | NAT/SIP ALG, firewall RTP portlarını engelliyor, yanlış routing |
| Kesik/robotik ses | Paket kaybı, jitter → QoS, hat doluluğu, Wi-Fi |
| Yankı | Gecikme, kulaklık/hoparlör, gateway ayarı |
| Telefon kayıt olmuyor | VLAN/DHCP (Option 66/150 TFTP sunucusu), SIP ALG, kimlik bilgisi |
| Çağrı 30 saniye sonra düşüyor | SIP ACK alınamıyor → NAT/ALG/firewall timeout |

---
<sub>İlgili: [WAN ve SD-WAN](14-WAN-VPN-SD-WAN-ve-Bulut.md) · [Ethernet ve Switching](04-Ethernet-ve-Switching-Temelleri.md) · [Ağ Yönetimi](15-Ag-Yonetimi-ve-Izleme.md)</sub>
