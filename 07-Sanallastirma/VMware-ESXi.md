<sub>[🏠 Ana Sayfa](../README.md) › [Sanallaştırma](README.md) › VMware ESXi</sub>

# VMware ESXi Kurulumu ve Temel Yönetim

> **Sürüm notu:** Güncel ana sürüm **vSphere 9.0** (Haziran 2025); 9.0 ile hypervisor'ın adı tekrar **ESX** oldu ve ücretsiz sürümü yoktur. Ücretsiz/lab kullanımı için **ESXi 8.0 Update 3e ve sonrası** kullanılır. Bu sayfadaki adımlar 8.0 içindir; 9.0'da da temel mantık aynıdır.

## Standart Kurulum Adımları ve Önemli Bilgiler
1. **ISO:** `VMware-VMvisor-Installer-8.0U3-24022510.x86_64.iso` --- ESXi kurulum imajının adı "VMvisor Installer" olarak geçer. Hem fiziksel sunucuya hem de lab için **VMware Workstation içine (nested)** bu ISO ile kurulur. (8.0U3, build 24022510, Haziran 2024.) Ücretsiz sürüm için **8.0U3e veya sonrası** gerekir → [Lisanslama](VMware-Lisanslama.md)
2. **Üretici imajları:** Dell, HPE, Lenovo gibi üreticilerin kendi sürücülerini içeren **Custom ISO**'ları vardır. Fiziksel sunucuda üreticinin imajını kullanmak sürücü sorunlarını önler.
3. **İndirme:** Broadcom Support Portal (ücretsiz hesap) → My Downloads → **VMware vSphere Hypervisor (ESXi)**. Ücretsiz sürüm "Free Software Downloads" bölümündedir.
4. **Donanım uyumluluğu:** Sunucunun/NIC'in/RAID kartının **Broadcom Compatibility Guide (HCL)**'da olduğunu kontrol edin: https://compatibilityguide.broadcom.com
5. **Gereksinimler (ESXi 8):** En az 2 CPU çekirdeği, 8 GB RAM, BIOS'ta **Intel VT-x / AMD-V** açık, desteklenen NIC, boot için 32 GB+ kalıcı disk (USB/SD kart boot artık önerilmez).

## Kurulum
1. ISO'dan boot → **Enter** (Install) → **F11** (EULA kabul).
2. Kurulacak diski seçin → klavye düzeni (Turkish) → **root parolası** (karmaşık olmalı).
3. Kurulum bitince ISO'yu çıkarıp **Reboot**.
4. **DCUI** (sarı-gri konsol ekranı) → **F2** → **Configure Management Network**:
   - Network Adapters: yönetim NIC'i
   - VLAN (opsiyonel): yönetim VLAN ID
   - IPv4 Configuration: **statik IP**, mask, gateway
   - DNS Configuration: DNS sunucuları ve hostname (`esxi01.ad.kemalck.com`)
   - Değişiklikleri **Y** ile uygulayın → **Test Management Network**.
5. Tarayıcıdan `https://<esxi-ip>` → **ESXi Host Client** → `root` ile giriş.

## İlk Yapılandırma (Host Client)
- **Manage → System → Time & date:** NTP sunucusu + NTP servisini "Start and stop with host".
- **Manage → Licensing:** Lisans anahtarı girişi (girilmezse 60 günlük evaluation modunda çalışır).
- **Storage → Datastores:** Yerel diski datastore yapın veya iSCSI/NFS ekleyin. ISO dosyalarını datastore'a yükleyin (Datastore browser).
- **Networking:**
  - **vSwitch0** ve **Management Network** kurulumla gelir.
  - **Port Group:** VM'lerin bağlanacağı ağ (örn. `VLAN10-IT`, VLAN ID 10). Fiziksel uplink'in bağlı olduğu switch portu **trunk** olmalı.
  - VLAN ID **4095** port group'a tüm VLAN'ları taşır (sanal firewall/router için).
  - Güvenlik: Promiscuous mode / MAC address changes / Forged transmits — sanal router/firewall (örn. Cisco CSR, Fortigate VM) veya nested ESXi çalıştırırken **Accept** yapılması gerekebilir.
- **Virtual Machines → Create/Register VM:** Guest OS, CPU, RAM, disk (thin), ağ (port group), CD/DVD → datastore ISO.
- VM'e **VMware Tools** kurun.
- Güvenlik: **SSH ve ESXi Shell** servislerini sadece gerektiğinde açın; Lockdown mode (vCenter ile).

## ESXi CLI (SSH veya ESXi Shell)
| Komut | Açıklama |
|---|---|
| `esxcli system version get` | ESXi sürümü ve build |
| `esxcli network ip interface ipv4 get` | Yönetim IP'leri |
| `esxcli network nic list` | Fiziksel NIC'ler, link durumu |
| `esxcli network vswitch standard list` | vSwitch'ler |
| `esxcli storage core device list` | Diskler |
| `esxcli storage filesystem list` | Datastore'lar |
| `vim-cmd vmsvc/getallvms` | Kayıtlı VM'ler ve ID'leri |
| `vim-cmd vmsvc/power.getstate <vmid>` | VM güç durumu |
| `vim-cmd vmsvc/power.on <vmid>` | VM'i başlat |
| `esxcli system maintenanceMode set --enable true` | Bakım moduna al |
| `vmkping -I vmk0 192.168.1.1` | Belirli VMkernel arayüzünden ping |
| `esxtop` | Canlı CPU/RAM/disk/ağ performansı (`q` çıkış) |
| `dcui` | Konsol menüsü |

## Güncelleme
- vCenter yoksa: Broadcom portalından **offline bundle (ZIP)** indirip datastore'a yükleyin →
  `esxcli software sources profile list -d /vmfs/volumes/datastore1/VMware-ESXi-8.0U3e-....zip` →
  `esxcli software profile update -d <zip_yolu> -p <profil_adı>` → reboot.
- Önce VM'leri kapatın / taşıyın ve host'u bakım moduna alın.

## Kaynaklar
- Broadcom - ESXi 8.0 Update 3e ücretsiz hypervisor: https://knowledge.broadcom.com/external/article/399823
- VMware vSphere Documentation: https://techdocs.broadcom.com (VMware vSphere → ESXi Installation and Setup)

---
<sub>İlgili: [VMware Lisanslama](VMware-Lisanslama.md) · [Hyper-V](Hyper-V.md) · [Static Routing + NAT Lab (ESXi üzerinde)](../02-Cisco/03-Routing/Static-Routing-NAT-Lab.md) · [Veeam ile VM yedekleme](../08-Yedekleme-Veeam/Veeam-Backup-Replication.md)</sub>
