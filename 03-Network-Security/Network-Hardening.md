<sub>[🏠 Ana Sayfa](../README.md) › [Network Security](README.md) › Network Hardening</sub>

# Network Cihazları için Hardening / Sıkılaştırma

Bu kontrol listesi Cisco switch/router'lar için yazılmıştır; mantığı tüm network cihazlarına (Fortigate, HP/Aruba, Huawei vb.) uygulanabilir. Komutların detaylı uygulamaları ilgili sayfalara linklidir.

## 1. Güncelleme - Güncel Kalmak
- IOS / IOS-XE sürüm güncellemeleri, şifreleme algoritmalarının güncelliği ve yayınlanan güvenlik güncelleştirmelerinin (Cisco Security Advisories) takip edilip yüklenmesi.
- End-of-Life (EoL) olmuş cihazların envanterinin tutulup yenileme planı yapılması.
- Kaynak: https://sec.cloudapps.cisco.com/security/center/publicationListing.x

## 2. Güvenli Giriş
Güvenli giriş yöntemlerinin oluşturulması.
- Enable / SSH / console - tüm parolaların farklılaştırılması ve güçlü olması
- `enable password` yerine `enable secret` kullanılması
- `Switch(config)# login block-for 600 attempts 3 within 60` --- 60 saniyede 3 başarısız denemede 600 saniye girişleri kapatma (brute-force koruması)
- `Switch(config)# crypto key generate rsa modulus 2048` --- SSH için 2048 bit (veya üstü) RSA anahtarı ile daha güçlü şifreleme
- `Switch(config)# ip domain-name kemalck.local` --- SSH için domain belirlenmesi
- `Switch(config)# ip ssh version 2` --- SSHv2 kullanılması
- `Switch(config)# username kemalcan privilege 15 secret <güçlü-parola>` --- SSH için standart admin hesapları dışında kişiye özel kullanıcı oluşturulması
- `Switch(config-line)# transport input ssh` --- sadece SSH kullanılması, Telnet'in kapatılması
- `Switch(config)# line vty 0 15` --- 16 eşzamanlı uzak oturum hattı vardır; kullanılmayan hatlar `transport input none` ile kapatılarak sadece ihtiyaç kadar hat açık bırakılabilir
- `Switch(config-line)# exec-timeout 3 30` --- VTY hattı için boşta kalma süresi (SSH/Telnet zaman aşımı)
- ACL ile sadece belirli adreslerin/cihazların yönetim erişimine izin verilmesi --- [ACL for VTY](../02-Cisco/04-Guvenlik/SECURITY.md#9-acl-for-vty-interfaces)
- Mümkünse merkezi kimlik doğrulama (AAA - TACACS+ / RADIUS) kullanılması
- `Switch(config)# security passwords min-length 10` --- minimum parola uzunluğu
- `Switch(config)# service password-encryption` --- config'teki düz metin parolaları gizleme

Detay: [Temel Yapılandırma](../02-Cisco/01-Temel-Yapilandirma/SW-BASIC-CONFIG.md)

## 3. Port Güvenliği
- `Switch(config)# interface range fa0/1 - 3` → `Switch(config-if-range)# shutdown` --- kullanılmayan portların kapatılması ve BlackHole VLAN'a (999) alınması
- **MAC flooding** saldırısını önlemek ve yetkisiz cihaz bağlanmasını engellemek için porttaki MAC sayısını sınırlamak veya belirli MAC adreslerine izin vermek: `Switch(config-if)# switchport port-security maximum 2`
- Yetkisiz kişinin bağlanması halinde portun kapatılması: `Switch(config-if)# switchport port-security` + `Switch(config-if)# switchport port-security violation shutdown`
> Gerçek bir **NAC (Network Access Control)** için 802.1X + RADIUS (örn. Cisco ISE, FortiNAC, Windows NPS) kullanılır; port-security MAC tabanlıdır ve MAC adresi taklit edilebilir.
- DTP'nin kapatılması, trunk'ların elle yapılandırılması: `switchport mode access` / `switchport nonegotiate`

Detay: [Switch Security › Port Security](../02-Cisco/04-Guvenlik/SECURITY.md#8-port-security)

## 4. VLAN Hopping Önlemleri ve Native VLAN
- Native VLAN'ı değiştirerek trunk hatları üzerinde VLAN 1 kullanımını kapatıyoruz; native VLAN'da hiçbir kullanıcı olmamalı: `Switch(config-if)# switchport trunk native vlan 99`
- `Switch(config)# vlan dot1q tag native` --- (destekleyen modellerde) native VLAN trafiğini de tag'leyerek double-tagging saldırısını engeller
- Tüm portlarda DTP kapatma (yukarıda)

Detay: [Switch Security › VLAN Hopping](../02-Cisco/04-Guvenlik/SECURITY.md#4-vlan-hopping-attack-prevention)

## 5. VTP (VLAN Trunking Protocol)
- VTP'nin transparent moda alınması (veya VTPv3 kullanılması), VLAN'ların elle girilmesi. Yanlış revision numaralı bir switch tüm VLAN veritabanını silebilir. `Switch(config)# vtp mode transparent`

Detay: [VLAN › VTP](../02-Cisco/02-Switching/VLAN.md#vtp-vlan-trunking-protocol)

## 6. Kullanılmayan Servislerin Kapatılması
- **CDP:** `Switch(config)# no cdp run` --- CDP, Cisco cihazlarının birbirlerini tanımak için kullandığı servis; model, IOS sürümü ve IP bilgisini ifşa eder. (Tüm cihazda kapatmak yerine sadece kullanıcı portlarında `no cdp enable` de yapılabilir.)
- **LLDP:** `Switch(config)# no lldp run` --- LLDP, CDP'ye benzer standart (IEEE 802.1AB) bir protokoldür ve cihazların birbirini keşfetmesine yardımcı olur. Bu protokol de bilgi ifşası riski oluşturabilir.
- **HTTP, HTTPS:** `Switch(config)# no ip http server` - `Switch(config)# no ip http secure-server` --- Switch'in web tabanlı yönetimi için kullanılır. Web arayüzünü kullanmıyorsanız kapatılması güvenlik açısından faydalıdır. Kullanılacaksa sadece HTTPS açık bırakılmalı.
- **Small Servers:** `Switch(config)# no service tcp-small-servers` / `Switch(config)# no service udp-small-servers` --- TCP (Echo, Chargen, Discard, Daytime) ve UDP (Echo, Chargen, Discard) küçük sunucular. Ağ yönetimi için kullanılmaz, potansiyel güvenlik riskidir. (Güncel IOS'ta varsayılan kapalıdır.)
- **Finger:** `Switch(config)# no service finger` (yeni IOS: `no ip finger`) --- Kullanıcı hakkında bilgi almak için kullanılır, güvenlik riskidir.
- **SNMP:** `Switch(config)# no snmp-server` --- SNMP kullanılmıyorsa kapatılmalı. Kullanılıyorsa varsayılan `public`/`private` community'leri silinmeli, mümkünse **SNMPv3** (authPriv) kullanılmalı.
- **Proxy ARP:** `Switch(config-if)# no ip proxy-arp` --- arayüz bazında yazılır; router'ın başka ağlar adına ARP cevabı vermesini engeller.
- **Directed Broadcast:** `Switch(config-if)# no ip directed-broadcast` --- arayüz bazında; Smurf saldırılarına karşı (IOS 12.0'dan beri varsayılan kapalı).
- **Source Routing:** `Switch(config)# no ip source-route`
- **Gereksiz arayüz mesajları:** `Switch(config-if)# no ip unreachables` / `no ip redirects` --- dışa bakan arayüzlerde keşfi zorlaştırır.

## 7. Spanning Tree Protocol için BPDU Guard Etkinleştirme
- `Switch(config)# spanning-tree portfast default`
- `Switch(config)# spanning-tree portfast bpduguard default` --- PortFast açık tüm portlarda BPDU Guard
- veya port bazında:
- `Switch(config)# interface GigabitEthernet0/1`
- `Switch(config-if)# spanning-tree portfast`
- `Switch(config-if)# spanning-tree bpduguard enable`
- Root bridge'i elle belirleyin (`spanning-tree vlan X priority 0/4096`) ve dağıtım katmanında **Root Guard** kullanın.

Detay: [STP](../02-Cisco/02-Switching/STP.md)

## 8. DTP Devre Dışı Bırakma
Otomatik trunk kuran DTP, saldırganın switch gibi davranıp trunk kurmasına (switch spoofing) izin verir. Access portlarda `switchport mode access`, trunk portlarda `switchport mode trunk` + `switchport nonegotiate`.

## 9. Loglama ve İzleme
- `Switch(config)# logging host 192.168.1.50` --- logları merkezi Syslog sunucusuna gönder
- `Switch(config)# logging trap informational` --- gönderilecek seviye
- `Switch(config)# service timestamps log datetime msec localtime show-timezone` --- loglara doğru zaman damgası
- `Switch(config)# ntp server 192.168.1.1` --- loglardaki saatin doğru olması için NTP **şart**
- `Switch(config)# login on-failure log` / `login on-success log`
- `Switch(config)# archive` → `log config` → `logging enable` --- yapılan config değişikliklerini loglar

## 10. DHCP Snooping, DAI ve IP Source Guard
Sahte DHCP sunucusu, ARP spoofing ve IP spoofing saldırılarına karşı:
- `Switch(config)# ip dhcp snooping` + `ip dhcp snooping vlan 10,20`
- `Switch(config)# ip arp inspection vlan 10,20`
- `Switch(config-if)# ip verify source`

Detay: [Switch Security](../02-Cisco/04-Guvenlik/SECURITY.md#5-dhcp-snooping)

## 11. Yönetim Düzlemi Ayrımı
- Yönetim için ayrı bir **Management VLAN** ve mümkünse ayrı (out-of-band) yönetim ağı
- Yönetim IP'si VLAN 1'de olmamalı
- Config yedeklerinin düzenli alınması ve güvenli saklanması

## Kontrol Listesi (Özet)
- [ ] IOS güncel, EoL değil
- [ ] `enable secret`, kişisel kullanıcılar, `service password-encryption`
- [ ] Sadece SSHv2, RSA ≥ 2048, VTY ACL, `exec-timeout`, `login block-for`
- [ ] Kullanılmayan portlar shutdown + VLAN 999
- [ ] DTP kapalı, native VLAN ≠ 1, VTP transparent
- [ ] Port security / 802.1X
- [ ] PortFast + BPDU Guard, Root Guard, root bridge elle seçili
- [ ] DHCP Snooping + DAI + IP Source Guard
- [ ] CDP/LLDP, HTTP, SNMPv1/v2c ve gereksiz servisler kapalı
- [ ] NTP + Syslog + timestamp

## Kaynakça
- Zehra Akmanlar - Switch Hardening: https://medium.com/@zehraakmanlar26/switch-hardening-abb3ca4d3a5f
- Cisco Guide to Harden Cisco IOS Devices: https://www.cisco.com/c/en/us/support/docs/ip/access-lists/13608-21.html
- CIS Benchmarks (Cisco IOS): https://www.cisecurity.org/benchmark/cisco

---
<sub>İlgili: [Switch Security](../02-Cisco/04-Guvenlik/SECURITY.md) · [Fortigate İlk Kurulum (sıkılaştırma)](../04-Fortinet-Fortigate/Ilk-Kurulum.md) · [Ağ İzleme](Ag-Izleme.md)</sub>
