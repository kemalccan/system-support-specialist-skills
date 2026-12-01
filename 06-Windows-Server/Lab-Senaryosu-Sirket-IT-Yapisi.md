<sub>[🏠 Ana Sayfa](../README.md) › [Windows Server](README.md) › Lab Senaryosu</sub>

# Lab Senaryosu: Şirket IT Yapısı ve Envanteri

> Bu sayfa, Windows Server / Cisco / Fortigate / Veeam konularını uygulamak için kurgulanmış **örnek (hayali) bir şirket** yapısıdır. Lab'inizi (VMware Workstation / ESXi / Hyper-V) bu senaryoya göre kurabilirsiniz.


## 1. Genel Yapı:
### İstanbul Lokasyonu:
- 150 çalışan
- Merkez ofis
- Ana veri merkezi

### Kocaeli Lokasyonu:
- 100 çalışan
- Yedek veri merkezi

## 2. Sunucu Yapısı:
### İstanbul Veri Merkezi:
#### Active Directory Sunucuları:
- **DC01 - İlk Domain Controller (PDC Emulator dahil tüm FSMO rolleri)**
  - İşletim Sistemi: Windows Server 2022
  - Rol: AD DS, DNS, DHCP
- **DC02 - Additional Domain Controller (ADC)**
  - İşletim Sistemi: Windows Server 2022
  - Rol: AD DS, DNS

#### File Server:
- İşletim Sistemi: Windows Server 2022
- Rol: Dosya paylaşımı ve depolama

#### Application Server:
- İşletim Sistemi: Windows Server 2022
- Rol: Şirket içi uygulamalar (örneğin, ERP, CRM)

#### Exchange Server:
- İşletim Sistemi: Windows Server 2022
- Rol: E-posta hizmetleri

#### Backup Server:
- İşletim Sistemi: Windows Server 2022
- Rol: Yedekleme ve geri yükleme hizmetleri

### Kocaeli Veri Merkezi:
#### Active Directory Sunucuları:
- **Read-Only Domain Controller (RODC)**
  - İşletim Sistemi: Windows Server 2022
  - Rol: AD DS, DNS

#### File Server:
- İşletim Sistemi: Windows Server 2022
- Rol: Dosya paylaşımı ve depolama

#### Backup Server:
- İşletim Sistemi: Windows Server 2022
- Rol: Yedekleme ve geri yükleme hizmetleri

## 3. Çalışan Profilleri:
### Üst Yönetim:
- CEO
- CFO
- COO
- CIO

### Orta Yönetim:
- IT Müdürü
- Finans Müdürü
- İnsan Kaynakları Müdürü
- Satış Müdürü

### IT Ekibi:
- Sistem Yöneticileri (3 kişi)
- Ağ Yöneticileri (2 kişi)
- Yardım Masası Uzmanları (4 kişi)

### Diğer Çalışanlar:
- Finans Ekibi (20 kişi)
- İnsan Kaynakları Ekibi (10 kişi)
- Satış Ekibi (30 kişi)
- Üretim Ekibi (60 kişi)
- Pazarlama Ekibi (20 kişi)

## 4. IT Envanteri:
### Ağ Cihazları:
#### Router ve Switchler:
- Cisco ISR Router (İstanbul)
- Cisco Catalyst Switch (İstanbul ve Kocaeli)

#### Firewall:
- Fortinet FortiGate

#### VPN Cihazları:
- Cisco ASA VPN Cihazı

### Sunucu Donanımı:
#### İstanbul Veri Merkezi:
- Dell PowerEdge R740 (4 adet)
- Dell EMC Unity 300 (Storage)

#### Kocaeli Veri Merkezi:
- Dell PowerEdge R540 (2 adet)
- Dell EMC Unity 300 (Storage)

## 5. Windows Server Üzerinde Kullanıcı Oluşturma:
### Active Directory Kullanıcıları ve Grupları:
#### Organizational Units (OU):
- İstanbul
  - Users
  - Computers
- Kocaeli
  - Users
  - Computers

#### Kullanıcı Grupları:
- İstanbul Users
- Kocaeli Users
- IT Admins
- Finance
- HR
- Sales
- Marketing
- Production

## 6. Lab'de Uygulama Sırası ve İlgili Sayfalar
| Adım | Yapılacak | Sayfa |
|---|---|---|
| 1 | IP planı ve VLAN'lar (İstanbul 192.168.16.0/24, Kocaeli 192.168.17.0/24) | [Subnetting](../01-Network-Temelleri/05-IP-Adresleme-ve-Subnetting.md) · [VLAN](../02-Cisco/02-Switching/VLAN.md) |
| 2 | Sanallaştırma ortamı | [Sanallaştırma](../07-Sanallastirma/README.md) |
| 3 | DC01 kurulumu, AD DS, DNS | [Kurulum ve AD DS](01-Kurulum/Kurulum-ve-AD-DS.md) · [DNS](03-Roller/DNS.md) |
| 4 | DHCP (her VLAN için scope) | [DHCP](03-Roller/DHCP.md) |
| 5 | OU / grup / kullanıcı yapısı | [AD PowerShell](02-Active-Directory/AD-PowerShell.md) |
| 6 | DC02 (ADC) ve FSMO | [FSMO ve ADC](02-Active-Directory/FSMO-ve-ADC.md) |
| 7 | GPO'lar (parola, kilitleme, RDP, WSUS) | [GPO](02-Active-Directory/GPO.md) · [RDP](03-Roller/RDP.md) |
| 8 | File Server ve izinler | [File Server](03-Roller/File-Server.md) |
| 9 | WSUS | [WSUS](03-Roller/WSUS.md) |
| 9a | Kurumsal CA (LDAPS, Wi-Fi sertifikaları) | [AD CS](03-Roller/AD-CS-Sertifika.md) |
| 9b | Kurumsal Wi-Fi (802.1X) | [NPS / RADIUS](03-Roller/NPS-RADIUS.md) |
| 9c | Yazıcılar | [Print Server](03-Roller/Print-Server.md) |
| 10 | İstanbul ↔ Kocaeli bağlantısı | [RRAS](03-Roller/RRAS.md) veya [Fortigate Site-to-Site VPN](../04-Fortinet-Fortigate/VPN.md) |
| 11 | Uzaktan erişim VPN | [RRAS VPN](03-Roller/VPN-Client-to-Site.md) · [Fortigate VPN](../04-Fortinet-Fortigate/VPN.md) |
| 12 | Kocaeli site'ı ve RODC | [AD Sites ve Trust](02-Active-Directory/AD-Sites-ve-Trust.md) |
| 12a | Lokasyonlar arası dosya erişimi | [DFS](03-Roller/DFS.md) |
| 12b | Microsoft 365 hibrit kimlik | [Entra ID](../11-Microsoft-365/Entra-ID-ve-Hibrit-Kimlik.md) |
| 13 | Yedekleme | [Veeam](../08-Yedekleme-Veeam/Veeam-Backup-Replication.md) |
| 14 | Güvenlik sıkılaştırma | [Network Hardening](../03-Network-Security/Network-Hardening.md) |

> Not: Senaryoda VPN için hem Fortigate hem Cisco ASA listelenmiştir; gerçek bir ortamda genellikle tek bir çözüm (örn. sadece Fortigate) kullanılır. Exchange Server yerine günümüzde çoğu kurum Exchange Online (Microsoft 365) tercih etmektedir.
