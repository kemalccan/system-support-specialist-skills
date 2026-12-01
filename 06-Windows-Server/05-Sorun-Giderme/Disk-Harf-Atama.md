<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Disk Harf Atama</sub>

# Diskpart ile Harf Atanmamış Bir Volume'e Sürücü Harfi Atama

Kurtarma ortamında (WinRE / kurulum DVD'si komut satırı) veya yeni eklenen bir diskte bölümün harfi yoksa:

```
diskpart
list disk                   --- diskleri listeler
select disk 0               --- ilgili diski seçer (numarayı list disk çıktısından alın)
list volume                 --- volume'leri listeler (Ltr sütunu boş olanlar harfsizdir)
select volume 2             --- harf atanacak volume (numarayı list volume çıktısından alın)
assign letter=E             --- E: harfini atar
exit
```
> Kurtarma ortamında Windows'un kurulu olduğu bölüm genelde `C:` değil `D:` veya başka bir harf görünür. Hangi harfin Windows olduğunu `dir D:\Windows` gibi komutlarla kontrol edin.
> Harfi kaldırmak için: `remove letter=E`
> Grafik arayüz: `diskmgmt.msc` → volume'e sağ tık → **Change Drive Letter and Paths**.

PowerShell:
```powershell
Get-Partition
Set-Partition -DiskNumber 1 -PartitionNumber 2 -NewDriveLetter E
```

---
<sub>İlgili: [KB5034439 / WinRE](KB5034439-WinRE.md) · [Şifre Sıfırlama](Sifre-Sifirlama.md)</sub>
