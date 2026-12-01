<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Windows 10 EOL ve Windows 11 Geçişi</sub>

# Windows 10 Destek Sonu ve Windows 11'e Geçiş

## Windows 10 Destek Durumu
- **Windows 10'un (22H2) desteği 14 Ekim 2025'te sona erdi.** Bilgisayarlar çalışmaya devam eder ama ESU'su olmayan cihazlar artık güvenlik güncellemesi almaz.
- **ESU (Extended Security Updates):** Ücretli ek güvenlik güncellemeleri, sadece Windows 10 22H2 için.
  - **Kurumsal (commercial):** En fazla 3 yıl; cihaz başı 1. yıl $61, her yıl iki katına çıkar (1. yıl Ekim 2026'ya, 2. yıl Ekim 2027'ye, 3. yıl Ekim 2028'e kadar). Geç katılımda önceki yılların bedeli de ödenir.
  - **Bireysel (consumer):** Microsoft bireysel ESU programını Ekim 2027'ye kadar uzattı.
  - Windows 365 / Azure Virtual Desktop üzerindeki Windows 10 sanal makineleri ESU'yu ek ücretsiz alır.
- **Microsoft 365 Apps** Windows 10 üzerinde destek sonrası belirli bir süre güvenlik güncellemesi almaya devam eder; ancak ESU'suz bir işletim sistemi üzerinde çalışmak güvenlik riski olarak kalır.
- Bazı **LTSC** sürümlerinin (Windows 10 Enterprise LTSC 2019/2021, IoT) destek tarihleri farklıdır.
> Kaynak: https://www.microsoft.com/windows/extended-security-updates · https://learn.microsoft.com/lifecycle/products/windows-10-enterprise-and-education

## Windows 11 Donanım Gereksinimleri
| Bileşen | Gereksinim |
|---|---|
| İşlemci | 1 GHz+, 2+ çekirdek, **desteklenen işlemci listesinde** (genel olarak Intel 8. nesil+, AMD Ryzen 2000+; 24H2 için SSE4.2 / POPCNT zorunlu) |
| RAM | 4 GB+ |
| Depolama | 64 GB+ |
| Firmware | **UEFI, Secure Boot** destekli |
| **TPM** | **2.0** |
| Ekran | 720p, 9"+ |
Kontrol:
- **PC Health Check** uygulaması
- `tpm.msc` → TPM sürümü (Specification Version: 2.0)
- `msinfo32` → BIOS Modu: **UEFI**, Güvenli Önyükleme Durumu: **Açık**
- Intune/Endpoint Analytics → "Work from anywhere" raporu ile toplu uyumluluk
> TPM çoğu bilgisayarda BIOS'ta kapalı olabilir: Intel **PTT**, AMD **fTPM** seçeneğini açın.
> Disk MBR ise UEFI'ye geçmeden önce veri kaybetmeden GPT'ye çevirin: `mbr2gpt /validate /disk:0 /allowFullOS` → `mbr2gpt /convert /disk:0 /allowFullOS` → BIOS'ta Legacy/CSM'yi kapatıp UEFI'ye alın.

## Desteklenmeyen Donanım
Gereksinimleri karşılamayan cihazlara kayıt defteri yöntemleriyle Windows 11 kurulabilir, ancak Microsoft bu cihazları **desteklenmeyen** olarak sınıflandırır ve güncelleme alacaklarını garanti etmez; kurumsal ortamda önerilmez. Seçenekler: donanım yenileme, ESU, Windows 365 Cloud PC, Linux/ChromeOS Flex (uygun iş yüklerinde).

## Geçiş Yöntemleri
| Yöntem | Ne zaman |
|---|---|
| **Yerinde yükseltme (In-place upgrade)** | Windows Update / WSUS / Intune "Feature update" veya Kurulum Yardımcısı. Uygulama ve veriler korunur; en hızlı yöntem |
| **Temiz kurulum / imaj** | Eski, sorunlu cihazlar; standartlaştırma → [Kurulum ve İmaj](Windows-Kurulum-ve-Imaj.md) |
| **Yeni cihaz + Autopilot** | Donanım yenileme döngüsü → [Intune ve Autopilot](../11-Microsoft-365/Intune-ve-Autopilot.md) |

## Geçiş Planı (Kontrol Listesi)
- [ ] Envanter: Hangi cihazlar uyumlu, hangileri değil (PC Health Check / Intune / script)
- [ ] Uygulama uyumluluk testi (ERP, muhasebe, eski donanım sürücüleri, yazıcılar)
- [ ] Pilot grup (IT + gönüllü kullanıcılar) → geri bildirim
- [ ] GPO/Intune: Windows 11 ADMX şablonlarını Central Store'a ekleyin (`\\domain\SYSVOL\domain\Policies\PolicyDefinitions`)
- [ ] Kullanıcı eğitimi (yeni Başlat menüsü, görev çubuğu)
- [ ] Kademeli dağıtım (WSUS onay grupları / Intune update ring'leri)
- [ ] Uyumsuz cihazlar için yenileme bütçesi veya ESU kararı

## Windows 11 Sürüm Döngüsü
- Yılda bir **feature update** (24H2, 25H2...). Home/Pro sürümler **24 ay**, Enterprise/Education **36 ay** desteklenir.
- Sürümü görmek: `winver`
- Sürüm bilgisi ve destek tarihleri: https://learn.microsoft.com/windows/release-health/windows11-release-information

---
<sub>İlgili: [Kurulum ve İmaj](Windows-Kurulum-ve-Imaj.md) · [WSUS](../06-Windows-Server/03-Roller/WSUS.md) · [Intune](../11-Microsoft-365/Intune-ve-Autopilot.md)</sub>
