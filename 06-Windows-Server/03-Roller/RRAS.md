<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › RRAS</sub>

# RRAS (Routing and Remote Access Service)

RRAS, Windows Server'ı bir **router**, **NAT cihazı** veya **VPN sunucusu** gibi çalıştırır. Lab ortamında iki lokasyonu (örn. İstanbul ve Kocaeli) birbirine bağlamak için kullanışlıdır. Üretim ortamında bu işler genelde firewall/router ile yapılır.

- Kurulum: **Server Manager → Add Roles and Features → Remote Access** → Role services: **Routing** (DirectAccess and VPN (RAS) ile birlikte gelir).
- Yönetim: **Routing and Remote Access** konsolu (`rrasmgmt.msc`).
- RRAS sunucusunda en az **2 ağ kartı** olmalı: biri iç ağ (LAN), biri dış/karşı ağ (WAN).

## Lab Topolojisi
```
İstanbul LAN 192.168.16.0/24          Kocaeli LAN 192.168.17.0/24
        |                                      |
   [RRAS1] LAN: 192.168.16.1              [RRAS2] LAN: 192.168.17.1
           WAN: 10.0.0.1 ---------------- WAN: 10.0.0.2
```

## 1. Static Routes ile İki RRAS Arası Bağlantı
1. Routing and Remote Access'i açıyoruz → sunucuya sağ tık → **Configure and Enable Routing and Remote Access** → **Custom configuration** → **LAN routing** servisini seçip başlatıyoruz.
2. **RRAS1 → IPv4 → Static Routes** → sağ tık → **New Static Route**
   - **Interface:** Router görevi gören makinenin karşı tarafla iletişim kurduğu arayüz (WAN)
   - **Destination:** İletişim kurulacak hedef ağın network ID'si. Bizim yapımızda İstanbul'daki RRAS için Kocaeli'deki ağ: `192.168.17.0`
   - **Network Mask:** `255.255.255.0`
   - **Gateway:** Diğer RRAS'ın WAN IP adresi: `10.0.0.2`
   - **Metric:** 1
3. Aynısını RRAS2'de ters yönde yapın (Destination `192.168.16.0`, Gateway `10.0.0.1`).
4. İstemcilerin default gateway'i kendi RRAS'ının LAN IP'si olmalı.
> Windows Firewall ICMP'yi engelleyebilir; ping testleri için "File and Printer Sharing (Echo Request - ICMPv4-In)" kuralını açın.

## 2. RIP ile Otomatik Yönlendirme
1. RRAS'ta **LAN routing** açık olmalı.
2. **IPv4 → General** → sağ tık → **New Routing Protocol** → **RIP Version 2 for Internet Protocol**.
   > Not: RIP eski bir protokoldür (sadece hop sayısına bakar, en fazla 15 hop). Lab için kullanışlıdır; üretimde OSPF gibi protokoller veya firewall/router tercih edilir.
3. **IPv4 → RIP** → sağ tık → **New Interface** → karşı RRAS'a bakan (WAN) arayüzü seçin.
4. Aynısını diğer RRAS'ta yapın. RRAS'lar birbirlerine kendi iç ağlarını RIP ile öğretir; tabloda **RIP** kaynaklı route'lar görünür.

## 3. NAT ile İç Ağı İnternete Çıkarma
1. **IPv4 → NAT** → sağ tık → **New Interface**
2. İnternete bakan arayüz: **Public interface connected to the Internet** + **Enable NAT on this interface**
3. İç arayüz: **Private interface connected to private network**
> Yani RRAS makine kendisine bağlı cihazların NAT ile dışarıya çıkmasına izin veriyor. Dışarıdan içeriye erişim için ise [Client-to-Site VPN](VPN-Client-to-Site.md) kullanılır.

## Kontrol
- RRAS konsolu → IPv4 → **Static Routes** → sağ tık → **Show IP Routing Table**
- `route print` --- Windows routing tablosu
- `tracert 192.168.17.10`

---
<sub>İlgili: [VPN Client-to-Site](VPN-Client-to-Site.md) · [Cisco Static Routing](../../02-Cisco/03-Routing/Static-Routing.md) · [Lab Senaryosu](../Lab-Senaryosu-Sirket-IT-Yapisi.md)</sub>
