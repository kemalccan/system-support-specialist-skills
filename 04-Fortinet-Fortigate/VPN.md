<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › VPN</sub>

# Fortigate VPN

| Tür | Kullanım | Fortigate'te |
|---|---|---|
| **Site-to-Site IPsec** | İki şube/lokasyonun ağlarını birbirine bağlamak (örn. İstanbul ↔ Kocaeli) | VPN → IPsec Wizard → Site to Site |
| **Remote Access (Dial-up IPsec)** | Evden/sahadan çalışan kullanıcının şirket ağına bağlanması | VPN → IPsec Wizard → Remote Access + FortiClient |
| **SSL VPN (tunnel mode)** | Eski remote access yöntemi | ⚠️ FortiOS 7.6.3 ile kaldırıldı |
| **Agentless VPN** (eski adı SSL VPN web mode) | Tarayıcı üzerinden portal | Bazı modellerde, varsayılan kapalı |

> [!IMPORTANT]
> **FortiOS 7.6.3 ve sonrasında SSL VPN tunnel mode tüm modellerde kaldırılmıştır**; standart IPsec ile değiştirilmiştir (IPsec, TCP 443 üzerinden çalışacak şekilde ayarlanabilir). Mevcut SSL VPN tunnel ayarları yükseltmede **taşınmaz**. FortiClient SSL VPN kullanıyorsanız 7.6.3'e yükseltmeden **önce** IPsec'e geçiş yapın. 90G/91G ve daha küçük G serisi modeller SSL VPN'i hiç desteklemez.
> Kaynak: https://docs.fortinet.com/document/fortigate/7.6.5/administration-guide/155142

## IPsec Temelleri
- **Phase 1 (IKE)**: İki uç birbirini doğrular (Pre-shared Key veya sertifika) ve güvenli bir kanal kurar. IKEv2 önerilir.
- **Phase 2 (IPsec SA)**: Hangi ağların (local/remote subnet) şifreleneceğini ve şifreleme algoritmalarını belirler.
- İki uçta **eşleşmesi gerekenler**: IKE sürümü, PSK, şifreleme/hash/DH grubu (proposal), Phase 2 subnet'leri (selector).
- Önerilen proposal örneği: `AES256-SHA256`, DH Group `14` veya üstü (eski DES/3DES/MD5/DH 1-2-5 kullanmayın).

## Site-to-Site IPsec (Wizard ile)
Senaryo: İstanbul `192.168.10.0/24` ↔ Kocaeli `192.168.17.0/24`
1. **VPN → IPsec Wizard** → Template: **Site to Site**, Remote device: **FortiGate**, NAT: duruma göre.
2. **Remote IP**: Karşı Fortigate'in WAN IP'si, **Outgoing interface**: wan1, **Authentication**: Pre-shared Key (güçlü, uzun bir anahtar).
3. **Local interface/subnet**: LAN, `192.168.10.0/24` — **Remote subnet**: `192.168.17.0/24`.
4. Wizard otomatik olarak tunnel arayüzü, **static route** (remote subnet → tunnel) ve iki yönlü **policy** (LAN ↔ tunnel, NAT kapalı) oluşturur.
5. Aynı işlemi karşı tarafta ters subnet'lerle yapın.
6. Kontrol: **Dashboard → Network → IPsec** veya `diagnose vpn tunnel list`, `get vpn ipsec tunnel summary`.

## Remote Access - Dial-up IPsec + FortiClient
1. **User & Authentication**: Yerel kullanıcılar veya LDAP (Active Directory) sunucusu ekleyin, bir **VPN grubu** oluşturun (örn. `GRP-VPN-Users`).
2. **VPN → IPsec Wizard** → Template: **Remote Access**, Remote device: **FortiClient**.
3. Authentication: PSK + **XAuth** (kullanıcı adı/parola) → kullanıcı grubunu seçin. Mümkünse **MFA (FortiToken)** ekleyin.
4. **Client address range**: VPN kullanıcılarına verilecek IP havuzu (iç ağlarla çakışmayan, örn. `10.212.134.0/24`).
5. **Split tunnel**: Sadece şirket ağlarının tünelden gitmesi için açın; kapalıysa tüm internet trafiği de şirketten çıkar.
6. **Policy**: tunnel → LAN, kaynak VPN havuzu, hedef sadece gerekli sunucular (least privilege).
7. İstemci: **FortiClient VPN** (ücretsiz) → New Connection → **IPsec VPN** → Remote Gateway, PSK, kullanıcı bilgileri.
> İndirme: https://www.fortinet.com/support/product-downloads (FortiClient VPN-only)

## Troubleshooting
- `diagnose vpn ike gateway list` --- Phase 1 durumu
- `diagnose vpn tunnel list` --- Phase 2 SA'ları, şifrelenen/çözülen paket sayaçları
- `get vpn ipsec tunnel summary` --- özet
- IKE debug (lab/bakım penceresinde):
```
diagnose debug reset
diagnose vpn ike log filter rem-addr4 <karşı_WAN_IP>
diagnose debug application ike -1
diagnose debug console timestamp enable
diagnose debug enable
...
diagnose debug disable
```
Sık hatalar: PSK uyuşmazlığı, proposal uyuşmazlığı ("no matching proposal"), Phase 2 subnet'lerinin iki tarafta birbirinin tersi olmaması, eksik static route veya policy, NAT'ın açık kalması, UDP 500/4500'ün araya giren bir cihazda engellenmesi.

---
<sub>İlgili: [Firewall Policy](Firewall-Policy-NAT-VIP.md) · [Troubleshooting](Troubleshooting.md) · [Windows RRAS Client-to-Site VPN](../06-Windows-Server/03-Roller/VPN-Client-to-Site.md)</sub>
