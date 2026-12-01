<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Static Routing + NAT Lab</sub>

# Lab: 2 Router Arası Static Routing + Loopback + NAT (VMware/ESXi Üzerinde)

## LOOPBACK
Loopback, hiçbir zaman down olmayan sanal bir arayüzdür. Router yönetimi, OSPF/BGP Router-ID ve test için kullanılır.
```
Router> enable
Router# configure terminal
Router(config)# interface loopback 0
Router(config-if)# ip address 10.255.255.1 255.255.255.255
Router(config-if)# exit
Router# copy running-config startup-config
```
> Loopback genelde /32 maske ile verilir. Fiziksel arayüzlerdeki bir ağla **çakışmamalıdır**.

## SHOW / DEBUG Komutları
- `show ip route`
- `show ip arp`
- `show access-lists`
- `show ip nat translations` --- aktif NAT çevirileri
- `show ip nat statistics`
- `show processes cpu`
- `show memory statistics`
- `show ip name-servers`
- `show interfaces`
- `Router# debug ip packet` --- ⚠️ Üretimde CPU'yu kilitleyebilir, sadece lab
- `Router# debug ip routing`
- `Router# undebug all` --- tüm debug'ları kapat

## ROUTER 2 PC ARASI VMWARE İLE İLETİŞİM
```
        [esxi0 host 192.168.41.11]                    [esxi1 host 192.168.42.11]
                   |                                             |
          gi1 192.168.41.1                               gi1 192.168.42.1
             [Router1]                                      [Router2]
          gi2 192.168.1.21 ------- WAN 192.168.1.0/24 ------- gi2 192.168.1.22
                                        |
                              Modem / GW 192.168.1.1 → Internet
```
IP Yapılandırmalarım şu şekilde:

**Router1:**
- gi1 = 192.168.41.1 (esxi0 network) Sanal ağ → `ip nat inside`
- gi2 = 192.168.1.21 (WAN Network, 192.168.1.1 gateway internet çıkışı, bridge) → `ip nat outside`
- esxi0 host = 192.168.41.11

```
Router1(config)# interface gi1
Router1(config-if)# ip address 192.168.41.1 255.255.255.0
Router1(config-if)# ip nat inside
Router1(config-if)# no shutdown
Router1(config)# interface gi2
Router1(config-if)# ip address 192.168.1.21 255.255.255.0
Router1(config-if)# ip nat outside
Router1(config-if)# no shutdown

Router1(config)# ip route 192.168.42.0 255.255.255.0 192.168.1.22
Router1(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.1

Router1(config)# access-list 1 permit 192.168.41.0 0.0.0.255
Router1(config)# ip nat inside source list 1 interface gi2 overload
```

**Router2:**
- gi1 = 192.168.42.1 (esxi1 network) Sanal ağ → `ip nat inside`
- gi2 = 192.168.1.22 (WAN Network) → `ip nat outside`
- esxi1 host = 192.168.42.11

```
Router2(config)# interface gi1
Router2(config-if)# ip address 192.168.42.1 255.255.255.0
Router2(config-if)# ip nat inside
Router2(config-if)# no shutdown
Router2(config)# interface gi2
Router2(config-if)# ip address 192.168.1.22 255.255.255.0
Router2(config-if)# ip nat outside
Router2(config-if)# no shutdown

Router2(config)# ip route 192.168.41.0 255.255.255.0 192.168.1.21
Router2(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.1

Router2(config)# access-list 1 permit 192.168.42.0 0.0.0.255
Router2(config)# ip nat inside source list 1 interface gi2 overload
```

> [!IMPORTANT]
> **NAT ile routing'in çakışması:** NAT ACL'ine karşı router'ın ağını da eklersek (orijinal notlarımda R1'de `access-list 1 permit 192.168.42.0` vardı), 41 → 42 trafiği de NAT'lanır ve karşı taraf kaynak IP olarak 192.168.1.21'i görür. İki iç ağ arasında NAT'sız haberleşme isteniyorsa:
> - NAT ACL'ine sadece **kendi iç ağınızı** yazın (yukarıdaki gibi). Trafik gi2'den diğer router'a çıkarken yine NAT'lanır; bunu da engellemek için extended ACL ile hedefi hariç tutun:
> ```
> Router1(config)# ip access-list extended NAT-ACL
> Router1(config-ext-nacl)# deny ip 192.168.41.0 0.0.0.255 192.168.42.0 0.0.0.255
> Router1(config-ext-nacl)# permit ip 192.168.41.0 0.0.0.255 any
> Router1(config)# ip nat inside source list NAT-ACL interface gi2 overload
> ```
> - Ayrıca modem/gateway (192.168.1.1) bu iç ağlara dönüş yolu bilmediği için NAT'sız internet çıkışı çalışmaz; internete çıkışta NAT şarttır.
> - VMware'de router'ın WAN arayüzü **Bridged** olmalı; ESXi'de vSwitch'te Promiscuous/Forged Transmits gerekebilir.

---
<sub>İlgili: [Static Routing](Static-Routing.md) · [NAT / PAT](NAT-PAT.md) · [ACL](../04-Guvenlik/ACL.md) · [VMware ESXi](../../07-Sanallastirma/VMware-ESXi.md)</sub>
