<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › VLAN Troubleshooting</sub>

# VLAN'larda Hata Giderme

Aynı VLAN'daki iki PC birbirine ping atamıyorsa veya InterVLAN çalışmıyorsa aşağıdaki sırayla kontrol edin (Layer 1'den yukarı doğru):

1. **Fiziksel bağlantı ve port durumu**
   - `show ip interface brief` / `show interfaces status` --- port `connected` / `up up` mı? `err-disabled` mı?
   - `show interfaces fa0/1` --- CRC/input error var mı? (kablo, duplex uyuşmazlığı)
   > Doğru port, doğru client'a takılmış mı? `show mac address-table interface fa0/1` ile porttaki MAC'i görün.

2. **IP yapılandırmaları**
   > Client tarafı da kontrol edilmeli: IP, subnet mask, gateway doğru mu? (`ipconfig /all`)

3. **VLAN'lar oluşturulmuş mu?**
   - `show vlan brief` --- VLAN listede yoksa port "inactive" olur.

4. **Portlar doğru şekilde VLAN'lara atanmış mı?**
   - `show vlan brief`
   - `show interfaces fa0/1 switchport` --- Administrative/Operational Mode ve Access VLAN

5. **Trunk yapılandırması doğru mu?**
   - `show interfaces trunk` --- trunk port listede mi? VLAN "allowed and active" ve "forwarding" altında mı?
   - `show interfaces gi0/1 switchport`
   - Native VLAN iki uçta aynı mı? (CDP `%CDP-4-NATIVE_VLAN_MISMATCH` mesajı)
   - Trunk iki uçta da trunk mı? (DTP tablosu: [VLAN.md](../02-Switching/VLAN.md#dtp-dynamic-trunking-protocol))
   - `show cdp neighbors` --- karşı cihaz ve port doğru mu?

6. **VTP sorunları**
   - `show vtp status` --- domain adı, mod, revision. Client'ta VLAN görünmüyorsa domain/parola uyuşmuyor olabilir.

7. **STP portu bloklamış olabilir mi?**
   - `show spanning-tree vlan 10`

8. **InterVLAN için Layer 3**
   - Router on a Stick: alt arayüzde `encapsulation dot1Q` VLAN ID doğru mu? Fiziksel arayüz `no shutdown` mı?
   - L3 Switch: `ip routing` açık mı? SVI `up/up` mı? (`show ip interface brief | include Vlan`)
   - `show ip route` --- VLAN ağları connected olarak görünüyor mu?
   - PC'lerin gateway'i doğru SVI/alt arayüz IP'si mi?

9. **Güvenlik özellikleri engelliyor olabilir mi?**
   - Port-security ihlali: `show port-security interface fa0/1`
   - DAI/DHCP snooping: `show ip dhcp snooping binding`, `show ip arp inspection statistics`
   - ACL: `show access-lists`

---
<sub>İlgili: [VLAN](../02-Switching/VLAN.md) · [Show Komutları](Show-Komutlari.md) · [Network Troubleshooting](../../01-Network-Temelleri/README.md#sorun-giderme-metodolojisi)</sub>
