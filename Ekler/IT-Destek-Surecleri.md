<sub>[🏠 Ana Sayfa](../README.md) › [Ekler](README.md) › IT Destek Süreçleri</sub>

# 🧾 IT Destek Süreçleri: ITIL, Ticket, SLA ve Envanter

Teknik bilgi kadar önemli olan, işin **nasıl yürütüldüğü**dür. Bu sayfa help desk / sistem destek ekiplerinde kullanılan süreçleri özetler.

## ITIL Nedir?
**ITIL** (Information Technology Infrastructure Library), IT hizmet yönetimi (ITSM) için en yaygın en iyi uygulamalar çerçevesidir (güncel sürüm ITIL 4). Sistem destek uzmanının en çok karşılaştığı süreçler:

| Süreç | Amaç | Örnek |
|---|---|---|
| **Incident (Olay) Yönetimi** | Kesintiyi **en kısa sürede** gidermek, hizmeti eski haline getirmek | "Outlook açılmıyor", "Yazıcı çalışmıyor" |
| **Service Request (Hizmet Talebi)** | Standart, önceden tanımlı talepler | Yeni kullanıcı hesabı, yazılım kurulumu, parola sıfırlama, yetki talebi |
| **Problem Yönetimi** | Tekrarlayan olayların **kök nedenini** bulup kalıcı çözmek | "Her pazartesi VPN kopuyor" → kök neden analizi |
| **Change (Değişiklik) Yönetimi** | Değişiklikleri kontrollü, riski değerlendirilmiş şekilde yapmak | Firewall kuralı, sunucu güncellemesi, yeni yazılım |
| **Knowledge (Bilgi) Yönetimi** | Çözümleri belgelemek ve paylaşmak | Wiki, bu repo gibi rehberler |
| **Asset / Configuration Management** | Varlıkların ve ilişkilerinin kaydı (CMDB) | Envanter, lisanslar |

## Ticket (Talep) Yönetimi
### İyi Bir Ticket'ta Olması Gerekenler
- **Kim:** Kullanıcı adı, departman, iletişim, etkilenen kişi sayısı
- **Ne:** Sorunun açık tanımı, hata mesajı (ekran görüntüsü), cihaz adı/IP
- **Ne zaman:** Başlangıç zamanı, sürekli mi aralıklı mı
- **Ne değişti:** Son güncelleme, yeni kurulum, taşınma
- **Yapılanlar:** Denenen adımlar ve sonuçları (sonraki kişi aynı şeyi tekrar denemesin)
- **Çözüm:** Kök neden ve uygulanan çözüm (bilgi bankasına aktarılabilir şekilde)

### Önceliklendirme (Etki × Aciliyet)
| | **Yüksek aciliyet** | **Orta** | **Düşük** |
|---|---|---|---|
| **Yüksek etki** (tüm şirket / kritik sistem) | **P1 - Kritik** | P2 | P3 |
| **Orta etki** (departman / grup) | P2 | P3 | P4 |
| **Düşük etki** (tek kullanıcı) | P3 | P4 | P5 |
Örnek: İnternet tüm şirkette yok → P1 · Muhasebe ERP'ye erişemiyor → P2 · Bir kullanıcının ikinci ekranı çalışmıyor → P4

### SLA, OLA ve KPI
| Terim | Anlamı | Örnek |
|---|---|---|
| **SLA** (Service Level Agreement) | Kullanıcı/müşteriye taahhüt edilen hizmet seviyesi | P1: 15 dk içinde yanıt, 4 saatte çözüm |
| **OLA** | IT ekipleri arası iç anlaşma | Network ekibi L1'den gelen talebe 1 saatte döner |
| **UC** (Underpinning Contract) | Tedarikçi ile sözleşme | ISS arızaya 4 saatte müdahale |
| **KPI** | Performans göstergeleri | İlk temasta çözüm oranı (FCR), ortalama çözüm süresi (MTTR), kullanıcı memnuniyeti (CSAT), SLA ihlal oranı |
| **MTTR / MTBF** | Ortalama onarım süresi / arızalar arası ortalama süre | |
| **Uptime** | Erişilebilirlik | %99,9 = yılda ~8,8 saat kesinti |

### Destek Seviyeleri (Tier)
| Seviye | Kim | Ne yapar |
|---|---|---|
| **L0 / Self-service** | Kullanıcı | SSPR, bilgi bankası, portal |
| **L1 / Help Desk** | Help desk uzmanı | İlk temas, kayıt, bilinen çözümler, parola sıfırlama, temel sorun giderme, yönlendirme |
| **L2 / Sistem Destek** | Sistem destek uzmanı | Derinlemesine sorun giderme, sunucu/ağ işlemleri, yerinde destek |
| **L3 / Uzman** | Sistem/network mühendisi, uygulama ekibi | Mimari sorunlar, kök neden, değişiklik tasarımı |
| **L4 / Üretici** | Microsoft, Fortinet, Cisco TAC | Ürün hataları |
**Eskalasyon:** Fonksiyonel (bilgi/yetki yetmiyor → üst seviyeye) veya hiyerarşik (SLA riski → yöneticiye). Eskale ederken tüm bulgularınızı ticket'a yazın.

### Ticket Araçları
GLPI (açık kaynak, envanter dahil), osTicket, Zammad, Freshservice, Jira Service Management, ServiceNow, ManageEngine ServiceDesk Plus.

## Change (Değişiklik) Yönetimi
| Tür | Açıklama | Onay |
|---|---|---|
| **Standard** | Önceden onaylanmış, düşük riskli, tekrarlanan | Gerekmez (prosedüre uygun) |
| **Normal** | Planlı, risk değerlendirmesi gereken | **CAB** (Change Advisory Board) onayı |
| **Emergency** | Acil (güvenlik açığı, kesinti) | Hızlandırılmış onay, sonradan belgeleme |
Değişiklik kaydında: **Ne, neden, risk, etkilenecekler, uygulama adımları, test, geri dönüş (rollback) planı, bakım penceresi, sorumlu**. Değişiklikten önce **yedek** alın. → [Ağ Yönetimi › Değişiklik Yönetimi](../01-Network-Temelleri/15-Ag-Yonetimi-ve-Izleme.md#değişiklik-yönetimi-change-management)

## Kullanıcı Yaşam Döngüsü (Onboarding / Offboarding)
### İşe Giriş (Onboarding) Kontrol Listesi
- [ ] AD/Entra hesabı (isimlendirme standardı), doğru OU ve gruplar (departman şablonu)
- [ ] Lisans (M365), e-posta, dağıtım listeleri
- [ ] Bilgisayar hazırlama (imaj/Autopilot), zimmet formu
- [ ] Yazıcı, paylaşım klasörleri, uygulama erişimleri (ERP vb.), VPN
- [ ] Telefon / dahili numara, kartlı geçiş
- [ ] MFA kaydı, güvenlik farkındalık eğitimi, BT kullanım politikası imzası
### İşten Çıkış (Offboarding) Kontrol Listesi
- [ ] **Son iş günü** saatinde hesabı devre dışı bırakma, oturumları sonlandırma, parola sıfırlama
- [ ] MFA yöntemlerini ve kayıtlı cihazları kaldırma, VPN erişimini kapatma
- [ ] Posta kutusunu shared mailbox'a çevirme / yönlendirme, otomatik yanıt, OneDrive devri → [Entra ID](../11-Microsoft-365/Entra-ID-ve-Hibrit-Kimlik.md#lisans-yönetimi)
- [ ] Ortak parolaları (Wi-Fi PSK, paylaşılan hesaplar) değiştirme
- [ ] Zimmetli cihazları teslim alma, cihazı sıfırlama (veriyi saklama politikasına göre yedekleme)
- [ ] Lisansı geri kazanma, hesabı belirli süre sonra silme
- [ ] Kartlı geçiş, fiziksel anahtarlar

## Varlık, Envanter ve Zimmet Yönetimi
- Her cihaz için: **demirbaş no, seri no, model, kullanıcı, lokasyon, satın alma tarihi, garanti bitişi, işletim sistemi**.
- Lisans takibi: Yazılım lisansları, abonelik yenileme tarihleri (M365, antivirüs, Fortigate FortiGuard, Veeam, alan adı, SSL sertifikaları).
- Yaşam döngüsü: Satın alma → hazırlama → kullanım → bakım → **güvenli imha** (disklerin silinmesi/kırılması, veri imha tutanağı — KVKK).
- Araçlar: GLPI, Snipe-IT (açık kaynak), Lansweeper (keşif), Intune/SCCM envanteri.

## Kullanıcıyla İletişim
- Teknik jargon yerine kullanıcının anlayacağı dil; ne yapacağınızı ve ne kadar süreceğini söyleyin.
- Kullanıcının bilgisayarına bağlanmadan önce izin alın; gizli verilere saygı gösterin.
- Çözümden sonra kullanıcıya teyit ettirin ("Şu an çalışıyor mu?") ve ticket'ı kapatın.
- Kesintilerde (P1) düzenli durum bilgilendirmesi yapın (örn. 30 dakikada bir), çözüm sonrası kısa bir olay raporu.
- Toplu duyurular: Planlı bakım duyurusu en az birkaç gün önceden.

---
<sub>İlgili: [Ağ Sorun Giderme](../01-Network-Temelleri/16-Sorun-Giderme.md) · [Windows Sorun Giderme](../05-Windows/Sorun-Giderme.md) · [Mülakat Soruları](Mulakat-Sorulari.md)</sub>
