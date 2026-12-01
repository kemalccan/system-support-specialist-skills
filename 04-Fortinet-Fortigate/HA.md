<sub>[🏠 Ana Sayfa](../README.md) › [Fortigate](README.md) › HA (High Availability)</sub>

# Fortigate HA (Yüksek Erişilebilirlik) - Active-Passive Cluster

İki Fortigate tek bir cihaz gibi çalışır (**FGCP** - FortiGate Clustering Protocol). Birincil (primary) cihaz arızalanırsa ikincil (secondary) birkaç saniye içinde devralır; IP ve MAC adresleri sanal olduğu için ağdaki cihazlar fark etmez.

## Modlar
| Mod | Açıklama |
|---|---|
| **Active-Passive (A-P)** | Bir cihaz trafiği işler, diğeri bekler. **En yaygın ve önerilen** |
| Active-Active (A-A) | İkisi de trafik işler (özellikle UTM taraması paylaşılır); daha karmaşık |
| FGSP | Bağımsız cihazlar arası oturum senkronizasyonu (farklı mimariler için) |

## Gereksinimler
- **Aynı model**, aynı donanım sürümü, **aynı firmware** sürümü.
- Aynı disk yapılandırması (disk varsa), aynı lisans seviyesi (FortiGuard lisansları **cihaz başınadır**; ikisinin de lisanslı olması gerekir).
- Arayüzler aynı şekilde kablolanmalı (wan1 ↔ aynı modem/switch, internal ↔ aynı switch).
- En az bir (tercihen **iki**) **heartbeat** bağlantısı (doğrudan kablo veya ayrı VLAN).
- Modemler/switch'ler iki cihazın da aynı porta bağlanabileceği şekilde (araya switch) yapılandırılmalı.

## Yapılandırma (Her iki cihazda)
**System → HA**
| Alan | Primary | Secondary |
|---|---|---|
| Mode | Active-Passive | Active-Passive |
| Device priority | **200** | 100 |
| Group name | `KEMALCK-HA` | aynı |
| Group ID | 10 | aynı (aynı ağda birden fazla cluster varsa farklı ID) |
| Password | (güçlü) | aynı |
| Session pickup | ✅ | ✅ (failover'da mevcut bağlantılar kopmasın) |
| Monitor interfaces | wan1, internal | aynı |
| Heartbeat interfaces | ha1 (priority 50), ha2 (priority 50) | aynı |
| Management interface reservation | mgmt (opsiyonel) | Her cihaza ayrı yönetim IP'si |

Adımlar:
1. Primary'yi tam yapılandırın ve **yedek alın**.
2. Secondary'yi fabrika ayarlarında, aynı firmware'de hazırlayın; sadece HA ayarlarını yapın (hostname farklı olabilir).
3. Heartbeat kablolarını bağlayın, sonra diğer kabloları.
4. Cluster oluşur; config primary'den secondary'ye **otomatik senkronize** olur. Bundan sonra yapılandırma sadece primary üzerinden yapılır.

CLI:
```
config system ha
    set group-name "KEMALCK-HA"
    set mode a-p
    set password <parola>
    set hbdev "ha1" 50 "ha2" 50
    set session-pickup enable
    set override disable
    set priority 200
    set monitor "wan1" "internal"
end
```
> **Override:** Varsayılan kapalıdır; primary seçiminde önce **izlenen arayüz sayısı**, sonra **HA uptime**, sonra **priority**, sonra seri numarası bakılır. Override açılırsa priority uptime'dan önce gelir (yüksek priority'li cihaz geri gelince primary'liği geri alır, ek bir failover yaşanır).

## Doğrulama ve Yönetim
- **System → HA** ekranında iki cihaz ve senkronizasyon durumu (yeşil = synchronized).
- `get system ha status` --- cluster durumu, primary/secondary, senkron
- `diagnose sys ha checksum cluster` --- config checksum'ları aynı mı
- `execute ha manage <id> <admin>` --- primary üzerinden secondary'nin CLI'ına geçiş
- `execute ha failover set 1` --- (7.x) test amaçlı elle failover; `execute ha failover unset 1` ile geri alın
- Test: Primary'nin izlenen bir arayüz kablosunu çıkarın; sürekli ping ile kesinti süresini gözlemleyin.

## Firmware Güncelleme
Cluster'da primary'ye firmware yüklendiğinde FortiOS önce secondary'yi günceller, sonra rolleri değiştirip eski primary'yi günceller (**uninterruptible upgrade**, varsayılan açık). Yine de bakım penceresinde yapın. → [Yönetim ve Firmware](Yonetim-Firmware-Log.md)

---
<sub>İlgili: [SD-WAN](SD-WAN.md) · [Ağ Tasarımı › Yedeklilik](../01-Network-Temelleri/17-Ag-Tasarimi.md#yedeklilik-redundancy) · [HSRP](../02-Cisco/03-Routing/HSRP.md)</sub>
