<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Print Server</sub>

# Print Server (Yazdırma Sunucusu)

İstemci tarafı yazıcı sorunları: [Yazıcı Yönetimi](../../05-Windows/Yazici-Yonetimi.md)

## Kurulum
- **Add Roles and Features → Print and Document Services → Print Server**
- PowerShell: `Install-WindowsFeature Print-Services -IncludeManagementTools`
- Yönetim: **Print Management** (`printmanagement.msc`)
> Print server'ı DC üzerine kurmayın; ayrı bir üye sunucu (veya uygulama sunucusu) kullanın. DC'lerde Print Spooler servisini **kapatın** (PrintNightmare sonrası güvenlik önerisi).

## Yazıcı Ekleme ve Paylaşma
1. Print Management → Print Servers → sunucu → **Drivers** → Add Driver: x64 sürücüyü (üreticinin Universal sürücüsü önerilir) ekleyin.
2. **Ports** → Add Port → Standard TCP/IP Port → yazıcının IP'si.
3. **Printers** → Add Printer → mevcut porttan → sürücü → isim ve paylaşım adı (örn. `IST-K2-Renkli`), konum ve açıklama (istemcilerin bulmasını kolaylaştırır).
4. Yazıcı özellikleri → **Sharing:** Share this printer ✅, **List in the directory** ✅ (AD'de yayınlar).
5. **Security:** Varsayılan "Everyone: Print". Kısıtlamak için grup bazlı izin (örn. sadece `GG_Muhasebe` yazdırabilsin).
6. **Advanced → Printing Defaults:** Varsayılan siyah-beyaz, çift taraflı (maliyet tasarrufu).

## GPO ile Yazıcı Dağıtma
### Yöntem 1: Group Policy Preferences (önerilen, esnek)
`User Configuration → Preferences → Control Panel Settings → Printers → New → Shared Printer`
- Action: **Update**, Share path: `\\PRINTSRV01\IST-K2-Renkli`, "Set this printer as the default printer" (isteğe bağlı)
- **Common → Item-level targeting:** Security Group = `GG_Kat2` veya IP aralığı / site → sadece ilgili kullanıcılara/kata gelsin.
### Yöntem 2: Print Management ile
Print Management → yazıcıya sağ tık → **Deploy with Group Policy** → GPO seçin → per user / per machine.

> Sürücü kurulumu için PrintNightmare kısıtlamaları geçerlidir: sürücülerin istemcilere önceden dağıtılması veya **Point and Print Restrictions** GPO'sunda sadece kendi print server'larınızın onaylanması gerekir → [Yazıcı Yönetimi › PrintNightmare](../../05-Windows/Yazici-Yonetimi.md#printnightmare-ve-point-and-print)

## Yedekleme ve Taşıma
- **Printer Migration** aracı: Print Management → sunucuya sağ tık → **Export printers to a file** (`.printerExport`) → yeni sunucuda **Import**. Komut satırı: `C:\Windows\System32\spool\tools\PrintBrm.exe -b -f yedek.printerExport`
- Yeni sunucuya geçerken eski sunucu adını DNS CNAME ile yeni sunucuya yönlendirmek istemci ayarlarını değiştirmeden geçiş sağlayabilir (CNAME için ek SPN/registry ayarları gerekebilir).

## İzleme ve Sorun Giderme
- Print Management → **Printers With Jobs**, **Printers Not Ready** özel filtreleri.
- Event Viewer → **Applications and Services Logs → Microsoft → Windows → PrintService → Admin / Operational** (Operational log varsayılan kapalıdır; açarsanız kim neyi yazdırdı görülebilir — Event ID 307).
- Spooler takılması: sunucuda Print Spooler'ı yeniden başlatın; tekrar ediyorsa sorunlu sürücüyü tespit edin (sürücü izolasyonu: Advanced → **Driver Isolation: Isolated**).
- Yazdırma maliyet takibi ve "güvenli yazdırma" (kartla serbest bırakma) için PaperCut gibi ek yazılımlar.

## Universal Print (Bulut Alternatifi)
Microsoft 365'in bulut yazdırma hizmeti; print server ve VPN gerektirmez, Entra ID ile kimlik doğrulama. Eski yazıcılar için **Universal Print connector** gerekir. Microsoft 365 E3/E5, Business Premium gibi lisanslara dahildir (yazdırma iş sayısı sınırlarıyla).

---
<sub>İlgili: [Yazıcı Yönetimi](../../05-Windows/Yazici-Yonetimi.md) · [GPO](../02-Active-Directory/GPO.md) · [File Server](File-Server.md)</sub>
