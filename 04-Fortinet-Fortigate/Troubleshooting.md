<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › Troubleshooting</sub>

# Fortigate Troubleshooting

## Sorun Giderme Sırası
1. **Fiziksel / arayüz:** `get system interface physical` → link up mı, hız/duplex doğru mu?
2. **Routing:** `get router info routing-table all` → hedefe route var mı? `get router info routing-table details <hedef_ip>`
3. **Policy:** Trafik doğru policy'ye eşleşiyor mu? (Policy Lookup, `debug flow`)
4. **NAT / VIP:** NAT açık/kapalı doğru mu? VIP doğru mu?
5. **Security profile:** AV/Web Filter/IPS/App Control engelliyor mu? (Log & Report → Security Events)
6. **Logs:** **Log & Report → Forward Traffic** → ilgili IP ile filtreleyin, "Policy ID" ve "Action" sütunlarına bakın.

## Packet Sniffer
Fortigate üzerinde Wireshark/tcpdump benzeri paket yakalama:
```
diagnose sniffer packet <arayüz> '<filtre>' <verbose> <sayı> <zaman>
```
| Örnek | Açıklama |
|---|---|
| `diagnose sniffer packet any 'host 192.168.10.50' 4` | Tüm arayüzlerde bu host'un trafiği, arayüz adıyla |
| `diagnose sniffer packet any 'host 192.168.10.50 and icmp' 4 20` | Sadece ICMP, 20 paket |
| `diagnose sniffer packet wan1 'port 443' 4 50 l` | wan1'de 443, 50 paket, tarih/saat ile |
| `diagnose sniffer packet any 'host 8.8.8.8 and port 53' 6` | Verbose 6: paket içeriği (hex) — Wireshark'a aktarılabilir |
- Filtre sözdizimi tcpdump (BPF) ile aynıdır. `Ctrl+C` ile durdurulur.
- Paket LAN'dan gelip WAN'dan **çıkmıyorsa** → policy/route sorunu. WAN'dan çıkıp cevap **gelmiyorsa** → karşı taraf/ISS.
- GUI: **Network → Diagnostics → Packet Capture** (7.4+), pcap olarak indirilebilir.

## Debug Flow
Paketin Fortigate içinde hangi aşamada neden düştüğünü gösterir (route lookup, policy, NAT):
```
diagnose debug reset
diagnose debug flow filter clear
diagnose debug flow filter addr 192.168.10.50
diagnose debug flow filter proto 1          --- 1=ICMP, 6=TCP, 17=UDP
diagnose debug flow show function-name enable
diagnose debug console timestamp enable
diagnose debug flow trace start 20
diagnose debug enable
```
(Test trafiğini oluşturun, örn. ping)
```
diagnose debug disable
diagnose debug reset
```
Çıktıda arayacaklarınız:
- `find a route: ... via wan1` --- route bulundu
- `Denied by forward policy check (policy 0)` --- **hiçbir policy eşleşmedi** (implicit deny)
- `Allowed by Policy-3` --- 3 numaralı policy eşleşti
- `SNAT 192.168.10.50->203.0.113.5` --- NAT yapıldı
- `reverse path check fail, drop` --- dönüş yolu (route) yanlış/eksik

> ⚠️ Debug komutları CPU kullanır; yoğun cihazlarda mutlaka filtre kullanın ve işiniz bitince `diagnose debug disable` yapın.

## Session Tablosu
- `diagnose sys session filter clear`
- `diagnose sys session filter src 192.168.10.50`
- `diagnose sys session list` --- eşleşen oturumlar (policy ID, NAT, süre)
- `diagnose sys session clear` --- ⚠️ filtre yoksa **tüm** oturumları siler (tüm bağlantılar kopar)

## Diğer Faydalı Komutlar
- `get system performance status` --- CPU, memory, session sayısı
- `diagnose sys top 2 20` --- en çok kaynak kullanan işlemler
- `diagnose hardware deviceinfo nic wan1` --- NIC detayları, hata sayaçları
- `execute log filter category 0` + `execute log display` --- CLI'dan trafik logları
- `diagnose test application dnsproxy 7` --- DNS proxy önbelleği
- `diagnose autoupdate versions` --- FortiGuard imza sürümleri ve lisans durumu
- `execute update-now` --- FortiGuard güncellemesini tetikle

## Kaynak
- FortiOS Administration Guide → *Troubleshooting* bölümü ("Debugging the packet flow", "Performing a sniffer trace"): https://docs.fortinet.com/product/fortigate
- Fortinet Community Technical Tips (arama: "debug flow", "sniffer"): https://community.fortinet.com

---
<sub>İlgili: [CLI](CLI.md) · [VPN](VPN.md) · [Ağ İzleme (Wireshark)](../03-Network-Security/Ag-Izleme.md)</sub>
