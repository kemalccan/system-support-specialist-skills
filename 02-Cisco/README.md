<sub>[🏠 Ana Sayfa](../README.md) › Cisco</sub>

# 🔌 Cisco - Switching, Routing ve Güvenlik

Cisco IOS / IOS-XE cihazlarında (Catalyst switch, ISR router) temel yapılandırmadan ileri switch güvenliğine kadar CCNA seviyesinde notlar. Tüm komutlar Packet Tracer, GNS3/EVE-NG veya gerçek cihazda denenebilir.

> 🗺️ Nereden başlayacağınızı bilmiyorsanız: **[CCNA Yol Haritası](CCNA-Yol-Haritasi.md)**
> Ön bilgi: [Network Temelleri](../01-Network-Temelleri/README.md) (OSI, IP, subnetting)

## 01 - Temel Yapılandırma
| Sayfa | Konu |
|---|---|
| [SW-BASIC-CONFIG](01-Temel-Yapilandirma/SW-BASIC-CONFIG.md) | Kullanıcı modları, hostname, parolalar, SVI, SSH, brute-force koruması, kaydetme |
| [Şifre Kurtarma](01-Temel-Yapilandirma/Sifre-Kurtarma.md) | Switch ve router password recovery |

## 02 - Switching
| Sayfa | Konu |
|---|---|
| [VLAN](02-Switching/VLAN.md) | VLAN türleri, access/trunk, DTP, VTP |
| [STP](02-Switching/STP.md) | Root bridge, RSTP, PortFast, BPDU Guard, Root Guard |
| [EtherChannel](02-Switching/ETHERCHANNEL.md) | On / PAgP / LACP |

## 03 - Routing
| Sayfa | Konu |
|---|---|
| [Static Routing](03-Routing/Static-Routing.md) | Static, default, floating route, AD, `show ip route` |
| [Static Routing + NAT Lab](03-Routing/Static-Routing-NAT-Lab.md) | VMware üzerinde 2 router lab |
| [NAT / PAT](03-Routing/NAT-PAT.md) | Static NAT, dynamic NAT, overload |
| [Router on a Stick](03-Routing/InterVLAN-Router-on-a-Stick.md) | Sub-interface ile InterVLAN |
| [Layer 3 Switch InterVLAN](03-Routing/InterVLAN-Layer3-Switch.md) | SVI ile InterVLAN |
| [Routed Port & L3 EtherChannel](03-Routing/Layer3-Routed-Port-EtherChannel.md) | `no switchport` |
| [Router DHCP](03-Routing/Router-DHCP.md) | DHCP pool, relay (`ip helper-address`) |
| [OSPF](03-Routing/OSPF.md) | Single-area OSPF |
| [EIGRP](03-Routing/EIGRP.md) | Klasik ve named mode EIGRP |
| [HSRP / VRRP](03-Routing/HSRP.md) | Gateway yedekliliği, interface tracking |
| [IPv6 Yapılandırması](03-Routing/IPv6-Yapilandirma.md) | IPv6 adresleme, SLAAC/DHCPv6, static route, OSPFv3, IPv6 ACL |

## 04 - Güvenlik
| Sayfa | Konu |
|---|---|
| [Switch Security](04-Guvenlik/SECURITY.md) | Port security, DHCP snooping, DAI, IP Source Guard, VLAN hopping |
| [ACL](04-Guvenlik/ACL.md) | Standard, extended, named ACL, wildcard |

## 05 - Troubleshooting
| Sayfa | Konu |
|---|---|
| [VLAN Troubleshooting](05-Troubleshooting/VLAN-Troubleshooting.md) | Adım adım VLAN/trunk hata giderme |
| [SSH Hataları](05-Troubleshooting/SSH-Hatalari.md) | "no matching key exchange method" ve SSH komutları |
| [Show Komutları](05-Troubleshooting/Show-Komutlari.md) | Cheat sheet |

## 06 - Yönetim ve Otomasyon
| Sayfa | Konu |
|---|---|
| [Cihaz Yönetimi](06-Yonetim-ve-Otomasyon/Cihaz-Yonetimi.md) | NTP, Syslog, SNMPv3, config yedekleme, IOS güncelleme, SPAN, AAA/RADIUS |
| [Wireless / WLC](06-Yonetim-ve-Otomasyon/Wireless-WLC.md) | Catalyst 9800 WLC, CAPWAP, AP join, WLAN profilleri |
| [Network Automation](06-Yonetim-ve-Otomasyon/Network-Automation.md) | REST API, JSON/YAML, Python Netmiko, Ansible |

## Resmi Kaynaklar
- Cisco Learning Network (CCNA): https://learningnetwork.cisco.com/s/ccna
- Cisco Packet Tracer (ücretsiz, Networking Academy hesabı ile): https://www.netacad.com/cisco-packet-tracer
- Cisco IOS Configuration Guides: https://www.cisco.com/c/en/us/support/ios-nx-os-software/index.html

---

---
<p align="center">
<a href="../01-Network-Temelleri/README.md"><img src="https://img.shields.io/badge/%C3%96nceki-Network_Temelleri-0969da?style=flat-square" alt="Önceki Network Temelleri"></a>
<a href="../README.md"><img src="https://img.shields.io/badge/Ana-Sayfa-24292f?style=flat-square" alt="Ana Sayfa"></a>
<a href="../03-Network-Security/README.md"><img src="https://img.shields.io/badge/Sonraki-Network_Security-8250df?style=flat-square" alt="Sonraki Network Security"></a>
</p>
