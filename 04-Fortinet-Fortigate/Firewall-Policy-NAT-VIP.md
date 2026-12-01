<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › Firewall Policy, NAT ve VIP</sub>

# Firewall Policy, NAT ve Virtual IP (VIP)

## Policy Mantığı
Fortigate'te iki arayüz arasında trafik geçebilmesi için **mutlaka** bir firewall policy olmalıdır. Varsayılan olarak her şey engellidir (**Implicit Deny**).
- Policy'ler yukarıdan aşağıya okunur, **ilk eşleşen** uygulanır.
- Daha spesifik kurallar üstte, genel kurallar altta olmalı.
- Policy **stateful**'dur: LAN → WAN policy'si varsa dönüş trafiği için ayrıca WAN → LAN policy gerekmez.

## Objeler (Policy & Objects)
- **Addresses**: Subnet (`192.168.10.0/24`), IP aralığı, tek host, **FQDN** (`*.windowsupdate.com`), Geography (ülke).
- **Address Group**: Birden fazla adresi tek grupta toplama (örn. `GRP-Sunucular`).
- **Services**: Port/protokol tanımları (HTTP=TCP/80, HTTPS=TCP/443, RDP=TCP/3389...). Özel servis: `Custom Service → TCP 8080`.
- **Schedules**: Recurring (her gün 08:00-18:00) veya One-time.
- **Users / Groups**: Yerel kullanıcılar veya LDAP/RADIUS (Active Directory) grupları; FSSO ile AD kullanıcısına göre policy.

## Örnek Policy Seti
| # | Name | Incoming | Outgoing | Source | Destination | Service | Action | NAT |
|---|---|---|---|---|---|---|---|---|
| 1 | Guest-Block-LAN | GUEST | LAN | GUEST-NET | LAN-NET | ALL | DENY | - |
| 2 | LAN-to-Servers | LAN | DMZ | LAN-NET | GRP-Sunucular | HTTPS, RDP | ACCEPT | Kapalı |
| 3 | LAN-to-Internet | LAN | wan1 | LAN-NET | all | ALL | ACCEPT | Açık |
| 4 | Guest-to-Internet | GUEST | wan1 | GUEST-NET | all | HTTP, HTTPS, DNS | ACCEPT | Açık |

## Source NAT (SNAT)
- Policy'de **NAT** açılınca iç IP'ler varsayılan olarak çıkış arayüzünün IP'sine çevrilir (Cisco'daki PAT/overload ile aynı mantık).
- **IP Pool**: Birden fazla public IP varsa, belirli bir kaynağı belirli bir public IP'den çıkarmak için `Policy & Objects → IP Pools` → policy'de "Use Dynamic IP Pool".
- Site-to-site VPN ve iç ağlar arası policy'lerde NAT **kapalı** olmalıdır.

## Virtual IP (VIP) - Port Forwarding / DNAT
İnternetten gelen trafiği içerideki bir sunucuya yönlendirmek için kullanılır (Destination NAT).

Örnek: `public-ip:443` → `192.168.10.20:443` (iç web sunucusu)
1. **Policy & Objects → Virtual IPs → Create New**
   - Interface: `wan1`
   - External IP: WAN IP'si (veya `0.0.0.0` = arayüzün IP'si)
   - Mapped IP: `192.168.10.20`
   - Port Forwarding: ✅ → Protocol TCP, External port 443, Map to port 443
2. **Firewall Policy**: Incoming `wan1` → Outgoing `LAN/DMZ`, Destination: **VIP objesi**, Service: HTTPS, Action: ACCEPT, NAT: kapalı.
   - Mutlaka **IPS** ve gerekirse **Geo-IP** kısıtlaması uygulayın.

CLI:
```
config firewall vip
    edit "VIP-WEB-443"
        set extintf "wan1"
        set extip 0.0.0.0
        set mappedip "192.168.10.20"
        set portforward enable
        set extport 443
        set mappedport 443
    next
end
```
> ⚠️ RDP (3389) veya SMB (445) gibi servisleri VIP ile internete **açmayın**; bunlar en çok saldırıya uğrayan portlardır. Uzaktan erişim için [VPN](VPN.md) kullanın.

## Policy Sıralaması ve Test
- **Policy Lookup** (GUI: Firewall Policy ekranında "Policy Lookup"): kaynak/hedef/port girerek hangi policy'nin eşleşeceğini gösterir.
- `diagnose firewall iprope lookup <src_ip> <src_port> <dst_ip> <dst_port> <proto> <dev>` (CLI)
- Trafik eşleşmiyorsa: [Troubleshooting › debug flow](Troubleshooting.md#debug-flow)

---
<sub>İlgili: [İlk Kurulum](Ilk-Kurulum.md) · [VPN](VPN.md) · [Cisco NAT](../02-Cisco/03-Routing/NAT-PAT.md) · [Cisco ACL](../02-Cisco/04-Guvenlik/ACL.md)</sub>
