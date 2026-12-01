<sub>[🏠 Ana Sayfa](../README.md) › [Network Security](README.md) › Nmap</sub>

# Nmap - Port Tarama ve Ağ Keşfi

> [!WARNING]
> Port taraması **sadece yetkili olduğunuz** ağlarda ve sistemlerde yapılmalıdır. İzinsiz tarama birçok ülkede (Türkiye'de TCK 243-244 kapsamında değerlendirilebilir) suç teşkil edebilir ve kurumsal ağlarda IPS alarmı tetikler.

Nmap, açık kaynaklı ağ keşif ve güvenlik denetim aracıdır. İndirme (Windows için Zenmap arayüzü ile): https://nmap.org/download.html

## Temel Komutlar
| Komut | Açıklama |
|---|---|
| `nmap 192.168.1.10` | En yaygın 1000 TCP portu tarar |
| `nmap -p- 127.0.0.1` | Tüm 65535 TCP portunu tarar |
| `nmap -p 22,80,443 192.168.1.10` | Belirli portlar |
| `nmap -p 1-1024 192.168.1.10` | Port aralığı |
| `nmap -sn 192.168.1.0/24` | Ping taraması: ağda hangi cihazlar açık (port taramaz) |
| `nmap -sS 192.168.1.10` | SYN (half-open) tarama — yönetici/root gerekir, varsayılan |
| `nmap -sT 192.168.1.10` | TCP connect tarama — yetki gerekmez |
| `nmap -sU -p 53,161 192.168.1.10` | UDP tarama (yavaştır) |
| `nmap -sV 192.168.1.10` | Açık portlardaki servis ve sürüm tespiti |
| `nmap -O 192.168.1.10` | İşletim sistemi tahmini |
| `nmap -A 192.168.1.10` | -O, -sV, script ve traceroute birlikte (agresif) |
| `nmap -Pn 192.168.1.10` | Ping'e cevap vermeyen (firewall'lu) host'u yine de tara |
| `nmap -T4 ...` | Hız şablonu (T0 en yavaş - T5 en hızlı) |
| `nmap --top-ports 100 192.168.1.10` | En yaygın 100 port |
| `nmap -oN sonuc.txt ...` | Sonucu dosyaya yaz |
| `nmap --script vuln 192.168.1.10` | NSE zafiyet scriptleri (dikkatli kullanın) |

## Port Durumları
- **open:** Servis dinliyor
- **closed:** Port erişilebilir ama dinleyen servis yok (RST döner)
- **filtered:** Firewall paketleri düşürüyor, cevap yok
- **open|filtered:** UDP'de sık görülür, karar verilemedi

## Sistem Destek Uzmanı İçin Kullanım Örnekleri
- Yeni kurulan sunucuda sadece gerekli portlar mı açık? → `nmap -sV <sunucu>`
- Fortigate WAN arayüzünde yönetim portları dışarıya kapalı mı? → dışarıdan `nmap -Pn -p 22,80,443,8443 <public-ip>`
- Ağdaki bilinmeyen cihazları bulmak → `nmap -sn 192.168.1.0/24`
- RDP (3389) açık bırakılmış makineler → `nmap -p 3389 --open 192.168.1.0/24`

---
<sub>İlgili: [Portlar ve Protokoller](../01-Network-Temelleri/09-Portlar-ve-Protokoller.md) · [Hping](Hping.md) · [Ağ İzleme](Ag-Izleme.md)</sub>
