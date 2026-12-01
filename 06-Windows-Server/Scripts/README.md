<sub>[🏠 Ana Sayfa](../../README.md) › [Windows Server](../README.md) › Scripts</sub>

# Scripts

| Script | Açıklama | Kaynak / Lisans |
|---|---|---|
| [ImportUpdateToWSUS.ps1](ImportUpdateToWSUS.ps1) | Microsoft Update Catalog'daki bir güncellemeyi UpdateID ile WSUS'a aktarır | Microsoft'un yayınladığı örnek script — [WSUS and the Catalog Site](https://learn.microsoft.com/windows-server/administration/windows-server-update-services/manage/wsus-and-the-catalog-site) |
| [WSUS-Cleanup.ps1](WSUS-Cleanup.ps1) | WSUS veritabanı bakımı: expired/superseded güncellemeleri decline, obsolete güncellemeleri silme, eski bilgisayarları temizleme, indeks yeniden oluşturma | [samersultan/wsus-cleanup](https://github.com/samersultan/wsus-cleanup) (son güncelleme 2019) |

## Kullanım
```powershell
# Yönetici PowerShell
Set-ExecutionPolicy RemoteSigned -Scope Process
Unblock-File .\ImportUpdateToWSUS.ps1      # internetten indirilen dosyanın engelini kaldırır
.\ImportUpdateToWSUS.ps1 -UpdateId <GUID>
```
> ⚠️ İnternetten indirilen scriptleri çalıştırmadan önce içeriğini okuyun ve önce test ortamında deneyin. Scriptler üçüncü taraflara aittir; güncel sürümleri için kaynak linklerine bakın.

Kullanım detayları: [WSUS](../03-Roller/WSUS.md#wsus-manuel-import)
