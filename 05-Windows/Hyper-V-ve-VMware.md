<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Hyper-V ve VMware Workstation Birlikte</sub>

# Hyper-V ve VMware Workstation'ı Aynı Bilgisayarda Kullanmak

## Sorun
Hyper-V (ve Hyper-V'yi kullanan WSL2, Docker Desktop, Windows Sandbox, Core Isolation / Memory Integrity - VBS) açıkken işlemcinin sanallaştırma özelliklerini (Intel VT-x / AMD-V) Windows hypervisor'ı kullanır. Eski VMware Workstation sürümleri bu durumda çalışmaz veya hata verir.

**İyi haber:** VMware Workstation **15.5.5 ve sonrası**, Hyper-V açıkken Microsoft'un **Windows Hypervisor Platform (WHP)** API'si üzerinden çalışabilir. Ancak bu modda performans düşebilir ve sanal makinelerin içinde iç içe sanallaştırma (**nested virtualization**, örn. VMware içinde ESXi veya Hyper-V çalıştırmak) **çalışmaz**.

Yani:
- Sadece normal sanal makineler çalıştıracaksanız → Hyper-V açık kalabilir (Workstation 17 güncel sürüm).
- VMware içinde **ESXi / Hyper-V lab'ı** (nested) kuracaksanız veya en iyi performansı istiyorsanız → Windows hypervisor'ını kapatın.

## Windows Hypervisor'ını Kapatmak / Açmak
Hyper-V'yi devre dışı bırakmak için PowerShell veya CMD'yi **yönetici olarak** açıp aşağıdaki komutu giriyoruz, sonrasında **yeniden başlatıyoruz**:
```
bcdedit /set hypervisorlaunchtype off
```
Tekrar Hyper-V, WSL2 ve Docker kullanımı için `auto` yapıyoruz ve yeniden başlatıyoruz:
```
bcdedit /set hypervisorlaunchtype auto
```
Durumunu görüntülemek için:
```
bcdedit /enum | findstr -i hypervisorlaunchtype
```
> Bu ayar Hyper-V rolünü kaldırmaz, sadece açılışta hypervisor'ın yüklenmesini engeller. Ayrıca **Windows Güvenliği → Cihaz güvenliği → Çekirdek yalıtımı → Bellek bütünlüğü (Memory Integrity)** açıksa VBS yine hypervisor'ı yükleyebilir; nested lab için bunun da kapatılması gerekebilir (güvenlik özelliğidir, sadece lab bilgisayarında kapatın).

## Kontrol
- `msinfo32` → en altta "Hyper-V için gereksinimler" yerine **"Bir hiper yönetici algılandı"** yazıyorsa hypervisor çalışıyordur.
- `systeminfo` çıktısının sonu aynı bilgiyi verir.

## Kaynaklar
- WSL Sorun Giderme (0x80370102 - sanallaştırma kapalı): https://learn.microsoft.com/windows/wsl/troubleshooting#error-0x80370102-the-virtual-machine-could-not-be-started-because-a-required-feature-is-not-installed
- WSL Kurulumu: https://learn.microsoft.com/windows/wsl/install
- Broadcom KB - VMware Workstation ve Hyper-V/VBS birlikte çalışma: https://knowledge.broadcom.com/external/article?legacyId=76918

---
<sub>İlgili: [Hyper-V](../07-Sanallastirma/Hyper-V.md) · [VMware ESXi](../07-Sanallastirma/VMware-ESXi.md) · [Sanallaştırma](../07-Sanallastirma/README.md)</sub>
