<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Kurulum ve AD DS</sub>

# Adım Adım Windows Server Kurulumu ve Active Directory (AD DS)

## Kurulum Öncesi
- **Sürüm:** Windows Server 2022 / 2025 — **Standard** (en fazla 2 sanal makine lisansı) veya **Datacenter** (sınırsız VM). Lab için Microsoft Evaluation Center'dan 180 günlük deneme sürümü: https://www.microsoft.com/evalcenter
- **Desktop Experience** (GUI) veya **Server Core** (GUI'siz, daha az saldırı yüzeyi, `sconfig` ile yönetilir).
- **Statik IP** ve DNS planı hazır olmalı. DC'nin kendi DNS'i önce **kendisini** (veya diğer DC'yi) göstermeli.

## ADIM ADIM SERVER KURULUMU CONFIG
1. Server kurulumunu yaptık.
2. **Server/bilgisayar ismini değiştir** (kullanım amacı ne olacaksa ismini öyle ver): `DCSRV01` — `sysdm.cpl` veya `Rename-Computer -NewName DCSRV01 -Restart`. Domain'e terfi ettirdikten sonra DC'nin adını değiştirmek zahmetlidir, **önce** yapın.
3. **Statik IP ver:** IP, mask, gateway; DNS = kendi IP'si (veya 127.0.0.1) + varsa ikinci DC.
4. **Güncellemeleri yükle**, saat dilimini ayarla.
5. **Lisanslama** yap → [Lisanslama](Lisanslama.md)
6. **Server Manager** → **Add Roles and Features** → **Active Directory Domain Services (AD DS)** → "Add Features" diyerek bağımlı bileşenleri (Group Policy Management, RSAT araçları) kabul ediyoruz. Kurulum bitene kadar bekliyoruz (rol kurulumu için restart gerekmez; DC'ye terfi sonrası otomatik restart olur).
7. Kurulum sonrası Server Manager'da sağ üstteki **bayrak (uyarı) simgesinden** "**Promote this server to a domain controller**" (AD DS Configuration Wizard) ekranını açıyoruz.
8. **Deployment Configuration:**
   - **Add a new forest** --- ilk DC için (yeni orman)
   - Add a domain controller to an existing domain --- ikinci DC (ADC) için
   - Add a new domain to an existing forest --- yeni child/tree domain için
   > Hiyerarşi: **Forest (orman) → Tree (ağaç) → Domain → Child domain**. Forest, güvenlik sınırıdır; en üstteki ilk domain "forest root domain"dir.
9. **Root domain name:** Microsoft'un önerisi, şirketin **sahip olduğu (kayıtlı) bir alan adının alt alan adını** kullanmaktır: örn. `ad.kemalck.com` veya `corp.kemalck.com`.
   - `.local` eskiden çok kullanılırdı ama **önerilmez**: mDNS (Bonjour/Apple, Linux Avahi) ile çakışır ve `.local` için genel geçer SSL sertifikası alınamaz (2015'ten beri sertifika otoriteleri internal isimlere sertifika vermez).
   - Kayıtlı alan adı yoksa `.internal` kullanılabilir; ICANN 2024'te `.internal`'ı özel ağlar için ayırmıştır.
   - Tek etiketli isim (`KEMALCK` gibi, nokta olmadan) **kullanmayın**.
10. **Domain Controller Options:**
    - **Forest / Domain Functional Level:** Ormandaki/domaindeki **en eski DC'nin işletim sistemi** seviyesinde seçilir. Yüksek seviye yeni özellikleri açar ama o sürümden eski DC eklenemez. Tüm DC'ler 2016+ ise "Windows Server 2016" seviyesi.
    - **DNS Server:** ✅ İsimleri IP'ye, IP'leri isme çeviren servis. AD tamamen DNS'e (SRV kayıtları) bağımlıdır; DC üzerinde DNS kurulmalıdır. → [DNS](../03-Roller/DNS.md)
    - **Global Catalog (GC):** ✅ Ormandaki tüm nesnelerin kısmi kopyasını tutar; oturum açma ve arama için gereklidir.
    - **Read Only Domain Controller (RODC):** Sadece okunabilir AD veritabanı kopyası tutan DC. Fiziksel güvenliğin zayıf olduğu şubelerde kullanılır; parolalar varsayılan olarak RODC'de saklanmaz, üzerinde değişiklik yapılamaz. İlk DC RODC olamaz.
    - **DSRM (Directory Services Restore Mode) Password:** AD'yi geri yükleme/kurtarma modunda kullanılacak **yerel** kurtarma parolası. Güvenli bir yerde saklayın!
11. **DNS Options:** "A delegation for this DNS server cannot be created..." uyarısı yeni ormanda normaldir, geçilir.
12. **NetBIOS Domain Name:** Domainin eski (pre-Windows 2000) uyumluluk için kullanılan kısa adı, örn. `KEMALCK`. Kullanıcılar `KEMALCK\kullanici` şeklinde giriş yapabilir. NetBIOS, DNS'in eski adı **değildir**; ayrı ve daha eski bir isimlendirme sistemidir (en fazla 15 karakter).
13. **Paths:** NTDS veritabanı, log ve SYSVOL klasörleri (varsayılan `C:\Windows\NTDS`, `C:\Windows\SYSVOL`).
14. **Prerequisites Check** → **Install**. Sunucu yeniden başlatılır.
15. Domain admin ile giriş yapıyoruz: `KEMALCK\Administrator`.
16. **İstemcileri domaine alma ("Etki Alanı"):** İstemcinin DNS'i DC'yi göstermeli → `sysdm.cpl` → Değiştir → Etki alanı: `ad.kemalck.com` → domain admin bilgileri → yeniden başlat. PowerShell: `Add-Computer -DomainName ad.kemalck.com -Restart`

## Kurulum Sonrası Kontroller
- `dcdiag` --- DC sağlık testi
- `repadmin /replsummary` --- (birden fazla DC varsa) replikasyon durumu
- `netdom query fsmo` --- FSMO rol sahipleri → [FSMO ve ADC](../02-Active-Directory/FSMO-ve-ADC.md)
- `nslookup -type=srv _ldap._tcp.dc._msdcs.ad.kemalck.com` --- DC SRV kayıtları
- **DNS Forwarder** ayarı (internet çözümlemesi için) → [DNS](../03-Roller/DNS.md#forwarders)
- **Yedekli DC (ADC):** Tek DC tek hata noktasıdır; en az 2 DC kurun.
- **Saat:** PDC Emulator dış bir NTP kaynağından saat almalı (`w32tm /config /manualpeerlist:"0.tr.pool.ntp.org" /syncfromflags:manual /reliable:yes /update`).

## PowerShell ile Kurulum (Server Core için)
```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "ad.kemalck.com" -DomainNetbiosName "KEMALCK" -InstallDns
```

## Kaynaklar
- Microsoft - Install AD DS: https://learn.microsoft.com/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-
- Microsoft - Active Directory domain naming (best practices): https://learn.microsoft.com/en-us/archive/technet-wiki/34981.active-directory-best-practices-for-internal-domain-and-network-names

---
<sub>İlgili: [FSMO ve ADC](../02-Active-Directory/FSMO-ve-ADC.md) · [DNS](../03-Roller/DNS.md) · [DHCP](../03-Roller/DHCP.md) · [GPO](../02-Active-Directory/GPO.md)</sub>
