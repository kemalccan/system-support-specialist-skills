<sub>[🏠 Ana Sayfa](../README.md) › [Network Security](README.md) › Hping</sub>

# hping3 - Paket Oluşturma ve Firewall Testi

> [!WARNING]
> hping3 ile yapılan testler **sadece kendi lab ortamınızda veya yazılı izniniz olan sistemlerde** yapılmalıdır. Yük/stres testi gibi kullanımlar hedef sistemi ve aradaki ağı etkileyebilir.

hping, ağ ve güvenlik testleri için kullanılan bir komut satırı aracıdır. TCP, UDP, ICMP ve RAW-IP protokollerinde **özel paketler** oluşturup gönderebilir. Güvenlik uzmanları, ağ yöneticileri ve penetrasyon test uzmanları tarafından tercih edilir.

## hping ile Yapılabilecek İşlemler
- **Paket Oluşturma ve Gönderme:** İstenen bayraklarla (SYN, ACK, FIN, RST...) TCP/UDP/ICMP paketleri oluşturma.
- **Port Kontrolü:** Belirli bir porta SYN gönderip SYN/ACK (açık) veya RST (kapalı) cevabına bakma.
- **Firewall Testi:** Güvenlik duvarının hangi paketlere nasıl tepki verdiğini (drop / reject) görme.
- **Traceroute:** ICMP'nin engellendiği yerlerde TCP/UDP ile yol izleme.
- **Ağ Yanıt Süresi:** ICMP engelliyse TCP ile "ping" atıp gecikmeyi ölçme.

## Örnek hping3 Komutları
| Komut | Açıklama |
|---|---|
| `hping3 -1 192.168.1.1` | ICMP echo request (klasik ping) |
| `hping3 -S -p 80 -c 3 192.168.1.1` | 80. porta 3 adet SYN paketi; `flags=SA` dönerse port açık, `flags=RA` dönerse kapalı |
| `hping3 -S -p 443 -c 3 192.168.1.1` | ICMP kapalı bir sunucuya TCP ile "ping" |
| `hping3 -A -p 80 -c 3 192.168.1.1` | ACK paketi: stateful firewall var mı testi (RST dönerse filtre yok) |
| `hping3 --traceroute -S -p 443 hedef.com` | TCP 443 ile traceroute |
| `hping3 -2 -p 53 -c 3 192.168.1.1` | UDP paketi |
| `hping3 --scan 20-25,80,443 -S 192.168.1.1` | Basit port taraması |

> Stres/yük testi gerekiyorsa bunu kontrollü bir lab'de ve uygun araçlarla (örn. `iperf3` bant genişliği için) yapın; Fortigate/IPS'in DoS politikalarını test etmek üretim ağında yapılmamalıdır.

## Kurulum
- **Linux (Debian/Ubuntu/Kali):** `sudo apt install hping3`
- **AlmaLinux/RHEL:** EPEL deposunda `sudo dnf install epel-release && sudo dnf install hping3` (paket mevcudiyeti sürüme göre değişebilir)
- **Windows:** Yerel bir sürümü yoktur. En kolay yol **WSL** (Windows Subsystem for Linux) ile Ubuntu kurup `apt install hping3` yapmaktır: `wsl --install` — bkz. https://learn.microsoft.com/windows/wsl/install
  > Eski yöntem Cygwin üzerinden kaynak koddan derlemekti (https://github.com/antirez/hping), ancak bakımı yapılmadığı için WSL önerilir.

---
<sub>İlgili: [Nmap](Nmap.md) · [Ağ İzleme (Wireshark)](Ag-Izleme.md) · [Fortigate Troubleshooting](../04-Fortinet-Fortigate/Troubleshooting.md)</sub>
