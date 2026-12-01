<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Switch Security</sub>

# Switch Güvenliği (Layer 2 Security)

> Bu sayfa CCNA projesindeki güvenlik maddelerinin uygulamasıdır. Genel sıkılaştırma kontrol listesi için: [Network Hardening](../../03-Network-Security/Network-Hardening.md)

## 1. Secure All Unused Switchports
- PORT GÜVENLİĞİ - KULLANILMAYAN PORTLAR
  - `Switch(config)#int range fa0/4-24`
  - `Switch(config-if-range)#switchport mode access`
  - `Switch(config-if-range)#switchport nonegotiate`
  - `Switch(config-if-range)#switchport access vlan 999`
  - `Switch(config-if-range)#shutdown`
- TRUNK HATTI OLUŞTURMAK:
  - `Switch(config)# interface gigabitEthernet 0/1`
  - `Switch(config-if)# switchport mode trunk`
  - `Switch(config-if)# switchport trunk allowed vlan 10,20,51,99,110,120` --- 999 trunk'tan geçmez
  - `Switch(config-if)# switchport trunk native vlan 99`
  - `Switch(config-if)# switchport nonegotiate`

## 2. STP Attack Prevention
Saldırgan, daha düşük Bridge ID'li BPDU göndererek kendini root bridge yapıp trafiği üzerinden geçirmeye çalışabilir.
- PortFast ve BPDU Guard (son kullanıcı portları)
  - `Switch(config)#interface fastEthernet 0/10`
  - `Switch(config-if)#spanning-tree portfast`
  - `Switch(config-if)#spanning-tree bpduguard enable`
- Root Guard (root olmaması gereken yöne bakan portlar)
  - `Switch(config-if)#spanning-tree guard root`
- PORTU TEKRAR AÇMAK (err-disabled sonrası)
  - `Switch(config)#int fa0/10`
  - `Switch(config-if)#shutdown`
  - `Switch(config-if)#no shutdown`

Detay: [STP](../02-Switching/STP.md)

## 3. Disable CDP on the Devices
CDP, cihaz modeli, IOS sürümü ve IP gibi bilgileri komşulara duyurur; saldırgan için bilgi kaynağıdır.
- `Switch(config)# no cdp run` --- tüm cihazda kapatır
- `Switch(config)# interface range fastethernet 0/4-24`
- `Switch(config-if)# no cdp enable` --- sadece son kullanıcı portlarında kapatır (switch-switch portlarında troubleshooting için açık bırakılabilir)
- LLDP için: `Switch(config)# no lldp run` / `Switch(config-if)# no lldp transmit` / `no lldp receive`
> IP telefonlar Voice VLAN bilgisini CDP/LLDP ile öğrenir; telefon kullanılan portlarda kapatmayın.

## 4. VLAN Hopping Attack Prevention
İki tür VLAN hopping vardır:
1. **Switch Spoofing:** Saldırgan DTP ile switch'le trunk kurar. Önlem: Tüm access portları `switchport mode access` ve tüm portlarda `switchport nonegotiate`.
2. **Double Tagging:** Saldırgan native VLAN ile aynı VLAN'dayken çift 802.1Q tag'li frame gönderir. Önlem: Native VLAN'ı kullanılmayan bir VLAN yapmak (VLAN 1 değil, hiçbir kullanıcının olmadığı örn. 99) veya `vlan dot1q tag native` ile native VLAN'ı da tag'lemek.
- `Switch(config-if)# switchport mode access`
- `Switch(config-if)# switchport nonegotiate`
- `Switch(config-if)# switchport trunk native vlan 99`

## 5. DHCP Snooping
Sahte (rogue) DHCP sunucularını engeller. Sadece **trusted** portlardan DHCP Offer/ACK geçebilir; ayrıca IP-MAC-port eşleşmelerini tutan **binding table** oluşturur (DAI ve IP Source Guard bu tabloyu kullanır).
- `Switch(config)#ip dhcp snooping`
- `Switch(config)#ip dhcp snooping vlan 10,20,30`
- Güvenilir portlar (DHCP sunucusuna / üst switch'e / router'a giden portlar):
  - `Switch(config)#int range gi0/1-2`
  - `Switch(config-if-range)#ip dhcp snooping trust`
- Kullanıcı portlarında DHCP paket hızını sınırla (DHCP starvation saldırısına karşı):
  - `Switch(config)#int range fa0/1-24`
  - `Switch(config-if-range)#ip dhcp snooping limit rate 10` --- saniyede en fazla 10 DHCP paketi; aşılırsa port err-disabled olur
- Router `ip helper-address` yerine switch'in Option 82 eklemesi sorun çıkarırsa: `Switch(config)#no ip dhcp snooping information option`
- `Switch#show ip dhcp snooping`
- `Switch#show ip dhcp snooping binding`

## 6. Dynamic ARP Inspection (DAI)
ARP spoofing / ARP poisoning (Man-in-the-Middle) saldırılarını engeller. ARP paketlerini DHCP snooping binding tablosuyla karşılaştırır. **DHCP snooping'in açık olması gerekir.**
- `Switch(config)#ip dhcp snooping`
- `Switch(config)#ip dhcp snooping vlan 10,20,30`
- `Switch(config)#ip arp inspection vlan 10,20,30` --- VLAN 10, 20, 30 üzerinde ARP denetimini etkinleştirir
- `Switch(config)#int range gi0/1-2`
- `Switch(config-if-range)#ip arp inspection trust` --- uplink portları
- `Switch#show ip arp inspection interfaces`
- `Switch#show ip arp inspection statistics`
> Statik IP kullanan cihazlar (sunucu, yazıcı) binding tablosunda olmadığı için engellenir; bunlar için ARP ACL tanımlanmalı veya rezervasyon kullanılmalı.

## 7. IP Source Guard
Kullanıcının, DHCP'den aldığı IP dışında başka bir IP (IP spoofing) ile trafik göndermesini engeller. DHCP snooping binding tablosunu kullanır.
- `Switch(config)#int range fa0/1-24`
- `Switch(config-if-range)#ip verify source` --- sadece IP kontrolü
- `Switch(config-if-range)#ip verify source port-security` --- IP + MAC kontrolü (port-security gerekir)
- `Switch#show ip verify source`
> Not: Orijinal notlarımda bu başlık altında `login block-for` vardı; o komut **brute-force koruması**dır ve [Temel Yapılandırma](../01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#brute-force-saldırısını-önleme) sayfasına taşındı.

## 8. Port Security
Bir porta bağlanabilecek MAC adresi sayısını sınırlar. **MAC flooding** (CAM table overflow) saldırısını ve yetkisiz cihaz bağlanmasını engeller. Sadece access veya statik trunk portlarda çalışır.
- `Switch(config)#interface range fa0/1-6`
- `Switch(config-if-range)#switchport mode access`
- `Switch(config-if-range)#switchport port-security` --- özelliği açar (varsayılan: max 1 MAC, violation shutdown)
- `Switch(config-if)# switchport port-security maximum 1`
- `Switch(config-if)# switchport port-security aging time 15` --- öğrenilen MAC 15 dakika sonra silinir
- `Switch(config-if)# switchport port-security mac-address 0001.1234.5678` --- Statik MAC adresi tanımlama
- `Switch(config-if)# switchport port-security mac-address sticky` --- Dinamik öğrenilen MAC'i running-config'e yazar (kaydederseniz kalıcı olur)

Violation (ihlal) modları:
| Mod | Paketi düşürür | Log / SNMP | Sayaç artar | Portu kapatır |
|---|---|---|---|---|
| `protect` | ✅ | ❌ | ❌ | ❌ |
| `restrict` | ✅ | ✅ | ✅ | ❌ |
| `shutdown` (varsayılan) | ✅ | ✅ | ✅ | ✅ (err-disabled) |
- `Switch(config-if)# switchport port-security violation restrict`
- `Switch# show port-security interface fa0/1`
- `Switch# show port-security`
- `Switch# show port-security address`

## 9. ACL for VTY Interfaces
Switch/router'a SSH ile sadece yönetim PC'sinin bağlanabilmesi:
1. Router üzerinden yönlendirmeleri yaptık.
2. Uzakta management PC var (192.168.1.11).
3. Test yapılacak switch üzerinde SSH yapılandırmalarını yaptık, `int vlan 1`'e IP atadık.
4. `TEST-SSH(config)#access-list 10 permit host 192.168.1.11` --- 192.168.1.11 IP adresli cihaza izin veriyoruz
5. `TEST-SSH(config)#access-list 10 deny any log` --- diğerlerini engelliyoruz (ve logluyoruz)
6. `TEST-SSH(config)#line vty 0 15` --- tüm VTY hatlarına giriyoruz
7. `TEST-SSH(config-line)#access-class 10 in` --- ACL 10'u VTY hattına uyguluyoruz
> `[Connection to 192.168.2.150 closed by foreign host]` --- diğer cihazların aldığı mesaj. 192.168.1.11 cihazı sadece erişebiliyor.
> VTY hatlarında ACL `ip access-group` ile değil **`access-class`** ile uygulanır.

Detay: [ACL](ACL.md)

---
<sub>İlgili: [Network Hardening](../../03-Network-Security/Network-Hardening.md) · [VLAN](../02-Switching/VLAN.md) · [STP](../02-Switching/STP.md) · [CCNA Yol Haritası](../CCNA-Yol-Haritasi.md)</sub>
