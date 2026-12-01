<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Layer 3 Routed Port / L3 EtherChannel</sub>

# Layer 3 Switch: Routed Port ve Layer 3 EtherChannel

- `ip routing` --- Layer 3 switch'in router gibi davranması (yönlendirmeyi açar)
- `no switchport` --- Layer 3 switch'te portu Layer 2 switch portundan **routed port**'a (router portu gibi) çevirir; porta direkt IP verilebilir.

## Routed Port
```
ip routing
interface gigabitEthernet 1/0/24
 no switchport
 ip address 10.0.0.1 255.255.255.252
 no shutdown
```

## Layer 3 EtherChannel
Üye portlar önce `no switchport` yapılır, sonra kanal oluşturulur; IP **Port-Channel arayüzüne** verilir.
```
ip routing
interface range gigabitEthernet 1/0/1-3
 no switchport
 channel-group 2 mode active
 exit

interface port-channel 2
 no switchport
 ip address 192.168.2.2 255.255.255.0
 no shutdown
 exit
```
> Orijinal notlarımda `channel-group 2 mode au` (auto = PAgP) vardı. Karşı uç `desirable` değilse kanal kurulmaz; standart olduğu için LACP `active` tercih edildi.
> Karşı uçta da (L3 switch veya router) aynı şekilde routed port-channel yapılandırılmalıdır.

## Doğrulama
- `show etherchannel summary` --- `(RU)` = Layer3 + in use
- `show ip interface brief`
- `show ip route`

---
<sub>İlgili: [EtherChannel](../02-Switching/ETHERCHANNEL.md) · [Layer 3 Switch InterVLAN](InterVLAN-Layer3-Switch.md) · [OSPF](OSPF.md)</sub>
