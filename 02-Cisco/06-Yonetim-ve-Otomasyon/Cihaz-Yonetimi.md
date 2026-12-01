<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Cihaz Yönetimi</sub>

# Cisco Cihaz Yönetimi: NTP, Syslog, SNMP, Yedekleme, IOS Güncelleme, SPAN

Kavramlar için: [Ağ Yönetimi ve İzleme](../../01-Network-Temelleri/15-Ag-Yonetimi-ve-Izleme.md)

## NTP
```
Switch(config)# clock timezone TRT 3 0
Switch(config)# ntp server 192.168.1.1 prefer
Switch(config)# ntp server 0.tr.pool.ntp.org              --- DNS çözümlemesi için "ip name-server" tanımlı olmalı
Switch(config)# ntp source vlan 99                        --- NTP isteklerinin kaynak arayüzü
Switch(config)# service timestamps log datetime msec localtime show-timezone
Switch(config)# service timestamps debug datetime msec localtime show-timezone
```
NTP kimlik doğrulama (opsiyonel):
```
Switch(config)# ntp authentication-key 1 md5 NtpKey123
Switch(config)# ntp trusted-key 1
Switch(config)# ntp authenticate
Switch(config)# ntp server 192.168.1.1 key 1
```
Router'ı NTP sunucusu yapmak: `Router(config)# ntp master 3` (dış kaynağa ulaşamıyorsa kendi saatini stratum 3 olarak sunar; sadece lab/izole ağ).
- `show ntp status` --- "Clock is synchronized" görülmeli
- `show ntp associations` --- `*` = senkronize olunan sunucu
- `show clock detail`

## Syslog
```
Switch(config)# logging host 192.168.1.50                 --- syslog sunucusu
Switch(config)# logging trap informational                --- sunucuya gönderilecek seviye (0-6)
Switch(config)# logging source-interface vlan 99
Switch(config)# logging buffered 64000 warnings           --- cihaz belleğinde tutulan log
Switch(config)# no logging console                        --- (opsiyonel) konsolu loglarla boğmamak için
Switch(config)# logging origin-id hostname
```
- `show logging` --- yerel log tamponu
- Seviyeler: [Syslog seviyeleri](../../01-Network-Temelleri/15-Ag-Yonetimi-ve-Izleme.md#syslog)

Config değişikliklerini loglamak (kim, ne zaman, hangi komut):
```
Switch(config)# archive
Switch(config-archive)# log config
Switch(config-archive-log-cfg)# logging enable
Switch(config-archive-log-cfg)# notify syslog contenttype plaintext
Switch(config-archive-log-cfg)# hidekeys
```

## SNMP
### SNMPv2c (sadece okuma, ACL ile kısıtlı)
```
Switch(config)# access-list 20 permit host 192.168.1.60   --- izleme sunucusu
Switch(config)# snmp-server community Gizli!RO ro 20     --- "public" kullanmayın
Switch(config)# snmp-server location Istanbul-MDF-Kabin1
Switch(config)# snmp-server contact it@kemalck.com
```
### SNMPv3 (önerilen - authPriv)
```
Switch(config)# snmp-server view TUMU iso included
Switch(config)# snmp-server group IZLEME v3 priv read TUMU access 20
Switch(config)# snmp-server user prtg IZLEME v3 auth sha AuthParola123 priv aes 128 PrivParola123
Switch(config)# snmp-server host 192.168.1.60 version 3 priv prtg
Switch(config)# snmp-server enable traps linkdown linkup config
```
- `show snmp user` / `show snmp group`
- SNMPv3 kullanıcıları güvenlik nedeniyle `show running-config` içinde **görünmez**.

## Config Yedekleme ve Geri Yükleme
```
Switch# copy running-config startup-config                       --- yerel kayıt
Switch# copy running-config tftp:                                --- TFTP sunucusuna (sorar: IP, dosya adı)
Switch# copy running-config scp://admin@192.168.1.50/SW1.cfg     --- SCP ile şifreli (önerilen)
Switch# copy tftp: running-config                                --- geri yükleme (mevcut config ile BİRLEŞTİRİR)
Switch# configure replace flash:SW1-yedek.cfg                    --- config'i tamamen değiştirir (IOS-XE / destekleyen sürümler)
Switch# show archive                                             --- archive ile otomatik yedekler
```
Otomatik periyodik yedek:
```
Switch(config)# archive
Switch(config-archive)# path tftp://192.168.1.50/$h-$t           --- $h hostname, $t zaman
Switch(config-archive)# write-memory                             --- her "wr"de yedek al
Switch(config-archive)# time-period 1440                         --- 24 saatte bir
```
> Windows'ta ücretsiz TFTP sunucusu: Tftpd64. Merkezi ve sürümlü yedek için: Oxidized, Unimus → [Ağ Yönetimi](../../01-Network-Temelleri/15-Ag-Yonetimi-ve-Izleme.md#config-yedekleme)
> Güvenli değişiklik: `reload in 10` → değişiklik → erişim varsa `reload cancel`.

## IOS / IOS-XE Güncelleme
1. **Hazırlık:** Cisco Software Download'dan önerilen (⭐ "Suggested") sürümü indirin (geçerli destek sözleşmesi gerekir). Release notes'u ve yükseltme yolunu okuyun. **Config yedeği alın.**
2. Flash alanını kontrol edin: `show flash:` / `dir flash:` · Mevcut sürüm: `show version`
3. İmajı kopyalayın: `copy tftp://192.168.1.50/c2960x-universalk9-mz.152-7.E10.bin flash:` (veya `scp:`)
4. Bütünlük kontrolü: `verify /md5 flash:<dosya>` → Cisco sitesindeki MD5/SHA ile karşılaştırın.
5. **Klasik IOS (2960 vb.):** `boot system flash:<yeni-imaj.bin>` → `write memory` → `reload`
6. **IOS-XE install mode (9200/9300 vb.):** `install add file flash:<dosya.bin> activate commit` (cihaz kendini yeniden başlatır)
7. Doğrulama: `show version`, `show boot`. Eski imajı yer açmak için silin: `delete flash:<eski.bin>` (IOS-XE: `install remove inactive`).
> Stack'lerde tüm üyeler aynı sürüme yükseltilir. Bakım penceresinde yapın; konsol erişiminiz olsun.

## SPAN (Port Mirroring)
Bir portun trafiğini analiz için başka bir porta (Wireshark çalışan PC) kopyalar.
```
Switch(config)# monitor session 1 source interface gi0/5 both       --- izlenecek port (rx, tx, both)
Switch(config)# monitor session 1 source vlan 10                     --- veya bir VLAN
Switch(config)# monitor session 1 destination interface gi0/24       --- Wireshark PC'nin portu
Switch# show monitor session 1
Switch(config)# no monitor session 1                                 --- işiniz bitince kaldırın
```
- Destination port normal trafik taşımaz (sadece kopyalanan trafiği gönderir).
- Başka switch'teki porta göndermek için **RSPAN** (özel VLAN) veya **ERSPAN** (IP üzerinden).
→ [Wireshark](../../03-Network-Security/Ag-Izleme.md#wireshark)

## AAA ve Merkezi Kimlik Doğrulama (TACACS+/RADIUS)
Yönetici girişlerini yerel kullanıcılar yerine merkezi sunucu (Cisco ISE, Windows NPS, FreeRADIUS) üzerinden yapmak:
```
Switch(config)# aaa new-model
Switch(config)# radius server NPS1
Switch(config-radius-server)# address ipv4 192.168.1.20 auth-port 1812 acct-port 1813
Switch(config-radius-server)# key RadiusSecret!
Switch(config)# aaa group server radius NPS-GRUP
Switch(config-sg-radius)# server name NPS1
Switch(config)# aaa authentication login default group NPS-GRUP local    --- RADIUS çalışmazsa yerel kullanıcıya düş
Switch(config)# aaa authorization exec default group NPS-GRUP local
```
> ⚠️ `aaa new-model` girildiği anda giriş yöntemleri değişir; **önce yerel bir privilege 15 kullanıcı oluşturun** ve ikinci bir oturumu açık tutarak test edin, yoksa kendinizi kilitleyebilirsiniz.
> NPS tarafı: [NPS / RADIUS](../../06-Windows-Server/03-Roller/NPS-RADIUS.md)

## Diğer Yönetim Komutları
- `show tech-support` --- TAC desteği için tüm bilgiler (çok uzun; `| redirect flash:tech.txt`)
- `show environment all` --- sıcaklık, fan, PSU
- `show inventory` --- seri numaraları
- `show license summary` --- (IOS-XE) lisans durumu, Smart Licensing
- `terminal monitor` --- SSH oturumunda log mesajlarını görmek

---
<sub>İlgili: [Network Hardening](../../03-Network-Security/Network-Hardening.md) · [Temel Yapılandırma](../01-Temel-Yapilandirma/SW-BASIC-CONFIG.md) · [Network Automation](Network-Automation.md)</sub>
