<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Ağ Yönetimi ve İzleme</sub>

# 📊 Ağ Yönetimi, İzleme ve Dokümantasyon

> **Bu sayfada:** SNMP · Syslog ve seviyeleri · NetFlow/sFlow · NTP · İzleme sistemleri (NMS) · Config yedekleme · IPAM · Ağ dokümantasyonu · Değişiklik yönetimi

## SNMP (Simple Network Management Protocol)
Ağ cihazlarından (switch, router, firewall, UPS, yazıcı, sunucu) durum bilgisi toplamak için kullanılır.
- **Manager (NMS):** Bilgiyi toplayan sistem (PRTG, Zabbix, LibreNMS). **Agent:** Cihaz üzerindeki SNMP servisi.
- **MIB / OID:** Okunabilecek değerlerin ağaç yapısı (örn. arayüz trafiği, CPU, sıcaklık). `1.3.6.1.2.1.1.3.0` = sysUpTime.
- **Get/Walk:** Manager değeri sorgular (UDP 161). **Trap/Inform:** Cihaz olayı kendisi bildirir (UDP 162; örn. "port down").

| Sürüm | Güvenlik | Durum |
|---|---|---|
| SNMPv1 / v2c | **Community string** (düz metin parola, varsayılan `public`/`private`) | Güvensiz; mecbursa sadece read-only ve ACL ile kısıtlı |
| **SNMPv3** | Kullanıcı bazlı kimlik doğrulama (SHA) + şifreleme (AES) - **authPriv** | **Önerilen** |
Cisco ve Fortigate yapılandırması: [Cisco Cihaz Yönetimi](../02-Cisco/06-Yonetim-ve-Otomasyon/Cihaz-Yonetimi.md#snmp)

## Syslog
Cihazların log mesajlarını merkezi bir sunucuya göndermesi (UDP 514; güvenli: TCP/TLS 6514).

| Seviye | Ad | Anlamı | Cisco örneği |
|---|---|---|---|
| **0** | Emergency | Sistem kullanılamaz | |
| **1** | Alert | Hemen müdahale | |
| **2** | Critical | Kritik durum | |
| **3** | Error | Hata | `%LINK-3-UPDOWN` (arayüz fiziksel up/down) |
| **4** | Warning | Uyarı | |
| **5** | Notice | Normal ama önemli | `%LINEPROTO-5-UPDOWN`, `%SYS-5-CONFIG_I` (config değişti) |
| **6** | Informational | Bilgi | `%SEC-6-IPACCESSLOGP` (ACL log) |
| **7** | Debug | Hata ayıklama | `debug` çıktıları |
> Akılda tutma: "**E**very **A**wesome **C**isco **E**ngineer **W**ill **N**eed **I**ce cream **D**aily". Bir seviye seçildiğinde o seviye ve **daha düşük numaralı (daha kritik)** tüm mesajlar gönderilir (örn. `logging trap 6` → 0-6).
- Log sunucuları: Graylog, Wazuh, Kiwi Syslog, Splunk, Microsoft Sentinel, FortiAnalyzer.
- Loglarda doğru saat için **NTP şarttır**.

## NetFlow / sFlow / IPFIX
SNMP "ne kadar trafik var" der; **NetFlow** "**kim, kiminle, hangi portta, ne kadar** konuşuyor" der. Router/switch/firewall akış (flow) kayıtlarını bir **collector**'a gönderir.
- Kullanım: Hattı kim dolduruyor, beklenmeyen trafik (veri sızıntısı, malware), kapasite planlama.
- Türleri: NetFlow v5/v9 (Cisco), **IPFIX** (standart), **sFlow** (örnekleme tabanlı, HP/Aruba vb.).
- Collector örnekleri: PRTG, ntopng, SolarWinds NTA, ManageEngine NetFlow Analyzer.

## NTP (Network Time Protocol)
Tüm cihazların saatinin aynı olması; log korelasyonu, sertifikalar ve **Kerberos** (AD, en fazla 5 dk fark) için kritiktir.
- **Stratum:** Zaman kaynağına uzaklık (0 = atomik saat/GPS, 1 = ona bağlı sunucu...). 16 = senkronize değil.
- Hiyerarşi önerisi: Dış NTP (`tr.pool.ntp.org`, `time.windows.com`) → firewall/core switch veya PDC Emulator → diğer cihazlar.
- Türkiye için: `0.tr.pool.ntp.org`, `1.tr.pool.ntp.org`
→ [DNS/DHCP/NTP](10-DNS-DHCP-ARP-NTP.md#ntp-network-time-protocol) · [Cisco NTP](../02-Cisco/06-Yonetim-ve-Otomasyon/Cihaz-Yonetimi.md#ntp)

## İzleme Sistemleri (NMS)
| Araç | Lisans | Not |
|---|---|---|
| **PRTG** | Ticari (100 sensöre kadar ücretsiz) | Kolay kurulum, Windows, KOBİ'lerde çok yaygın |
| **Zabbix** | Açık kaynak | Güçlü, Linux, şablonlar |
| **LibreNMS** | Açık kaynak | Otomatik keşif, SNMP odaklı |
| **Uptime Kuma** | Açık kaynak | Basit ping/HTTP/port izleme, hafif |
| **Grafana + Prometheus** | Açık kaynak | Metrik ve gösterge panelleri |
| **SolarWinds, ManageEngine OpManager** | Ticari | Kurumsal |
Ne izlenmeli?
- **Erişilebilirlik:** Ping, port (uptime)
- **Arayüzler:** Trafik (bps), hata/discard sayaçları, up/down
- **Kaynaklar:** CPU, RAM, disk, sıcaklık, fan, PSU
- **Servisler:** DNS, DHCP, web, AD replikasyonu, yedekleme job sonuçları
- **Alarmlar:** E-posta/Teams/SMS, eşik değerleri (örn. disk %90, CPU 5 dk boyunca %85)

## Config Yedekleme
- Cihaz yapılandırmaları **düzenli ve otomatik** yedeklenmeli, değişiklik geçmişi tutulmalı.
- Araçlar: **Oxidized** / **RANCID** (açık kaynak, git ile sürüm takibi), Unimus, SolarWinds NCM, FortiManager.
- Elle: Cisco `copy running-config tftp:` · Fortigate GUI → Configuration → Backup → [Cihaz Yönetimi](../02-Cisco/06-Yonetim-ve-Otomasyon/Cihaz-Yonetimi.md#config-yedekleme-ve-geri-yükleme)
> ⚠️ Config yedekleri parola hash'leri, VPN anahtarları ve SNMP community'leri içerir; **public bir git reposuna asla koymayın**.

## IPAM ve Dokümantasyon
İyi dokümantasyon, arıza süresini ve yeni personelin uyum süresini dramatik kısaltır.
| Doküman | İçerik | Araç |
|---|---|---|
| **Topoloji diyagramı** | Fiziksel (kabinet, port) ve mantıksal (VLAN, IP, routing) çizim | draw.io (diagrams.net), Visio, Lucidchart |
| **IP planı (IPAM)** | Hangi subnet hangi VLAN/lokasyon, statik IP'ler, DHCP aralıkları | phpIPAM, NetBox, Windows Server IPAM, Excel (küçük ortam) |
| **Envanter** | Cihaz modeli, seri no, firmware, garanti/destek bitişi, lokasyon | NetBox, Snipe-IT, GLPI |
| **Port/priz eşleşmesi** | Patch panel ↔ switch port ↔ oda/priz | |
| **Erişim bilgileri** | Yönetim IP'leri, kimin erişimi var | **Parola yöneticisi** (Bitwarden/Vaultwarden, KeePass, Passbolt) — asla düz metin dosya |
| **Runbook / prosedürler** | "Fortigate yedek hatta nasıl geçilir", "yeni kullanıcı açma" | Wiki (BookStack, Confluence), bu repo gibi Markdown |
| **ISS ve tedarikçi bilgileri** | Devre no, destek hattı, SLA | |

## Değişiklik Yönetimi (Change Management)
- Değişiklikten önce: **plan, risk, geri dönüş (rollback) planı, yedek, bakım penceresi, onay**.
- Değişiklikten sonra: test, dokümantasyon güncelleme.
- Cisco'da güvenli değişiklik hilesi: `reload in 10` → değişikliği yap → erişim kaybolmadıysa `reload cancel`. Erişim kaybolursa cihaz 10 dakika sonra kaydedilmemiş (eski) config ile açılır.
→ [IT Destek Süreçleri](../Ekler/IT-Destek-Surecleri.md#change-değişiklik-yönetimi)

---
<sub>İlgili: [Sorun Giderme](16-Sorun-Giderme.md) · [Cisco Cihaz Yönetimi](../02-Cisco/06-Yonetim-ve-Otomasyon/Cihaz-Yonetimi.md) · [Ağ İzleme (Wireshark)](../03-Network-Security/Ag-Izleme.md)</sub>
