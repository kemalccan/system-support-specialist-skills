<sub>[🏠 Ana Sayfa](../README.md) › [Ekler](README.md) › Mülakat Soruları</sub>

# 🎤 Sistem Destek / Help Desk Mülakat Soruları ve Cevapları

Cevaplar kısa tutulmuştur; her birinin detayı bağlantılı sayfadadır. Cevabı görmek için soruya tıklayın. Mülakatta sadece tanımı değil, **gerçek bir örnek veya lab deneyiminizi** anlatmanız fark yaratır.

## 🌐 Network
<details><summary><b>1. OSI modelinin katmanlarını sayın. Switch ve router hangi katmanda çalışır?</b></summary>

Physical, Data Link, Network, Transport, Session, Presentation, Application. Switch **Layer 2** (MAC adresi), router **Layer 3** (IP adresi) çalışır; L3 switch ikisini de yapar. → [OSI](../01-Network-Temelleri/02-OSI-ve-TCP-IP.md)
</details>

<details><summary><b>2. TCP ile UDP arasındaki fark nedir? Örnek verin.</b></summary>

TCP bağlantı yönelimli ve güvenilirdir (3-way handshake, ACK, yeniden gönderim): web, e-posta, RDP. UDP bağlantısız ve hızlıdır, garanti yoktur: DNS sorguları, DHCP, VoIP, video. → [OSI › TCP vs UDP](../01-Network-Temelleri/02-OSI-ve-TCP-IP.md#tcp-vs-udp)
</details>

<details><summary><b>3. Bir bilgisayar 169.254.x.x IP adresi almış. Ne anlama gelir, ne yaparsınız?</b></summary>

APIPA adresidir; bilgisayar **DHCP sunucusuna ulaşamamış**. Kabloyu/Wi-Fi'yi, switch portunu (err-disabled, VLAN), DHCP sunucusunun çalışıp çalışmadığını ve scope'un dolu olup olmadığını, farklı VLAN'daysa DHCP relay'i kontrol ederim; sonra `ipconfig /release` ve `/renew`. → [Sorun Giderme](../01-Network-Temelleri/16-Sorun-Giderme.md)
</details>

<details><summary><b>4. DHCP DORA sürecini anlatın.</b></summary>

Discover (istemci broadcast ile sunucu arar) → Offer (sunucu IP önerir) → Request (istemci kabul eder) → Acknowledge (sunucu onaylar, kira süresiyle). → [DHCP](../01-Network-Temelleri/10-DNS-DHCP-ARP-NTP.md#dhcp-dynamic-host-configuration-protocol)
</details>

<details><summary><b>5. Kullanıcı "internet yok" diyor. Adım adım ne yaparsınız?</b></summary>

Fiziksel bağlantı → `ipconfig /all` (IP, gateway, DNS) → gateway'e ping → 8.8.8.8'e ping → `nslookup google.com` (DNS) → sorunun tek kullanıcıda mı herkeste mi olduğunu kontrol → tarayıcı/proxy/firewall. IP ile ping var ama siteler açılmıyorsa DNS sorunudur. → [Hızlı Test Sırası](../01-Network-Temelleri/16-Sorun-Giderme.md#hızlı-test-sırası-windows)
</details>

<details><summary><b>6. 192.168.10.0/26 ağında kaç kullanılabilir host vardır? Broadcast adresi nedir?</b></summary>

/26 → 6 host biti → 2⁶ − 2 = **62** host. Ağ 192.168.10.0, broadcast **192.168.10.63**, kullanılabilir aralık .1 - .62. → [Subnetting](../01-Network-Temelleri/05-IP-Adresleme-ve-Subnetting.md)
</details>

<details><summary><b>7. VLAN nedir, neden kullanılır? Access ve trunk port farkı?</b></summary>

Bir switch'i mantıksal olarak ayrı broadcast domain'lere bölmektir; güvenlik (segmentasyon), performans ve yönetim kolaylığı sağlar. Access port tek VLAN taşır (PC), trunk port 802.1Q tag ile birden fazla VLAN taşır (switch-switch, switch-router). → [VLAN](../02-Cisco/02-Switching/VLAN.md)
</details>

<details><summary><b>8. DNS nasıl çalışır? A, CNAME, MX, PTR kayıtları nedir?</b></summary>

İsimleri IP'ye çevirir; istemci önce önbelleğe ve hosts'a, sonra DNS sunucusuna sorar; sunucu bilmiyorsa forwarder veya root sunuculara sorar. A: isim→IPv4, CNAME: takma ad, MX: e-posta sunucusu, PTR: IP→isim. → [DNS](../06-Windows-Server/03-Roller/DNS.md)
</details>

<details><summary><b>9. STP ne işe yarar?</b></summary>

Yedekli switch bağlantılarında oluşan Layer 2 döngülerini (broadcast storm) bazı portları bloklayarak önler; ana yol koparsa bloklu yolu açar. Uç portlarda PortFast + BPDU Guard kullanılır. → [STP](../02-Cisco/02-Switching/STP.md)
</details>

<details><summary><b>10. NAT nedir? PAT ile farkı?</b></summary>

Private IP'leri public IP'ye çevirir. PAT (NAT overload) tüm iç ağı **tek public IP**'nin farklı portlarıyla internete çıkarır (en yaygın kullanım). → [NAT](../02-Cisco/03-Routing/NAT-PAT.md)
</details>

<details><summary><b>11. Hangi portlar hangi servise aittir? (22, 53, 80, 443, 445, 3389)</b></summary>

22 SSH, 53 DNS, 80 HTTP, 443 HTTPS, 445 SMB, 3389 RDP. Ayrıca 25 SMTP, 67/68 DHCP, 88 Kerberos, 389 LDAP, 123 NTP. → [Portlar](../01-Network-Temelleri/09-Portlar-ve-Protokoller.md)
</details>

<details><summary><b>12. Hub, switch ve router arasındaki fark nedir?</b></summary>

Hub sinyali tüm portlara kopyalar (L1). Switch MAC tablosuyla sadece hedef porta iletir (L2). Router farklı IP ağları arasında yönlendirme yapar (L3). → [Ağ Cihazları](../01-Network-Temelleri/01-Ag-Turleri-ve-Topolojiler.md#ağ-cihazları-özet)
</details>

## 🖥️ Windows Server ve Active Directory
<details><summary><b>13. Active Directory nedir? Domain, OU, forest kavramlarını açıklayın.</b></summary>

Kullanıcı, bilgisayar ve kaynakların merkezi yönetildiği dizin hizmetidir. Domain yönetim/güvenlik birimidir; OU domain içindeki klasörlerdir (GPO linklenir, yetki devredilir); forest bir veya daha fazla domainin en üst kapsayıcısı ve güvenlik sınırıdır. → [Kurulum ve AD DS](../06-Windows-Server/01-Kurulum/Kurulum-ve-AD-DS.md)
</details>

<details><summary><b>14. FSMO rolleri nelerdir?</b></summary>

Forest seviyesinde Schema Master ve Domain Naming Master; domain seviyesinde PDC Emulator (saat, parola, kilitleme), RID Master (SID için RID havuzu) ve Infrastructure Master. `netdom query fsmo` ile görülür. → [FSMO](../06-Windows-Server/02-Active-Directory/FSMO-ve-ADC.md)
</details>

<details><summary><b>15. GPO uygulama sırası nedir? Bir GPO uygulanmıyorsa ne kontrol edersiniz?</b></summary>

LSDOU: Local → Site → Domain → OU (son uygulanan kazanır, Enforced ve Block Inheritance istisnadır). Kontrol: GPO doğru OU'ya linkli mi (kullanıcı ayarı kullanıcının, bilgisayar ayarı bilgisayarın OU'sunda), Security Filtering, WMI filtresi, `gpupdate /force`, `gpresult /r`, DNS/DC erişimi, replikasyon. → [GPO](../06-Windows-Server/02-Active-Directory/GPO.md)
</details>

<details><summary><b>16. Kullanıcının hesabı sürekli kilitleniyor. Nasıl bulursunuz?</b></summary>

PDC Emulator'daki Security log'da **Event ID 4740** "Caller Computer Name" alanı kilitlemenin kaynağını gösterir. Genelde eski parolayla kalmış bir cihaz/oturum: telefon (e-posta), eşlenmiş sürücü, kayıtlı kimlik bilgisi (Credential Manager), servis/zamanlanmış görev, bağlantısı kopmamış RDP oturumu. → [AD PowerShell › Event ID](../06-Windows-Server/02-Active-Directory/AD-PowerShell.md#event-idleri-dc-security-log)
</details>

<details><summary><b>17. "Trust relationship between this workstation and the primary domain failed" hatası nasıl çözülür?</b></summary>

Bilgisayar hesabının parolası DC ile uyuşmuyor (genelde eski snapshot/imaj). Yerel admin ile girip `Test-ComputerSecureChannel -Repair -Credential domain\admin` veya domain'den çıkarıp tekrar almak. → [Windows Sorun Giderme](../05-Windows/Sorun-Giderme.md#2-domaine-giriş-yapamıyorum)
</details>

<details><summary><b>18. Share izinleri ile NTFS izinleri arasındaki fark?</b></summary>

Share izinleri sadece ağ erişiminde, NTFS hem yerel hem ağda geçerlidir; etkin izin ikisinin **en kısıtlayıcısıdır**. En iyi uygulama: share'de geniş izin, yetkilendirmeyi NTFS ve gruplarla yapmak (AGDLP). → [File Server](../06-Windows-Server/03-Roller/File-Server.md)
</details>

<details><summary><b>19. DHCP kira süresi dolmadan istemci ne yapar?</b></summary>

Sürenin %50'sinde (T1) aynı sunucudan yenileme ister; olmazsa %87,5'te (T2) herhangi bir sunucuya broadcast ile sorar; süre biterse IP'yi bırakıp DORA'yı baştan başlatır. → [DHCP](../06-Windows-Server/03-Roller/DHCP.md)
</details>

<details><summary><b>20. Silinen bir AD kullanıcısını nasıl geri getirirsiniz?</b></summary>

AD Recycle Bin açıksa Active Directory Administrative Center'dan veya `Get-ADObject -IncludeDeletedObjects | Restore-ADObject` ile tüm özellikleriyle. Açık değilse authoritative restore (yedekten). → [AD Recycle Bin](../06-Windows-Server/02-Active-Directory/AD-PowerShell.md#ad-recycle-bin)
</details>

## 🪟 Windows İstemci ve Help Desk
<details><summary><b>21. Bilgisayar çok yavaş açılıyor ve çalışıyor. Neleri kontrol edersiniz?</b></summary>

Görev Yöneticisi (CPU/RAM/Disk %100 olan işlem), başlangıç uygulamaları, disk doluluğu ve sağlığı (HDD ise SSD), zararlı yazılım taraması, `sfc /scannow` ve DISM, sürücü/Windows güncellemeleri, oturum açma süresinde GPO ve ağ sürücüleri. → [Windows Sorun Giderme](../05-Windows/Sorun-Giderme.md#4-bilgisayar-yavaş)
</details>

<details><summary><b>22. Yazıcı kuyruğu takıldı, belgeler silinmiyor. Ne yaparsınız?</b></summary>

Print Spooler servisini durdurur, `C:\Windows\System32\spool\PRINTERS` klasörünü boşaltır, servisi yeniden başlatırım. → [Yazıcı Yönetimi](../05-Windows/Yazici-Yonetimi.md)
</details>

<details><summary><b>23. Kullanıcı BitLocker kurtarma anahtarı istiyor. Ne yaparsınız?</b></summary>

Kullanıcının kimliğini doğrularım, ekrandaki Key ID'yi alırım, anahtarı AD (BitLocker Recovery sekmesi) veya Entra ID/Intune'da bulup okurum. Sebebini araştırırım (BIOS güncellemesi vb.) ve gerekiyorsa anahtarı yenilerim. → [BitLocker](../05-Windows/BitLocker-ve-Defender.md)
</details>

<details><summary><b>24. Geçici profille oturum açılıyor. Çözüm?</b></summary>

`ProfileList` kayıt defteri anahtarında `.bak` uzantılı SID kaydını düzeltmek veya profili yeniden adlandırıp sıfırlamak ve verileri taşımak. → [Kullanıcı Profilleri](../05-Windows/Kullanici-Profilleri.md)
</details>

<details><summary><b>25. Bir kullanıcı şüpheli bir e-postadaki linke tıkladığını söylüyor. Ne yaparsınız?</b></summary>

Bilgisayarı ağdan ayırırım (veya EDR ile izole ederim), parolasını sıfırlar ve tüm oturumlarını sonlandırırım, MFA yöntemlerini ve posta kutusu kurallarını kontrol ederim, tam virüs taraması yaparım, e-postayı diğer kullanıcılardan kaldırır (Defender) ve güvenlik ekibine/olay sürecine bildiririm. Kullanıcıyı suçlamam; bildirdiği için teşekkür ederim. → [MFA ve Conditional Access](../11-Microsoft-365/MFA-ve-Conditional-Access.md#kullanıcı-destek-senaryoları)
</details>

<details><summary><b>26. Bir talebin önceliğini nasıl belirlersiniz?</b></summary>

Etki (kaç kişi/ne kadar kritik sistem) × aciliyet matrisiyle. Tüm şirketi etkileyen bir kesinti, bir kullanıcının ekran sorunundan önce gelir. → [IT Destek Süreçleri](IT-Destek-Surecleri.md#önceliklendirme-etki--aciliyet)
</details>

## 🔥 Güvenlik, Firewall ve Yedekleme
<details><summary><b>27. 3-2-1 yedekleme kuralı nedir?</b></summary>

3 kopya veri, 2 farklı ortam, 1 kopya site dışında. Fidye yazılımına karşı +1 offline/immutable kopya ve 0 hata (geri yükleme testi). → [Yedekleme](../08-Yedekleme-Veeam/README.md)
</details>

<details><summary><b>28. RAID yedekleme midir? RAID 1, 5, 10 farkı?</b></summary>

Hayır; RAID disk arızasına karşı süreklilik sağlar, silinmeye veya fidye yazılımına karşı korumaz. RAID 1 ayna (%50 kapasite), RAID 5 parity (1 disk arızası tolere eder), RAID 10 ayna+şerit (en iyi performans, %50 kapasite). → [Donanım ve RAID](Donanim-ve-Depolama.md#raid)
</details>

<details><summary><b>29. Stateful firewall nedir? NGFW'den farkı?</b></summary>

Stateful firewall bağlantı durumunu takip eder, dönüş trafiğine otomatik izin verir. NGFW buna ek olarak uygulama tanıma, IPS, web filtreleme, kullanıcı bazlı politika ve SSL inspection sunar. → [Ağ Güvenliği](../01-Network-Temelleri/12-Ag-Guvenligi-Temelleri.md)
</details>

<details><summary><b>30. Neden RDP'yi internete doğrudan açmamalıyız?</b></summary>

Brute force ve zafiyet istismarlarının (fidye yazılımının) en yaygın giriş noktalarındandır. Uzaktan erişim VPN, RD Gateway + MFA veya ZTNA ile verilmelidir. → [RDP Güvenliği](../06-Windows-Server/03-Roller/RDP.md#rdp-güvenliği)
</details>

<details><summary><b>31. MFA nedir, neden önemlidir?</b></summary>

Parolaya ek ikinci bir doğrulama faktörüdür (Authenticator, FIDO2 anahtarı). Parola çalınsa bile hesabın ele geçirilmesini büyük ölçüde engeller. → [MFA](../11-Microsoft-365/MFA-ve-Conditional-Access.md)
</details>

## ☁️ Sanallaştırma ve Bulut
<details><summary><b>32. Type 1 ve Type 2 hypervisor farkı?</b></summary>

Type 1 doğrudan donanımda çalışır (ESXi, Hyper-V Server, Proxmox) — üretim. Type 2 bir işletim sistemi üzerinde uygulama olarak çalışır (VMware Workstation, VirtualBox) — lab/masaüstü. → [Sanallaştırma](../07-Sanallastirma/README.md)
</details>

<details><summary><b>33. Snapshot neden yedek değildir?</b></summary>

Snapshot aynı depolama üzerinde durur ve ana diske bağımlıdır; depolama arızasında birlikte kaybolur. Uzun süre tutulursa performansı düşürür. → [Sanallaştırma](../07-Sanallastirma/README.md#temel-kavramlar)
</details>

<details><summary><b>34. IaaS, PaaS, SaaS farkı nedir? Microsoft 365 hangisidir?</b></summary>

IaaS: sanal sunucu (siz OS'i yönetirsiniz), PaaS: platform (sadece uygulamanızı yönetirsiniz), SaaS: hazır uygulama. Microsoft 365 **SaaS**'tır. → [Bulut](../01-Network-Temelleri/14-WAN-VPN-SD-WAN-ve-Bulut.md#bulut-bilişim)
</details>

<details><summary><b>35. Entra ID ile Active Directory farkı nedir?</b></summary>

AD şirket içi, Kerberos/LDAP, GPO ve OU tabanlıdır. Entra ID bulut kimlik hizmetidir; SAML/OAuth ile SaaS uygulamalarına SSO, MFA ve Conditional Access sağlar. Hibrit ortamda Entra Connect/Cloud Sync ile senkronize edilir. → [Entra ID](../11-Microsoft-365/Entra-ID-ve-Hibrit-Kimlik.md)
</details>

## 🗣️ Davranışsal Sorular (İpuçları)
- **"Çözemediğiniz bir sorunla karşılaştığınızda ne yaparsınız?"** → Araştırma (log, dokümantasyon, üretici KB), adımları belgeleme, zamanında eskalasyon, sonrasında öğrendiğini bilgi bankasına ekleme.
- **"Sinirli bir kullanıcıyla nasıl başa çıkarsınız?"** → Dinleme, empati, beklenti yönetimi (ne yapacağınızı ve süreyi söyleme), düzenli bilgilendirme.
- **"Aynı anda birden fazla acil talep gelirse?"** → Etki/aciliyet önceliklendirmesi, ekiple/yöneticiyle iletişim.
- **"Yaptığınız bir hata ve ondan ne öğrendiniz?"** → Dürüst, somut örnek + aldığınız önlem (örn. değişiklik öncesi yedek, `reload in`).
- **STAR yöntemi:** Situation (durum), Task (görev), Action (ne yaptınız), Result (sonuç).
- Kendi lab'inizi ve GitHub reponuzu (bu repo gibi!) mutlaka anlatın; pratik deneyimin en iyi kanıtıdır.

---
<sub>İlgili: [Kariyer ve Sertifikalar](Kariyer-ve-Sertifikalar.md) · [IT Destek Süreçleri](IT-Destek-Surecleri.md) · [Subnetting Alıştırmaları](../01-Network-Temelleri/06-Subnetting-Alistirmalari.md)</sub>
