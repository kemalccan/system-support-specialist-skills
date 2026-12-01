<sub>[🏠 Ana Sayfa](../README.md) › [Sanallaştırma](README.md) › Hyper-V</sub>

# Microsoft Hyper-V

Hyper-V, Microsoft'un Type 1 hypervisor'ıdır. Windows Server'da rol olarak, Windows 10/11 **Pro / Enterprise / Education**'da özellik olarak gelir (Home sürümünde yoktur).

## Gereksinimler
- 64 bit işlemci, **SLAT** desteği, BIOS/UEFI'de **Intel VT-x / AMD-V** açık.
- Kontrol: `systeminfo` çıktısının sonundaki "Hyper-V Requirements" bölümü.

## Kurulum
- **Windows Server:** `Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart`
- **Windows 10/11:** `optionalfeatures` → Hyper-V ✅ veya PowerShell (yönetici): `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`
- Yönetim: **Hyper-V Manager** (`virtmgmt.msc`), **Windows Admin Center**, PowerShell. Kümeleme için **Failover Cluster Manager**.

## Sanal Switch Türleri (Virtual Switch Manager)
| Tür | Açıklama |
|---|---|
| **External** | Fiziksel ağ kartına bağlanır; VM'ler fiziksel ağa ve internete çıkar |
| **Internal** | VM'ler kendi aralarında **ve host ile** haberleşir, fiziksel ağa çıkamaz |
| **Private** | VM'ler sadece kendi aralarında haberleşir (host dahil değil) — izole lab |
| **Default Switch** (Windows 10/11) | NAT ile otomatik internet erişimi sağlar |

## VM Oluşturma
1. Hyper-V Manager → **New → Virtual Machine**
2. **Generation 2** (UEFI, Secure Boot, modern işletim sistemleri) — Gen 1 sadece eski OS'ler için.
3. Bellek: Statik veya **Dynamic Memory**.
4. Ağ: Virtual switch seçimi.
5. Disk: **VHDX** (dinamik genişleyen veya sabit boyut).
6. Kurulum ISO'su.
> Windows 11 VM için Gen 2 + **vTPM** açılmalıdır: VM Settings → Security → Enable Trusted Platform Module.

PowerShell:
```powershell
New-VM -Name "DC01" -MemoryStartupBytes 4GB -Generation 2 -NewVHDPath "D:\VMs\DC01.vhdx" -NewVHDSizeBytes 80GB -SwitchName "External"
Set-VMProcessor -VMName "DC01" -Count 2
Add-VMDvdDrive -VMName "DC01" -Path "D:\ISO\WindowsServer2022.iso"
Set-VMFirmware -VMName "DC01" -FirstBootDevice (Get-VMDvdDrive -VMName "DC01")
Start-VM -Name "DC01"
Get-VM                                   # tüm VM'ler ve durumları
Set-VMNetworkAdapterVlan -VMName "DC01" -Access -VlanId 10     # VM'i VLAN 10'a al
```

## Checkpoint (Snapshot)
- **Production checkpoint** (varsayılan): VM içinde VSS kullanır, uygulama tutarlıdır.
- **Standard checkpoint**: Bellek durumu dahil anlık görüntü.
- `Checkpoint-VM -Name DC01 -SnapshotName "Guncelleme-Oncesi"` · `Get-VMSnapshot DC01` · `Restore-VMSnapshot` · `Remove-VMSnapshot`
> Checkpoint **yedek değildir**. Domain Controller'larda checkpoint'e dönmek için Windows Server 2012+ ve VM-GenerationID destekli hypervisor gerekir; yine de DC'yi checkpoint ile geri almak yerine desteklenen yedekleme kullanın.

## Nested Virtualization (Hyper-V içinde Hyper-V)
VM kapalıyken:
```powershell
Set-VMProcessor -VMName "HV-LAB" -ExposeVirtualizationExtensions $true
Get-VMNetworkAdapter -VMName "HV-LAB" | Set-VMNetworkAdapter -MacAddressSpoofing On
```

## Lisans Notu
- **Windows Server Standard:** Lisanslanan fiziksel çekirdekler için **2 Windows Server VM** (OSE) hakkı.
- **Windows Server Datacenter:** **Sınırsız** Windows Server VM hakkı.
- Linux VM'ler için Windows lisansı gerekmez.

## Kaynak
- Microsoft - Hyper-V on Windows Server: https://learn.microsoft.com/windows-server/virtualization/hyper-v/hyper-v-overview
- Microsoft - Hyper-V on Windows 10/11: https://learn.microsoft.com/virtualization/hyper-v-on-windows/

---
<sub>İlgili: [Hyper-V ve VMware Birlikte](../05-Windows/Hyper-V-ve-VMware.md) · [VMware ESXi](VMware-ESXi.md) · [Lab Senaryosu](../06-Windows-Server/Lab-Senaryosu-Sirket-IT-Yapisi.md)</sub>
