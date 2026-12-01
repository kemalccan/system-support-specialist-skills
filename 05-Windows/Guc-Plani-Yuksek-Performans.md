<sub>[🏠 Ana Sayfa](../README.md) › [Windows](README.md) › Güç Planı</sub>

# Windows Güç Planları (Notebook Yüksek Performans)

Dizüstü bilgisayarlarda varsayılan "Dengeli" plan, işlemci hızını düşürebilir. Yönetici CMD/PowerShell:

- `powercfg /list` --- mevcut güç planlarını ve GUID'lerini listeler (aktif olan `*` ile işaretli)
- `powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c` --- **Yüksek Performans** planını etkinleştirir
- `powercfg -setactive 381b4222-f694-41f0-9685-ff5bb260df2e` --- **Dengeli** (Balanced)
- `powercfg -setactive a1841308-3541-4fab-bc81-f71556f20b4a` --- **Güç Tasarrufu** (Power saver)
- `powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61` --- **Nihai Performans** (Ultimate Performance) planını görünür yapar (Workstation/Pro sürümlerinde); ardından `powercfg /list` ile oluşan yeni GUID'i `-setactive` ile seçin.

> Yeni nesil (Modern Standby / S0) dizüstülerinde Yüksek Performans planı listede olmayabilir; bu durumda **Ayarlar → Sistem → Güç ve pil → Güç modu → En iyi performans** kullanılır.

Faydalı raporlar:
- `powercfg /batteryreport` --- pil sağlığı (tasarım kapasitesi vs. tam şarj kapasitesi) → `battery-report.html`
- `powercfg /energy` --- güç verimliliği sorunları raporu
- `powercfg /requests` --- bilgisayarın uykuya geçmesini engelleyen işlemler
- `powercfg /h off` --- hazırda bekletmeyi kapatır, `hiberfil.sys` dosyasını siler (disk alanı kazandırır)

## Kaynak
- Microsoft - Powercfg command-line options: https://learn.microsoft.com/windows-hardware/design/device-experiences/powercfg-command-line-options

---
<sub>İlgili: [Sorun Giderme › Bilgisayar Yavaş](Sorun-Giderme.md#4-bilgisayar-yavaş) · [Windows CLI](Windows-CLI.md)</sub>
