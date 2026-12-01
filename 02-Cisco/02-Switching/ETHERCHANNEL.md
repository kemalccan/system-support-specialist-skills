<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › EtherChannel</sub>

# EtherChannel (Link Aggregation)

Birden fazla fiziksel portu tek bir mantıksal port (**Port-Channel**) gibi birleştirir. Bant genişliği artar ve bir link koparsa trafik diğerlerinden devam eder. STP, Port-Channel'ı tek bir link olarak gördüğü için portları bloklamaz.
- En fazla 8 aktif port (LACP'de +8 hot-standby).
- Gruptaki tüm portlarda **hız, duplex, mode (access/trunk), native VLAN ve allowed VLAN** aynı olmalıdır.

Statik Mode "On", PAgP ve LACP protokollerinden farklıdır. İşte bu modların arasındaki farklar:

## 1. Statik Mode "On"
- Statik yapılandırma anlamına gelir; EtherChannel'ı müzakere etmeden zorla etkinleştirir.
- Protokol kullanılmaz, yani ne PAgP ne de LACP ile müzakere yapılır.
- **Avantajı:** Müzakere süreci yoktur, her cihazla çalışır.
- **Dezavantajı:** Bağlantı denetimi yoktur. İki uç arasında uyumsuzluk varsa (örneğin biri "On", diğeri protokol modunda) kanal oluşmaz veya loop/trafik kaybı yaşanabilir ve bu hata kolay tespit edilemez.

## 2. PAgP (Port Aggregation Protocol)
- Cisco'ya özgü bir EtherChannel müzakere protokolüdür.
- Bağlantıyı oluşturmadan önce iki cihaz arasında müzakere eder.
- Modlar:
  - **Auto:** Pasif olarak bekler, PAgP teklifini yanıtlar ama kendisi başlatmaz.
  - **Desirable:** Aktif olarak PAgP teklifini başlatır.
- **Avantajı:** Uyumluluk kontrol edilir; uyumsuzluk durumunda EtherChannel oluşturulmaz.
- **Dezavantajı:** Sadece Cisco cihazlarında çalışır, çok satıcılı (multi-vendor) ağlarda kullanılamaz.

## 3. LACP (Link Aggregation Control Protocol)
- IEEE standardıdır (ilk olarak 802.3ad, günümüzde **802.1AX**).
- Cisco dışındaki cihazlar (Fortigate, sunucu NIC teaming, ESXi vDS, diğer üreticiler) tarafından da desteklenir.
- Modlar:
  - **Passive:** Pasif olarak LACP teklifini bekler, kendisi başlatmaz.
  - **Active:** Aktif olarak LACP teklifini başlatır.
- **Avantajı:** Standart bir protokol olduğu için çok satıcılı ağlarda uyumluluk sağlar; bağlantı denetimi ve hot-standby link desteği sunar.
- **Öneri:** Yeni kurulumlarda **LACP active** tercih edin.

## Etherchannel Yapılandırılması
| Protokol | Aktif mod | Pasif mod |
|---|---|---|
| Yok (statik) | `on` | - |
| PAgP | `desirable` | `auto` |
| LACP | `active` | `passive` |

> Yapılandırma sonrası trunk ve VLAN ayarları **Port-Channel arayüzü** üzerinden yapılmalıdır; `interface port-channel` altında yapılan ayarlar üye portlara uygulanır.

### No Protocol - Statik Yapılandırma
```
Switch(config)#interface range gigabitEthernet 0/1-2
Switch(config-if-range)#channel-group 1 mode on
```
> İki switch'te de ilgili portları `mode on` yaptık.

### PAgP
```
Switch(config)#interface range gi0/1-2
Switch(config-if-range)#channel-group 2 mode desirable
```

### LACP
```
SW1(config)#interface range gi0/1-2
SW1(config-if-range)#channel-group 1 mode active

SW2(config)#interface range gi0/1-2
SW2(config-if-range)#channel-group 1 mode passive
```

### Port-Channel'ı Trunk Yapmak
```
Switch(config)#interface port-channel 1
Switch(config-if)#switchport mode trunk
Switch(config-if)#switchport trunk allowed vlan 10,20,51,99
Switch(config-if)#switchport trunk native vlan 99
```

### Load Balancing
- `Switch(config)#port-channel load-balance src-dst-ip` --- trafik dağıtım yöntemi (varsayılan genelde `src-mac` veya `src-dst-ip`, modele göre değişir)
> EtherChannel trafiği **akış (flow) bazlı** dağıtır; tek bir bağlantı (örn. tek bir dosya kopyalama) tek bir fiziksel linkin hızını aşamaz.

## Karşılaştırmalar
**PAgP:**
- Auto - Auto: Kanal oluşmaz (ikisi de bekler)
- Auto - Desirable: Kanal oluşur ✅
- Desirable - Desirable: Kanal oluşur ✅
- Auto/Desirable - On: Kanal oluşmaz ❌

**LACP:**
- Passive - Passive: Kanal oluşmaz (ikisi de bekler)
- Passive - Active: Kanal oluşur ✅
- Active - Active: Kanal oluşur ✅
- Passive/Active - On: Kanal oluşmaz ❌

**On - On:** Kanal oluşur ✅ (müzakere yok)

## SHOW Komutları
- `Switch#show etherchannel summary` --- en çok kullanılan; `(SU)` = Layer2 + in use, `(P)` = port bundled
- `Switch#show etherchannel port-channel` --- port-channel detayları ve üye portlar
- `Switch#show etherchannel load-balance` --- load-balance yöntemi
- `Switch#show interfaces etherchannel` --- EtherChannel'a bağlı portların durumları
- `Switch#show interfaces port-channel 1` --- yapılandırılmış EtherChannel özellikleri
- `Switch#show lacp neighbor` / `show pagp neighbor`
- `Switch#show spanning-tree` --- STP'nin Po1'i tek port olarak gördüğünü doğrulama

---
<sub>İlgili: [Layer 3 EtherChannel (routed port)](../03-Routing/Layer3-Routed-Port-EtherChannel.md) · [STP](STP.md) · [VLAN](VLAN.md)</sub>
