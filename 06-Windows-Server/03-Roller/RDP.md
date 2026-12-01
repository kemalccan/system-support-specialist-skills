<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › RDP</sub>

# RDP (Remote Desktop / Uzak Masaüstü) Yapılandırması

## MK RDP Yapılandırması - Neler Yaptık
1. **RDPUsers** adında bir güvenlik grubu oluşturduk; adminleri ve 1 domain kullanıcısını ekledik.
2. Tüm bilgisayarlarda **System Properties → Uzak Masaüstü**'nün açılması için GPO ayarladık.
3. Firewall ve gerekli izinler için GPO oluşturduk.
4. Yetki verdiğimiz kullanıcılar RDP yapabilecek.

## GPO ile RDP'yi Açma (Adım Adım)
Bilgisayarların bulunduğu OU'ya linklenen yeni bir GPO (örn. `GPO-RDP-Enable`):
1. **Uzak masaüstünü açma:**
   `Computer Config → Policies → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections` → **Allow users to connect remotely by using Remote Desktop Services** = Enabled
2. **NLA (Network Level Authentication) zorunlu:**
   `... → Remote Desktop Session Host → Security` → **Require user authentication for remote connections by using Network Level Authentication** = Enabled
3. **Firewall kuralı:**
   `Computer Config → Policies → Administrative Templates → Network → Network Connections → Windows Defender Firewall → Domain Profile` → **Allow inbound Remote Desktop exceptions** = Enabled (IP'yi sadece yönetim ağı ile sınırlayın, örn. `192.168.51.0/24`)
4. **Kimler bağlanabilir:**
   `Computer Config → Policies → Windows Settings → Security Settings → Restricted Groups` (veya **Preferences → Control Panel Settings → Local Users and Groups**) → yerel **Remote Desktop Users** grubuna `KEMALCK\RDPUsers` grubunu ekleyin.
   > Alternatif: `User Rights Assignment → Allow log on through Remote Desktop Services`. Administrators grubu varsayılan olarak bağlanabilir.
5. İstemcide `gpupdate /force` → başka bir makineden `mstsc /v:PC01` ile test.

## Uzaktan Kapatma (Remote Shutdown)
`shutdown /m \\PC01 /r /t 0` veya `shutdown /i` (grafik iletişim kutusu) uzaktaki bilgisayarı yeniden başlatır.
- Çalışması için hedefte **Windows Defender Firewall**'da **"Windows Management Instrumentation (WMI)"** ve **"Remote Service Management"** gelen kuralları (RPC - TCP 135 + dinamik portlar) açık olmalı ve kullanıcı hedefte yönetici olmalıdır. Güvenlik duvarı kapalıyken çalışıp açıkken çalışmamasının sebebi budur.
- GPO: `Windows Defender Firewall with Advanced Security → Inbound Rules → New Rule → Predefined: "Remote Service Management"` ve `"Windows Management Instrumentation (WMI)"`.
- PowerShell alternatifi: `Restart-Computer -ComputerName PC01 -Force` (WinRM / TCP 5985 gerekir).

## RDP Güvenliği
- ⚠️ **RDP'yi (TCP 3389) asla doğrudan internete açmayın** (port forwarding/VIP ile). Fidye yazılımı saldırılarının en yaygın giriş noktalarındandır. Dışarıdan erişim için [VPN](../../04-Fortinet-Fortigate/VPN.md) veya **RD Gateway** kullanın.
- NLA zorunlu, güçlü parola + [hesap kilitleme politikası](../02-Active-Directory/GPO.md).
- RDP'yi sadece gerekli kullanıcı grubuna ve yönetim ağına açın.
- Mümkünse MFA (örn. RD Gateway + Entra ID MFA / Duo).
- Event ID **4624 (Logon Type 10)** = RDP ile başarılı giriş; **4625** = başarısız.

## Kısayollar
- `mstsc` --- RDP istemcisi; `mstsc /v:192.168.10.20 /admin` --- konsol oturumuna bağlan
- `qwinsta /server:SRV01` --- sunucudaki oturumları listeler
- `logoff <oturum_id> /server:SRV01` --- oturumu kapatır

---
<sub>İlgili: [GPO](../02-Active-Directory/GPO.md) · [Windows Sorun Giderme › RDP](../../05-Windows/Sorun-Giderme.md#7-uzak-masaüstü-rdp-bağlanmıyor) · [Network Security](../../03-Network-Security/README.md)</sub>
