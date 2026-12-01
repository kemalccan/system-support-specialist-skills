<sub>[🏠 Ana Sayfa](../README.md) › Sanallaştırma</sub>

# ☁️ Sanallaştırma (Virtualization)

Sanallaştırma, tek bir fiziksel sunucu üzerinde birden fazla izole işletim sistemi (sanal makine - VM) çalıştırmayı sağlar. Bu işi yapan yazılıma **hypervisor** denir.

| Tür | Açıklama | Örnek |
|---|---|---|
| **Type 1 (Bare-metal)** | Doğrudan donanım üzerinde çalışır, üretim sunucuları için | VMware ESXi, Microsoft Hyper-V (Server), Proxmox VE, Nutanix AHV |
| **Type 2 (Hosted)** | Normal bir işletim sistemi üzerinde uygulama olarak çalışır, lab/masaüstü için | VMware Workstation, VMware Fusion (Mac), Oracle VirtualBox |

## VMware Ürünleri
- **VMware ESXi** (9.0'dan itibaren tekrar **ESX** adıyla)**:** Fiziksel sunucularda birden fazla sanal makine çalıştırmak için kullanılan, doğrudan donanım üzerinde çalışan (Type 1) bir sanallaştırma platformudur. Tarayıcıdan **ESXi Host Client** ile yönetilir. → [VMware ESXi](VMware-ESXi.md)
- **VMware vCenter Server:** Birden fazla ESXi sunucusunu ve sanal makineleri **merkezi olarak** yönetmek için kullanılan yazılımdır (appliance olarak kurulur: VCSA). vMotion, HA, DRS gibi özellikler vCenter gerektirir.
- **VMware vSphere:** ESXi + vCenter ikilisinin oluşturduğu platformun genel adı.
- **VMware Workstation Pro:** Masaüstü bilgisayarlarda (Windows/Linux) birden fazla sanal makine çalıştırmaya olanak tanıyan (Type 2) sanallaştırma yazılımıdır. Lab ortamı için idealdir. → [Hyper-V ve VMware birlikte](../05-Windows/Hyper-V-ve-VMware.md)

> VMware, 2023'te **Broadcom** tarafından satın alındı. Lisanslama ve indirme portalı değişti → [VMware Lisanslama](VMware-Lisanslama.md)

## Bu Bölümdeki Sayfalar
| Sayfa | Konu |
|---|---|
| [VMware ESXi](VMware-ESXi.md) | Kurulum adımları, ağ (vSwitch, port group), datastore, temel CLI |
| [VMware Lisanslama](VMware-Lisanslama.md) | Ücretsiz ESXi 8.0U3e, ücretsiz Workstation/Fusion, Broadcom portalı |
| [Hyper-V](Hyper-V.md) | Hyper-V kurulumu, sanal switch türleri, checkpoint, PowerShell |

## Temel Kavramlar
- **vCPU / vRAM:** Sanal makineye atanan işlemci çekirdeği ve bellek. Gereğinden fazla vCPU vermek performansı düşürebilir.
- **Virtual Switch (vSwitch):** VM'lerin ağa bağlandığı sanal switch. VLAN tag'leri taşıyabilir (fiziksel switch portu **trunk** olmalı → [VLAN](../02-Cisco/02-Switching/VLAN.md)).
- **Datastore / Storage:** VM dosyalarının tutulduğu disk alanı (yerel disk, iSCSI, NFS, vSAN).
- **Thin / Thick provisioning:** Thin disk kullandıkça büyür; thick baştan tüm alanı ayırır.
- **Snapshot / Checkpoint:** VM'in anlık durumunu kaydeder. **Yedek değildir!** Uzun süre tutulursa disk performansını ve alanını olumsuz etkiler; işlem (güncelleme vb.) bitince silinmelidir.
- **Template / Clone:** Hazır VM'den hızlı kopya üretme. Windows'ta klonlamadan önce `sysprep /generalize` yapılmalı (aynı SID sorunu).
- **VMware Tools / Hyper-V Integration Services:** VM içine kurulan sürücüler (ağ, ekran, zaman senkronizasyonu, düzgün kapatma).
- **Nested Virtualization:** Sanal makine içinde hypervisor çalıştırma (örn. Workstation içinde ESXi lab).

## Alternatifler
- **Proxmox VE:** Açık kaynaklı, KVM tabanlı Type 1 hypervisor; Broadcom değişiklikleri sonrası popülerleşti. https://www.proxmox.com
- **Microsoft Hyper-V:** Windows Server ile birlikte gelir (Standard: 2 VM lisansı, Datacenter: sınırsız).

---
<p align="center">
<a href="../06-Windows-Server/README.md"><img src="https://img.shields.io/badge/%C3%96nceki-Windows_Server-005a9e?style=flat-square" alt="Önceki Windows Server"></a>
<a href="../README.md"><img src="https://img.shields.io/badge/Ana-Sayfa-24292f?style=flat-square" alt="Ana Sayfa"></a>
<a href="../08-Yedekleme-Veeam/README.md"><img src="https://img.shields.io/badge/Sonraki-Yedekleme_--_Veeam-00b336?style=flat-square" alt="Sonraki Yedekleme - Veeam"></a>
</p>
