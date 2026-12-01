<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › DHCP</sub>

# DHCP Server Kurulum ve Yapılandırma

DHCP'nin çalışma mantığı (DORA) için: [DNS ve DHCP Temelleri](../../01-Network-Temelleri/10-DNS-DHCP-ARP-NTP.md#dhcp-dynamic-host-configuration-protocol)

## Kurulum
1. **Server Manager → Add Roles and Features → DHCP Server** kurduk.
2. Kurulum sonrası bayraktan **Complete DHCP configuration** → domain ortamında DHCP sunucusunun **AD'de yetkilendirilmesi (Authorize)** gerekir. Yetkilendirilmemiş Windows DHCP sunucusu domainde IP dağıtmaz (rogue DHCP koruması).
3. **Server Manager → Tools → DHCP** (`dhcpmgmt.msc`) açtık.

## Scope Oluşturma
IPv4 üzerinde önce **scope** oluşturmamız lazım: **IPv4 → sağ tık → New Scope**
1. **Name / Description:** Kategorize etmek için (örn. `VLAN10-IT`).
2. **IP Address Range:** Dağıtılacak aralık, örn. `192.168.10.1 - 192.168.10.254`, subnet mask `255.255.255.0` (/24).
   > Not: `192.168.10.0` **ağ adresi** (network ID), `192.168.10.255` ise **broadcast adresidir**; ikisi de cihazlara verilemez. Bir /24 ağda kullanılabilir host adresleri .1 - .254'tür.
3. **Add Exclusions and Delay:**
   - **Exclusion:** Scope içinde kimseye verilmeyecek IP'ler. Örn. `192.168.10.1 - 192.168.10.20` → gateway, sunucular, yazıcılar, ısı/kamera cihazları, NVR'lar gibi IP'si değişmemesi gereken cihazlar için. Tek bir IP de yazılabilir.
   - **Subnet delay in milliseconds:** Sunucunun DHCPOFFER göndermeden önce bekleyeceği süre. Aynı ağda 2 DHCP sunucusu varsa (split-scope), yedek sunucuya gecikme verilerek önce birincil sunucunun cevap vermesi sağlanır (örn. 1000 ms).
4. **Lease Duration (Kira süresi):** Varsayılan **8 gün**.
   - İstemci kira süresinin **%50**'sinde (T1) IP'yi aldığı sunucuya doğrudan "bu IP'yi kullanmaya devam edebilir miyim?" diye sorar (DHCPREQUEST). Cevap olumluysa süre baştan başlar → **renewal**.
   - Cevap alamazsa **%87.5**'te (T2) ağdaki herhangi bir DHCP sunucusuna broadcast ile sorar → **rebinding**.
   - Süre dolana kadar hiç cevap alamazsa IP'yi bırakır ve yeniden DORA sürecini başlatır.
   > Misafir/Wi-Fi gibi cihaz değişiminin yoğun olduğu ağlarda kira süresi kısa (1-8 saat), sabit masaüstü ağlarında uzun tutulur.
5. **Configure DHCP Options:**
   - **Router (Default Gateway) - Option 003:** Ağın çıkış kapısı. Genellikle ağın ilk veya son kullanılabilir IP'si seçilir (örn. `192.168.10.1`), bu bir **gelenektir**, kural değildir.
   - **DNS Servers - Option 006:** Domain ortamında **DC'lerin IP'leri** (8.8.8.8 değil).
   - **DNS Domain Name - Option 015:** `ad.kemalck.com`
   - WINS: Günümüzde gerekmez.
6. **Activate the scope** → scope aktif edilmeden IP dağıtılmaz.

## Reservation (IP Rezervasyonu)
Scope → **Reservations → New Reservation** → IP + istemcinin **MAC adresi**. Yazıcı ve IP telefon gibi cihazlarda statik IP yerine rezervasyon önerilir (merkezi yönetim).

## Farklı VLAN'lara DHCP (Relay)
DHCP Discover bir broadcast'tir ve router'dan geçmez. DHCP sunucusu ile istemci farklı VLAN'lardaysa, istemcinin gateway'inde (router/L3 switch/Fortigate) **DHCP Relay** yapılandırılmalıdır:
- Cisco: `ip helper-address 192.168.1.10` → [Router DHCP › Relay](../../02-Cisco/03-Routing/Router-DHCP.md#dhcp-relay-ip-helper-address)
- Fortigate: Interface → DHCP Server → Mode: **Relay**
Ardından Windows DHCP'de her VLAN için ayrı scope oluşturulur.

## Yedeklilik: DHCP Failover
İkinci bir DHCP sunucusuyla scope'u paylaşmak için: Scope'a sağ tık → **Configure Failover** → Partner sunucu → Mod: **Load Balance** (50/50) veya **Hot Standby** (aktif/pasif).

## İstemci Komutları
- `ipconfig /all` --- tüm IP, DNS, DHCP sunucusu ve kira bilgilerini görme
- `ipconfig /release` --- IP'yi bırakma (DHCP sunucusuna IP'yi iade eder)
- `ipconfig /renew` --- IP'yi yenile / yeni IP al

## PowerShell
```powershell
Add-DhcpServerv4Scope -Name "VLAN10-IT" -StartRange 192.168.10.1 -EndRange 192.168.10.254 -SubnetMask 255.255.255.0
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.10.0 -StartRange 192.168.10.1 -EndRange 192.168.10.20
Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -Router 192.168.10.1 -DnsServer 192.168.10.10 -DnsDomain ad.kemalck.com
Add-DhcpServerv4Reservation -ScopeId 192.168.10.0 -IPAddress 192.168.10.50 -ClientId "00-11-22-33-44-55" -Name "Yazici-IT"
Get-DhcpServerv4Lease -ScopeId 192.168.10.0          # dağıtılan IP'ler
Add-DhcpServerInDC -DnsName dc01.ad.kemalck.com      # AD'de yetkilendirme
```

---
<sub>İlgili: [DNS](DNS.md) · [Router DHCP](../../02-Cisco/03-Routing/Router-DHCP.md) · [DHCP Snooping](../../02-Cisco/04-Guvenlik/SECURITY.md#5-dhcp-snooping) · [IP & Subnetting](../../01-Network-Temelleri/05-IP-Adresleme-ve-Subnetting.md)</sub>
