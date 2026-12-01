<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Group Policy (GPO)</sub>

# Active Directory Group Policy (GPO)

GPO, domaindeki kullanıcı ve bilgisayarlara merkezi olarak ayar uygulamayı sağlar. Yönetim konsolu: **Group Policy Management** (`gpmc.msc`).

## Temel Kavramlar
- **Computer Configuration**: Bilgisayara uygulanır, açılışta ve periyodik olarak (varsayılan 90 dk ± 30 dk) yenilenir. GPO, bilgisayar nesnesinin bulunduğu OU'ya linklenmelidir.
- **User Configuration**: Kullanıcıya uygulanır, oturum açılışında. GPO, kullanıcı nesnesinin bulunduğu OU'ya linklenmelidir.
- **Uygulama sırası (LSDOU):** **L**ocal → **S**ite → **D**omain → **O**U (üst OU → alt OU). Son uygulanan kazanır, yani OU'ya bağlı GPO domain GPO'sunu ezer.
- **Enforced**: Alt OU'larda ezilmesini engeller. **Block Inheritance**: OU'nun üstten gelen GPO'ları almasını engeller (Enforced olanlar yine gelir).
- **Security Filtering**: GPO'nun sadece belirli grup/kullanıcı/bilgisayarlara uygulanması (varsayılan: Authenticated Users).
- **WMI Filtering**: Örn. sadece Windows 11 veya sadece dizüstü bilgisayarlara uygulamak.
- **Policies vs Preferences**: Policies zorunludur ve kullanıcı değiştiremez; Preferences (sürücü eşleme, yazıcı, kısayol, registry) varsayılan ayardır.

> **Not: Default Domain Policy dosyası üzerinden işlem yapmayınız.** Parola/hesap kilitleme politikaları dışındaki ayarlar için yeni GPO oluşturup ilgili OU'ya linkleyin. Bozulursa `dcgpofix /target:Domain` ile varsayılana döndürülebilir (tüm özel ayarlar silinir).

## Sık Kullanılan GPO Ayarları
| Ayar | Yol |
|---|---|
| **Parola İlkesi** (Password Policy) | Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Password Policy *(Default Domain Policy'de veya domain'e linkli GPO'da tanımlanır; farklı gruplara farklı politika için **Fine-Grained Password Policy**)* |
| **Hesap Kilitleme İlkesi** (Account Lockout Policy) | ... → Account Policies → Account Lockout Policy (örn. 10 hatalı denemede 15 dakika kilitle) |
| **Denetim İlkesi** (Advanced Audit Policy Configuration) | Computer Config → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration (Logon, Account Management, Object Access) |
| **Kullanıcı Hakları Ataması** (User Rights Assignment) | ... → Security Settings → Local Policies → User Rights Assignment (örn. "Allow log on through Remote Desktop Services", "Deny log on locally") |
| **Windows Güvenlik Duvarını Zorunlu Kıl** | Computer Config → Policies → Windows Settings → Security Settings → Windows Defender Firewall with Advanced Security → Properties → Firewall state: On (Domain/Private/Public) |
| **Şirket logolu masaüstü arka planı** | User Config → Policies → Administrative Templates → Desktop → Desktop → **Desktop Wallpaper** (görüntü yolu: `\\dc\NETLOGON\wallpaper.jpg`). Kilit ekranı görseli için Computer Config → ... → Control Panel → Personalization → *Force a specific default lock screen image* (bu politika sadece Enterprise/Education sürümlerinde çalışır). |
| **Komut İstemi engelleme** | User Config → Policies → Administrative Templates → System → **Prevent access to the command prompt** |
| **Regedit engelleme** | User Config → ... → System → **Prevent access to registry editing tools** |
| **Win+R (Çalıştır) engelleme** | User Config → ... → Start Menu and Taskbar → **Remove Run menu from Start Menu** |
| **Denetim Masası engelleme** | User Config → ... → Control Panel → **Prohibit access to Control Panel and PC settings** |
| **Ethernet/ağ ayarlarını düzenlemeyi engelleme** | User Config → ... → Network → Network Connections → **Prohibit access to properties of a LAN connection** vb. |
| **Tarayıcı ana sayfası** | Internet Explorer kullanımdan kalkmıştır. **Microsoft Edge** için ADMX şablonlarını indirip: User/Computer Config → Administrative Templates → Microsoft Edge → Startup, home page and new tab page |
| **USB depolama engelleme** | Computer Config → ... → System → Removable Storage Access → **All Removable Storage classes: Deny all access** |
| **Ağ sürücüsü eşleme** | User Config → Preferences → Windows Settings → **Drive Maps** (Item-level targeting ile gruba göre) |
| **Yazıcı dağıtma** | User Config → Preferences → Control Panel Settings → Printers |
| **Ekran kilidi (zaman aşımı)** | Computer Config → ... → Security Settings → Local Policies → Security Options → **Interactive logon: Machine inactivity limit** |
| **WSUS istemci ayarı** | Bkz. [WSUS](../03-Roller/WSUS.md) |
| **Uzak masaüstünü açma** | Bkz. [RDP](../03-Roller/RDP.md) |

> **"Adminler hariç"** engellemeler için: GPO'yu kullanıcı OU'suna linkleyin ve aşağıdaki **hariç tutma** yöntemini kullanın.

## GPO'yu Bir Kullanıcı veya Gruba Uygulamamak (Hariç Tutma)
1. GPMC'de GPO'yu seçin → **Delegation** sekmesi → **Add** → hariç tutulacak grubu/kullanıcıyı ekleyin (örn. `IT Admins`).
2. **Advanced** → eklenen grubu seçin → **Apply group policy** için **Deny** işaretleyin.
> Deny, Allow'u ezer. Alternatif yöntem: Security Filtering'den "Authenticated Users"ı kaldırıp sadece hedef grubu eklemek (bu durumda Delegation'da "Authenticated Users" için **Read** izni kalmalıdır, MS16-072 değişikliği).

## Komutlar
- `gpupdate /force` --- istemcide GPO'ları hemen uygula
- `gpresult /r` --- uygulanan GPO'lar; `gpresult /h rapor.html` --- detaylı rapor
- `rsop.msc` --- uygulanan politikalar (grafik)
- `Invoke-GPUpdate -Computer PC01 -Force` --- uzaktaki bilgisayarda GPO yenileme (GPMC'den de: OU'ya sağ tık → Group Policy Update)
- `dcgpofix /target:Domain` --- Default Domain Policy'yi sıfırlar (`/target:DC` → Default Domain Controllers Policy)
- `Backup-GPO -All -Path C:\GPOBackup` --- tüm GPO'ları yedekle

## Kaynaklar
- Koray Bilgin - Favori GPO Uygulamalarım: https://www.linkedin.com/pulse/favori-gpo-uygulamalar%C4%B1m-1-koray-bi%CC%87lgi%CC%87n/
- İlker Okur - Group Policy Uygulamaları: https://ilkerokur.medium.com/group-policy-uygulamalari-49d07a11584
- AktifDizin - En önemli 10 grup ilkesi ayarı: https://aktifdizin.com/en-onemli-10-grup-ilkesi-ayari-ile-guvenlik-ihlallerinin-onlenmesi/
- Microsoft - Group Policy overview: https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview
- Microsoft Edge ADMX şablonları: https://www.microsoft.com/edge/business/download

---
<sub>İlgili: [AD PowerShell](AD-PowerShell.md) · [RDP](../03-Roller/RDP.md) · [WSUS](../03-Roller/WSUS.md) · [Network Security](../../03-Network-Security/README.md)</sub>
