<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › DNS, DHCP ve ARP</sub>

# 🔎 DNS, DHCP, ARP ve NTP Temelleri

## DNS (Domain Name System)
İnsanların hatırladığı isimleri (`www.google.com`) bilgisayarların kullandığı IP adreslerine çevirir.

### Çözümleme Süreci
1. İstemci önce **yerel önbelleğine** (`ipconfig /displaydns`) ve **hosts** dosyasına bakar.
2. Bulamazsa yapılandırılmış **DNS sunucusuna** (domain ortamında DC) sorar → **recursive query** ("bana cevabı bul getir").
3. DNS sunucusu cevabı biliyorsa (kendi zone'u veya önbelleği) döner. Bilmiyorsa:
   - **Forwarder** varsa sorguyu ona iletir, veya
   - **Root server** → `.com` TLD sunucusu → `google.com`'un yetkili (authoritative) sunucusu sırasıyla sorulur → **iterative query**.
4. Cevap istemciye döner ve **TTL** süresi boyunca önbellekte tutulur.

### FQDN
`dc01.ad.kemalck.com.` → host (`dc01`) + domain (`ad.kemalck.com`) + kök (`.`)

Kayıt türleri (A, AAAA, CNAME, MX, PTR, NS, SOA, SRV, TXT) ve Windows DNS yönetimi: **[Windows Server › DNS](../06-Windows-Server/03-Roller/DNS.md)**

## DHCP (Dynamic Host Configuration Protocol)
Cihazlara otomatik olarak **IP adresi, subnet mask, default gateway, DNS sunucusu** (ve diğer seçenekleri) dağıtır. UDP 67 (sunucu) / 68 (istemci).

### DORA Süreci
| Adım | Mesaj | Yön | Tür |
|---|---|---|---|
| 1 | **D**iscover | İstemci → herkes | Broadcast ("DHCP sunucusu var mı?") |
| 2 | **O**ffer | Sunucu → istemci | "Sana 192.168.10.50'yi önerebilirim" |
| 3 | **R**equest | İstemci → herkes | Broadcast ("Bu teklifi kabul ediyorum") — birden fazla sunucu varsa diğerleri de duyar |
| 4 | **A**cknowledge | Sunucu → istemci | "Onaylandı, kira süren X gün" |

- **Lease (kira):** IP belirli bir süre için verilir. İstemci sürenin **%50**'sinde (T1) yenileme ister, olmazsa **%87.5**'te (T2) herhangi bir sunucuya sorar.
- **Relay:** DHCP Discover broadcast olduğu için router'dan geçmez; farklı ağdaki sunucuya **DHCP relay / `ip helper-address`** ile iletilir.
- DHCP sunucusuna ulaşılamazsa Windows kendine **169.254.x.x (APIPA)** adresi verir.
- Güvenlik: Sahte DHCP sunucularına karşı switch'te **DHCP Snooping**.

Uygulama: [Windows Server DHCP](../06-Windows-Server/03-Roller/DHCP.md) · [Cisco Router DHCP](../02-Cisco/03-Routing/Router-DHCP.md) · [DHCP Snooping](../02-Cisco/04-Guvenlik/SECURITY.md#5-dhcp-snooping)

## ARP (Address Resolution Protocol)
Aynı ağdaki bir IP adresinin **MAC adresini** bulur.
1. PC-A, 192.168.10.20'ye paket göndermek istiyor; MAC'ini bilmiyor.
2. **ARP Request** (broadcast): "192.168.10.20 kimde? MAC'ini söyle."
3. **ARP Reply** (unicast): "Bende, MAC'im 00:1A:2B:..."
4. PC-A bunu **ARP tablosuna** kaydeder (`arp -a`).
> Hedef **farklı bir ağdaysa**, PC hedefin değil **default gateway'in** MAC adresini ARP ile bulur ve frame'i gateway'e gönderir.
> Güvenlik: **ARP spoofing / poisoning** saldırısına karşı switch'te **Dynamic ARP Inspection (DAI)**.

## NTP (Network Time Protocol)
- UDP 123. Tüm cihazların saatinin aynı olması; loglar, sertifikalar ve **Kerberos (en fazla 5 dk fark)** için kritiktir.
- Domain'de hiyerarşi: İstemciler → DC'ler → **PDC Emulator** → dış NTP (`tr.pool.ntp.org`).

---
<sub>İlgili: [Portlar ve Protokoller](09-Portlar-ve-Protokoller.md) · [IP Adresleme](05-IP-Adresleme-ve-Subnetting.md) · [Windows CLI](../05-Windows/Windows-CLI.md)</sub>
