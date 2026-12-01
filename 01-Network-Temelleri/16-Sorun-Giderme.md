<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Ağ Sorun Giderme</sub>

# 🛠️ Ağ Sorun Giderme: Metodoloji ve Araçlar

> **Bu sayfada:** Sorun giderme adımları · OSI'ye göre yaklaşımlar · Hızlı test sırası · Komut satırı araçları · Donanım araçları · Sık karşılaşılan senaryolar

## Sorun Giderme Adımları (CompTIA / Cisco Metodolojisi)
1. **Sorunu tanımla:** Kullanıcıdan bilgi al, belirtileri gözlemle. *Ne çalışmıyor? Ne zaman başladı? Kimler etkileniyor? Son zamanlarda ne değişti?*
2. **Olası sebep teorisi oluştur:** Bariz olanla başla (kablo, IP, kimlik bilgisi).
3. **Teoriyi test et:** Doğrulanmazsa yeni teori kur veya üst seviyeye eskale et.
4. **Eylem planı oluştur** ve olası etkileri değerlendir (kesinti gerekir mi? onay?).
5. **Çözümü uygula** (gerekirse eskale et).
6. **Sistemin tamamen çalıştığını doğrula**, gerekiyorsa önleyici tedbir al.
7. **Belgele:** Bulgular, yapılanlar, sonuç (ticket notu, wiki).

**Altın kurallar**
- Kapsamı daralt: Tek kullanıcı mı, tek kat/VLAN mı, tüm şirket mi, tek uygulama mı?
- **Bir seferde tek bir şeyi değiştir** ve test et.
- "Son ne değişti?" sorusu sorunların çoğunu çözer (güncelleme, config değişikliği, yeni cihaz).
- Önce kendi tarafını kanıtla, sonra ISS/üretici desteğine kanıtla (ping/traceroute/log çıktılarıyla) git.

## OSI'ye Göre Yaklaşımlar
| Yaklaşım | Nasıl | Ne zaman |
|---|---|---|
| **Bottom-up** | Layer 1'den yukarı | Fiziksel/bağlantı şüphesi, karmaşık sorunlar |
| **Top-down** | Uygulamadan aşağı | Tek uygulama çalışmıyor, diğerleri çalışıyor |
| **Divide and conquer** | Ortadan başla (örn. ping ile L3), sonuca göre yukarı/aşağı | Deneyimli teknisyen, hızlı |
| **Follow the path** | Kaynaktan hedefe yol üzerindeki her cihazı kontrol et | Routing/firewall sorunları |
| **Swap / karşılaştır** | Çalışan bir cihazla karşılaştır, parça değiştir | Donanım şüphesi |

| Katman | Kontrol | Araç |
|---|---|---|
| 1 - Fiziksel | Kablo, port ışığı, güç, Wi-Fi sinyali | Port LED, kablo test cihazı, `show interfaces status` |
| 2 - Data Link | VLAN, MAC öğrenme, STP, port err-disabled, duplex | `show vlan brief`, `show mac address-table`, `arp -a` |
| 3 - Network | IP / mask / gateway, routing, ACL | `ipconfig /all`, `ping`, `tracert`, `show ip route` |
| 4 - Transport | Port açık mı, firewall policy | `Test-NetConnection -Port`, `telnet ip port`, `nmap`, firewall logları |
| 7 - Application | DNS, kimlik doğrulama, servis çalışıyor mu, sertifika | `nslookup`, Event Viewer, servis logları, tarayıcı geliştirici araçları |

## Hızlı Test Sırası (Windows)
```
ipconfig /all          → IP aldı mı? (169.254.x.x = DHCP'ye ulaşılamıyor), gateway ve DNS doğru mu?
ping 127.0.0.1         → TCP/IP yığını çalışıyor mu?
ping <kendi IP>        → Ağ kartı çalışıyor mu?
ping <gateway>         → Yerel ağ (L2/L3) çalışıyor mu?
ping 8.8.8.8           → İnternete IP ile çıkış var mı? (routing, NAT, firewall)
nslookup google.com    → DNS çalışıyor mu?
tracert 8.8.8.8        → Paket nerede takılıyor?
Test-NetConnection sunucu -Port 443  → Belirli servis portuna erişim var mı?
```
| Sonuç | Muhtemel sorun |
|---|---|
| `8.8.8.8`'e ping var, `google.com` açılmıyor | **DNS** |
| Gateway'e ping yok | Kablo/Wi-Fi, VLAN, IP/mask yanlış, gateway kapalı |
| Gateway var, internet yok | Router/firewall routing, NAT, ISS hattı |
| Ping var, uygulama yok | Port/firewall, servis kapalı, kimlik doğrulama, proxy |
| Bazı siteler açılıyor, bazıları değil | DNS, MTU, web filtresi, SSL inspection, proxy |
| Sadece büyük dosyalar/VPN üzerinde sorun | **MTU** (`ping -f -l 1472 hedef` ile test) |

## Komut Satırı Araçları
| Araç | Windows | Linux | Ne için |
|---|---|---|---|
| IP yapılandırması | `ipconfig /all` | `ip a`, `ip r` | IP, mask, gateway, DNS |
| Erişilebilirlik | `ping` | `ping` | ICMP testi |
| Yol izleme | `tracert`, `pathping` | `traceroute`, `mtr` | Paketin geçtiği hop'lar, kayıp |
| DNS | `nslookup`, `Resolve-DnsName` | `dig`, `nslookup` | İsim çözümleme |
| ARP | `arp -a` | `ip neigh` | IP-MAC eşleşmesi |
| Bağlantılar / portlar | `netstat -ano`, `Get-NetTCPConnection` | `ss -tulpn` | Açık bağlantılar, dinleyen portlar |
| Port testi | `Test-NetConnection -Port`, `telnet` | `nc -zv`, `curl` | TCP port erişimi |
| Routing tablosu | `route print` | `ip route` | Yollar |
| Paket yakalama | Wireshark, `pktmon` | `tcpdump` | Paket düzeyinde analiz |
| Hız testi | iperf3, speedtest | iperf3 | Bant genişliği |
| Wi-Fi | `netsh wlan show interfaces` | `iw`, `nmcli` | Sinyal, kanal |
| Port tarama | nmap | nmap | Açık portlar |
Detaylar: [Windows CLI](../05-Windows/Windows-CLI.md) · [Linux Komutları](../09-Linux/Linux-Temel-Komutlar.md) · [Ağ İzleme / Wireshark](../03-Network-Security/Ag-Izleme.md) · [Nmap](../03-Network-Security/Nmap.md)
> Windows'ta dahili paket yakalama: `pktmon start --capture` → `pktmon stop` → `pktmon etl2pcap PktMon.etl` (Wireshark ile açılır).

## Donanım Araçları
| Araç | Ne için |
|---|---|
| **Kablo test cihazı** | Wire map (çiftler doğru mu, kopuk/kısa devre), kablo uzunluğu |
| **Toner & probe (ton üreteci)** | Bir kablonun patch panelde/duvarda hangi porta gittiğini bulma |
| **Sertifikasyon cihazı** (Fluke DSX vb.) | Kablonun Cat6/6a performans standardını karşıladığını belgeleme |
| **Loopback adaptörü** | Port/ağ kartı testi |
| **OTDR** | Fiberde kopukluk veya kayıp noktasının mesafesini bulma |
| **Optik güç ölçer / ışık kaynağı** | Fiber zayıflama ölçümü |
| **Fiber temizleme kalemi / mikroskop** | Kirli fiber konnektörü (en yaygın fiber sorunu) |
| **Wi-Fi analizörü / spektrum analizörü** | Kanal kullanımı, parazit kaynağı |
| **PoE test cihazı** | Porttan gelen güç seviyesi |
| **Konsol kablosu** (RJ-45 / USB) | Ağ cihazına doğrudan erişim (ağ çalışmadığında) |

## Sık Karşılaşılan Senaryolar
| Senaryo | Kontrol sırası |
|---|---|
| **Tek kullanıcının interneti yok** | Kablo/Wi-Fi → `ipconfig` → APIPA mı? → switch portu (err-disabled, VLAN) → DHCP scope dolu mu → [Windows Sorun Giderme](../05-Windows/Sorun-Giderme.md) |
| **Tüm katın interneti yok** | Kat switch'i (güç, uplink), uplink trunk/VLAN, STP, DHCP relay |
| **Tüm şirketin interneti yok** | Firewall (CPU, oturum sayısı, default route), ISS hattı/modem, DNS sunucuları |
| **Yavaşlık** | Hat doluluğu (kim dolduruyor? NetFlow/firewall FortiView), duplex mismatch, hatalı kablo (CRC), Wi-Fi kanal yoğunluğu, broadcast storm |
| **Aralıklı kopmalar** | Fiziksel (gevşek kablo, ısınan cihaz), STP topoloji değişimleri (`show spanning-tree detail`), IP çakışması (Event ID 4199), DHCP kira |
| **IP çakışması** | Windows uyarısı / Event ID 4199 → `arp -a` ile MAC'i bul → `show mac address-table address <mac>` ile switch portunu bul |
| **Ağ tamamen kilitlendi, ışıklar sürekli yanıp sönüyor** | **Broadcast storm / L2 loop** → son eklenen kablo/switch, STP ve BPDU Guard kontrolü |
| **VPN bağlanıyor ama iç sunuculara erişilemiyor** | Split tunnel route'ları, firewall policy, iç ağ ile VPN havuzunun çakışması (ev ağı da 192.168.1.0/24 ise!) |
| **Bir site açılmıyor, diğerleri açılıyor** | DNS (`nslookup`), web filter logu, SSL inspection sertifika hatası, MTU |

---
<sub>İlgili: [Ağ Yönetimi ve İzleme](15-Ag-Yonetimi-ve-Izleme.md) · [Cisco VLAN Troubleshooting](../02-Cisco/05-Troubleshooting/VLAN-Troubleshooting.md) · [Fortigate Troubleshooting](../04-Fortinet-Fortigate/Troubleshooting.md)</sub>
