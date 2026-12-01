[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Portlar ve Protokoller

# Sık Kullanılan Port Numaraları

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

## Kontrol Komutları
- Windows: `netstat -ano | findstr :3389` · `Test-NetConnection sunucu -Port 443`
- Linux: `ss -tulpn` · `nc -zv sunucu 443`
- Ağdan: `nmap -p 1-1024 sunucu` → [Nmap](../03-Network-Security/Nmap.md)

## Kaynak
- IANA Service Name and Port Number Registry: https://www.iana.org/assignments/service-names-port-numbers
- Microsoft - Service overview and network port requirements for Windows: https://learn.microsoft.com/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements

---
İlgili: [OSI ve TCP/IP](OSI-ve-TCP-IP.md) · [Fortigate Policy](../04-Fortinet-Fortigate/Firewall-Policy-NAT-VIP.md) · [ACL](../02-Cisco/04-Guvenlik/ACL.md)
