<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › AD Sites, Replikasyon ve Trust</sub>

# AD Sites and Services, Replikasyon ve Trust İlişkileri

## AD Site Nedir?
**Site**, iyi bağlantıya sahip (LAN hızında) IP alt ağlarının mantıksal grubudur; genelde bir **fiziksel lokasyon**. Lab senaryosundaki İstanbul ve Kocaeli iki ayrı site olmalıdır → [Lab Senaryosu](../Lab-Senaryosu-Sirket-IT-Yapisi.md)

Site'lar şunları belirler:
- **İstemcilerin hangi DC'den** oturum açacağı (kendi site'ındaki DC; WAN üzerinden İstanbul'a gitmesin).
- **Replikasyon trafiği**: Site içi (intra-site) anında, site'lar arası (inter-site) zamanlanmış ve sıkıştırılmış.
- DFS, Exchange gibi site-aware uygulamaların en yakın sunucuyu seçmesi.

## Yapılandırma (Active Directory Sites and Services - `dssite.msc`)
1. **Sites → Default-First-Site-Name**'i yeniden adlandırın: `Istanbul`.
2. **Sites → New Site** → `Kocaeli` → site link olarak `DEFAULTIPSITELINK` seçin.
3. **Subnets → New Subnet**: `10.10.0.0/16` → site: Istanbul · `10.20.0.0/16` → site: Kocaeli. (VPN istemci havuzunu da uygun site'a ekleyin.)
   > ⚠️ Subnet tanımlanmayan IP'lerden gelen istemciler rastgele bir DC'ye gidebilir. DC'lerde `C:\Windows\debug\netlogon.log` dosyasında "NO_CLIENT_SITE" kayıtları eksik subnet'leri gösterir.
4. Kocaeli'deki DC'yi (veya RODC'yi) **Servers** altında `Kocaeli` site'ına taşıyın (DC kurulurken subnet doğruysa otomatik yerleşir).
5. **Inter-Site Transports → IP → DEFAULTIPSITELINK** (veya `IST-KOC` adında yeni link):
   - **Cost:** Birden fazla yol varsa tercih (düşük olan)
   - **Replicate every:** Varsayılan **180 dakika**; minimum 15 dakika
   - **Schedule:** Replikasyonun izinli olduğu saatler
   - İsteğe bağlı: site link özelliklerinde **change notification** etkinleştirilerek site'lar arası replikasyon da neredeyse anlık yapılabilir (`options` özniteliği = 1; yeterli WAN bant genişliği varsa).

### Replikasyon Bileşenleri
- **KCC (Knowledge Consistency Checker):** Replikasyon bağlantılarını (connection objects) otomatik oluşturur.
- **Bridgehead server:** Site'lar arası replikasyonu yürüten DC (otomatik seçilir).
- Site içi değişiklikler yaklaşık 15 saniye içinde ortaklara bildirilir; parola değişiklikleri ve hesap kilitleme **acil (urgent) replikasyon** ile hemen PDC Emulator'a iletilir.

## Replikasyon Kontrol ve Sorun Giderme
| Komut | Açıklama |
|---|---|
| `repadmin /replsummary` | Tüm DC'lerin replikasyon özeti, hata sayıları |
| `repadmin /showrepl` | DC'nin replikasyon ortakları ve son başarılı zaman |
| `repadmin /syncall /AdeP` | Tüm ortaklarla zorla senkronizasyon |
| `repadmin /queue` | Bekleyen replikasyonlar |
| `dcdiag /v` / `dcdiag /test:replications` | DC sağlık testi |
| `Get-ADReplicationFailure -Target DC01` | PowerShell ile hatalar |
| `nltest /dsgetsite` | İstemcinin hangi site'ta olduğunu gösterir |
| `nltest /dsgetdc:ad.kemalck.com` | İstemcinin hangi DC'yi kullandığı |
Sık sebepler: DNS (DC'ler birbirini çözemiyor), firewall (RPC 135 + dinamik portlar, 389, 88, 445, 53), saat farkı, **tombstone lifetime** (180 gün) aşılmış uzun süre kapalı kalmış DC (bu DC metadata cleanup ile kaldırılıp yeniden kurulmalı).

## Global Catalog ve RODC Notları
- Her site'ta en az bir **Global Catalog** sunucusu olması oturum açma performansı için önerilir.
- **RODC** (Read-Only DC): Fiziksel güvenliği zayıf şubeler için. **Password Replication Policy (PRP)** ile sadece belirli kullanıcıların parolaları RODC'de önbelleğe alınır (örn. sadece Kocaeli çalışanları). RODC çalınırsa sadece onların parolaları sıfırlanır.

## Trust (Güven) İlişkileri
Farklı domain/forest'lardaki kullanıcıların birbirinin kaynaklarına erişebilmesi için kurulur (örn. şirket birleşmeleri, iştirakler).
| Trust türü | Açıklama |
|---|---|
| **Parent-child / Tree-root** | Aynı forest içindeki domainler arası; otomatik, iki yönlü, geçişli (transitive) |
| **Forest trust** | İki forest arası; tek veya iki yönlü, forest içinde geçişli |
| **External trust** | Farklı forest'taki belirli bir domainle; geçişsiz |
| **Shortcut trust** | Aynı forest'ta uzak domainler arası kimlik doğrulamayı hızlandırma |
| **Realm trust** | Kerberos (Unix/MIT) realm ile |
- **Yön:** "A trusts B" → B'deki kullanıcılar A'daki kaynaklara erişebilir (güven yönü ile erişim yönü terstir).
- Önkoşul: İki ortamın DNS'i birbirini çözebilmeli → **Conditional Forwarder** → [DNS](../03-Roller/DNS.md)
- Oluşturma: **Active Directory Domains and Trusts** (`domain.msc`) → domain → Properties → **Trusts → New Trust**.
- Güvenlik: **SID filtering** (varsayılan açık) ve **Selective Authentication** ile erişimi sınırlayın.
- Doğrulama: `nltest /domain_trusts`, `netdom trust`

---
<sub>İlgili: [FSMO ve ADC](FSMO-ve-ADC.md) · [DFS](../03-Roller/DFS.md) · [DNS](../03-Roller/DNS.md) · [Lab Senaryosu](../Lab-Senaryosu-Sirket-IT-Yapisi.md)</sub>
