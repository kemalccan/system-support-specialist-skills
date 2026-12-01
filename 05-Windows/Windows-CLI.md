<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Windows CLI</sub>

# Windows Komutları (CMD)

> Komutların çoğu normal CMD'de çalışır; ⚡ işaretliler **yönetici olarak** çalıştırılmalıdır. Bir komutun yardımı için: `komut /?`

## Ağ (Network) Komutları
- `ipconfig` --- IP, subnet mask, default gateway
- `ipconfig /all` --- tüm IP / DNS / DHCP / MAC yapılandırma bilgileri
- `ipconfig /release` --- DHCP'den alınan IP'yi bırakır
- `ipconfig /renew` --- DHCP'den yeni IP ister
- `ipconfig /flushdns` --- DNS önbelleğini (cache) temizler
- `ipconfig /displaydns` --- DNS önbelleğindeki (daha önce çözümlenmiş) kayıtları gösterir
- `ipconfig /registerdns` ⚡ --- bilgisayarın DNS kaydını (A/PTR) DNS sunucusuna yeniden kaydeder
- `ping 192.168.0.1` --- ICMP ile erişilebilirlik testi (`-t` sürekli, `-n 10` 10 paket)
- `ping -l 1500 192.168.0.1` --- 1500 byte veri ile ping
- `ping -f -l 1472 192.168.0.1` --- parçalama (fragment) yapmadan MTU testi (1472 + 28 byte başlık = 1500)
- `tracert google.com` --- hedefe giden yoldaki router'ları (hop) listeler. Sayfa yavaş açılıyorsa hangi durağın yavaşlattığını bulmak için kullanılır.
- `tracert -d google.com` --- isim çözümlemesi yapmadan, daha hızlı
- `pathping google.com` --- tracert + her hop'ta paket kaybı ve gecikme istatistiği (birkaç dakika sürer)
- `nslookup google.com` --- alan adını IP'ye çözer (DNS sorgusu)
- `nslookup google.com 8.8.8.8` --- belirli bir DNS sunucusuna sor
- `nslookup -type=mx kemalck.com` --- belirli kayıt türünü sorgula (A, AAAA, MX, TXT, NS, SOA, CNAME, SRV)
- `nslookup -type=srv _ldap._tcp.dc._msdcs.kemalck.local` --- domain controller'ları bulma (AD DNS testi)
- `arp -a` --- ARP tablosu: IP adreslerine karşılık gelen MAC adresleri
- `arp -d *` ⚡ --- ARP tablosunu temizler
- `netstat -ano` --- tüm bağlantılar + PID
- `netstat -r` --- **routing (yönlendirme) tablosu** (`route print` ile aynı)
- `route print` --- routing tablosu
- `route add 10.10.0.0 mask 255.255.0.0 192.168.1.254` ⚡ --- geçici statik route (`-p` ile kalıcı)
- `getmac /v` --- ağ kartlarının MAC adresleri
- `netsh interface show interface` --- ağ bağlantılarını listeler
- `netsh interface set interface "Ethernet" admin=enable` ⚡ --- belirli bir bağlantıyı etkinleştirme
- `netsh interface set interface "Ethernet" admin=disable` ⚡ --- devre dışı bırakma
- `netsh interface ip set address "Ethernet" static 192.168.1.50 255.255.255.0 192.168.1.1` ⚡ --- statik IP verme
- `netsh interface ip set address "Ethernet" dhcp` ⚡ --- DHCP'ye geri alma
- `netsh interface ip set dns "Ethernet" static 192.168.1.10` ⚡ --- DNS sunucusu
- `netsh wlan show profiles` --- kayıtlı Wi-Fi profilleri
- `netsh wlan show profile name="WiFiAdi" key=clear` ⚡ --- kayıtlı Wi-Fi parolasını görmek
- `netsh winsock reset` ⚡ --- Winsock kataloğunu sıfırlar (internet var ama tarayıcı açmıyor gibi sorunlarda, yeniden başlatma gerekir)
- `netsh int ip reset` ⚡ --- TCP/IP yığınını sıfırlar
- `curl ifconfig.me` veya `curl ip.sb` --- dış (**public**) IP adresini öğrenme
- `telnet 192.168.1.10 443` --- porta TCP bağlantı testi (Telnet Client özelliği kurulu olmalı); PowerShell alternatifi: `Test-NetConnection 192.168.1.10 -Port 443`

## Sistem Komutları
- `winver` --- Windows sürümünü (version/build) gösterir
- `systeminfo` --- detaylı Windows sürümü, kurulum tarihi, son açılış, RAM, domain, yüklü güncellemeler
- `hostname` --- bilgisayar adı
- `whoami` / `whoami /groups` --- oturum açan kullanıcı ve grupları
- `set` --- ortam değişkenleri (`set logonserver` → kullanıcının doğrulandığı DC)
- `tasklist` / `taskkill /PID 1234 /F` --- işlemleri listele / zorla kapat
- `shutdown /r /t 0` --- hemen yeniden başlat; `shutdown /s /t 0` kapat; `shutdown /a` iptal
- `sfc /scannow` ⚡ --- bozuk sistem dosyalarını onarır
- `DISM /Online /Cleanup-Image /RestoreHealth` ⚡ --- Windows imajını onarır (sfc'den önce çalıştırılması önerilir)
- `chkdsk C: /f` ⚡ --- disk hatalarını kontrol eder (sistem diskinde yeniden başlatmada çalışır)
- `powercfg /batteryreport` --- dizüstü pil sağlık raporu (HTML)
- `wmic bios get serialnumber` --- seri numarası (WMIC kullanımdan kaldırılıyor; PowerShell: `Get-CimInstance Win32_BIOS | Select SerialNumber`)

## Group Policy
- `gpupdate /force` --- GPO'ları hemen uygula
- `gpresult /r` --- uygulanan GPO'ları görme
- `gpresult /r /scope computer` --- sadece bilgisayar politikaları
- `gpresult /h C:\gpo_report.html` ⚡ --- detaylı HTML GPO raporu
- `rsop.msc` --- uygulanan politikaların grafik görünümü

## Kısayollar (Win + R)
| Komut | Açılan |
|---|---|
| `mstsc` | Uzak Masaüstü (RDP) istemcisi |
| `ncpa.cpl` | Ağ bağlantıları |
| `appwiz.cpl` | Programlar ve Özellikler (program kaldırma) |
| `optionalfeatures` | Windows özelliklerini aç/kapat (Hyper-V, Telnet Client, .NET 3.5...) |
| `sysdm.cpl` | Sistem Özellikleri (bilgisayar adı, domain'e alma, uzak masaüstü) |
| `devmgmt.msc` | Aygıt Yöneticisi |
| `diskmgmt.msc` | Disk Yönetimi |
| `compmgmt.msc` | Bilgisayar Yönetimi |
| `services.msc` | Hizmetler |
| `eventvwr.msc` | Olay Görüntüleyicisi |
| `lusrmgr.msc` | Yerel kullanıcılar ve gruplar (Pro/Enterprise) |
| `gpedit.msc` | Yerel Grup İlkesi (Pro/Enterprise) |
| `regedit` | Kayıt Defteri |
| `taskmgr` | Görev Yöneticisi |
| `resmon` | Kaynak İzleyicisi |
| `perfmon` | Performans İzleyicisi |
| `msinfo32` | Sistem Bilgisi |
| `cleanmgr` | Disk Temizleme |
| `control printers` | Yazıcılar |
| `certmgr.msc` | Kullanıcı sertifikaları |
| `wf.msc` | Gelişmiş Güvenlik Özellikli Windows Defender Güvenlik Duvarı |
| `shell:startup` | Başlangıç klasörü |

## Windows 11 Kurulumunda Microsoft Hesabı / İnternet Olmadan Devam Etme
- Eskiden kurulumda `Shift + F10` ile komut satırı açılıp `oobe\bypassnro` yazılarak yerel hesapla devam edilebiliyordu.
- ⚠️ Microsoft, `bypassnro.cmd` betiğini 2025'ten itibaren yeni Windows 11 sürümlerinden (Insider 26200.5516 ve 24H2/25H2 güncel imajlar) **kaldırmıştır**. Sürüme göre çalışmayabilir.
- Kurumsal ortamlarda önerilen yöntem: **Windows 11 Pro/Enterprise'da "Domain'e katıl / İş veya okul için ayarla"** seçeneği, **otomatik yanıt dosyası (autounattend.xml)** veya **Windows Autopilot / Intune** ile kurulum.

## Kayıt Defteri Yolları (Sık Kullanılan)
- `HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\Windows\Explorer` --- Explorer politikaları (bkz. [Web Arama Kapatma](Web-Arama-Kapatma.md))
- `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` --- tüm kullanıcılar için açılışta çalışan programlar
- `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` --- mevcut kullanıcı için açılış programları

## Kaynak
- Microsoft - Windows Commands: https://learn.microsoft.com/windows-server/administration/windows-commands/windows-commands
- DonanımHaber - Windows CMD komutları: https://www.donanimhaber.com/windows-cmd-komutlari-ve-kodlari--160039

---
<sub>İlgili: [PowerShell](PowerShell.md) · [Sorun Giderme](Sorun-Giderme.md) · [Ağ İzleme](../03-Network-Security/Ag-Izleme.md) · [Windows Server Komutları](../06-Windows-Server/README.md#server-komutları)</sub>
