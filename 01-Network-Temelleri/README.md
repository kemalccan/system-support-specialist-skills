[🏠 Ana Sayfa](../README.md) › Network Temelleri

# 🌐 Network Temelleri

Cisco, Fortigate ve Windows Server bölümlerine geçmeden önce bilinmesi gereken temel ağ kavramları.

| Sayfa | Konu |
|---|---|
| [OSI ve TCP/IP Modeli](OSI-ve-TCP-IP.md) | Katmanlar, cihazlar (hub/switch/router/firewall), TCP vs UDP, kapsülleme |
| [IP Adresleme ve Subnetting](IP-Adresleme-ve-Subnetting.md) | IPv4, private IP, CIDR, subnet hesaplama, wildcard mask, IPv6 temelleri |
| [Portlar ve Protokoller](Portlar-ve-Protokoller.md) | Sık kullanılan port numaraları |
| [DNS ve DHCP Temelleri](DNS-ve-DHCP-Temelleri.md) | DNS çözümleme süreci, DHCP DORA, ARP |

## Sorun Giderme Metodolojisi
Ağ sorunlarında **OSI modeline göre aşağıdan yukarı** (bottom-up) ilerlemek en hızlı yoldur:

| Katman | Kontrol | Araç |
|---|---|---|
| 1 - Fiziksel | Kablo takılı mı, port ışığı yanıyor mu, kablo/port arızası? | Port LED, `show interfaces`, kablo test cihazı |
| 2 - Data Link | Doğru VLAN'da mı, MAC öğrenilmiş mi, port err-disabled mi? | `show vlan brief`, `show mac address-table`, `arp -a` |
| 3 - Network | IP / mask / gateway doğru mu, route var mı? | `ipconfig /all`, `ping`, `tracert`, `show ip route` |
| 4 - Transport | Port açık mı, firewall engelliyor mu? | `Test-NetConnection -Port`, `telnet ip port`, `nmap` |
| 7 - Application | DNS çözülüyor mu, servis çalışıyor mu, kimlik doğrulama? | `nslookup`, servis logları, Event Viewer |

**Altın kurallar:**
1. Sorunu tanımla: Kim etkileniyor? Ne zaman başladı? Ne değişti?
2. Tek bir kişi mi, tüm kat mı, tüm şirket mi? (Kapsam sorunu daraltır.)
3. Bir seferde **tek bir şeyi** değiştir ve test et.
4. Yaptığını **belgele** (bu repo gibi!).

Hızlı test sırası (Windows):
```
ipconfig /all          → IP aldı mı? (169.254.x.x = DHCP yok)
ping 127.0.0.1         → TCP/IP yığını çalışıyor mu?
ping <gateway>         → yerel ağ
ping 8.8.8.8           → internet (IP ile)
nslookup google.com    → DNS
```
Detaylı istemci sorun giderme: [Windows › Sorun Giderme](../05-Windows/Sorun-Giderme.md)

---
Önceki: [🚀 Başlangıç](../00-Baslangic/README.md) · Sonraki: [🔌 Cisco](../02-Cisco/README.md)
