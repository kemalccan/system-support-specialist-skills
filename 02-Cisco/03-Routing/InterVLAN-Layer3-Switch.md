<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › InterVLAN - Layer 3 Switch (SVI)</sub>

# Layer 3 Switch (Multilayer) ile InterVLAN Routing (SVI)

Router on a Stick'ten farklı olarak burada yönlendirmeyi L3 switch'in kendisi yapar. Her VLAN için bir **SVI** (`interface vlan X`) oluşturulur ve bu SVI'ların IP'leri o VLAN'ın gateway'i olur. Yönlendirme donanımda (ASIC) yapıldığı için hızlıdır.

## Örnek 1 - Tek L3 Switch
```
vlan 10
 name IT-DEPT
vlan 20
 name HR-DEPT
vlan 30
 name FIN-DEPT
exit

ip routing                         --- L3 switch'in router gibi davranması (varsayılan kapalı!)

int range fa0/1-2
 switchport mode access
 switchport access vlan 30
exit
int range fa0/3-4
 switchport mode access
 switchport access vlan 20
exit

int gi0/1                          --- erişim switch'ine giden trunk
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

int vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
int vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
int vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit
```

## Örnek 2 - L3 Switch (Core) + VTP ile Erişim Switch'leri
```
Switch(config)#int range gi1/0/1-3
Switch(config-if-range)#switchport mode trunk
Switch(config-if-range)#exit
Switch(config)#vtp domain itu
Switch(config)#vtp mode server
Switch(config)#vtp password itupass

Switch(config)#vlan 100
Switch(config)#vlan 200
Switch(config)#int vlan 100
Switch(config-if)#ip address 192.168.100.1 255.255.255.0
Switch(config-if)#no shutdown
Switch(config-if)#int vlan 200
Switch(config-if)#ip address 172.16.200.1 255.255.255.0
Switch(config-if)#no shutdown
Switch(config-if)#exit

Switch(config)#ip routing
```

## Yaptıklarımızın Özeti
1. VLAN'ları oluşturduk, portlara VLAN'ları atadık.
2. `ip routing` etkinleştirdik.
3. L3 switch üzerinde SVI'ları oluşturduk, `no shutdown` ile açtık.
4. L3 switch trunk portunda (gerekiyorsa) `encapsulation dot1q` ayarladık.
5. PC'lere IP adreslerini ve gateway olarak SVI IP'lerini verdik.

> **NOT:** 3650/3850/9300 gibi switch'ler sadece 802.1Q desteklediği için `switchport trunk encapsulation dot1q` komutu yoktur, port direkt trunk yapılır. 3560/3750 gibi ISL de destekleyen modellerde önce `switchport trunk encapsulation dot1q` girilmeden `switchport mode trunk` kabul edilmez.
> SVI'ın up olması için VLAN'ın veritabanında olması ve VLAN'da en az bir aktif port olması gerekir.

## Doğrulama
- `show ip route` --- VLAN ağları `C` olarak görünmeli
- `show ip interface brief | include Vlan`
- `show interfaces trunk`

---
<sub>İlgili: [Router on a Stick](InterVLAN-Router-on-a-Stick.md) · [Layer 3 Routed Port](Layer3-Routed-Port-EtherChannel.md) · [Router DHCP](Router-DHCP.md)</sub>
