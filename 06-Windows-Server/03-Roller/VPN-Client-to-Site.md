<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › VPN Client-to-Site (RRAS)</sub>

# Client-to-Site VPN Bağlantısı Yapılandırması (RRAS)

## Amaç
1. [NAT](RRAS.md#3-nat-ile-i̇ç-ağı-i̇nternete-çıkarma) yapılandırmamızda iç (LAN) ağımız dışarıya çıkıyordu ama dış (WAN) ağdaki birisi içeriye giremiyordu. Client-to-Site VPN'de dışarıdan içeriye şifreli bir **tünel** oluşturacağız.
2. VPN için domainde VPN kullanıcısına ihtiyacımız var.
3. Yönetim için DC ve RRAS lazım; RRAS cihazımız domain kullanıcılarını doğrulayacağı için **domaine dahil** olmalı.
4. RRAS makinemize domain admin ile giriş yapıyoruz.

## Başlıyoruz
1. **VPN kullanıcısı** açıyoruz. Henüz NPS (RADIUS) sunucusu olmadığı için kullanıcının özelliklerinde **Dial-in** sekmesi → **Network Access Permission: Allow access** diyoruz.
   > Kurumsal ortamda kullanıcı bazında "Allow access" yerine **"Control access through NPS Network Policy"** bırakılır ve erişim **NPS** üzerinde bir VPN grubu ile yönetilir.
2. RRAS cihazımızı domaine dahil ettik.
3. RRAS'ı yeniden yapılandırıyoruz: sunucuya sağ tık → **Disable Routing and Remote Access** (mevcut yapılandırma varsa) → **Configure and Enable** → **Remote access (dial-up or VPN)** veya **VPN and NAT**.
   - İnternete bakan arayüzü seçiyoruz.
   - **IP Address Assignment:** VPN istemcilerine verilecek IP aralığını belirliyoruz (**From a specified range**, iç ağda kullanılmayan bir aralık veya DHCP).
   - **RADIUS:** Şimdilik RADIUS olmadığı için **"No, use Routing and Remote Access to authenticate"** diyoruz.
4. Site dışındaki cihazlarımızı Windows VPN istemcisinden ekliyoruz: **Ayarlar → Ağ ve İnternet → VPN → VPN ekle** → Sunucu adı/adresi: RRAS'ın (router görevi gören cihazın) dış IP'si veya DNS adı → VPN türü → VPN kullanıcımızı giriyoruz.
5. **VPN Türleri:**
   - **PPTP (Point-to-Point Tunneling Protocol):** Kolay yapılandırılır ama şifrelemesi (MS-CHAPv2) **kırılabilir**; günümüzde **kullanılmamalıdır**. Microsoft da kullanımdan kaldırılmasını önermektedir.
   - **L2TP/IPsec (Layer 2 Tunneling Protocol over IPsec):** L2TP tünel sağlar, şifrelemeyi IPsec yapar. Pre-shared key (PSK) veya sertifika ile. UDP 500, 4500 ve ESP gerektirir; NAT arkasında ek ayar gerekebilir.
   - **SSTP (Secure Socket Tunneling Protocol):** TLS (TCP 443) kullanır, güvenlik duvarlarından kolay geçer. Sunucuda geçerli bir **SSL sertifikası** gerekir. Windows istemcilerle iyi uyumludur.
   - **IKEv2 (Internet Key Exchange version 2):** Mobil cihazlar için güvenilir ve kararlıdır; ağ değişimlerinde (Wi-Fi → 4G) bağlantıyı korur (MOBIKE). Sertifika gerektirir. **Önerilen** seçeneklerdendir.
6. L2TP için: RRAS Manager'da sunucuya sağ tık → **Properties → Security** → **Allow custom IPsec policy for L2TP/IKEv2 connection** → **Preshared Key** girdik ve site dışı makinemizde VPN ayarlarında aynı anahtarı girdik (VPN ekle → VPN türü: L2TP/IPsec with pre-shared key).
7. Bağlandıktan sonra site dışındaki makineme, belirlediğim aralıktan site içi IP verildi.
8. Diğer VPN türleri (SSTP, IKEv2) ile de bağlantı deneyeceğiz.

## Firewall'da Açılması Gereken Portlar (RRAS önünde firewall varsa)
| VPN | Port/Protokol |
|---|---|
| PPTP | TCP 1723 + GRE (IP protokol 47) |
| L2TP/IPsec | UDP 500, UDP 4500, ESP (IP protokol 50) |
| SSTP | TCP 443 |
| IKEv2 | UDP 500, UDP 4500 |

## Sorun Giderme
- RRAS konsolu → **Remote Access Clients**: bağlı kullanıcılar.
- Olay günlüğü: **System** log, kaynak **RemoteAccess**; NPS kullanılıyorsa **Security** log Event ID 6272 (izin verildi) / 6273 (reddedildi).
- Hata 809: Genelde firewall/NAT UDP 500/4500'ü engelliyor (L2TP/IKEv2). NAT arkasındaki L2TP sunucusu için istemcide `AssumeUDPEncapsulationContextOnSendRule` kayıt değeri gerekebilir.

> Kurumsal ortamlarda Remote Access için genelde firewall üzerindeki VPN (örn. [Fortigate IPsec + FortiClient](../../04-Fortinet-Fortigate/VPN.md)) tercih edilir; RRAS çoğunlukla lab ve küçük ortamlarda kullanılır.

## Kaynak
- Microsoft - Remote Access (VPN): https://learn.microsoft.com/windows-server/remote/remote-access/remote-access

---
<sub>İlgili: [RRAS](RRAS.md) · [Fortigate VPN](../../04-Fortinet-Fortigate/VPN.md) · [AD Kullanıcı Yönetimi](../02-Active-Directory/AD-PowerShell.md)</sub>
