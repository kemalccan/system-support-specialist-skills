[🏠 Ana Sayfa](../README.md) › Ekler › Sözlük

# 📚 Sözlük (Kısaltmalar ve Terimler)

| Terim | Açılım | Kısa açıklama | Sayfa |
|---|---|---|---|
| AAA | Authentication, Authorization, Accounting | Merkezi kimlik doğrulama (TACACS+/RADIUS) | [Hardening](../03-Network-Security/Network-Hardening.md) |
| ACL | Access Control List | Trafik izin/engelleme listesi | [ACL](../02-Cisco/04-Guvenlik/ACL.md) |
| AD DS | Active Directory Domain Services | Microsoft dizin hizmeti | [Kurulum](../06-Windows-Server/01-Kurulum/Kurulum-ve-AD-DS.md) |
| ADC | Additional Domain Controller | Ek (yedek) DC | [FSMO ve ADC](../06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md) |
| APIPA | Automatic Private IP Addressing | DHCP yokken 169.254.x.x | [IP Adresleme](../01-Network-Temelleri/IP-Adresleme-ve-Subnetting.md) |
| ARP | Address Resolution Protocol | IP → MAC çözümleme | [DNS/DHCP/ARP](../01-Network-Temelleri/DNS-ve-DHCP-Temelleri.md) |
| BPDU | Bridge Protocol Data Unit | STP mesajı | [STP](../02-Cisco/02-Switching/STP.md) |
| CAL | Client Access License | Windows Server erişim lisansı | [Lisanslama](../06-Windows-Server/01-Kurulum/Lisanslama.md) |
| CDP / LLDP | Cisco Discovery Protocol / Link Layer Discovery Protocol | Komşu cihaz keşfi | [Security](../02-Cisco/04-Guvenlik/SECURITY.md) |
| CIDR | Classless Inter-Domain Routing | /24 gibi prefix gösterimi | [IP Adresleme](../01-Network-Temelleri/IP-Adresleme-ve-Subnetting.md) |
| DAI | Dynamic ARP Inspection | ARP spoofing koruması | [Security](../02-Cisco/04-Guvenlik/SECURITY.md) |
| DC | Domain Controller | AD sunucusu | [Windows Server](../06-Windows-Server/README.md) |
| DHCP | Dynamic Host Configuration Protocol | Otomatik IP dağıtımı | [DHCP](../06-Windows-Server/03-Roller/DHCP.md) |
| DLP | Data Loss Prevention | Veri sızıntısı önleme | [Fortigate](../04-Fortinet-Fortigate/README.md) |
| DMZ | Demilitarized Zone | Dışa açık sunucuların ayrı bölgesi | [Fortigate İlk Kurulum](../04-Fortinet-Fortigate/Ilk-Kurulum.md) |
| DNS | Domain Name System | İsim → IP çözümleme | [DNS](../06-Windows-Server/03-Roller/DNS.md) |
| DSRM | Directory Services Restore Mode | DC kurtarma modu | [Parola Sıfırlama](../06-Windows-Server/05-Sorun-Giderme/Sifre-Sifirlama.md) |
| DTP | Dynamic Trunking Protocol | Otomatik trunk müzakeresi | [VLAN](../02-Cisco/02-Switching/VLAN.md) |
| FQDN | Fully Qualified Domain Name | `dc01.ad.kemalck.com` | [DNS Temelleri](../01-Network-Temelleri/DNS-ve-DHCP-Temelleri.md) |
| FSMO | Flexible Single Master Operations | 5 özel AD rolü | [FSMO](../06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md) |
| GPO | Group Policy Object | Merkezi ayar politikası | [GPO](../06-Windows-Server/02-Active-Directory/GPO.md) |
| GVLK | Generic Volume License Key | KMS istemci anahtarı | [Lisanslama](../06-Windows-Server/01-Kurulum/Lisanslama.md) |
| HA | High Availability | Yüksek erişilebilirlik | |
| IPS / IDS | Intrusion Prevention / Detection System | Saldırı önleme / tespit | [Fortigate](../04-Fortinet-Fortigate/README.md) |
| IPsec | Internet Protocol Security | VPN şifreleme protokol ailesi | [Fortigate VPN](../04-Fortinet-Fortigate/VPN.md) |
| KMS | Key Management Service | Kurum içi toplu etkinleştirme | [Lisanslama](../06-Windows-Server/01-Kurulum/Lisanslama.md) |
| LACP / PAgP | Link Aggregation Control Protocol / Port Aggregation Protocol | EtherChannel müzakeresi | [EtherChannel](../02-Cisco/02-Switching/ETHERCHANNEL.md) |
| LAPS | Local Administrator Password Solution | Yerel admin parola yönetimi | [Parola Sıfırlama](../06-Windows-Server/05-Sorun-Giderme/Sifre-Sifirlama.md) |
| MAK | Multiple Activation Key | Toplu lisans anahtarı | [Lisanslama](../06-Windows-Server/01-Kurulum/Lisanslama.md) |
| MFA / 2FA | Multi-Factor / Two-Factor Authentication | Çok faktörlü doğrulama | |
| NAT / PAT | Network / Port Address Translation | Adres çevirimi | [NAT](../02-Cisco/03-Routing/NAT-PAT.md) |
| NGFW / UTM | Next-Generation Firewall / Unified Threat Management | Gelişmiş firewall | [Fortigate](../04-Fortinet-Fortigate/README.md) |
| NLA | Network Level Authentication | RDP ön kimlik doğrulama | [RDP](../06-Windows-Server/03-Roller/RDP.md) |
| NTP | Network Time Protocol | Saat senkronizasyonu | [DNS/DHCP/NTP](../01-Network-Temelleri/DNS-ve-DHCP-Temelleri.md) |
| OSPF | Open Shortest Path First | Link-state routing protokolü | [OSPF](../02-Cisco/03-Routing/OSPF.md) |
| OU | Organizational Unit | AD klasörü (GPO linklenir) | [AD PowerShell](../06-Windows-Server/02-Active-Directory/AD-PowerShell.md) |
| PDC Emulator | Primary Domain Controller Emulator | FSMO rolü (saat, parola) | [FSMO](../06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md) |
| RDP | Remote Desktop Protocol | Uzak masaüstü (TCP 3389) | [RDP](../06-Windows-Server/03-Roller/RDP.md) |
| RODC | Read-Only Domain Controller | Salt okunur DC | [Kurulum](../06-Windows-Server/01-Kurulum/Kurulum-ve-AD-DS.md) |
| RPO / RTO | Recovery Point / Time Objective | Kabul edilebilir veri kaybı / kesinti süresi | [Yedekleme](../08-Yedekleme-Veeam/README.md) |
| RRAS | Routing and Remote Access Service | Windows router/VPN | [RRAS](../06-Windows-Server/03-Roller/RRAS.md) |
| SID | Security Identifier | Nesnenin benzersiz güvenlik kimliği | [FSMO](../06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md) |
| SMB | Server Message Block | Windows dosya paylaşımı (TCP 445) | [File Server](../06-Windows-Server/03-Roller/File-Server.md) |
| SNMP | Simple Network Management Protocol | Cihaz izleme | [Hardening](../03-Network-Security/Network-Hardening.md) |
| SSH | Secure Shell | Şifreli uzak yönetim (TCP 22) | [SSH Hataları](../02-Cisco/05-Troubleshooting/SSH-Hatalari.md) |
| STP / RSTP | Spanning Tree / Rapid STP | L2 döngü önleme | [STP](../02-Cisco/02-Switching/STP.md) |
| SVI | Switch Virtual Interface | VLAN arayüzü (`interface vlan X`) | [L3 Switch](../02-Cisco/03-Routing/InterVLAN-Layer3-Switch.md) |
| VIP | Virtual IP | Fortigate port yönlendirme (DNAT) | [Fortigate Policy](../04-Fortinet-Fortigate/Firewall-Policy-NAT-VIP.md) |
| VLAN | Virtual LAN | Mantıksal ağ bölümleme | [VLAN](../02-Cisco/02-Switching/VLAN.md) |
| VPN | Virtual Private Network | Şifreli tünel | [Fortigate VPN](../04-Fortinet-Fortigate/VPN.md) |
| VTP | VLAN Trunking Protocol | VLAN bilgisi dağıtımı | [VLAN](../02-Cisco/02-Switching/VLAN.md) |
| WID | Windows Internal Database | WSUS varsayılan veritabanı | [WSUS](../06-Windows-Server/03-Roller/WSUS.md) |
| WinRE | Windows Recovery Environment | Windows kurtarma ortamı | [KB5034439](../06-Windows-Server/05-Sorun-Giderme/KB5034439-WinRE.md) |
| WSUS | Windows Server Update Services | Merkezi güncelleme | [WSUS](../06-Windows-Server/03-Roller/WSUS.md) |

---
[🏠 Ana Sayfaya Dön](../README.md)
