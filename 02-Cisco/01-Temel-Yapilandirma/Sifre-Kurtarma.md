<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Şifre Kurtarma</sub>

# Cisco Switch / Router Şifre Kurtarma (Password Recovery)

> [!NOTE]
> Bu işlem cihaza **fiziksel erişim** (console kablosu) gerektirir ve sadece yönetimi size ait cihazlarda yapılmalıdır. Konfigürasyon silinmez, sadece açılışta yüklenmesi atlanır.
> Cihazda `no service password-recovery` yapılandırılmışsa bu yöntem çalışmaz (config silinerek fabrika ayarına dönülür). Kurtarma prosedürü modele göre değişir. Cihazınızın modeli için Cisco'nun resmi "Password Recovery Procedure" dokümanına bakın.

## SWİTCH ŞİFRE KURTARMA (Catalyst 2960 / 3560 / 3750 gibi)
1. Console kablosu ile bağlanın (9600 baud, 8N1).
2. Switch'in elektriğini kesin. **MODE** tuşuna basılı tutarak elektriği verin, SYST LED'i sabit yanana / `switch:` prompt'u gelene kadar bekleyin.
3. `switch: flash_init` --- flash dosya sistemini başlatır
4. `switch: dir flash:` --- flash içeriğini listeler, `config.text` dosyasını görürüz
5. `switch: rename flash:config.text flash:config.text.old` --- config dosyasının ismini değiştiriyoruz, böylece açılışta yüklenmez
6. `switch: boot` --- (bazı modellerde `reset`) switch boş config ile açılır. Setup sorusuna `no` deyin.
7. `Switch>enable` --- şifre sormadan enable moda girdik
8. `Switch#rename flash:config.text.old flash:config.text` --- dosya adını geri alıyoruz
9. `Switch#copy flash:config.text running-config` --- eski config'i çalışan config'e yüklüyoruz
   - `Destination filename [running-config]?` --- Enter
10. `DC-SW#conf t` --- configure terminale girip yeni şifre belirliyoruz
11. `DC-SW(config)#enable secret YeniParola123!`
12. `DC-SW(config)#username admin privilege 15 secret YeniParola123!`
13. Arayüzleri kontrol edin: config kopyalanınca portlar `shutdown` gelebilir → `show ip int brief`, gerekirse `no shutdown`.
14. `DC-SW#copy running-config startup-config` --- **kaydetmeyi unutmayın**

## ROUTER ŞİFRE KURTARMA (ISR 1900/2900/4000 gibi) - Özet
1. Router açılırken console'dan **Break** sinyali gönderin (PuTTY: `Ctrl+Break`) → `rommon 1 >`
2. `rommon 1 > confreg 0x2142` --- açılışta startup-config'i yok say
3. `rommon 2 > reset`
4. Setup sorusuna `no` → `Router>enable`
5. `Router#copy startup-config running-config`
6. Yeni parola: `Router(config)#enable secret YeniParola123!`
7. `Router(config)#config-register 0x2102` --- **normal açılışa geri al** (çok önemli)
8. `Router#copy running-config startup-config` → `reload`

## Kaynak
- Cisco - Recover Password for Catalyst Fixed Configuration Switches (eski Catalyst modelleri): https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html
- Cisco - Troubleshoot Password Recovery in Cisco IOS and IOS XE Routers (ISR G2, ISR4000, ASR1000, ISR1000): https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/217045-troubleshoot-password-recovery-in-cisco.html

---
<sub>İlgili: [Temel Yapılandırma](SW-BASIC-CONFIG.md) · [Network Hardening](../../03-Network-Security/Network-Hardening.md)</sub>
