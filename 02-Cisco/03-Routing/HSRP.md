<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › HSRP</sub>

# HSRP (Hot Standby Router Protocol) - Gateway Yedekliliği

İki (veya daha fazla) router/L3 switch tek bir **sanal IP** ve **sanal MAC** paylaşır. İstemcilerin default gateway'i bu sanal IP'dir. **Active** router trafiği taşır; çökerse **Standby** router birkaç saniye içinde sanal IP'yi devralır, istemciler hiçbir şey fark etmez. Kavram: [Routing Temelleri › FHRP](../../01-Network-Temelleri/08-Routing-Temelleri.md#first-hop-redundancy-gateway-yedekliliği)

| Özellik | HSRPv1 | HSRPv2 |
|---|---|---|
| Grup numarası | 0-255 | 0-4095 |
| Multicast | 224.0.0.2 | 224.0.0.102 |
| Sanal MAC | `0000.0c07.acXX` (XX = grup, hex) | `0000.0c9f.fXXX` |
| IPv6 | ❌ | ✅ |
- **Hello / Hold timer:** varsayılan 3 / 10 saniye.
- **Priority:** varsayılan 100; yüksek olan Active olur (eşitse yüksek IP).
- **Preempt:** Yüksek öncelikli router geri geldiğinde Active rolünü geri alması için gerekir (**varsayılan kapalı**).

## Topoloji
```
          VLAN 10: 192.168.10.0/24 — Sanal Gateway: 192.168.10.1
   [L3-SW1] 192.168.10.2 (Active, priority 110)    [L3-SW2] 192.168.10.3 (Standby, priority 100)
```

## Yapılandırma
```
L3-SW1(config)# interface vlan 10
L3-SW1(config-if)# ip address 192.168.10.2 255.255.255.0
L3-SW1(config-if)# standby version 2
L3-SW1(config-if)# standby 10 ip 192.168.10.1          --- sanal IP (istemcilerin gateway'i)
L3-SW1(config-if)# standby 10 priority 110
L3-SW1(config-if)# standby 10 preempt
L3-SW1(config-if)# standby 10 authentication md5 key-string Hsrp!Key   --- opsiyonel

L3-SW2(config)# interface vlan 10
L3-SW2(config-if)# ip address 192.168.10.3 255.255.255.0
L3-SW2(config-if)# standby version 2
L3-SW2(config-if)# standby 10 ip 192.168.10.1
L3-SW2(config-if)# standby 10 preempt
L3-SW2(config-if)# standby 10 authentication md5 key-string Hsrp!Key
```
> DHCP scope'unda istemcilere gateway olarak **sanal IP (192.168.10.1)** verilir, fiziksel IP'ler değil.
> Her VLAN için ayrı HSRP grubu yapılır. Yük paylaşımı için bazı VLAN'larda SW1, bazılarında SW2 Active yapılabilir. Bu durumda **STP root bridge** da aynı switch olmalıdır (trafik verimli aksın).

### Interface Tracking
Active router'ın internete giden uplink'i düşerse, LAN tarafı hâlâ up olduğu için Active kalır ve trafik kara deliğe gider. Tracking ile priority düşürülür:
```
L3-SW1(config)# track 1 interface GigabitEthernet1/0/24 line-protocol
L3-SW1(config)# interface vlan 10
L3-SW1(config-if)# standby 10 track 1 decrement 20      --- uplink düşerse 110 → 90 (< 100), SW2 Active olur
```

## Doğrulama
- `show standby brief` --- grup, priority, Active/Standby, sanal IP
- `show standby vlan 10` --- detay
- Test: Active switch'in uplink'ini veya SVI'ını kapatıp istemciden sürekli ping (`ping -t 192.168.10.1`) ile kesinti süresini gözlemleyin.

## VRRP (Standart Alternatif)
Çoklu üretici ortamında (örn. Cisco + HP, Fortigate) **VRRP** (RFC 5798) kullanılır. Mantık aynıdır; terimler **Master/Backup**, preempt **varsayılan açık**.
```
SW1(config-if)# vrrp 10 ip 192.168.10.1
SW1(config-if)# vrrp 10 priority 110
```
> IOS-XE'nin yeni sürümlerinde VRRPv3 için `fhrp version vrrp v3` ve `vrrp 10 address-family ipv4` sözdizimi kullanılır.

---
<sub>İlgili: [STP](../02-Switching/STP.md) · [L3 Switch InterVLAN](InterVLAN-Layer3-Switch.md) · [Ağ Tasarımı](../../01-Network-Temelleri/17-Ag-Tasarimi.md)</sub>
