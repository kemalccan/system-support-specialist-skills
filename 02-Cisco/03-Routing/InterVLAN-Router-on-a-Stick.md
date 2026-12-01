<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › InterVLAN - Router on a Stick</sub>

# Configure Inter-VLAN Routing - Router on a Stick

Router on a Stick yapılandırması, bir router ile birden fazla VLAN arasında yönlendirme yapmak için kullanılan bir tekniktir. Router'ın **tek bir fiziksel arayüzü** üzerinde alt arayüzler (sub-interfaces) oluşturulur ve her alt arayüz bir VLAN'a atanır. Router, tek bir trunk bağlantı üzerinden VLAN'lar arasında yönlendirme yapar.
> Dezavantajı: Tüm VLAN'lar arası trafik tek bir linkten gidip geldiği için link darboğaz olabilir. Büyük ağlarda [Layer 3 Switch](InterVLAN-Layer3-Switch.md) tercih edilir.

## Topoloji
```
              [Router] Gi0/0  (.10 → 192.168.10.1, .20 → 172.16.20.1)
                  | trunk
              Fa0/1
              [Switch]
          Fa0/2 /   \ Fa0/3
     VLAN 10 PC1     PC2 VLAN 20
 192.168.10.10/24     172.16.20.10/24
```

## Switch Tarafı
```
Switch(config)#vlan 10
Switch(config-vlan)#name IT
Switch(config)#vlan 20
Switch(config-vlan)#name HR

Switch(config)#int fa0/2
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 10
Switch(config)#int fa0/3
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 20

Switch(config)#int fa0/1
Switch(config-if)#switchport mode trunk
```

## Router Tarafı
Fiziksel arayüzü açma (IP verilmez):
```
Router(config)#int gi0/0
Router(config-if)#no shutdown
```
1. SUB INTERFACE
```
Router(config)#int gi0/0.10
Router(config-subif)#encapsulation dot1Q 10        --- bu alt arayüz VLAN 10 tag'li frame'leri işler
Router(config-subif)#ip address 192.168.10.1 255.255.255.0
Router(config-subif)#exit
```
2. SUB INTERFACE
```
Router(config)#int gi0/0.20
Router(config-subif)#encapsulation dot1Q 20
Router(config-subif)#ip address 172.16.20.1 255.255.255.0
Router(config-subif)#exit
```
Native VLAN kullanılıyorsa (örn. 99):
```
Router(config)#int gi0/0.99
Router(config-subif)#encapsulation dot1Q 99 native
```
> Burada router bacağı üzerinden sub-interface'ler oluşturduk ve VLAN'lar arası geçişi açtık. Alt arayüz numarasının (.10) VLAN ID ile aynı olması zorunlu değildir ama okunabilirlik için önerilir; belirleyici olan `encapsulation dot1Q 10` satırıdır.

## Özet
1. Switch'te VLAN'ları oluşturun, access portları atayın.
2. Router'a bakan switch portunu trunk mode'a alın.
3. Router'da fiziksel arayüzü `no shutdown` yapın, her VLAN için alt arayüz + `encapsulation dot1Q` + IP verin.
4. PC'lere uygun IP adreslerini ve **gateway olarak ilgili alt arayüzün IP'sini** verin.

## Doğrulama
- `Router#show ip interface brief` --- alt arayüzler up/up olmalı
- `Router#show vlans` --- alt arayüz - VLAN eşleşmeleri
- `Router#show ip route` --- her VLAN ağı `C` olarak görünmeli
- `Switch#show interfaces trunk`
- PC1 → `ping 172.16.20.10`

---
<sub>İlgili: [Layer 3 Switch InterVLAN](InterVLAN-Layer3-Switch.md) · [VLAN](../02-Switching/VLAN.md) · [Router DHCP](Router-DHCP.md)</sub>
