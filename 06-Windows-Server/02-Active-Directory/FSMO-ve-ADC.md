<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › FSMO Rolleri ve ADC</sub>

# Active Directory FSMO Rolleri ve Additional Domain Controller (ADC)

Active Directory **multi-master** çalışır: tüm DC'ler eşittir, her birinde değişiklik yapılabilir ve değişiklikler diğerlerine replike olur. Ancak çakışma riski olan bazı işler **tek bir DC** tarafından yapılmalıdır. Bu işlere **FSMO (Flexible Single Master Operations)** rolleri denir. Toplam 5 rol vardır.

## Forest Seviyesi Roller (Tüm ormanda 1 adet)
### 1. Schema Master (Şema Yöneticisi)
- **Görev:** Active Directory şemasında yapılan tüm güncellemeleri ve değişiklikleri yönetir.
- **Ne İşe Yarar:** Şema, AD'deki tüm nesne sınıflarını ve öznitelikleri tanımlar. Exchange kurulumu veya yeni bir Windows Server sürümüyle DC eklerken (`adprep /forestprep`) şema genişletilir; bu işlem Schema Master'a ulaşabilmeyi gerektirir.

### 2. Domain Naming Master (Etki Alanı Adlandırma Yöneticisi)
- **Görev:** Ormana yeni domain eklenmesini ve kaldırılmasını denetler.
- **Ne İşe Yarar:** Ormandaki domain adlarının benzersiz olmasını sağlar.

## Domain Seviyesi Roller (Her domainde 1 adet; ormanda domain sayısı kadar)
### 3. RID Master (Relative ID Master)
- **Görev:** Domaindeki DC'lere **RID havuzları** (500'lük bloklar) dağıtır.
- **Ne İşe Yarar:** Her güvenlik nesnesinin (kullanıcı, grup, bilgisayar) benzersiz bir **SID**'i vardır: `Domain SID + RID`. DC'ler yeni nesne oluştururken kendi havuzlarındaki RID'leri kullanır; havuz azalınca RID Master'dan yenisini ister. RID Master uzun süre erişilemezse yeni nesne oluşturulamaz hale gelinebilir.

### 4. PDC Emulator (Birincil Etki Alanı Denetleyicisi Öykünücüsü)
- **Görev:** Domainde en çok iş yapan roldür.
- **Ne İşe Yarar:**
  - **Saat senkronizasyonu:** Domain hiyerarşisinin zaman kaynağıdır (ormanın kök domainindeki PDC Emulator dış NTP'den saat almalı). Kerberos 5 dakikadan fazla saat farkında çalışmaz.
  - **Parola değişiklikleri:** Parola değişiklikleri öncelikli olarak PDC'ye iletilir; yanlış parola ile başarısız girişlerde diğer DC'ler son kontrolü PDC'ye sorar.
  - **Hesap kilitleme** (account lockout) işlemlerini işler.
  - **GPO düzenleme:** Group Policy Management Console varsayılan olarak GPO'ları PDC Emulator üzerinde düzenler.
  - Eski (NT 4.0 dönemi) uygulamalar için "PDC" gibi davranır — adı buradan gelir.

### 5. Infrastructure Master (Altyapı Yöneticisi)
- **Görev:** Domain'deki nesnelerin **başka domainlerdeki** nesnelere olan referanslarını (örneğin başka domaindeki bir kullanıcının bu domaindeki bir gruba üyeliği) güncel tutar.
- **Ne İşe Yarar:** Diğer domaindeki bir kullanıcının adı değiştirilince veya taşınınca, bu domaindeki grup üyelik referansını günceller.
- Tek domainli ormanda veya tüm DC'ler Global Catalog ise fiilen bir işi yoktur.

## ADC FSMO Özet Tablosu
| Rol | Kapsam | Adet |
|---|---|---|
| Schema Master | Forest | Ormanda 1 |
| Domain Naming Master | Forest | Ormanda 1 |
| PDC Emulator | Domain | Her domainde 1 |
| RID Master | Domain | Her domainde 1 |
| Infrastructure Master | Domain | Her domainde 1 |

- AD rollerinin kontrolü: `netdom query fsmo`
- PowerShell: `Get-ADForest | Select SchemaMaster, DomainNamingMaster` ve `Get-ADDomain | Select PDCEmulator, RIDMaster, InfrastructureMaster`

> [!NOTE]
> **"PDC / BDC" kavramı Windows 2000 ile birlikte ortadan kalkmıştır.** Günümüzde "birincil DC" ve "yedek DC" yoktur; tüm DC'ler eşittir. Bir DC'ye "PDC" denmesi, üzerinde **PDC Emulator rolü** bulunduğu içindir. İlk kurulan DC varsayılan olarak 5 rolün hepsini taşır. "ADC" (Additional Domain Controller) ise sadece **ek DC** anlamında kullanılan bir terimdir; teknik olarak o da tam bir DC'dir.

## ADC (Additional Domain Controller) Kurulum Adımları
Amaç: AD'yi yedekli hale getirmek. Bir DC çökerse kullanıcılar diğerinden oturum açmaya devam eder.
1. ADC olacak sunucuyu kurun, statik IP verin, **DNS'ini mevcut DC'nin IP'si** yapın.
2. Sunucuyu domaine dahil edin, **domain admin** ile giriş yapın.
3. **Server Manager → Add Roles and Features → AD DS** kurun.
4. Bayraktan **Promote this server to a domain controller** → **Add a domain controller to an existing domain**.
5. **DNS Server** ve **Global Catalog** seçili olsun. Replication kaynağı: "Any domain controller" veya mevcut DC.
6. Kurulum tamamlanıp yeniden başladıktan sonra her iki DC'nin DNS ayarlarını düzenleyin: tercih edilen DNS = diğer DC, alternatif = kendisi (veya tersi).
7. DHCP scope'unda istemcilere **iki DC'yi de** DNS olarak verin.

### Replikasyon
- Aynı site içinde (intra-site) bir DC'deki değişiklik varsayılan olarak **yaklaşık 15 saniye** sonra replikasyon ortaklarına bildirilir. Site'lar arası (inter-site) replikasyon zamanlamaya bağlıdır (varsayılan 180 dakika).
- Elle tetiklemek: **Active Directory Sites and Services** → Sites → Servers → DC → **NTDS Settings** → bağlantıya sağ tık → **Replicate Now**.
- Komutla: `repadmin /syncall /AdeP`
- Kontrol: `repadmin /replsummary`, `repadmin /showrepl`, `dcdiag /v`

## FSMO Rollerini Taşıma (Transfer)
Eski DC'yi kaldırmadan önce veya yük dağılımı için roller taşınır.

### GUI ile
| Rol | Konsol |
|---|---|
| RID, PDC, Infrastructure | **Active Directory Users and Computers** → domaine sağ tık → **Operations Masters** |
| Domain Naming Master | **Active Directory Domains and Trusts** → sağ tık → **Operations Master** |
| Schema Master | `Win+R` → `regsvr32 schmmgmt.dll` (bir kez, şema konsolunu kaydeder) → `mmc` → Add/Remove Snap-in → **Active Directory Schema** → sağ tık → **Operations Master** |

### PowerShell ile (önerilen)
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "DCSRV02" -OperationMasterRole SchemaMaster,DomainNamingMaster,PDCEmulator,RIDMaster,InfrastructureMaster
```
> Rolü taşıyan DC **çevrimdışı ve geri dönmeyecekse** rol "seize" (zorla alma) edilir: aynı komuta `-Force` eklenir. Seize edilen rolün eski sahibi **asla** ağa geri bağlanmamalıdır.

## DC'yi Kaldırma (Demote)
- Server Manager → Manage → **Remove Roles and Features** → AD DS → "Demote this domain controller".
- Önce FSMO rollerini taşıyın, DNS/DHCP'deki referansları güncelleyin.

## Kaynaklar
- Microsoft - FSMO roles: https://learn.microsoft.com/troubleshoot/windows-server/active-directory/fsmo-roles
- Microsoft - Transfer or seize FSMO roles: https://learn.microsoft.com/troubleshoot/windows-server/active-directory/transfer-or-seize-operation-master-roles-in-ad-ds

---
<sub>İlgili: [Kurulum ve AD DS](../01-Kurulum/Kurulum-ve-AD-DS.md) · [AD PowerShell](AD-PowerShell.md) · [GPO](GPO.md) · [Lab Senaryosu](../Lab-Senaryosu-Sirket-IT-Yapisi.md)</sub>
