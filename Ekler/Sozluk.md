<sub>[🏠 Ana Sayfa](../README.md) › [Ekler](README.md) › Sözlük</sub>

# 📚 Sözlük (Kısaltmalar ve Terimler)

| Terim | Açılım | Kısa açıklama | Sayfa |
|---|---|---|---|
| AAA | Authentication, Authorization, Accounting | Merkezi kimlik doğrulama (TACACS+/RADIUS) | [Hardening](../03-Network-Security/Network-Hardening.md) |
| ACL | Access Control List | Trafik izin/engelleme listesi | [ACL](../02-Cisco/04-Guvenlik/ACL.md) |
| AD CS | Active Directory Certificate Services | Kurumsal sertifika otoritesi | [AD CS](../06-Windows-Server/03-Roller/AD-CS-Sertifika.md) |
| AD DS | Active Directory Domain Services | Microsoft dizin hizmeti | [Kurulum](../06-Windows-Server/01-Kurulum/Kurulum-ve-AD-DS.md) |
| ADC | Additional Domain Controller | Ek (yedek) DC | [FSMO ve ADC](../06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md) |
| APIPA | Automatic Private IP Addressing | DHCP yokken 169.254.x.x | [IP Adresleme](../01-Network-Temelleri/05-IP-Adresleme-ve-Subnetting.md) |
| ARP | Address Resolution Protocol | IP → MAC çözümleme | [DNS/DHCP/ARP](../01-Network-Temelleri/10-DNS-DHCP-ARP-NTP.md) |
| Autopilot | Windows Autopilot | Kutudan çıktığı gibi otomatik cihaz kurulumu | [Intune](../11-Microsoft-365/Intune-ve-Autopilot.md) |
| BPDU | Bridge Protocol Data Unit | STP mesajı | [STP](../02-Cisco/02-Switching/STP.md) |
| CAL | Client Access License | Windows Server erişim lisansı | [Lisanslama](../06-Windows-Server/01-Kurulum/Lisanslama.md) |
| CAPWAP | Control And Provisioning of Wireless Access Points | AP-WLC tünel protokolü | [WLC](../02-Cisco/06-Yonetim-ve-Otomasyon/Wireless-WLC.md) |
| CDP / LLDP | Cisco Discovery Protocol / Link Layer Discovery Protocol | Komşu cihaz keşfi | [Security](../02-Cisco/04-Guvenlik/SECURITY.md) |
| CIDR | Classless Inter-Domain Routing | /24 gibi prefix gösterimi | [IP Adresleme](../01-Network-Temelleri/05-IP-Adresleme-ve-Subnetting.md) |
| Conditional Access | Koşullu Erişim | Entra ID'de koşula bağlı erişim politikaları | [MFA ve CA](../11-Microsoft-365/MFA-ve-Conditional-Access.md) |
| DAI | Dynamic ARP Inspection | ARP spoofing koruması | [Security](../02-Cisco/04-Guvenlik/SECURITY.md) |
| DC | Domain Controller | AD sunucusu | [Windows Server](../06-Windows-Server/README.md) |
| DFS | Distributed File System | Tek isim altında paylaşımlar + replikasyon | [DFS](../06-Windows-Server/03-Roller/DFS.md) |
| DHCP | Dynamic Host Configuration Protocol | Otomatik IP dağıtımı | [DHCP](../06-Windows-Server/03-Roller/DHCP.md) |
| DKIM / DMARC / SPF | DomainKeys Identified Mail / Domain-based Message Authentication / Sender Policy Framework | E-posta sahteciliğine karşı DNS kayıtları | [Exchange Online](../11-Microsoft-365/Exchange-Online.md#e-posta-dns-kayıtları-ve-güvenliği-spf-dkim-dmarc) |
| DLP | Data Loss Prevention | Veri sızıntısı önleme | [Fortigate](../04-Fortinet-Fortigate/README.md) |
| DMZ | Demilitarized Zone | Dışa açık sunucuların ayrı bölgesi | [Fortigate İlk Kurulum](../04-Fortinet-Fortigate/Ilk-Kurulum.md) |
| DNS | Domain Name System | İsim → IP çözümleme | [DNS](../06-Windows-Server/03-Roller/DNS.md) |
| DSCP / CoS | Differentiated Services Code Point / Class of Service | QoS öncelik işaretleri | [QoS](../01-Network-Temelleri/13-QoS-ve-VoIP.md) |
| DSRM | Directory Services Restore Mode | DC kurtarma modu | [Parola Sıfırlama](../06-Windows-Server/05-Sorun-Giderme/Sifre-Sifirlama.md) |
| DTP | Dynamic Trunking Protocol | Otomatik trunk müzakeresi | [VLAN](../02-Cisco/02-Switching/VLAN.md) |
| EAP / 802.1X | Extensible Authentication Protocol | Port/Wi-Fi tabanlı kimlik doğrulama | [NPS](../06-Windows-Server/03-Roller/NPS-RADIUS.md) |
| Entra ID | Microsoft Entra ID (eski Azure AD) | Microsoft bulut kimlik hizmeti | [Entra ID](../11-Microsoft-365/Entra-ID-ve-Hibrit-Kimlik.md) |
| FHRP / HSRP / VRRP | First Hop Redundancy Protocol | Gateway yedekliliği | [HSRP](../02-Cisco/03-Routing/HSRP.md) |
| FQDN | Fully Qualified Domain Name | `dc01.ad.kemalck.com` | [DNS Temelleri](../01-Network-Temelleri/10-DNS-DHCP-ARP-NTP.md) |
| FSMO | Flexible Single Master Operations | 5 özel AD rolü | [FSMO](../06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md) |
| FSSO | Fortinet Single Sign-On | AD kullanıcısına göre Fortigate policy | [LDAP/FSSO](../04-Fortinet-Fortigate/Kullanici-Dogrulama-LDAP-FSSO.md) |
| GPO | Group Policy Object | Merkezi ayar politikası | [GPO](../06-Windows-Server/02-Active-Directory/GPO.md) |
| GVLK | Generic Volume License Key | KMS istemci anahtarı | [Lisanslama](../06-Windows-Server/01-Kurulum/Lisanslama.md) |
| HA | High Availability | Yüksek erişilebilirlik | |
| Intune | Microsoft Intune | Bulut tabanlı cihaz/uygulama yönetimi (MDM/MAM) | [Intune](../11-Microsoft-365/Intune-ve-Autopilot.md) |
| IPS / IDS | Intrusion Prevention / Detection System | Saldırı önleme / tespit | [Fortigate](../04-Fortinet-Fortigate/README.md) |
| IPsec | Internet Protocol Security | VPN şifreleme protokol ailesi | [Fortigate VPN](../04-Fortinet-Fortigate/VPN.md) |
| ITIL | Information Technology Infrastructure Library | IT hizmet yönetimi çerçevesi | [IT Süreçleri](IT-Destek-Surecleri.md) |
| KMS | Key Management Service | Kurum içi toplu etkinleştirme | [Lisanslama](../06-Windows-Server/01-Kurulum/Lisanslama.md) |
| LACP / PAgP | Link Aggregation Control Protocol / Port Aggregation Protocol | EtherChannel müzakeresi | [EtherChannel](../02-Cisco/02-Switching/ETHERCHANNEL.md) |
| LAPS | Local Administrator Password Solution | Yerel admin parola yönetimi | [Parola Sıfırlama](../06-Windows-Server/05-Sorun-Giderme/Sifre-Sifirlama.md) |
| MAK | Multiple Activation Key | Toplu lisans anahtarı | [Lisanslama](../06-Windows-Server/01-Kurulum/Lisanslama.md) |
| MFA / 2FA | Multi-Factor / Two-Factor Authentication | Çok faktörlü doğrulama | |
| MTU | Maximum Transmission Unit | Taşınabilecek en büyük paket (1500 byte) | [Ethernet](../01-Network-Temelleri/04-Ethernet-ve-Switching-Temelleri.md) |
| NAT / PAT | Network / Port Address Translation | Adres çevirimi | [NAT](../02-Cisco/03-Routing/NAT-PAT.md) |
| NDP | Neighbor Discovery Protocol | IPv6'da ARP karşılığı | [IPv6](../01-Network-Temelleri/07-IPv6.md) |
| NetFlow | | Trafik akış analizi (kim kiminle konuşuyor) | [Ağ Yönetimi](../01-Network-Temelleri/15-Ag-Yonetimi-ve-Izleme.md) |
| NGFW / UTM | Next-Generation Firewall / Unified Threat Management | Gelişmiş firewall | [Fortigate](../04-Fortinet-Fortigate/README.md) |
| NLA | Network Level Authentication | RDP ön kimlik doğrulama | [RDP](../06-Windows-Server/03-Roller/RDP.md) |
| NPS | Network Policy Server | Microsoft RADIUS sunucusu | [NPS](../06-Windows-Server/03-Roller/NPS-RADIUS.md) |
| NTP | Network Time Protocol | Saat senkronizasyonu | [DNS/DHCP/NTP](../01-Network-Temelleri/10-DNS-DHCP-ARP-NTP.md) |
| OSPF | Open Shortest Path First | Link-state routing protokolü | [OSPF](../02-Cisco/03-Routing/OSPF.md) |
| OU | Organizational Unit | AD klasörü (GPO linklenir) | [AD PowerShell](../06-Windows-Server/02-Active-Directory/AD-PowerShell.md) |
| PDC Emulator | Primary Domain Controller Emulator | FSMO rolü (saat, parola) | [FSMO](../06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md) |
| PoE | Power over Ethernet | Ağ kablosu üzerinden elektrik | [Kablolama](../01-Network-Temelleri/03-Kablolama-ve-Fiziksel-Katman.md#poe-power-over-ethernet) |
| RAID | Redundant Array of Independent Disks | Disk yedekliliği/performansı (yedek değildir!) | [Donanım](Donanim-ve-Depolama.md#raid) |
| RDP | Remote Desktop Protocol | Uzak masaüstü (TCP 3389) | [RDP](../06-Windows-Server/03-Roller/RDP.md) |
| RODC | Read-Only Domain Controller | Salt okunur DC | [Kurulum](../06-Windows-Server/01-Kurulum/Kurulum-ve-AD-DS.md) |
| RPO / RTO | Recovery Point / Time Objective | Kabul edilebilir veri kaybı / kesinti süresi | [Yedekleme](../08-Yedekleme-Veeam/README.md) |
| RRAS | Routing and Remote Access Service | Windows router/VPN | [RRAS](../06-Windows-Server/03-Roller/RRAS.md) |
| SD-WAN | Software-Defined WAN | Çoklu WAN hattının akıllı kullanımı | [Fortigate SD-WAN](../04-Fortinet-Fortigate/SD-WAN.md) |
| SID | Security Identifier | Nesnenin benzersiz güvenlik kimliği | [FSMO](../06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md) |
| SLA | Service Level Agreement | Hizmet seviyesi taahhüdü | [IT Süreçleri](IT-Destek-Surecleri.md#sla-ola-ve-kpi) |
| SLAAC | Stateless Address Autoconfiguration | IPv6 otomatik adres | [IPv6](../01-Network-Temelleri/07-IPv6.md) |
| SMB | Server Message Block | Windows dosya paylaşımı (TCP 445) | [File Server](../06-Windows-Server/03-Roller/File-Server.md) |
| SNMP | Simple Network Management Protocol | Cihaz izleme | [Hardening](../03-Network-Security/Network-Hardening.md) |
| SPAN | Switched Port Analyzer | Port mirroring | [Cihaz Yönetimi](../02-Cisco/06-Yonetim-ve-Otomasyon/Cihaz-Yonetimi.md#span-port-mirroring) |
| SSH | Secure Shell | Şifreli uzak yönetim (TCP 22) | [SSH Hataları](../02-Cisco/05-Troubleshooting/SSH-Hatalari.md) |
| SSID | Service Set Identifier | Kablosuz ağ adı | [Wi-Fi](../01-Network-Temelleri/11-Kablosuz-Ag-WiFi.md) |
| STP / RSTP | Spanning Tree / Rapid STP | L2 döngü önleme | [STP](../02-Cisco/02-Switching/STP.md) |
| SVI | Switch Virtual Interface | VLAN arayüzü (`interface vlan X`) | [L3 Switch](../02-Cisco/03-Routing/InterVLAN-Layer3-Switch.md) |
| TPM | Trusted Platform Module | Donanım güvenlik yongası (BitLocker, Windows 11) | [BitLocker](../05-Windows/BitLocker-ve-Defender.md) |
| UPS | Uninterruptible Power Supply | Kesintisiz güç kaynağı | [Donanım](Donanim-ve-Depolama.md#ups-kesintisiz-güç-kaynağı) |
| VIP | Virtual IP | Fortigate port yönlendirme (DNAT) | [Fortigate Policy](../04-Fortinet-Fortigate/Firewall-Policy-NAT-VIP.md) |
| VLAN | Virtual LAN | Mantıksal ağ bölümleme | [VLAN](../02-Cisco/02-Switching/VLAN.md) |
| VoIP / SIP / RTP | Voice over IP | IP üzerinden ses, sinyalleşme, medya | [VoIP](../01-Network-Temelleri/13-QoS-ve-VoIP.md) |
| VPN | Virtual Private Network | Şifreli tünel | [Fortigate VPN](../04-Fortinet-Fortigate/VPN.md) |
| VTP | VLAN Trunking Protocol | VLAN bilgisi dağıtımı | [VLAN](../02-Cisco/02-Switching/VLAN.md) |
| WID | Windows Internal Database | WSUS varsayılan veritabanı | [WSUS](../06-Windows-Server/03-Roller/WSUS.md) |
| WinRE | Windows Recovery Environment | Windows kurtarma ortamı | [KB5034439](../06-Windows-Server/05-Sorun-Giderme/KB5034439-WinRE.md) |
| WLC | Wireless LAN Controller | AP'leri merkezi yöneten cihaz | [WLC](../02-Cisco/06-Yonetim-ve-Otomasyon/Wireless-WLC.md) |
| WSUS | Windows Server Update Services | Merkezi güncelleme | [WSUS](../06-Windows-Server/03-Roller/WSUS.md) |
| Zero Trust | | "Asla güvenme, her zaman doğrula" güvenlik modeli | [Ağ Güvenliği](../01-Network-Temelleri/12-Ag-Guvenligi-Temelleri.md#zero-trust) |

---
<sub>[🏠 Ana Sayfaya Dön](../README.md)</sub>
