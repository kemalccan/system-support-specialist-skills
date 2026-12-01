<sub>[🏠 Ana Sayfa](../README.md) › [Yedekleme](README.md) › Veeam Backup & Replication</sub>

# Veeam Backup & Replication (VBR) - Yapılan İşlemler

## Sürümler ve Sistem Gereksinimleri
- **VBR 13** (Windows sürümü 19 Kasım 2025'te çıktı, güncel ana sürüm 13.1): Windows tabanlı kurulumun yanında, Rocky Linux tabanlı hazır **Veeam Software Appliance** (Linux backup server) seçeneği geldi. Windows tabanlı backup server için minimum işletim sistemi Windows Server 2016'dır (2016 / 2019 / 2022 / 2025).
  - Veeam Software Appliance (Linux): en az **8 çekirdek** (5 iş yüküne kadar küçük ortamlarda 6), **16 GB RAM** + her eşzamanlı job için 500 MB, sistem diski en az 240 GB.
- **VBR 12.3** (Windows backup server): CPU x86-64, en az **4 çekirdek önerilir**; **8 GB RAM** + her eşzamanlı job için 500 MB; kurulum için 5 GB + .NET için 4.5 GB disk, ayrıca guest dosya kataloğu için her 100 VM'e 10 GB. Windows Server **Desktop Experience** gerekir (Server Core desteklenmez).
- Kaynaklar: [VBR 13 Backup Server gereksinimleri](https://helpcenter.veeam.com/docs/vbr/userguide/system_requirements_backup_server.html) · [VBR 12.3 Release Notes](https://helpcenter.veeam.com/rn/veeam_backup_12_3_release_notes.html) · [VBR 13 sürüm bilgileri (KB4738)](https://www.veeam.com/kb4738)
> Aşağıdaki menü yolları VBR 12 konsoluna göredir; VBR 13'te arayüz yenilenmiş olsa da kavramlar (protection group, repository, job, restore türleri) aynıdır.

> **Kendi deneyimim:** Lab'de **100 GB SSD disk cache, 4 çekirdek, 16 GB RAM**'in altındaki sistemlerde düzgün çalışmadı. Resmi minimumun üzerinde kaynak vermek (özellikle SSD ve RAM) önerilir.

> **Lisans:** **Veeam Backup & Replication Community Edition** 10 iş yüküne (VM/sunucu/workstation) kadar ücretsizdir. Tek bir Windows makine için **Veeam Agent for Microsoft Windows FREE** de kullanılabilir. Kurumsal ortamda Veeam Data Platform lisansı gerekir.

## 1. Kurulum
- Kurulum ISO'su: https://www.veeam.com/products/free/backup-recovery.html (Community Edition) veya Veeam hesabınızdan.
- Lisanslama işlemlerini gerçekleştirdik (veya Community Edition seçilir).
- Kurulum sırasında yapılandırma veritabanı olarak **PostgreSQL** (v12 ve sonrası varsayılan) veya Microsoft SQL seçilir.
- Servislerin çalıştığını kontrol ettik (Veeam Backup Service vb.).
- Sanallaştırma mimarisi kullanıyorsak **Virtual Infrastructure** bölümünden ekleme yaptık.
- Fiziksel makine veya tek bir sunucu için **Physical Infrastructure** olarak ekleme yapıyoruz.

## 2. Ortamın Eklenmesi (Fiziksel Makine veya vCenter)
- **vCenter / ESXi:** Ana menü → **Inventory → Virtual Infrastructure** → sağ tık → **Add Server → VMware vSphere** → vCenter (veya tek ESXi host) bilgileri. Hyper-V için **Microsoft Hyper-V**.
  > Ücretsiz ESXi lisansında API kısıtlı olduğu için Veeam VM'leri doğrudan yedekleyemez; bu durumda VM'lere agent kurulur → [VMware Lisanslama](../07-Sanallastirma/VMware-Lisanslama.md)
- **Fiziksel makineler / agent ile:** **Inventory → Physical Infrastructure → Create Protection Group**:
  - **Individual Computers:** Sunucu veya PC'lerimizi IP/isim ile tek tek ekleyebiliriz.
  - **Microsoft Active Directory Objects:** Domainin Computers OU'sunu, belirli OU'ları, sunucuları veya domain controller'ları ekleyebiliriz. Yeni eklenen bilgisayarları otomatik kapsaması için periyodik tarama yapılır.
  - **Computers from CSV file:** Liste ile ekleme.
- **Discovery / Rescan:** Günlük veya belirlediğimiz saatlerde cihazlarımızı taramak için **Rescan** yapıyoruz. Bu işlem, yeni eklenen veya offline olan cihazların tespit edilmesi ve agent kurulumu için kullanılır.
- **Review:** Yedekleme yapılacak cihazlara kurulacak bileşenleri (Veeam Agent, Installer Service) görüntüleyebiliriz.
- Agent'ın uzaktan kurulabilmesi için hedeflerde **admin$** paylaşımına erişim ve firewall'da gerekli portların açık olması gerekir.

## 3. Repository Ekleme
- **Backup Infrastructure → Backup Repositories → Add Backup Repository**:
  - **Direct Attached Storage:** Microsoft Windows veya Linux sunucuya doğrudan bağlı diskler.
  - **Network Attached Storage:** SMB (CIFS) paylaşımı veya NFS (NAS cihazı, file server).
  - **Deduplicating Storage Appliance:** Data Domain, StoreOnce vb.
  - **Object Storage:** S3 uyumlu, Azure Blob, Wasabi vb.
- iSCSI LUN, Windows sunucuya bağlanıp "Direct Attached" olarak eklenebilir.
- **Hardened Repository (Linux, immutable):** Fidye yazılımına karşı yedeklerin belirli süre silinemez/değiştirilemez olmasını sağlar — önerilir.

> **Mount Server:** Dosya düzeyinde geri yükleme (guest file restore) ve instant recovery sırasında yedek dosyalarının bağlandığı (mount edildiği) sunucudur. Mount server'ın **SSD üzerinde** ve repository'ye yakın olması geri yükleme performansını artırır; mount sırasında yazma önbelleği (cache) bu sunucuda tutulur. Repository sihirbazının **Mount Server** adımında seçilir.

## 4. JOB Oluşturma
- **Home → Backup Job → Virtual machine** (VM'ler için) veya **Windows/Linux computer** (agent ile).
- Adımlar: Name → VM/bilgisayar seçimi → **Storage** (repository, retention: örn. 14 restore point) → **Guest Processing** (uygulama tutarlı yedek için: AD, SQL, Exchange — application-aware processing + guest OS kimlik bilgileri) → **Schedule** (örn. her gün 22:00) → Finish.
- **Backup Copy Job:** Yedeğin ikinci kopyasını başka bir repository'ye/siteye göndermek (3-2-1 kuralı).
- Job sonrası e-posta bildirimi: **Main menu → General Options → E-mail Settings**.

## 5. Backup Restore İşlemleri
Ana ekranda **Home → Backups → Disk** → yedeğe sağ tık veya üst menüden **Restore**:
- **Instant Recovery:** Yedeği doğrudan repository üzerinden çalıştırarak bir VM'i dakikalar içinde ayağa kaldırır; sonra canlı depolamaya taşınır (Migrate to production). Bir **hypervisor (VMware vSphere veya Hyper-V) hedefi gerektirir**. Fiziksel makinelerin agent yedekleri de VMware/Hyper-V'de VM olarak instant recovery ile açılabilir.
- **Volume Restore (agent):** Bir diskin/volume'ün tamamını geri yükler. Çalışmakta olan sistemin **işletim sistemi volume'ü** canlı iken geri yüklenemez; bunun için **Recovery Media** ile boot edip bare-metal restore yapılır. Veri volume'leri başka bir diske veya aynı makineye geri yüklenebilir.
- **Restore Guest Files:** Dosya bazlı kurtarma; yedekten istediğimiz bir dosyayı/klasörü orijinal konumuna veya başka bir yere geri yükleyebiliyoruz (Windows, Linux ve diğer dosya sistemleri).
- **Restore Application Items:** **Veeam Explorer** araçları ile uygulama nesnelerini tek tek geri yükleme. **Veeam Explorer for Microsoft Active Directory** ile silinen kullanıcıları, OU'ları, grupları ve GPO'ları görebiliyor ve geri yükleyebiliyoruz (SQL, Exchange, SharePoint için de Explorer'lar vardır).
- **Entire VM Restore:** VM'in tamamını orijinal veya farklı bir host'a geri yükleme.
- **Bare Metal Recovery / Create Recovery Media:** Veeam Agent ile önyüklenebilir **kurtarma medyası (ISO/USB)** oluşturuyoruz; çökmüş fiziksel makineyi bu medyayla açıp yedekten tamamen geri yükledik.

## İzleme ve Test
- **History** sekmesi: job sonuçları (Success / Warning / Failed).
- **SureBackup:** Yedeklerin gerçekten açılabildiğini izole bir ortamda otomatik test eder.
- Düzenli **geri yükleme testi** yapılmayan yedek, yedek sayılmaz.

## Kaynaklar
- Veeam Help Center (User Guide): https://helpcenter.veeam.com/docs/backup/vsphere/overview.html
- Veeam 12 Eğitim Serisi (YouTube): https://www.youtube.com/watch?v=TRGeVpfRTKc&list=PLx9CclV47ioiUfzngSqZEb5nrM8WL7-Sq
- Veeam Community Edition: https://www.veeam.com/products/free/backup-recovery.html

---
<sub>İlgili: [Veeam PowerShell](Veeam-PowerShell.md) · [Windows Server Backup](../06-Windows-Server/04-Yedekleme/Windows-Server-Backup.md) · [VMware ESXi](../07-Sanallastirma/VMware-ESXi.md)</sub>
