<sub>[🏠 Ana Sayfa](../README.md) › Windows Server</sub>

# 🖥️ Windows Server

Windows Server 2019 / 2022 / 2025 üzerinde Active Directory, temel sunucu rolleri, yedekleme ve sorun giderme. Uygulama için örnek bir şirket yapısı: **[Lab Senaryosu](Lab-Senaryosu-Sirket-IT-Yapisi.md)**

## 01 - Kurulum
| Sayfa | Konu |
|---|---|
| [Kurulum ve AD DS](01-Kurulum/Kurulum-ve-AD-DS.md) | Adım adım kurulum, forest/domain, domain adı seçimi, RODC, DSRM, istemciyi domaine alma |
| [Lisanslama](01-Kurulum/Lisanslama.md) | DISM ile sürüm değiştirme, slmgr, KMS/MAK, GVLK, CAL |
| [Server Core ve Windows Admin Center](01-Kurulum/Server-Core-ve-WAC.md) | sconfig, Core'da PowerShell yapılandırma, RSAT, WAC, Azure Arc |

## 02 - Active Directory
| Sayfa | Konu |
|---|---|
| [FSMO Rolleri ve ADC](02-Active-Directory/FSMO-ve-ADC.md) | 5 FSMO rolü, ek DC kurulumu, replikasyon, rol taşıma |
| [Group Policy (GPO)](02-Active-Directory/GPO.md) | LSDOU, sık kullanılan GPO ayarları ve yolları, hariç tutma |
| [AD Kullanıcı/Grup Yönetimi ve PowerShell](02-Active-Directory/AD-PowerShell.md) | OU tasarımı, AGDLP, PowerShell, CSV ile toplu kullanıcı, Recycle Bin |
| [AD Sites, Replikasyon ve Trust](02-Active-Directory/AD-Sites-ve-Trust.md) | Site/subnet, site link, repadmin, RODC, trust türleri |

## 03 - Roller
| Sayfa | Konu |
|---|---|
| [DNS](03-Roller/DNS.md) | Zone'lar, kayıt türleri, forwarder, scavenging |
| [DHCP](03-Roller/DHCP.md) | Scope, exclusion, lease, option, reservation, relay, failover |
| [File Server](03-Roller/File-Server.md) | Share vs NTFS izinleri, ABE, shadow copy, FSRM |
| [DFS](03-Roller/DFS.md) | DFS Namespaces ve DFS Replication |
| [Print Server](03-Roller/Print-Server.md) | Yazıcı paylaşımı, GPO ile dağıtım, PrintBrm, Universal Print |
| [NPS / RADIUS](03-Roller/NPS-RADIUS.md) | 802.1X Wi-Fi, VPN ve cihaz girişi için RADIUS, PEAP/EAP-TLS |
| [AD CS (Sertifika Hizmetleri)](03-Roller/AD-CS-Sertifika.md) | Kurumsal CA, şablonlar, auto-enrollment, LDAPS |
| [IIS](03-Roller/IIS.md) | Web sitesi yayınlama, binding, HTTPS |
| [RDP](03-Roller/RDP.md) | GPO ile RDP, NLA, uzaktan kapatma, güvenlik |
| [RRAS](03-Roller/RRAS.md) | Static route, RIP, NAT |
| [VPN Client-to-Site](03-Roller/VPN-Client-to-Site.md) | RRAS ile PPTP/L2TP/SSTP/IKEv2 |
| [WSUS](03-Roller/WSUS.md) | Kurulum, GPO, manuel import, hatalar, kaldırma, bakım |

## 04 - Yedekleme
| Sayfa | Konu |
|---|---|
| [Windows Server Backup](04-Yedekleme/Windows-Server-Backup.md) | wbadmin, System State, AD geri yükleme |

## 05 - Sorun Giderme
| Sayfa | Konu |
|---|---|
| [KB5034439 / 0x80070643](05-Sorun-Giderme/KB5034439-WinRE.md) | WinRE bölümünü büyütme |
| [Disk Harf Atama](05-Sorun-Giderme/Disk-Harf-Atama.md) | diskpart `assign letter` |
| [Klavye TR-Q / TR-F](05-Sorun-Giderme/Klavye-TR-Q-F.md) | Oturum açma ekranı klavye düzeni |
| [Parola Sıfırlama](05-Sorun-Giderme/Sifre-Sifirlama.md) | Domain kullanıcı, DSRM, Windows LAPS |

## Scripts
[ImportUpdateToWSUS.ps1, WSUS-Cleanup.ps1](Scripts/README.md)

## Server Komutları
- `sconfig` --- Server Core / Desktop'ta menü tabanlı temel yapılandırma (isim, IP, domain, güncelleme, RDP)
- `dcdiag` --- Domain Controller sağlık testi
- `repadmin /replsummary` --- AD replikasyon özeti
- `netdom query fsmo` --- FSMO rollerinin hangi DC'de olduğunu gösterir
- `dnscmd /clearcache` --- sunucu tarafındaki DNS önbelleğini temizler
- `dcgpofix /target:Domain` --- Default Domain Policy'yi varsayılana sıfırlar (dikkat: özel ayarlar silinir)
- `gpupdate /force` / `gpresult /r` --- GPO uygulama ve kontrol
- `w32tm /query /status` --- saat senkronizasyon durumu
- `nltest /dsgetdc:ad.kemalck.com` --- DC bulma testi
- `Get-WindowsFeature | Where Installed` --- kurulu rol ve özellikler
- `Install-WindowsFeature <Ad> -IncludeManagementTools` --- rol kurma
- `Enter-PSSession -ComputerName SRV01` --- uzak PowerShell oturumu (WinRM)
- İstemci komutları için: [Windows CLI](../05-Windows/Windows-CLI.md) · [PowerShell](../05-Windows/PowerShell.md)

## Resmi Kaynaklar
- Microsoft Learn - Windows Server: https://learn.microsoft.com/windows-server/
- Windows Server Evaluation (180 gün deneme): https://www.microsoft.com/evalcenter
- Windows Admin Center (tarayıcıdan sunucu yönetimi): https://learn.microsoft.com/windows-server/manage/windows-admin-center/overview

---
<p align="center">
<a href="../05-Windows/README.md"><img src="https://img.shields.io/badge/%C3%96nceki-Windows-0078d4?style=flat-square" alt="Önceki Windows"></a>
<a href="../README.md"><img src="https://img.shields.io/badge/Ana-Sayfa-24292f?style=flat-square" alt="Ana Sayfa"></a>
<a href="../07-Sanallastirma/README.md"><img src="https://img.shields.io/badge/Sonraki-Sanalla%C5%9Ft%C4%B1rma-1f883d?style=flat-square" alt="Sonraki Sanallaştırma"></a>
</p>
