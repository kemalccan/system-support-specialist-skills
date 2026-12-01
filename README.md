<div align="center">

# 🛠️ System Support Specialist Skills

**Sistem Destek Uzmanı için A'dan Z'ye Türkçe Rehber**

Network · Cisco · Network Security · Fortinet · Windows · Windows Server · Sanallaştırma · Yedekleme · Linux · Git

[![Visitor](https://visitor-badge.laobi.icu/badge?page_id=kemalcankrlsn.system-support-specialist-skills)](#)
![Last Commit](https://img.shields.io/github/last-commit/kemalcankrlsn/system-support-specialist-skills)
![Dil](https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e-red)

</div>

---

Bu depo, bir **sistem destek uzmanının** günlük işinde ihtiyaç duyduğu bilgileri; kurulum adımları, komutlar, yapılandırma örnekleri ve sorun giderme notları halinde bir araya getirir. İçerik gerçek lab çalışmalarından ve sahadaki deneyimlerden derlenmiştir; teknik bilgiler resmi üretici dokümanlarıyla kontrol edilmiş ve her sayfada kaynakları verilmiştir.

> 🚀 **İlk kez mi buradasınız?** → **[Başlangıç: Bu rehber nasıl kullanılır?](00-Baslangic/README.md)** (öğrenme yolu, ücretsiz lab ortamı, yazım kuralları)

## 🗺️ Bölümler

| # | Bölüm | Neler var? |
|:-:|---|---|
| 00 | 🚀 **[Başlangıç](00-Baslangic/README.md)** | Öğrenme yolu, ücretsiz lab ortamı kurulumu, sayfa yazım kuralları |
| 01 | 🌐 **[Network Temelleri](01-Network-Temelleri/README.md)** | OSI/TCP-IP, IP adresleme ve subnetting, portlar, DNS/DHCP/ARP, sorun giderme metodolojisi |
| 02 | 🔌 **[Cisco](02-Cisco/README.md)** | Temel yapılandırma, VLAN/VTP/DTP, STP, EtherChannel, static routing, OSPF, NAT, InterVLAN, DHCP, switch güvenliği, ACL |
| 03 | 🛡️ **[Network Security](03-Network-Security/README.md)** | Network hardening kontrol listesi, ağ izleme (Wireshark), Nmap, hping3 |
| 04 | 🔥 **[Fortinet Fortigate](04-Fortinet-Fortigate/README.md)** | UTM özellikleri, ilk kurulum, firewall policy/NAT/VIP, IPsec VPN, CLI, troubleshooting |
| 05 | 🪟 **[Windows](05-Windows/README.md)** | CMD ve PowerShell komutları, help desk sorun giderme, Hyper-V/VMware, ipuçları |
| 06 | 🖥️ **[Windows Server](06-Windows-Server/README.md)** | AD DS kurulumu, FSMO, GPO, DNS, DHCP, File Server, IIS, RDP, RRAS/VPN, WSUS, yedekleme, sorun giderme |
| 07 | ☁️ **[Sanallaştırma](07-Sanallastirma/README.md)** | VMware ESXi, VMware lisanslama (güncel ücretsiz seçenekler), Hyper-V |
| 08 | 💾 **[Yedekleme - Veeam](08-Yedekleme-Veeam/README.md)** | 3-2-1 kuralı, Veeam Backup & Replication, restore türleri, PowerShell |
| 09 | 🐧 **[Linux](09-Linux/README.md)** | Temel komutlar, AlmaLinux (dnf, firewalld, SELinux) |
| 10 | 🐙 **[Git & GitHub](10-Git-GitHub/README.md)** | Git komutları, GitHub'a push, Markdown rehberi |
| 📚 | **[Sözlük](Ekler/Sozluk.md)** | Kısaltmalar ve terimler (sayfa linkleriyle) |

## ⚡ Hızlı Erişim (En Çok Kullanılanlar)

| İhtiyaç | Sayfa |
|---|---|
| "İnternet yok", domain'e giremiyorum, yazıcı, yavaşlık | [Windows Sorun Giderme](05-Windows/Sorun-Giderme.md) |
| Windows komutları (`ipconfig`, `netstat`, `gpresult`...) | [Windows CLI](05-Windows/Windows-CLI.md) |
| Subnet hesaplama tablosu | [IP Adresleme ve Subnetting](01-Network-Temelleri/IP-Adresleme-ve-Subnetting.md#cidr--subnet-mask-tablosu) |
| Port numaraları | [Portlar ve Protokoller](01-Network-Temelleri/Portlar-ve-Protokoller.md) |
| Cisco switch'e ilk config + SSH | [SW-BASIC-CONFIG](02-Cisco/01-Temel-Yapilandirma/SW-BASIC-CONFIG.md) |
| Cisco show komutları | [Show Komutları](02-Cisco/05-Troubleshooting/Show-Komutlari.md) |
| VLAN çalışmıyor | [VLAN Troubleshooting](02-Cisco/05-Troubleshooting/VLAN-Troubleshooting.md) |
| Switch/router sıkılaştırma | [Network Hardening](03-Network-Security/Network-Hardening.md) |
| Fortigate'te paket nereye gidiyor? | [Fortigate Troubleshooting](04-Fortinet-Fortigate/Troubleshooting.md) |
| Sıfırdan Active Directory kurmak | [Kurulum ve AD DS](06-Windows-Server/01-Kurulum/Kurulum-ve-AD-DS.md) |
| GPO ayar yolları | [GPO](06-Windows-Server/02-Active-Directory/GPO.md#sık-kullanılan-gpo-ayarları) |
| WSUS kurulum ve hataları | [WSUS](06-Windows-Server/03-Roller/WSUS.md) |
| Windows Update 0x80070643 | [KB5034439 / WinRE](06-Windows-Server/05-Sorun-Giderme/KB5034439-WinRE.md) |
| Uçtan uca lab kurmak | [Lab Senaryosu: Şirket IT Yapısı](06-Windows-Server/Lab-Senaryosu-Sirket-IT-Yapisi.md) |

## 📖 Tüm İçerik

<details>
<summary><b>01 · Network Temelleri</b></summary>

- [OSI ve TCP/IP Modeli](01-Network-Temelleri/OSI-ve-TCP-IP.md)
- [IP Adresleme ve Subnetting](01-Network-Temelleri/IP-Adresleme-ve-Subnetting.md)
- [Portlar ve Protokoller](01-Network-Temelleri/Portlar-ve-Protokoller.md)
- [DNS, DHCP ve ARP Temelleri](01-Network-Temelleri/DNS-ve-DHCP-Temelleri.md)
- [Sorun Giderme Metodolojisi](01-Network-Temelleri/README.md#sorun-giderme-metodolojisi)
</details>

<details>
<summary><b>02 · Cisco</b></summary>

- [CCNA Yol Haritası](02-Cisco/CCNA-Yol-Haritasi.md)
- **Temel Yapılandırma:** [SW-BASIC-CONFIG](02-Cisco/01-Temel-Yapilandirma/SW-BASIC-CONFIG.md) · [Şifre Kurtarma](02-Cisco/01-Temel-Yapilandirma/Sifre-Kurtarma.md)
- **Switching:** [VLAN / DTP / VTP](02-Cisco/02-Switching/VLAN.md) · [STP](02-Cisco/02-Switching/STP.md) · [EtherChannel](02-Cisco/02-Switching/ETHERCHANNEL.md)
- **Routing:** [Static Routing](02-Cisco/03-Routing/Static-Routing.md) · [Static Routing + NAT Lab](02-Cisco/03-Routing/Static-Routing-NAT-Lab.md) · [NAT / PAT](02-Cisco/03-Routing/NAT-PAT.md) · [Router on a Stick](02-Cisco/03-Routing/InterVLAN-Router-on-a-Stick.md) · [Layer 3 Switch InterVLAN](02-Cisco/03-Routing/InterVLAN-Layer3-Switch.md) · [Routed Port & L3 EtherChannel](02-Cisco/03-Routing/Layer3-Routed-Port-EtherChannel.md) · [Router DHCP](02-Cisco/03-Routing/Router-DHCP.md) · [OSPF](02-Cisco/03-Routing/OSPF.md)
- **Güvenlik:** [Switch Security](02-Cisco/04-Guvenlik/SECURITY.md) · [ACL](02-Cisco/04-Guvenlik/ACL.md)
- **Troubleshooting:** [VLAN Troubleshooting](02-Cisco/05-Troubleshooting/VLAN-Troubleshooting.md) · [SSH Hataları](02-Cisco/05-Troubleshooting/SSH-Hatalari.md) · [Show Komutları](02-Cisco/05-Troubleshooting/Show-Komutlari.md)
</details>

<details>
<summary><b>03 · Network Security</b></summary>

- [Network Hardening](03-Network-Security/Network-Hardening.md)
- [Ağ İzleme (netstat, Wireshark, NetLimiter)](03-Network-Security/Ag-Izleme.md)
- [Nmap](03-Network-Security/Nmap.md)
- [Hping](03-Network-Security/Hping.md)
</details>

<details>
<summary><b>04 · Fortinet Fortigate</b></summary>

- [UTM Özellikleri ve Güvenlik Profilleri](04-Fortinet-Fortigate/README.md)
- [İlk Kurulum](04-Fortinet-Fortigate/Ilk-Kurulum.md)
- [Firewall Policy, NAT ve VIP](04-Fortinet-Fortigate/Firewall-Policy-NAT-VIP.md)
- [VPN (IPsec, FortiOS 7.6.3 değişikliği)](04-Fortinet-Fortigate/VPN.md)
- [CLI](04-Fortinet-Fortigate/CLI.md)
- [Troubleshooting](04-Fortinet-Fortigate/Troubleshooting.md)
</details>

<details>
<summary><b>05 · Windows</b></summary>

- [Windows CLI](05-Windows/Windows-CLI.md)
- [PowerShell](05-Windows/PowerShell.md)
- [Sorun Giderme](05-Windows/Sorun-Giderme.md)
- [Hyper-V ve VMware Birlikte](05-Windows/Hyper-V-ve-VMware.md)
- [Güç Planı / Yüksek Performans](05-Windows/Guc-Plani-Yuksek-Performans.md)
- [Web Aramayı Kapatma](05-Windows/Web-Arama-Kapatma.md)
- [Hosts Engelleme Listesi](05-Windows/Hosts-Engelleme-Listesi.md)
</details>

<details>
<summary><b>06 · Windows Server</b></summary>

- **Kurulum:** [Kurulum ve AD DS](06-Windows-Server/01-Kurulum/Kurulum-ve-AD-DS.md) · [Lisanslama](06-Windows-Server/01-Kurulum/Lisanslama.md)
- **Active Directory:** [FSMO ve ADC](06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md) · [GPO](06-Windows-Server/02-Active-Directory/GPO.md) · [AD Kullanıcı/Grup ve PowerShell](06-Windows-Server/02-Active-Directory/AD-PowerShell.md)
- **Roller:** [DNS](06-Windows-Server/03-Roller/DNS.md) · [DHCP](06-Windows-Server/03-Roller/DHCP.md) · [File Server](06-Windows-Server/03-Roller/File-Server.md) · [IIS](06-Windows-Server/03-Roller/IIS.md) · [RDP](06-Windows-Server/03-Roller/RDP.md) · [RRAS](06-Windows-Server/03-Roller/RRAS.md) · [VPN Client-to-Site](06-Windows-Server/03-Roller/VPN-Client-to-Site.md) · [WSUS](06-Windows-Server/03-Roller/WSUS.md)
- **Yedekleme:** [Windows Server Backup](06-Windows-Server/04-Yedekleme/Windows-Server-Backup.md)
- **Sorun Giderme:** [KB5034439 / 0x80070643](06-Windows-Server/05-Sorun-Giderme/KB5034439-WinRE.md) · [Disk Harf Atama](06-Windows-Server/05-Sorun-Giderme/Disk-Harf-Atama.md) · [Klavye TR-Q/TR-F](06-Windows-Server/05-Sorun-Giderme/Klavye-TR-Q-F.md) · [Parola Sıfırlama](06-Windows-Server/05-Sorun-Giderme/Sifre-Sifirlama.md)
- [Scripts](06-Windows-Server/Scripts/README.md) · [Lab Senaryosu](06-Windows-Server/Lab-Senaryosu-Sirket-IT-Yapisi.md)
</details>

<details>
<summary><b>07 · Sanallaştırma</b></summary>

- [Sanallaştırma Temelleri](07-Sanallastirma/README.md)
- [VMware ESXi](07-Sanallastirma/VMware-ESXi.md)
- [VMware Lisanslama](07-Sanallastirma/VMware-Lisanslama.md)
- [Hyper-V](07-Sanallastirma/Hyper-V.md)
</details>

<details>
<summary><b>08 · Yedekleme - Veeam</b></summary>

- [3-2-1 Kuralı ve Kavramlar](08-Yedekleme-Veeam/README.md)
- [Veeam Backup & Replication](08-Yedekleme-Veeam/Veeam-Backup-Replication.md)
- [Veeam PowerShell](08-Yedekleme-Veeam/Veeam-PowerShell.md)
</details>

<details>
<summary><b>09 · Linux</b></summary>

- [Linux Temel Komutlar](09-Linux/Linux-Temel-Komutlar.md)
- [AlmaLinux](09-Linux/AlmaLinux.md)
</details>

<details>
<summary><b>10 · Git & GitHub</b></summary>

- [Git CLI](10-Git-GitHub/Git-CLI.md)
- [Markdown Rehberi](10-Git-GitHub/Markdown-Rehberi.md)
</details>

## 🧭 Sayfalarda Gezinme
- Her sayfanın en üstünde **konum çubuğu** vardır: `🏠 Ana Sayfa › Bölüm › Sayfa` — tıklayarak üst seviyeye dönebilirsiniz.
- Her sayfanın sonunda **İlgili** sayfalar listelenir; bölüm sayfalarında **Önceki / Sonraki** bölüm bağlantıları bulunur.
- Komut yazım kuralları (`---` açıklama, `<değer>`, ⚡ yönetici, ⚠️ dikkat) için: [Başlangıç › Yazım Kuralları](00-Baslangic/README.md#sayfalardaki-yazım-kuralları)

## ⚠️ Sorumluluk Reddi
Bu rehberdeki komutlar ve yapılandırmalar eğitim amaçlıdır. Üretim ortamında uygulamadan önce **lab ortamında test edin**, **yedek alın** ve kurumunuzun değişiklik yönetimi kurallarına uyun. Ürün sürümleri değiştikçe menüler ve komutlar farklılık gösterebilir; güncel bilgi için sayfalardaki resmi kaynaklara başvurun. Örneklerdeki IP adresleri, alan adları ve parolalar temsilidir.

## 🤝 Katkı
Hata bulduysanız veya eklemek istediğiniz bir konu varsa **Issue** açabilir veya **Pull Request** gönderebilirsiniz. Yazım kuralları ve Markdown için: [Markdown Rehberi](10-Git-GitHub/Markdown-Rehberi.md)

---

<div align="center">

Hazırlayan: **[Kemal Can](https://github.com/kemalcankrlsn)** · Beğendiyseniz ⭐ vermeyi unutmayın!

</div>
