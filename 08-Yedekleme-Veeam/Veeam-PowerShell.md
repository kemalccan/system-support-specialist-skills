<sub>[🏠 Ana Sayfa](../README.md) › [Yedekleme](README.md) › Veeam PowerShell</sub>

# Veeam PowerShell Komutları

> VBR 11 ve sonrasında komutlar **Veeam.Backup.PowerShell** modülü ile gelir (eski sürümlerde `Add-PSSnapin VeeamPSSnapin`). Veeam konsolunda **Main menu → Console → PowerShell** ile açılabilir veya:
> `Import-Module Veeam.Backup.PowerShell`

## Servisler
- `Get-Service Veeam*` --- Veeam servislerinin durumu
- `Get-Service Veeam* | Start-Service` --- durdurulan hizmetleri başlattık
- `Get-Service Veeam* | Stop-Service -Force` --- tüm hizmetleri durdurma (güncelleme/bakım öncesi)

## Job Yönetimi
- `Get-VBRJob` --- tüm job'lar *(VBR 12.1+ sürümlerinde agent ve bazı job türleri için `Get-VBRComputerBackupJob` kullanılır; `Get-VBRJob` uyarı verebilir)*
- `Get-VBRJob -Name "Agent Backup Job 1" | Stop-VBRJob` --- çalışan job'u durdurmak
- `Get-VBRJob -Name "DC-Backup" | Start-VBRJob` --- job'u başlatmak
- `Get-VBRJob -Name "DC-Backup" | Disable-VBRJob` / `Enable-VBRJob` --- zamanlamayı devre dışı / etkin
- `Get-VBRBackupSession | Sort-Object EndTime -Descending | Select-Object -First 10 Name, Result, EndTime` --- son 10 job sonucu
- `Get-VBRBackup` --- yedek zincirleri
- `Get-VBRRestorePoint -Backup (Get-VBRBackup -Name "DC-Backup")` --- geri dönüş noktaları
- `Get-VBRBackupRepository` --- repository'ler

## Kaynak
- Veeam PowerShell Reference: https://helpcenter.veeam.com/docs/backup/powershell/getting_started.html

---
<sub>İlgili: [Veeam Backup & Replication](Veeam-Backup-Replication.md) · [PowerShell (Temel)](../05-Windows/PowerShell.md)</sub>
