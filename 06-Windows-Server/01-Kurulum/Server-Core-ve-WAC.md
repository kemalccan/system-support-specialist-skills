<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Server Core ve Windows Admin Center</sub>

# Server Core, sconfig ve Windows Admin Center

## Server Core Nedir?
Grafik masaüstü (Desktop Experience) olmadan kurulan Windows Server. Avantajları:
- Daha az disk/RAM, **daha az güncelleme ve yeniden başlatma**
- Daha küçük saldırı yüzeyi
- DC, DNS, DHCP, File Server, Hyper-V gibi roller için uygun
> Kurulumdan sonra Core ↔ Desktop Experience arasında geçiş yapılamaz (2016 ve sonrası); karar kurulumda verilir.

## sconfig
Server Core açıldığında (2022+ varsayılan olarak) **sconfig** menüsü gelir; temel ayarlar numaralı menüden yapılır:
| Seçenek | İşlem |
|---|---|
| 1 | Domain / Workgroup'a katılma |
| 2 | Bilgisayar adı |
| 3 | Yerel yönetici ekleme |
| 4 | Uzaktan yönetim (WinRM) |
| 5 | Windows Update ayarları |
| 6 | Güncellemeleri yükle |
| 7 | Uzak Masaüstü |
| 8 | Ağ ayarları (IP, DNS) |
| 9 | Tarih ve saat |
| 10 | Telemetri |
| 11 | Windows etkinleştirme |
| 15 | PowerShell'e çık |
Menüden çıkıp tekrar açmak: `sconfig`

## PowerShell ile Temel Yapılandırma (Core)
```powershell
Rename-Computer -NewName "CORE-DC02" -Restart
Get-NetAdapter
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.20.11 -PrefixLength 24 -DefaultGateway 10.10.20.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.20.10,10.10.20.11
Add-Computer -DomainName ad.kemalck.com -Credential KEMALCK\Administrator -Restart
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"
```

## Uzaktan Yönetim Araçları
| Araç | Açıklama |
|---|---|
| **Server Manager** (başka sunucudan) | All Servers → Add Servers ile Core sunucuları ekleyin; roller uzaktan kurulabilir |
| **RSAT** (Windows 10/11) | ADUC, DNS, DHCP, GPMC konsollarını istemciden kullanma (Ayarlar → İsteğe bağlı özellikler) |
| **PowerShell Remoting** | `Enter-PSSession CORE-DC02`, `Invoke-Command` |
| **Windows Admin Center (WAC)** | Tarayıcı tabanlı modern yönetim aracı |

## Windows Admin Center (WAC)
Ücretsiz, tarayıcıdan sunucu, cluster, Hyper-V ve Windows 10/11 yönetimi: olay günlükleri, servisler, depolama, güncellemeler, sertifikalar, dosyalar, PowerShell, uzak masaüstü, Azure hibrit hizmetleri.
- İndirme: https://www.microsoft.com/windows-server/windows-admin-center
- Bir yönetim sunucusuna (gateway) kurulur; https ile erişilir. Yönetilen sunucularla WinRM (5985/5986) üzerinden konuşur.
- Erişimi yönetim ağı ile sınırlayın ve MFA/AD grupları ile kısıtlayın.
- Dokümantasyon: https://learn.microsoft.com/windows-server/manage/windows-admin-center/overview

## Azure Arc (Hibrit)
Şirket içi sunucuları Azure portalından yönetme (güncelleme yönetimi, Defender for Servers, policy, izleme). WSUS'un deprecated olmasıyla Microsoft'un sunucu güncellemeleri için önerdiği **Azure Update Manager** Arc üzerinden çalışır → [WSUS](../03-Roller/WSUS.md)

---
<sub>İlgili: [Kurulum ve AD DS](Kurulum-ve-AD-DS.md) · [PowerShell](../../05-Windows/PowerShell.md) · [Uzaktan Destek Araçları](../../05-Windows/Uzaktan-Destek-Araclari.md)</sub>
