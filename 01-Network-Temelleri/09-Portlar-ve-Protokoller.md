<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Portlar ve Protokoller</sub>

# 🔢 Portlar ve Protokoller

Port aralıkları: **0-1023** Well-known · **1024-49151** Registered · **49152-65535** Dynamic/Ephemeral (istemcinin kaynak portları)

| Port | Protokol | Servis | Not |
|---|---|---|---|
| 20, 21 | TCP | FTP (data, control) | Şifresiz; yerine SFTP/FTPS |
| 22 | TCP | SSH, SFTP, SCP | Güvenli uzak yönetim |
| 23 | TCP | Telnet | ⚠️ Şifresiz, kullanmayın |
| 25 | TCP | SMTP | Sunucular arası e-posta |
| 53 | UDP / TCP | DNS | Sorgular UDP; zone transfer ve büyük cevaplar TCP |
| 67, 68 | UDP | DHCP (sunucu, istemci) | |
| 69 | UDP | TFTP | Cisco IOS/config aktarımı, PXE |
| 80 | TCP | HTTP | |
| 88 | TCP / UDP | Kerberos | AD kimlik doğrulama |
| 110 | TCP | POP3 | |
| 123 | UDP | NTP | Saat senkronizasyonu |
| 135 | TCP | RPC Endpoint Mapper | Windows yönetimi, AD |
| 137-139 | UDP / TCP | NetBIOS | Eski Windows ağ paylaşımı |
| 143 | TCP | IMAP | |
| 161, 162 | UDP | SNMP, SNMP Trap | Ağ izleme |
| 389 | TCP / UDP | LDAP | AD dizin sorguları |
| 443 | TCP | HTTPS | (UDP 443 = HTTP/3 QUIC) |
| 445 | TCP | SMB | Dosya paylaşımı. ⚠️ İnternete asla açmayın |
| 464 | TCP / UDP | Kerberos parola değişimi | |
| 465 / 587 | TCP | SMTPS / SMTP Submission | İstemciden e-posta gönderme |
| 500 | UDP | IKE (IPsec VPN) | |
| 514 | UDP | Syslog | |
| 636 | TCP | LDAPS | Şifreli LDAP |
| 853 | TCP | DNS over TLS | |
| 993 / 995 | TCP | IMAPS / POP3S | |
| 1194 | UDP | OpenVPN | |
| 1433 | TCP | Microsoft SQL Server | |
| 1723 | TCP | PPTP | ⚠️ Güvensiz VPN |
| 1812, 1813 | UDP | RADIUS (auth, accounting) | NPS, 802.1X |
| 3268 / 3269 | TCP | Global Catalog / GC SSL | AD |
| 3306 | TCP | MySQL / MariaDB | |
| 3389 | TCP / UDP | RDP | ⚠️ İnternete doğrudan açmayın |
| 4500 | UDP | IPsec NAT-T | |
| 5060 / 5061 | UDP / TCP | SIP / SIP-TLS | VoIP |
| 5985 / 5986 | TCP | WinRM (HTTP / HTTPS) | PowerShell Remoting |
| 8530 / 8531 | TCP | WSUS (HTTP / HTTPS) | |
| 9090 | TCP | Cockpit (Linux web yönetimi) | |
| 9392 | TCP | Veeam Backup Service (konsol bağlantısı) | |
| 10443 / 8443 | TCP | Fortigate/çeşitli cihazlarda alternatif HTTPS yönetim | Cihaza göre değişir |

## Protokoller Ne İşe Yarar?

### Web
| Protokol | Açıklama |
|---|---|
| **HTTP** (80) | Web sayfası aktarımı, şifresiz. Sürümler: HTTP/1.1, HTTP/2 (tek bağlantıda çoklu istek), HTTP/3 (UDP üzerinde QUIC) |
| **HTTPS** (443) | HTTP + **TLS** şifrelemesi. Sunucunun kimliği **sertifika** ile doğrulanır |
| **TLS** | Taşıma katmanı şifreleme protokolü. Güncel sürümler **TLS 1.2 ve 1.3**; SSL 2.0/3.0 ve TLS 1.0/1.1 güvensizdir ve kapatılmalıdır |

HTTP durum kodları: `200` OK · `301/302` yönlendirme · `401` kimlik doğrulama gerekli · `403` yasak · `404` bulunamadı · `500` sunucu hatası · `502/503/504` gateway/servis/zaman aşımı (genelde arka uç sunucu veya proxy sorunu)

### E-posta
| Protokol | Port | Görev |
|---|---|---|
| **SMTP** | 25 | Sunucular arası posta iletimi |
| **SMTP Submission** | 587 (STARTTLS) / 465 (TLS) | İstemciden/uygulamadan (yazıcı, tarayıcı) posta gönderme |
| **POP3 / POP3S** | 110 / 995 | Postayı indirip (genelde) sunucudan silme |
| **IMAP / IMAPS** | 143 / 993 | Postayı sunucuda tutarak senkronize okuma (çoklu cihaz) |
| Exchange / M365 | 443 | Outlook, MAPI over HTTP ve Exchange Web Services HTTPS üzerinden çalışır |
E-posta güvenliği (SPF, DKIM, DMARC): [Exchange Online](../11-Microsoft-365/Exchange-Online.md#e-posta-dns-kayıtları-ve-güvenliği-spf-dkim-dmarc)

### Dosya Aktarımı ve Paylaşım
| Protokol | Açıklama |
|---|---|
| **FTP** (20/21) | Eski, şifresiz; kullanıcı adı/parola açık gider |
| **SFTP** (22) | SSH üzerinden dosya aktarımı (FTP ile ilgisi yoktur), önerilen |
| **FTPS** (990 / 21+TLS) | FTP + TLS |
| **TFTP** (UDP 69) | Kimlik doğrulamasız basit aktarım; Cisco IOS/config, PXE boot, IP telefon config |
| **SMB** (445) | Windows dosya/yazıcı paylaşımı. SMBv1 kapatılmalı; SMBv3 şifreleme destekler |
| **NFS** (2049) | Unix/Linux ve VMware datastore dosya paylaşımı |
| **iSCSI** (3260) | Ağ üzerinden blok depolama (SAN) |

### Uzaktan Erişim ve Yönetim
| Protokol | Açıklama |
|---|---|
| **SSH** (22) | Şifreli komut satırı yönetimi (Linux, network cihazları) |
| **Telnet** (23) | Şifresiz; kullanılmamalı |
| **RDP** (3389) | Windows uzak masaüstü |
| **VNC** (5900) | Platformdan bağımsız uzak masaüstü |
| **WinRM** (5985/5986) | PowerShell Remoting |
| **SNMP** (UDP 161/162) | Cihaz izleme; v3 kullanın → [Ağ Yönetimi](15-Ag-Yonetimi-ve-Izleme.md) |
| **Syslog** (UDP 514) | Log toplama |

### Kimlik Doğrulama ve Dizin
| Protokol | Açıklama |
|---|---|
| **Kerberos** (88) | Active Directory'nin varsayılan kimlik doğrulama protokolü; bilet (ticket) tabanlı, saat senkronu ister |
| **NTLM** | Eski Windows kimlik doğrulaması; Kerberos çalışmazsa devreye girer, kademeli olarak kaldırılmaktadır |
| **LDAP / LDAPS** (389 / 636) | Dizin sorgulama (kullanıcı/grup). Fortigate, VPN ve uygulamalar AD'yi LDAP ile sorgular; LDAPS (şifreli) tercih edilmeli |
| **RADIUS** (UDP 1812/1813) | Ağ erişimi kimlik doğrulaması (Wi-Fi 802.1X, VPN); Windows'ta NPS → [NPS](../06-Windows-Server/03-Roller/NPS-RADIUS.md) |
| **TACACS+** (TCP 49) | Network cihazlarına yönetici girişi için AAA (komut bazında yetkilendirme) |
| **SAML / OAuth 2.0 / OpenID Connect** | Web ve bulut uygulamalarında tek oturum açma (SSO); Entra ID kullanır |

## Kontrol Komutları
- Windows: `netstat -ano | findstr :3389` · `Test-NetConnection sunucu -Port 443`
- Linux: `ss -tulpn` · `nc -zv sunucu 443`
- Ağdan: `nmap -p 1-1024 sunucu` → [Nmap](../03-Network-Security/Nmap.md)

## Kaynak
- IANA Service Name and Port Number Registry: https://www.iana.org/assignments/service-names-port-numbers
- Microsoft - Service overview and network port requirements for Windows: https://learn.microsoft.com/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements

---
<sub>İlgili: [OSI ve TCP/IP](02-OSI-ve-TCP-IP.md) · [Fortigate Policy](../04-Fortinet-Fortigate/Firewall-Policy-NAT-VIP.md) · [ACL](../02-Cisco/04-Guvenlik/ACL.md)</sub>
