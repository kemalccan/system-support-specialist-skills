<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Temel Yapılandırma</sub>

# Cisco Switch / Router Temel Yapılandırma (Basic Configuration)

> Bu sayfadaki komutlar Cisco IOS / IOS-XE çalışan switch ve router'larda geçerlidir. Örneklerde `Switch` yazan yerlerde router için `Router` prompt'u görürsünüz, komutlar aynıdır.

## İçindekiler
1. [CISCO Kullanıcı Modları](#cisco-kullanıcı-modları)
2. [Hostname](#hostname)
3. [Banner MOTD](#ekrana-uyari-banner-motd)
4. [Enable Parolası](#enable-parolası)
5. [Kullanıcı Oluşturma](#kullanıcı-oluşturma)
6. [Konsol Hattı Güvenliği](#konsol-config-ve-kablosu-güvenlik-i̇şlemleri)
7. [Switch SVI (Management IP)](#switch-svi-ayarları)
8. [Genel Config Komutları](#swi̇tch-genel-config-kodları)
9. [SSH / VTY Hattı](#sshline-hattı-ayarları)
10. [Brute-force Koruması](#brute-force-saldırısını-önleme)
11. [Ayarları Kaydetme](#ayarları-sw-router-kayıt-etme)
12. [Show Komutları](#swi̇tch-show-komutları)

## CISCO Kullanıcı Modları
| Prompt | Mod | Nasıl girilir |
|---|---|---|
| `Switch>` | User EXEC Mode | Cihaza ilk bağlanınca |
| `Switch#` | Privileged EXEC Mode | `enable` (kısaca `en`) |
| `Switch(config)#` | Global Configuration Mode | `configure terminal` (kısaca `conf t`) |
| `Switch(config-if)#` | Interface Configuration Mode | `interface GigabitEthernet0/0` |
| `Switch(config-line)#` | Line Configuration Mode | `line console 0` / `line vty 0 4` |

- `enable` --- Privileged EXEC moda geçer
- `disable` --- Privileged EXEC moddan User EXEC moda döner
- `exit` --- Bir üst moda çıkar
- `end` veya `Ctrl+Z` --- Direkt Privileged EXEC moda (`#`) döner
- `do <komut>` --- Config modundayken show komutu çalıştırmak için. Örn: `Switch(config)#do show ip int brief`
- `?` --- O modda kullanılabilecek komutları listeler. `sh?` gibi yarım komutla da çalışır.
- `Tab` --- Komutu tamamlar.

## Hostname
- `Switch(config)#hostname DC-SW` --- Cihaz adını değiştirir.

## EKRANA UYARI (Banner MOTD)
- `Switch(config)#banner motd %Yetkisiz erisim yasaktir!%`
> `%` işareti ayraçtır (delimiter); başlangıç ve bitiş karakteri aynı olmalı, mesajın içinde bu karakter geçmemeli. Mesaj birden fazla satır olabilir.

## Enable Parolası:
- `Switch(config)#enable secret Cisco123!` --- enable parolası belirler (**önerilen**). Parola hash'lenerek saklanır.
- `Switch(config)#enable password cisco` --- eski yöntem, parola düz metin saklanır. `enable secret` tanımlıysa `enable password` **kullanılmaz**.
> Yeni IOS-XE sürümlerinde `enable algorithm-type scrypt secret <parola>` ile daha güçlü hash (type 9) kullanılabilir.

## Kullanıcı oluşturma:
- `Switch(config)#username kemalcan secret Cisco123!` --- kullanıcı ve şifre oluşturma (privilege 1)
- `Switch(config)#username admin privilege 15 secret Cisco123!` --- yönetici (privilege level 15) kullanıcı; SSH ile girince direkt `#` moduna düşer.
> `username ... password` yerine her zaman `username ... secret` kullanın; `password` düz metin (type 0/7) saklar.

## Konsol Config ve Kablosu Güvenlik İşlemleri:
- `Switch(config)#line console 0`
- `Switch(config-line)#password cisco` --- konsol (RS-232 / USB console) hattı parolası
- `Switch(config-line)#login` --- yukarıdaki hat parolasını sorar
- `Switch(config-line)#login local` --- hat parolası yerine yerel kullanıcı adı + parola sorar (`username` ile oluşturulan)
- `Switch(config-line)#exec-timeout 3 30` --- 3 dakika 30 saniye işlem olmazsa oturumu kapatır
- `Switch(config-line)#logging synchronous` --- log mesajları yazdığınız komutu bölmesin
- `Switch(config-line)#end`
> `exec-timeout 0 0` veya `no exec-timeout` zaman aşımını kaldırır. Üretim ortamında önerilmez.

## Switch SVI Ayarları:
Layer 2 switch'e uzaktan (SSH/Telnet) bağlanabilmek için bir VLAN arayüzüne (SVI - Switch Virtual Interface) IP verilir.
- `Switch>en`
- `Switch#conf t`
- `Switch(config)#interface vlan 1`
- `Switch(config-if)#ip address 192.168.1.11 255.255.255.0`
- `Switch(config-if)#no shutdown`
- `Switch(config-if)#exit`
- `Switch(config)#ip default-gateway 192.168.1.1` --- L2 switch'in başka ağlara cevap verebilmesi için
> Güvenlik için yönetim IP'si VLAN 1 yerine ayrı bir **Management VLAN** üzerinde olmalı. Bkz. [VLAN.md › Management VLAN](../02-Switching/VLAN.md#cli-vlan).
> Router'larda SVI yerine fiziksel arayüz veya `interface loopback 0` kullanılır.

## SWİTCH Genel Config Kodları:
- `Switch#clock set 15:54:00 24 October 2024` --- saati elle ayarla (Privileged EXEC modda)
- `Switch(config)#ntp server 192.168.1.1` --- saati NTP sunucusundan al (önerilen)
- `Switch(config)#clock timezone TRT 3` --- saat dilimi (Türkiye UTC+3)
- `Switch(config)#no ip domain-lookup` --- Yanlış yazılan komutları DNS adı sanıp sorgulamasını kapatır. Sorgu esnasında `Ctrl+Shift+6` ile de iptal edilebilir.
- `Switch(config)#service password-encryption` --- config içindeki düz metin parolaları (line, `enable password`) type 7 ile gizler.
> `service password-encryption` yapılmazsa `show run` çıktısında parolalar açık görünür. Type 7 **zayıf bir gizlemedir**, kolayca çözülebilir; asıl koruma için `secret` kullanın.

## SSH/LINE Hattı Ayarları:
SSH için 4 şart: **hostname** (varsayılan `Switch`/`Router` olmamalı), **ip domain-name**, **RSA anahtarı**, **yerel kullanıcı**.
- `Switch(config)#hostname DC-SW`
- `DC-SW(config)#ip domain-name kemalck.local` --- (yeni IOS'ta `ip domain name` de çalışır)
- `DC-SW(config)#username admin privilege 15 secret Cisco123!`
- `DC-SW(config)#crypto key generate rsa modulus 2048` --- RSA anahtarı üretir
- `DC-SW(config)#ip ssh version 2` --- SSHv2 (SSHv2 için en az 768 bit anahtar gerekir, 2048 önerilir)
- `DC-SW(config)#line vty 0 4` --- 5 eşzamanlı uzak bağlantı (0-4). Çoğu cihazda `line vty 0 15` ile 16 hat vardır.
- `DC-SW(config-line)#login local` --- yerel kullanıcı ile giriş
- `DC-SW(config-line)#transport input ssh` --- sadece SSH, Telnet kapalı
- `DC-SW(config-line)#exec-timeout 3 30`
- `DC-SW(config-line)#exit`
> Interaktif modda `crypto key generate rsa` yazıp `How many bits in the modulus [512]:` sorusuna `2048` da girebilirsiniz.
> Telnet şifrelenmez; parolalar ağda düz metin gider. `transport input telnet` sadece lab ortamında kullanılmalı.
> Not: Burada cisco cihazımıza RS-232 console portundan bağlandık, `interface vlan 1` yaratıp IP verdik, `line vty` hattını SSH ile girilecek şekilde açtık ve `enable secret` belirledik.

## Brute-force Saldırısını Önleme
- `DC-SW(config)#login block-for 300 attempts 5 within 60` --- 60 saniye içinde 5 başarısız denemede 300 saniye girişleri engeller (Quiet Mode).
- `DC-SW(config)#login quiet-mode access-class 10` --- (opsiyonel) Quiet Mode sırasında ACL 10'daki yönetim IP'lerine izin ver.
- `DC-SW(config)#login on-failure log` --- başarısız girişleri logla
- `DC-SW#show login` --- durumu gösterir

## Ayarları Sw-Router Kayıt Etme
- `Switch#copy running-config startup-config` --- RAM'deki çalışan config'i NVRAM'e kaydeder
- `Switch#write memory` veya kısaca `Switch#wr` --- aynı işlem
> Kaydetmezseniz cihaz yeniden başladığında tüm değişiklikler kaybolur.

## SWİTCH Teknolojisi Kullanım:
- `Switch#reload` --- cihazı yeniden başlatır (kaydedilmemiş değişiklik varsa sorar)
- `Switch#end` --- Privileged EXEC (`#`) ekranına döner
- `Switch>exit` veya `Switch>logout` --- cihazdan çıkış yapar
- `Switch#erase startup-config` --- kayıtlı config'i siler (fabrika ayarı için sonra `reload`)
- `Switch#delete flash:vlan.dat` --- switch'te VLAN veritabanını siler (tam sıfırlama için)

## SWİTCH SHOW Komutları:
- `Switch#show clock` --- Cihaz saatini görüyoruz
- `Switch#show running-config` --- Çalışan (RAM) config
- `Switch#show startup-config` --- Kayıtlı (NVRAM) config
- `Switch#show version` --- IOS sürümü, uptime, model, seri no
- `Switch#show ip interface brief` --- Portların IP ve up/down durumları
- `Switch#show interfaces status` --- (switch) port, VLAN, duplex, hız
- `Switch#show mac address-table` --- MAC adres tablosu (eski sürümlerde `show mac-address-table`)
- `Switch#clear mac address-table dynamic` --- dinamik MAC kayıtlarını temizler
- `Switch#show running-config | include username` --- kullanıcıları görmek
- `Switch#show ip ssh` --- SSH sürümü ve durumu
- `Switch#show ssh` --- aktif SSH oturumları
- `Switch#show users` --- bağlı kullanıcılar

---
<sub>İlgili: [CCNA Yol Haritası](../CCNA-Yol-Haritasi.md) · [Şifre Kurtarma](Sifre-Kurtarma.md) · [Network Hardening](../../03-Network-Security/Network-Hardening.md) · [Show Komutları](../05-Troubleshooting/Show-Komutlari.md)</sub>
