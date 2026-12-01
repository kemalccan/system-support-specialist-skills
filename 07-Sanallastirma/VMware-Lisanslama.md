<sub>[🏠 Ana Sayfa](../README.md) › [Sanallaştırma](README.md) › VMware Lisanslama</sub>

# VMware Lisanslama (Broadcom Sonrası Güncel Durum)

VMware 2023'te Broadcom tarafından satın alındıktan sonra kalıcı (perpetual) lisanslar kaldırıldı, **abonelik (subscription)** ve **çekirdek (core) bazlı** modele geçildi. Ancak lab ve masaüstü kullanımı için **yasal ücretsiz** seçenekler mevcuttur:

## 1. VMware Workstation Pro ve Fusion Pro → Tamamen Ücretsiz
- **11 Kasım 2024**'ten itibaren **VMware Workstation Pro** (Windows/Linux) ve **VMware Fusion Pro** (Mac) **ticari, eğitim ve kişisel kullanım dahil herkes için ücretsiz**dir.
- **Lisans anahtarı gerekmez.** Kurulumda lisans sorulduğunda ücretsiz kullanım seçeneği seçilir.
- Ücretsiz kullanım **Workstation Pro 17.5.2 / Fusion 13.5.2 ve sonrası** sürümler için geçerlidir; daha eski sürümler için anahtar aramak yerine güncel sürümü indirin.
- Ücretsiz sürümde Broadcom'dan resmi destek (Global Support) alınamaz.
- İndirme: Broadcom Support Portal'a ücretsiz kayıt → **My Downloads → Free Software Downloads → VMware Workstation Pro**.
- Kaynak: https://knowledge.broadcom.com/external/article/368667 · https://blogs.vmware.com/cloud-foundation/2024/11/11/vmware-fusion-and-workstation-are-now-free-for-all-users/

## 2. VMware ESXi (vSphere Hypervisor) → Ücretsiz Sürüm (8.0U3e+)
- Broadcom, ücretsiz ESXi'yi Şubat 2024'te sonlandırmış, **10 Nisan 2025'te ESXi 8.0 Update 3e** ile **geri getirmiştir**.
- Ücretsiz sürüm **home lab, geliştirme ve test** ortamları için tasarlanmıştır. Yazılım aynıdır; fark lisans türündedir. Ücretsiz sürümün lisans anahtarı indirilen imajın **içine gömülüdür**, ayrıca anahtar girmeye gerek yoktur.
- ⚠️ **vSphere 9.0** (17 Haziran 2025, hypervisor'ın adı tekrar **ESX** oldu) için ücretsiz sürüm **sunulmamaktadır**; ücretsiz sürüm **8.0U3 serisi** ile sınırlıdır. (Broadcom vSphere 9 FAQ)
- **Kısıtlamalar:** vCenter'a eklenemez, resmi destek yoktur, yedekleme yazılımlarının kullandığı API erişimi (vStorage API / VADP) kısıtlıdır → **Veeam gibi ürünler ücretsiz ESXi'deki VM'leri doğrudan yedekleyemez** (VM içine agent kurulması gerekir).
- İndirme: Broadcom Support Portal → **My Downloads → "Free Software Downloads available HERE" → VMware vSphere Hypervisor** → 8.0U3e veya sonrası.
- Kaynak: https://knowledge.broadcom.com/external/article/399823 · https://www.vmware.com/docs/vsphere9-faq

## 3. Evaluation (Deneme) Modu
- ESXi ve vCenter, lisans girilmeden kurulduğunda **60 gün** tüm özellikleriyle (evaluation) çalışır. Lab çalışmaları için bu süre kullanılabilir; süre bitince host üzerindeki VM'ler yeniden başlatıldığında açılmaz.

## 4. Eğitim ve Sertifikasyon Lab'leri
- **VMware Hands-on Labs (HOL):** Tarayıcı üzerinden ücretsiz, hazır vSphere/vCenter lab ortamları: https://labs.hol.vmware.com
- **VMUG Advantage:** Yıllık ücretli üyelikle ev lab'i için vSphere/vCenter lisansları (koşulları değişebilir, güncel durumu VMUG sitesinden kontrol edin).

## Üretim Ortamı
Ticari üretim ortamlarında vSphere Foundation (VVF) / VMware Cloud Foundation (VCF) aboneliği Broadcom veya yetkili iş ortağından satın alınır. Lisanslar Broadcom Support Portal'daki hesaba tanımlanır.

> ⚠️ İnternette "ücretsiz/test edilmiş VMware key" adıyla paylaşılan listeler Broadcom tarafından yayınlanmamıştır; bunlar sızdırılmış veya korsan anahtarlardır, kullanılmaları lisans ihlalidir. Yukarıdaki resmi ücretsiz seçenekler lab ihtiyacının tamamını karşılar.

---
<sub>İlgili: [VMware ESXi](VMware-ESXi.md) · [Windows Server Lisanslama](../06-Windows-Server/01-Kurulum/Lisanslama.md) · [Veeam](../08-Yedekleme-Veeam/README.md)</sub>
