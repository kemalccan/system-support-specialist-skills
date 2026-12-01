<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › SSH Hataları</sub>

# SSH Hataları ve SSH Komutları

## Hata: "no matching key exchange method found"
Merhabalar, router'a SSH yapmak istedik, aşağıdaki hatayı aldık:
```
Unable to negotiate with 192.168.1.15 port 22: no matching key exchange method found. Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1
```
**Sebep:** Güncel OpenSSH istemcileri (Windows 10/11 `ssh.exe`, Linux, macOS) SHA-1 tabanlı eski anahtar değişim (KEX) algoritmalarını varsayılan olarak kapatmıştır. Eski IOS sürümleri sadece bunları sunar.

### Çözüm 1: SSH İstemcisine Uyumlu Algoritmaları Eklemek (geçici)
```
ssh -o KexAlgorithms=+diffie-hellman-group14-sha1 admin@192.168.1.15
```
```
ssh -o KexAlgorithms=+diffie-hellman-group-exchange-sha1 admin@192.168.1.15
```
Ardından host key hatası alırsanız (`no matching host key type found. Their offer: ssh-rsa`):
```
ssh -o KexAlgorithms=+diffie-hellman-group14-sha1 -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa admin@192.168.1.15
```
Kalıcı yapmak için `~/.ssh/config` (Windows: `C:\Users\<kullanici>\.ssh\config`):
```
Host 192.168.1.15
    KexAlgorithms +diffie-hellman-group14-sha1
    HostKeyAlgorithms +ssh-rsa
```

### Çözüm 2: Router Tarafını Güncellemek (kalıcı ve önerilen)
1. Mümkünse IOS/IOS-XE'yi güncel bir sürüme yükseltin (yeni sürümler SHA-2 tabanlı KEX destekler).
2. RSA anahtarını en az 2048 bit ile yeniden üretin:
```
RouterName(config)# crypto key generate rsa modulus 2048
RouterName(config)# ip ssh version 2
RouterName(config)# ip ssh dh min size 2048
```
3. Destekleyen sürümlerde güçlü algoritmaları seçin:
```
RouterName(config)# ip ssh server algorithm kex ecdh-sha2-nistp256 diffie-hellman-group14-sha256
RouterName(config)# ip ssh server algorithm encryption aes256-ctr aes192-ctr aes128-ctr
RouterName(config)# ip ssh server algorithm mac hmac-sha2-256 hmac-sha2-512
```
> `kex`, `encryption` ve `mac` seçenekleri IOS sürümüne göre değişir; `ip ssh server algorithm kex ?` ile cihazınızın desteklediklerini görün. Sadece `encryption` ve `mac` değiştirmek **KEX hatasını çözmez**.

## SSH KOMUTLARI (İstemci)
- `ssh kullanıcı_adı@sunucu_adresi`
- `ssh -i /path/to/private_key kullanıcı_adı@sunucu_adresi` --- özel anahtar ile bağlantı kurma
- `ssh -p 2222 admin@192.168.1.15` --- farklı port ile bağlan (varsayılan 22)
- `ssh -v admin@192.168.1.15` --- detaylı (verbose) çıktı; hangi algoritmaların denendiğini gösterir, troubleshooting için
- `exit` --- bağlantıyı sonlandırma
- `ssh-keygen -R 192.168.1.15` --- cihaz değiştiğinde "REMOTE HOST IDENTIFICATION HAS CHANGED" hatası için eski host key'i siler

## SHOW KOMUTLARI (Cihaz)
- `Router# show ip ssh` --- SSH sürümü, timeout, algoritmalar
- `Router# show ssh` --- aktif oturumlar
- `Router# show crypto key mypubkey rsa` --- RSA anahtarı

---
<sub>İlgili: [Temel Yapılandırma › SSH](../01-Temel-Yapilandirma/SW-BASIC-CONFIG.md#sshline-hattı-ayarları) · [Linux Temel Komutlar](../../09-Linux/Linux-Temel-Komutlar.md)</sub>
