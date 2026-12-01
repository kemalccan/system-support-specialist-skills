<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › OSI ve TCP/IP</sub>

# OSI ve TCP/IP Modeli

## OSI Modeli (7 Katman)
| # | Katman | Görev | Veri birimi (PDU) | Protokol / Örnek | Cihaz |
|---|---|---|---|---|---|
| 7 | **Application** (Uygulama) | Kullanıcının kullandığı ağ servisleri | Data | HTTP, HTTPS, DNS, DHCP, SMTP, FTP, SSH, RDP, SMB | Firewall (L7/NGFW), Proxy |
| 6 | **Presentation** (Sunum) | Veri formatı, şifreleme, sıkıştırma | Data | TLS/SSL, JPEG, ASCII | |
| 5 | **Session** (Oturum) | Oturum kurma/sürdürme/sonlandırma | Data | NetBIOS, RPC | |
| 4 | **Transport** (Taşıma) | Uçtan uca iletim, port numaraları, güvenilirlik | **Segment** (TCP) / Datagram (UDP) | TCP, UDP | Firewall (L4) |
| 3 | **Network** (Ağ) | Mantıksal adresleme (IP) ve yönlendirme | **Packet** | IPv4, IPv6, ICMP, OSPF | **Router**, L3 Switch |
| 2 | **Data Link** (Veri Bağlantı) | Fiziksel adresleme (MAC), aynı ağ içi iletim | **Frame** | Ethernet, 802.1Q (VLAN), ARP*, STP | **Switch**, Bridge, Access Point |
| 1 | **Physical** (Fiziksel) | Bitlerin elektrik/ışık/radyo sinyali olarak iletimi | **Bit** | Kablo (UTP Cat6, fiber), RJ-45, Wi-Fi radyo | Hub, Repeater, Kablo, Media converter |

\* ARP, Layer 2 ile Layer 3 arasında çalışır (IP → MAC çözümlemesi), genelde Layer 2 kabul edilir.

> Akılda tutmak için (yukarıdan aşağı): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

## TCP/IP Modeli (4 Katman)
| TCP/IP | OSI karşılığı |
|---|---|
| Application | 7 + 6 + 5 |
| Transport | 4 |
| Internet | 3 |
| Network Access (Link) | 2 + 1 |

## Kapsülleme (Encapsulation)
Veri gönderilirken her katman kendi başlığını (header) ekler:
`Data` → `[TCP header | Data]` = Segment → `[IP header | Segment]` = Packet → `[Eth header | Packet | FCS]` = Frame → Bitler
Alıcı tarafta tersi yapılır (de-encapsulation).

## Ağ Cihazları
| Cihaz | Katman | Ne yapar |
|---|---|---|
| **Hub** | 1 | Gelen sinyali tüm portlara kopyalar. Tek collision domain. Artık kullanılmaz. |
| **Switch** | 2 | MAC adres tablosuna bakarak frame'i sadece hedef porta gönderir. Her port ayrı collision domain; VLAN'lar ile broadcast domain'i böler. |
| **L3 Switch** | 2-3 | Switch + VLAN'lar arası yönlendirme (SVI). |
| **Router** | 3 | Farklı ağlar arasında IP adresine göre yönlendirme yapar. Her arayüzü ayrı broadcast domain'dir. |
| **Firewall** | 3-7 | Trafiğe güvenlik politikasına göre izin verir/engeller (stateful). NGFW/UTM uygulama seviyesinde inceler. |
| **Access Point** | 1-2 | Kablosuz cihazları kablolu ağa bağlar. |

## TCP vs UDP
| | TCP | UDP |
|---|---|---|
| Bağlantı | Bağlantı yönelimli (3-way handshake) | Bağlantısız |
| Güvenilirlik | Sıra numarası, onay (ACK), yeniden gönderim | Garanti yok |
| Hız | Daha yavaş, ek yük fazla | Hızlı, ek yük az |
| Kullanım | Web (HTTP/S), e-posta, dosya transferi, SSH, RDP | DNS sorguları, DHCP, VoIP, video, SNMP, NTP, Syslog |

**TCP 3-Way Handshake:** `SYN` → `SYN-ACK` → `ACK`. Bağlantı kapatma: `FIN` / `ACK` (veya `RST` ile ani kapanma).

## IPv4 Başlığı (Önemli Alanlar)
| Alan | Açıklama |
|---|---|
| Version | 4 |
| DSCP / ECN | QoS önceliklendirme → [QoS](13-QoS-ve-VoIP.md) |
| Total Length | Paketin toplam boyutu |
| Identification, Flags, Fragment Offset | Parçalama (fragmentation). **DF (Don't Fragment)** biti set ise router paketi parçalamaz, ICMP hatası döner |
| **TTL** (Time To Live) | Her router'da 1 azalır, 0 olunca paket atılır (döngü koruması). Windows varsayılan 128, Linux 64, Cisco 255 |
| **Protocol** | İçerik: `1` ICMP, `6` TCP, `17` UDP, `50` ESP, `89` OSPF |
| Header Checksum | Başlık hata kontrolü |
| **Source / Destination IP** | Kaynak ve hedef IP |

## ICMP (Internet Control Message Protocol)
IP'nin hata bildirme ve test protokolüdür (Layer 3, port kullanmaz).
| Type | Mesaj | Nerede görülür |
|---|---|---|
| 0 | Echo Reply | `ping` cevabı |
| 3 | Destination Unreachable | Code 0 ağ, 1 host, 3 port ulaşılamaz; Code 4 "fragmentation needed" (MTU sorunu) |
| 5 | Redirect | Daha iyi gateway var |
| 8 | Echo Request | `ping` isteği |
| 11 | Time Exceeded | TTL bitti → `tracert` her hop'tan bu mesajı alarak yolu çıkarır |
- `ping` cevabı "Request timed out" → paket veya cevap bir yerde düşüyor (firewall ICMP'yi engelliyor olabilir; Windows varsayılan olarak ping'e cevap vermez).
- "Destination host unreachable" (gateway'den) → router hedefe yol bilmiyor veya hedef ARP'a cevap vermiyor.
- `tracert` (Windows) ICMP, Linux `traceroute` varsayılan UDP kullanır.

## Port Numaraları ve Soket
- **Port:** Bir cihazdaki uygulamayı/servisi tanımlar (0-65535). Sunucular sabit portlarda dinler (HTTPS 443), istemciler rastgele **ephemeral** portlardan (49152-65535) bağlanır.
- **Soket:** IP + port (örn. `192.168.1.10:443`). Bir bağlantı: kaynak IP:port + hedef IP:port + protokol (**5-tuple**) ile tanımlanır; firewall ve NAT tabloları bu bilgiyi tutar.
- Liste: [Portlar ve Protokoller](09-Portlar-ve-Protokoller.md)

## Unicast, Broadcast, Multicast
- **Unicast:** Tek bir hedefe (1'e 1).
- **Broadcast:** Ağdaki herkese (`255.255.255.255` veya ağın broadcast adresi; MAC `FF:FF:FF:FF:FF:FF`). Router'lar broadcast'i geçirmez.
- **Multicast:** Belirli bir gruba (`224.0.0.0/4`, örn. OSPF 224.0.0.5).

## MAC Adresi
- 48 bit, 6 byte, hex: `00:1A:2B:3C:4D:5E` (Cisco formatı `001a.2b3c.4d5e`).
- İlk 3 byte **OUI** (üretici kodu). Ağ kartına gömülüdür ama yazılımla değiştirilebilir.
- Sadece **yerel ağ** içinde anlamlıdır; router'dan geçerken frame'deki MAC adresleri değişir, IP adresleri (NAT yoksa) değişmez.

---
<sub>İlgili: [IP Adresleme ve Subnetting](05-IP-Adresleme-ve-Subnetting.md) · [Portlar ve Protokoller](09-Portlar-ve-Protokoller.md) · [VLAN](../02-Cisco/02-Switching/VLAN.md)</sub>
