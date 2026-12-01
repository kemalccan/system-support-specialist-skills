[🏠 Ana Sayfa](../README.md) › [Cisco](README.md) › CCNA Yol Haritası

# CCNA PROJECT - Yol Haritası ve Kontrol Listesi

Bu liste, bir CCNA lab projesinde (Packet Tracer / GNS3 / EVE-NG) uygulanan teknolojilerin sırasıdır. Her madde ilgili sayfaya linklidir.

## [BASIC CONFIGURATIONS](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md)
1. [Navigating User Levels](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#cisco-kullanıcı-modları) --- `en` / `conf t` kullanıcı modları
2. [Hostname](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#hostname) --- cihaz adı (router/switch adı)
3. [Banner MOTD](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#ekrana-uyari-banner-motd) --- ilk giriş mesajı
4. [Enable Secret](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#enable-parolası) --- `en` parolası
5. [Line Console Password](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#konsol-config-ve-kablosu-güvenlik-i̇şlemleri) --- **console** hattı parolası
6. [Line VTY Password](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#sshline-hattı-ayarları) --- uzak erişim (Telnet/SSH) hattı
7. Exec Timeout --- işlemsizlik zaman aşımı (logout süresi)
8. Logging Synchronous --- komut yazarken log mesajlarının araya girmemesi
9. Disabling IP Domain Lookup --- yanlış komutun DNS'te aranmasını kapatma (sorgu sırasında `Ctrl+Shift+6` ile iptal)
10. IP Domain Name --- SSH için gerekli
11. Username and Password --- yerel kullanıcı oluşturma
12. Encrypting All Passwords --- `service password-encryption`
13. Set Current Clock Time --- `clock set` / NTP
14. [Set Management IP Address (SW)](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#switch-svi-ayarları) --- SVI; router'da loopback 0
15. [Prevent Brute-force Attack](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#brute-force-saldırısını-önleme) --- `login block-for`
16. Viewing Running & Startup Configs --- `sh run` / `sh start`
17. [Saving Running into Startup Configs](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#ayarları-sw-router-kayıt-etme) --- `wr`

## SWITCHING TECHNOLOGIES
1. [VLANs](02-Switching/VLAN.md)
2. [VLAN Trunking Protocol - VTP](02-Switching/VLAN.md#vtp-vlan-trunking-protocol)
3. [Trunk - Allowed/Denied VLANs](02-Switching/VLAN.md#cli-vlan)
4. [Configure Native VLAN](02-Switching/VLAN.md#vlan-türleri)
5. Remote Access - Telnet --- [SW-BASIC-CONFIG](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md)
6. Remote Access - SSH --- [SW-BASIC-CONFIG](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#sshline-hattı-ayarları)
7. [L2 EtherChannel - PAgP/LACP](02-Switching/ETHERCHANNEL.md)
8. [L2 EtherChannel - ON Mode](02-Switching/ETHERCHANNEL.md#no-protocol---statik-yapılandırma)
9. [Secure All Unused Switchports](04-Guvenlik/SECURITY.md#1-secure-all-unused-switchports)
10. [STP Attack Prevention](04-Guvenlik/SECURITY.md#2-stp-attack-prevention) --- [STP](02-Switching/STP.md)
11. [Disable CDP on the Devices](04-Guvenlik/SECURITY.md#3-disable-cdp-on-the-devices)
12. [VLAN Hopping Attack Prevention](04-Guvenlik/SECURITY.md#4-vlan-hopping-attack-prevention)
13. [DHCP Snooping](04-Guvenlik/SECURITY.md#5-dhcp-snooping)
14. [Dynamic ARP Inspection](04-Guvenlik/SECURITY.md#6-dynamic-arp-inspection-dai)
15. [IP Source Guard](04-Guvenlik/SECURITY.md#7-ip-source-guard)
16. [Port Security](04-Guvenlik/SECURITY.md#8-port-security)
17. [ACL for VTY Interfaces](04-Guvenlik/SECURITY.md#9-acl-for-vty-interfaces)

## ROUTING TECHNOLOGIES
1. [Static Routing](03-Routing/Static-Routing.md)
2. [Default & Floating Static Route](03-Routing/Static-Routing.md#static-route-türleri)
3. [Inter-VLAN Routing - Router on a Stick](03-Routing/InterVLAN-Router-on-a-Stick.md)
4. [Inter-VLAN Routing - Layer 3 Switch (SVI)](03-Routing/InterVLAN-Layer3-Switch.md)
5. [Routed Port & L3 EtherChannel](03-Routing/Layer3-Routed-Port-EtherChannel.md)
6. [DHCP Server & Relay](03-Routing/Router-DHCP.md)
7. [NAT / PAT](03-Routing/NAT-PAT.md)
8. [OSPF](03-Routing/OSPF.md)
9. [ACL](04-Guvenlik/ACL.md)

## Proje Planlama Kontrol Listesi
- [ ] Topoloji çizimi ve IP planı ([Subnetting](../01-Network-Temelleri/IP-Adresleme-ve-Subnetting.md))
- [ ] VLAN planı (Data / Voice / Management / Native / BlackHole)
- [ ] Temel yapılandırma tüm cihazlarda
- [ ] Switching (VLAN, trunk, EtherChannel, STP root seçimi)
- [ ] Routing (InterVLAN, static/OSPF, default route, NAT)
- [ ] Servisler (DHCP, DNS, NTP, Syslog)
- [ ] Güvenlik ([Hardening](../03-Network-Security/Network-Hardening.md))
- [ ] Doğrulama: her VLAN'dan diğerine ve internete ping, `show` çıktılarının kaydı
- [ ] Config yedekleri (`show running-config` → TFTP/dosya)
