<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › CLI</sub>

# Fortigate CLI Komutları

> CLI'a erişim: GUI'de sağ üstteki **CLI Console** (`>_`) simgesi, SSH (`ssh admin@<FortiGate_IP>`) veya console kablosu.
> FortiOS CLI'da `config` → `edit` → `set` → `next` → `end` yapısı vardır. `end` yazınca ayarlar **kaydedilir** (Cisco'daki gibi ayrıca `wr` gerekmez). `abort` ile kaydetmeden çıkılır.

## Varsayılan Giriş
- Kullanıcı: `admin`, parola: **boş** (ilk girişte değiştirmek zorunlu).
- Varsayılan yönetim IP'si: `192.168.1.99` (modele göre MGMT veya internal port).

## Admin Parolası ve Trusted Host
```
config system admin
    edit admin
        set password <yeni-parola>
        set trusthost1 192.168.18.0 255.255.255.0
    next
end
```

## Port Yapılandırmaları
```
config system interface
    edit port2
        set mode static
        set ip 192.168.18.1 255.255.255.0
        set allowaccess ping https ssh      --- yönetim erişimi (WAN'da kapalı olmalı!)
        set role lan
        set alias LAN
        set status up                        --- portu up yapmak
    next
end
```
WAN portu (DHCP ile IP alan):
```
config system interface
    edit wan1
        set mode dhcp
        set allowaccess ping                 --- WAN'da yönetim protokolü açmayın
        set role wan
    next
end
```

## Default Route
```
config router static
    edit 1
        set dst 0.0.0.0 0.0.0.0
        set gateway 192.168.1.1
        set device wan1
    next
end
```

## Sistem Bilgisi ve Durum
- `ssh admin@<FortiGate_IP>` --- SSH ile bağlanma
- `get system status` --- sürüm, seri no, lisans, uptime, hostname
- `get system interface` --- portları detaylı inceleme
- `show system interface` --- yapılandırılmış port ayarları (sadece varsayılandan farklı olanlar)
- `get system interface physical` --- fiziksel (Layer 1) port durumları, hız, duplex
- `get router info routing-table all` --- routing tablosu
- `get system arp` --- ARP tablosu
- `get system performance status` --- CPU, RAM, session sayısı
- `diagnose sys top` --- işlem bazında CPU/RAM kullanımı (`q` ile çık)
- `get system ha status` --- HA durumu

## Yedekleme ve Geri Yükleme
- `execute backup config ftp <dosya_adi> <server_ip> <kullanici> <parola>` --- konfigürasyon yedeği alma (FTP)
- `execute backup config tftp <dosya_adi> <server_ip>` --- TFTP ile yedek
- `execute restore config ftp <dosya_adi> <server_ip> <kullanici> <parola>` --- konfigürasyon geri yükleme (cihaz yeniden başlar)
> GUI'den: sağ üst admin menüsü → **Configuration → Backup / Restore**. Yedeği şifreli almanız önerilir.

## Test Komutları
- `execute ping <hedef_ip>` --- ping
- `execute ping-options source <ip>` --- ping'in kaynak IP'sini belirleme (sonra `execute ping`)
- `execute traceroute <hedef_ip>` --- traceroute
- `execute telnet <ip> <port>` --- bir porta TCP bağlantı testi
- `execute nslookup name <alan_adi>` --- DNS çözümleme testi

## Saat ve NTP
- `execute date` / `execute time` --- sistem tarihi / saatini görmek
- `get system status | grep -i time` --- çıktıyı filtreleme (FortiOS CLI'da `| grep` desteklenir)
- `show system ntp` --- NTP yapılandırması
- `diagnose sys ntp status` --- NTP sunucularının senkronizasyon durumu

NTP değiştirmek:
```
config system ntp
    set ntpsync enable
    set type custom
    config ntpserver
        edit 1
            set server "0.tr.pool.ntp.org"
        next
        edit 2
            set server "1.tr.pool.ntp.org"
        next
    end
end
```
Saat dilimi (İstanbul):
```
config system global
    set timezone ?        --- önce listeyi görün, "Istanbul" satırındaki değeri yazın
end
```

## Diğer Kullanışlı Komutlar
- `config system global` → `set hostname FGT-IST` → `end` --- hostname
- `config system global` → `set admin-sport 8443` → `end` --- HTTPS yönetim portunu değiştirme
- `execute reboot` / `execute shutdown`
- `execute factoryreset` --- ⚠️ fabrika ayarlarına döner, tüm config silinir

---
<sub>İlgili: [Troubleshooting](Troubleshooting.md) · [İlk Kurulum](Ilk-Kurulum.md) · [Firewall Policy](Firewall-Policy-NAT-VIP.md)</sub>
