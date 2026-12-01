<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › WAN, VPN, SD-WAN ve Bulut</sub>

# 🌐 WAN, İnternet Erişimi, VPN, SD-WAN ve Bulut

> **Bu sayfada:** İnternet erişim teknolojileri · Kurumsal WAN (MPLS, Metro Ethernet) · Public/statik IP · VPN türleri ve IPsec · SD-WAN · Bulut modelleri (IaaS/PaaS/SaaS) · SDN · SASE

## İnternet Erişim Teknolojileri
| Teknoloji | Ortam | Not |
|---|---|---|
| **ADSL / VDSL** | Bakır telefon hattı | Asimetrik (indirme > yükleme), santrale mesafeye bağlı |
| **Fiber (FTTH / FTTB, GPON)** | Fiber | Yüksek hız; evde/ofiste **ONT** cihazı. Türkiye'de yaygın altyapı |
| **Kurumsal fiber / Metro Ethernet** | Fiber | Simetrik, SLA'lı, garantili bant genişliği |
| **Kablo (DOCSIS)** | Koaksiyel | Kablo TV altyapısı |
| **4G/5G (LTE)** | Mobil | Yedek hat, saha, şube; Fortigate'te USB/ dahili LTE modem ile yedek WAN |
| **Uydu (GEO / LEO)** | Uydu | Altyapının olmadığı yerler; LEO (Starlink vb.) düşük gecikme |
- **Asimetrik vs simetrik:** Ev/KOBİ hatları genelde asimetriktir (örn. 100/10 Mbps). Sunucu barındıran, çok yükleme yapan veya bulut yedekleme kullanan kurumlar **simetrik** hat tercih eder.
- **Statik public IP:** Kurumsal VPN, mail sunucusu veya dışa açık servis için ISS'den **sabit IP** alınır. Dinamik IP'de DDNS kullanılabilir.
- **CGNAT:** Bazı operatörler müşterilere private (100.64.0.0/10) IP verir; bu durumda dışarıdan gelen bağlantılar (VPN sunucusu, port yönlendirme) çalışmaz → operatörden public IP talep edin.
- **Bridge mode:** Firewall kullanılıyorsa ISS modemi köprü (bridge) moduna alınıp public IP'nin (veya PPPoE oturumunun) doğrudan firewall'da sonlanması, çift NAT'ı önler.

## Kurumsal WAN
| Teknoloji | Açıklama |
|---|---|
| **Kiralık hat (Leased line)** | İki nokta arası özel hat; pahalı, güvenilir |
| **MPLS VPN** | Operatörün özel ağı üzerinden lokasyonlar arası bağlantı; QoS ve SLA garantisi. Operatör yönetir (L3VPN) |
| **Metro Ethernet / VPLS (L2VPN)** | Lokasyonlar sanki aynı switch'e bağlıymış gibi L2 bağlantı |
| **Internet VPN (IPsec)** | Ucuz; internet üzerinden şifreli tünel. Kalite garanti edilmez |
| **SD-WAN** | Birden fazla hattı (MPLS + internet + LTE) akıllıca kullanma |
- **Topolojiler:** Hub-and-spoke (tüm şubeler merkeze), full mesh, partial mesh.

## VPN (Virtual Private Network)
İnternet gibi güvenilmeyen bir ağ üzerinde **şifreli tünel** oluşturur.
| Tür | Kullanım | Örnek |
|---|---|---|
| **Site-to-Site** | İki lokasyonun ağlarını kalıcı bağlama | Merkez ↔ şube firewall'ları arası IPsec |
| **Remote Access (Client-to-Site)** | Kullanıcının şirkete bağlanması | FortiClient, Windows VPN istemcisi, GlobalProtect, AnyConnect |
| **ZTNA** | VPN yerine kimlik + cihaz durumuna göre **uygulama bazlı** erişim | FortiClient ZTNA, Entra Private Access, Cloudflare Access |

### VPN Protokolleri
| Protokol | Açıklama | Durum |
|---|---|---|
| **IPsec (IKEv2)** | Standart, site-to-site ve remote access. UDP 500/4500, ESP | Kurumsal standart |
| **SSL/TLS VPN** | HTTPS (443) üzerinden; firewall'lardan kolay geçer | Fortigate'te 7.6.3 ile tunnel mode kaldırıldı → [Fortigate VPN](../04-Fortinet-Fortigate/VPN.md) |
| **WireGuard** | Modern, hızlı, basit (UDP) | Linux, bazı firewall'lar, ev/küçük ofis |
| **OpenVPN** | Açık kaynak, TLS tabanlı | Yaygın |
| **SSTP** | Windows, TLS 443 | Windows RRAS |
| **L2TP/IPsec** | Eski Windows/mobil uyumu | Azalıyor |
| **PPTP** | ❌ Kırılmış, kullanmayın | - |

### IPsec Nasıl Çalışır?
1. **IKE Phase 1:** Uçlar birbirini doğrular (Pre-Shared Key veya sertifika) ve güvenli yönetim kanalı (IKE SA) kurar.
2. **IKE Phase 2:** Hangi trafiğin (local/remote subnet - "selector") şifreleneceği ve algoritmalar belirlenir (IPsec SA).
3. Veri **ESP** ile şifrelenip taşınır. NAT arkasındaysa ESP, UDP 4500 içine sarılır (**NAT-T**).
- İki uçta **eşleşmesi gerekenler:** IKE sürümü, kimlik doğrulama, şifreleme/hash/DH grubu, Phase 2 subnet'leri, (varsa) PFS.
- **Split tunnel:** Sadece şirket ağlarının tünelden gitmesi; **full tunnel:** tüm trafik şirket üzerinden (güvenlik denetimi için).
Uygulama: [Fortigate VPN](../04-Fortinet-Fortigate/VPN.md) · [Windows RRAS VPN](../06-Windows-Server/03-Roller/VPN-Client-to-Site.md)

## SD-WAN (Software-Defined WAN)
Birden fazla WAN bağlantısını (fiber, MPLS, LTE) tek mantıksal havuzda toplar ve uygulama bazında en uygun hattı seçer.
- **Performance SLA:** Her hattın gecikme, jitter ve kayıp değerleri sürekli ölçülür (ping/HTTP probe).
- **Kurallar:** "Teams/ses → en düşük jitter'lı hat", "yedekleme → ucuz hat", "ana hat bozulursa → yedek hatta otomatik geçiş".
- Faydaları: Yedeklilik, maliyet (pahalı MPLS yerine internet), merkezi yönetim, bulut uygulamalarına doğrudan çıkış.
- Örnekler: Fortinet Secure SD-WAN (Fortigate'in dahili özelliği), Cisco Catalyst SD-WAN, VMware VeloCloud.
Uygulama: [Fortigate SD-WAN](../04-Fortinet-Fortigate/SD-WAN.md)

## Bulut Bilişim
### Hizmet Modelleri
| Model | Siz yönetirsiniz | Sağlayıcı yönetir | Örnek |
|---|---|---|---|
| **On-premises** | Her şey | - | Kendi sistem odanız |
| **IaaS** | İşletim sistemi, uygulama, veri | Donanım, sanallaştırma, ağ, veri merkezi | Azure VM, AWS EC2 |
| **PaaS** | Uygulama, veri | + işletim sistemi, çalışma ortamı | Azure App Service, Azure SQL |
| **SaaS** | Kullanıcılar ve veri (ayarlar) | Uygulamanın tamamı | **Microsoft 365**, Salesforce, Gmail |
> **Paylaşılan sorumluluk modeli:** SaaS'ta bile **kimlik, erişim ve veri** sizin sorumluluğunuzdadır (MFA, yetkiler, yedekleme). Microsoft 365 verileri için de ayrı yedekleme önerilir.

### Dağıtım Modelleri
- **Public cloud:** Azure, AWS, Google Cloud
- **Private cloud:** Kurumun kendi sanallaştırılmış altyapısı (VMware, Hyper-V, Proxmox)
- **Hybrid cloud:** İkisinin birlikte kullanımı (örn. AD on-prem + Entra ID, şirket içi sunucular + Azure yedekleme)
- **Multi-cloud:** Birden fazla public cloud sağlayıcısı

### Buluta Bağlantı
- İnternet üzerinden (HTTPS), **Site-to-Site VPN** (Azure VPN Gateway), özel hat (**Azure ExpressRoute**, AWS Direct Connect).

## SDN, SASE ve Diğer Kavramlar
| Kavram | Açıklama |
|---|---|
| **SDN** (Software-Defined Networking) | Kontrol düzlemi (karar) merkezi bir **controller**'da, veri düzlemi (iletim) cihazlarda. Ağ API'ler ile programlanır (Cisco Catalyst Center/DNA, ACI) |
| **Control / Data / Management plane** | Karar verme (routing protokolleri) / paket iletme / yönetim (SSH, SNMP) |
| **Network Automation** | Ansible, Python, REST API ile toplu yapılandırma → [Network Automation](../02-Cisco/06-Yonetim-ve-Otomasyon/Network-Automation.md) |
| **SASE** | SD-WAN + bulut tabanlı güvenlik (SWG, CASB, ZTNA, FWaaS) tek hizmette (FortiSASE, Zscaler, Prisma Access) |
| **CDN** | İçeriği kullanıcıya yakın sunuculardan dağıtma (Cloudflare, Akamai) |

---
<sub>İlgili: [Routing Temelleri](08-Routing-Temelleri.md) · [Ağ Güvenliği](12-Ag-Guvenligi-Temelleri.md) · [Microsoft 365](../11-Microsoft-365/README.md) · [Fortigate SD-WAN](../04-Fortinet-Fortigate/SD-WAN.md)</sub>
