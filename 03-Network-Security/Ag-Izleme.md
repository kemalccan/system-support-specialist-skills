<sub>[🏠 Ana Sayfa](../README.md) › [Network Security](README.md) › Ağ İzleme</sub>

# Network İzleme (Ağ Trafiğini Görmek)

## Network İzleme Uygulamaları (Windows)
1. **Görev Yöneticisi** (`Ctrl+Shift+Esc`) → Performans → Ethernet/Wi-Fi: anlık bant genişliği
2. **Resource Monitor (Kaynak İzleyicisi)** (`resmon`) → Ağ sekmesi: hangi işlem hangi adrese bağlanıyor, TCP bağlantıları, Listening Ports
3. **netstat** (komut satırı, yönetici olarak):
   - `netstat -ano` --- tüm bağlantılar (TCP/UDP), yerel ve uzak adresler, durum ve işlem kimliği (PID)
   - `netstat -anob` --- ek olarak bağlantıyı açan programın adı (yönetici gerekir)
   - `netstat -anob 5` --- her 5 saniyede bir yenilenen liste
   - `netstat -b -f` --- program adı + uzak adreslerin FQDN (alan adı) hali
   - `tasklist /fi "PID eq 1234"` --- PID'in hangi işleme ait olduğunu bulma
4. **PowerShell:**
   - `Get-NetTCPConnection | Format-Table -Property State, LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess` --- listeleme
   - `Get-NetTCPConnection -State Listen` --- dinleyen portlar
   - `while ($true) {Get-NetTCPConnection | Format-Table -Property State, LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess; Start-Sleep -Seconds 5}` --- sürekli izleme (`Ctrl+C` ile durdur)
5. **Ağ İzleme Yazılımları:** Wireshark, GlassWire, NetLimiter, TCPView (Sysinternals)

## Wireshark
Wireshark açık kaynaklı paket analiz (packet capture) aracıdır. İndirme: https://www.wireshark.org/download.html (Windows'ta kurulum sırasında **Npcap** de kurulur.)

### Display Filter Örnekleri
| Filtre | Açıklama |
|---|---|
| `ip.addr == 192.168.1.10` | Kaynak **veya** hedefi bu IP olan paketler |
| `ip.src == 192.168.1.10` | Kaynağı bu IP olan paketler |
| `ip.dst == 192.168.1.10` | Hedefi bu IP olan paketler |
| `ip.src == 192.168.1.10 && tcp.port == 80` | Bu IP'den gelen HTTP trafiği |
| `ip.src == 192.168.1.10 && tcp` | Bu IP'den gelen tüm TCP |
| `ip.src == 192.168.1.10 && icmp` | Ping (ICMP) |
| `ip.src == 192.168.1.10 && udp` | UDP |
| `ip.src == 192.168.1.10 && frame.len > 500` | 500 byte'tan büyük frame'ler |
| `dns` | DNS sorguları |
| `dhcp` (eski sürüm: `bootp`) | DHCP DORA süreci |
| `arp` | ARP istek/cevapları |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Yeni bağlantı denemeleri (SYN) — port taraması tespiti |
| `tcp.analysis.retransmission` | Yeniden gönderilen paketler (ağ sorunu göstergesi) |
| `http.request` | HTTP istekleri |
| `tls.handshake.extensions_server_name contains "google"` | HTTPS'te ziyaret edilen site adı (SNI) |
| `!(arp or dns or icmp)` | Gürültüyü gizle |

> **Capture filter** (yakalama öncesi, BPF sözdizimi) farklıdır: `host 192.168.1.10`, `port 53`, `net 192.168.1.0/24`.
> Switch'li bir ağda Wireshark sadece kendi makinenizin trafiğini görür. Başka bir cihazın trafiği için switch'te **port mirroring (SPAN)** gerekir: `monitor session 1 source interface fa0/5` + `monitor session 1 destination interface fa0/24`.

## NetLimiter
Windows için uygulama bazlı bant genişliği izleme ve sınırlama aracıdır. Hangi programın ne kadar indirdiğini/yüklediğini gösterir ve program bazında hız limiti koyar.
- İndirme ve lisans: https://www.netlimiter.com/download
- Ücretsiz alternatif (sadece izleme): Resource Monitor, TCPView, GlassWire (ücretsiz sürüm)

## Diğer Araçlar
- **TCPView** (Microsoft Sysinternals): `netstat`'ın grafik ve canlı hali — https://learn.microsoft.com/sysinternals/downloads/tcpview
- **PRTG / Zabbix / LibreNMS**: SNMP ile switch/router/sunucu bant genişliği ve uptime izleme (kurumsal NMS)
- **iperf3**: iki nokta arası gerçek bant genişliği testi — `iperf3 -s` (sunucu), `iperf3 -c 192.168.1.10` (istemci)

---
<sub>İlgili: [Nmap](Nmap.md) · [Hping](Hping.md) · [Windows CLI](../05-Windows/Windows-CLI.md) · [Fortigate Troubleshooting (sniffer)](../04-Fortinet-Fortigate/Troubleshooting.md)</sub>
