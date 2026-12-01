<sub>[🏠 Ana Sayfa](../README.md) › Network Security</sub>

# 🛡️ Network Security

Network cihazlarını sıkılaştırma, ağ trafiğini izleme ve güvenlik testleri.

| Sayfa | Konu |
|---|---|
| [Network Hardening](Network-Hardening.md) | Switch/router sıkılaştırma kontrol listesi (güvenli giriş, port güvenliği, VLAN hopping, gereksiz servisler, loglama) |
| [Ağ İzleme](Ag-Izleme.md) | netstat, Resource Monitor, PowerShell, Wireshark filtreleri, NetLimiter |
| [Nmap](Nmap.md) | Port tarama ve ağ keşfi |
| [Hping](Hping.md) | Paket oluşturma, firewall testi |

## Bu Konuyla İlgili Diğer Bölümler
- Layer 2 güvenlik uygulamaları: [Cisco › Switch Security](../02-Cisco/04-Guvenlik/SECURITY.md)
- Erişim listeleri: [Cisco › ACL](../02-Cisco/04-Guvenlik/ACL.md)
- Firewall / UTM: [Fortinet Fortigate](../04-Fortinet-Fortigate/README.md)
- Windows tarafı: [GPO](../06-Windows-Server/02-Active-Directory/GPO.md) · [RDP güvenliği](../06-Windows-Server/03-Roller/RDP.md)

## Temel Güvenlik Prensipleri
- **Least Privilege (En az yetki):** Kullanıcı ve servislere sadece ihtiyaç duydukları kadar yetki.
- **Defense in Depth (Katmanlı savunma):** Firewall + switch güvenliği + endpoint + yedekleme birlikte.
- **Segmentasyon:** VLAN ve firewall politikalarıyla ağı bölmek (kullanıcı, sunucu, yönetim, misafir, IoT/kamera).
- **Loglama ve izleme:** Görmediğiniz şeyi koruyamazsınız; NTP + merkezi log.
- **Yedekleme:** Ransomware'e karşı son savunma hattı → [3-2-1 Kuralı](../08-Yedekleme-Veeam/README.md#3-2-1-yedekleme-kuralı)

---
<p align="center">
<a href="../02-Cisco/README.md"><img src="https://img.shields.io/badge/%C3%96nceki-Cisco-1b8ae6?style=flat-square" alt="Önceki Cisco"></a>
<a href="../README.md"><img src="https://img.shields.io/badge/Ana-Sayfa-24292f?style=flat-square" alt="Ana Sayfa"></a>
<a href="../04-Fortinet-Fortigate/README.md"><img src="https://img.shields.io/badge/Sonraki-Fortinet_Fortigate-d1242f?style=flat-square" alt="Sonraki Fortinet Fortigate"></a>
</p>
