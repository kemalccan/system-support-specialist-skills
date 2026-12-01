<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Lisanslama</sub>

# Windows Server Lisanslama ve Sürüm Değiştirme

## Sürüm (Edition) Görüntüleme ve Yükseltme
- `DISM /Online /Get-CurrentEdition` --- mevcut sürüm (ServerStandard, ServerDatacenter, ServerStandardEval...)
- `DISM /Online /Get-TargetEditions` --- yükseltilebilecek sürümler
- `DISM /Online /Set-Edition:ServerDatacenter /ProductKey:XXXXX-XXXXX-XXXXX-XXXXX-XXXXX /AcceptEula` --- sürümü değiştirir/yükseltir (yeniden başlatma gerekir)
> Evaluation (deneme) sürümünü lisanslı sürüme çevirmek için bu yöntem kullanılır. **Domain Controller olan bir sunucu Evaluation'dan lisanslı sürüme çevrilemez.** Microsoft'un önerisi: lisanslı sürümde yeni bir DC kurmak, FSMO rollerini ona taşımak ve deneme sürümündeki DC'den AD DS'i kaldırmak. Bu yüzden önce sürümü dönüştürüp sonra DC yapın.

## Etkinleştirme (Activation) Komutları
- `slmgr /dli` --- lisans bilgisi (kısa)
- `slmgr /dlv` --- lisans bilgisi (detaylı)
- `slmgr /xpr` --- etkinleştirme bitiş tarihi
- `slmgr /ipk XXXXX-XXXXX-XXXXX-XXXXX-XXXXX` --- ürün anahtarı yükleme
- `slmgr /ato` --- çevrimiçi etkinleştirme
- `slmgr /skms kms.kemalck.com:1688` --- KMS sunucusunu elle belirtme
- `slmgr /rearm` --- deneme süresini sıfırlama (sınırlı sayıda)

## Lisans Türleri
| Tür | Açıklama |
|---|---|
| **Retail** | Perakende, tek cihaz |
| **OEM** | Sunucu ile birlikte gelen (Dell/HPE), donanıma bağlı |
| **MAK** (Multiple Activation Key) | Toplu lisans, her cihaz Microsoft'a bir kez bağlanıp etkinleşir |
| **KMS** (Key Management Service) | Toplu lisans, istemciler **kurum içindeki KMS sunucusuna** bağlanarak etkinleşir; en az 180 günde bir yenilemek zorundadır (varsayılan 7 günde bir dener) |
| **ADBA** (Active Directory-Based Activation) | KMS'in AD'ye entegre hali; domain'e katılan sunucu otomatik etkinleşir |

## KMS İstemci Anahtarları (GVLK)
GVLK (Generic Volume License Key), Microsoft'un **herkese açık yayınladığı** anahtarlardır. Bir sunucuyu kurumunuzdaki **KMS sunucusuna veya ADBA'ya** bağlanacak şekilde ayarlar. KMS sunucusu yoksa tek başına **etkinleştirme yapmaz**; retail lisans yerine geçmez.

| İşletim Sistemi | KMS Client Key (GVLK) |
|---|---|
| Windows Server 2025 Standard | `TVRH6-WHNXV-R9WG3-9XRFY-MY832` |
| Windows Server 2025 Datacenter | `D764K-2NDRG-47T6Q-P8T8W-YP6DF` |
| Windows Server 2022 Standard | `VDYBN-27WPP-V4HQT-9VMD4-VMK7H` |
| Windows Server 2022 Datacenter | `WX4NM-KYWYW-QJJR4-XV3QB-6VM33` |
| Windows Server 2019 Standard | `N69G4-B89J2-4G8F4-WWYCC-J464C` |
| Windows Server 2019 Datacenter | `WMDGN-G9PQG-XVVXX-R3X43-63DFG` |

Örnek: Server 2022 Datacenter'a geçiş (KMS ortamı için):
```
DISM /Online /Set-Edition:ServerDatacenter /ProductKey:WX4NM-KYWYW-QJJR4-XV3QB-6VM33 /AcceptEula
slmgr /ato
```

## CAL (Client Access License)
Windows Server'a bağlanan her **kullanıcı veya cihaz** için Windows Server CAL gerekir (User CAL veya Device CAL). Uzak Masaüstü Hizmetleri (RDS) için ayrıca **RDS CAL** gerekir. Standard/Datacenter lisansı ise **çekirdek (core) başına** satılır (sunucu başına en az 16 çekirdek).

## Kaynaklar
- Microsoft - KMS client activation keys (GVLK listesi): https://learn.microsoft.com/windows-server/get-started/kms-client-activation-keys
- Microsoft - Upgrade and conversion options (Evaluation → lisanslı): https://learn.microsoft.com/windows-server/get-started/upgrade-conversion-options
- Microsoft - KMS activation planning: https://learn.microsoft.com/windows-server/get-started/kms-activation-planning

---
<sub>İlgili: [Kurulum ve AD DS](Kurulum-ve-AD-DS.md) · [VMware Lisanslama](../../07-Sanallastirma/VMware-Lisanslama.md)</sub>
