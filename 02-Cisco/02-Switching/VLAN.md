<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › VLAN / DTP / VTP</sub>

# VLAN, Trunk, DTP ve VTP

## VLAN Nedir?
VLAN (Virtual LAN), tek bir fiziksel switch'i mantıksal olarak birden fazla **broadcast domain**'e böler. Farklı VLAN'daki cihazlar birbirleriyle ancak bir **Layer 3 cihaz** (router veya L3 switch) üzerinden haberleşebilir. Bkz. [InterVLAN Routing](../03-Routing/InterVLAN-Router-on-a-Stick.md).

## VLAN Türleri
1. **Data VLAN (10,20,30,...)** - Verilerin (bilgisayar, yazıcı vb.) taşındığı VLAN türüdür. Çalışanların günlük veri trafiğini taşır.
2. **Default VLAN - VLAN 1** - Cisco switch'lerde varsayılan VLAN'dır. Başlangıç yapılandırmasında tüm portlar VLAN 1'dedir. VLAN 1 silinemez ve adı değiştirilemez.
3. **Native VLAN (99)** - Trunk portu üzerinden **etiketlenmemiş (untagged)** trafiği taşıyan VLAN'dır. Varsayılan olarak VLAN 1'dir; trunk üzerinde `switchport trunk native vlan 99` ile değiştirilir. Trunk'ın **iki ucunda da aynı** olmalıdır, yoksa CDP "native VLAN mismatch" uyarısı verir.
4. **Management VLAN (51)** - Switch'in uzaktan yönetimi için kullanılan VLAN'dır. Switch'in IP adresi (SVI) bu VLAN'da olur, SSH ile bu IP'ye bağlanılır.
5. **Voice VLAN (110)** - IP telefonlar için ayrılmış VLAN'dır. Ses trafiğini (VoIP) veri trafiğinden ayırır; QoS ile ses paketleri önceliklendirilebilir. Bir access port aynı anda 1 data VLAN + 1 voice VLAN taşıyabilir.
6. **Unused / BlackHole VLAN (999)** - Kullanılmayan portları bu VLAN'a atıyoruz ve trunk hattı üzerinden geçişine izin vermiyoruz.

## VLAN Aralıkları
| Aralık | Açıklama |
|---|---|
| 0 ve 4095 | Rezerve, kullanılamaz |
| 1 | Default VLAN |
| 2 - 1001 | Normal aralık, `vlan.dat` dosyasında saklanır |
| 1002 - 1005 | Token Ring / FDDI için rezerve, silinemez |
| 1006 - 4094 | Extended (genişletilmiş) aralık. VTPv1/v2'de sadece transparent modda; VTPv3'te tüm modlarda kullanılabilir |

Bu repodaki örnek VLAN planı:
```
10   DATA-VLAN-10                     active
20   DATA-VLAN-20                     active
51   MANAGEMENT-VLAN                  active
99   NATIVE-VLAN                      active
110  VOICE-VLAN-110                   active
120  VOICE-VLAN-120                   active
999  BlackHole-VLAN                   active
```

## Access ve Trunk Port
- **Access port**: Tek bir VLAN taşır. Switch → PC / yazıcı bağlantısı.
- **Trunk port**: Birden fazla VLAN taşır, frame'lere **802.1Q tag** ekler. Switch → Switch, Switch → Router, Switch → Hypervisor bağlantısı.

## DTP (Dynamic Trunking Protocol)
1. Cisco'ya özel bir protokoldür; iki switch portunun trunk mı access mi olacağına otomatik karar vermesini sağlar.
2. DTP Modları:
   - **Dynamic Auto** - Pasif. Karşı taraf trunk veya desirable ise trunk olur; değilse access kalır. (Birçok yeni switch'te varsayılan.)
   - **Dynamic Desirable** - Aktif olarak trunk olmak ister. Karşı taraf trunk, desirable veya auto ise trunk olur.
   - **Trunk** - Sabit trunk. DTP mesajı göndermeye devam eder (kapatmak için `nonegotiate`).
   - **Access** - Sabit access, trunk olmaz.

| | Auto | Desirable | Trunk | Access |
|---|---|---|---|---|
| **Auto** | Access | Trunk | Trunk | Access |
| **Desirable** | Trunk | Trunk | Trunk | Access |
| **Trunk** | Trunk | Trunk | Trunk | ⚠️ Çalışmaz |
| **Access** | Access | Access | ⚠️ Çalışmaz | Access |

- `Switch(config-if)#switchport mode dynamic desirable` --- "trunk olmak ister misin?"

> Cisco'nun önerisi: Bu yapılandırmaları auto'da bırakma, elle yap. DTP açık bırakılırsa saldırgan kendini switch gibi tanıtıp trunk kurabilir (**VLAN hopping / switch spoofing**).

3. DTP Devre dışı bırakma
- `Switch1(config)# interface gigabitEthernet 0/1`
- `Switch1(config-if)# switchport mode trunk`
- `Switch1(config-if)# switchport nonegotiate` --- DTP'yi devre dışı bırakıyoruz

## VTP (VLAN Trunking Protocol)
VLAN bilgisini (oluşturma/silme/isim) trunk'lar üzerinden aynı **VTP domain**'deki switch'lere dağıtır. Port-VLAN atamalarını dağıtmaz.

VTP'nin 3 ana modu vardır (+ VTPv3'te `off`):
- **Server Mode**: VLAN oluşturulabilir, değiştirilebilir, silinebilir. Bilgiyi tüm switch'lere dağıtır. Varsayılan moddur.
- **Client Mode**: VLAN'ları server'dan alır. Yeni VLAN oluşturamaz/değiştiremez.
- **Transparent Mode**: Kendi lokal VLAN yapılandırmasını saklar, VTP güncellemelerine uymaz; ancak VTPv2'de aldığı VTP mesajlarını diğer trunk'lara **iletir**.

> [!WARNING]
> **Revision number** tehlikesi: Daha yüksek revision numaralı bir switch ağa server veya client olarak takılırsa, tüm domain'in VLAN veritabanını **kendi veritabanıyla ezer**; VLAN'lar silinebilir. Yeni bir switch'i ağa eklemeden önce revision'ı sıfırlayın: modu `transparent` yapıp tekrar `client` yapmak veya VTP domain adını geçici değiştirmek revision'ı 0'lar.
> Bu yüzden birçok kurum VTP'yi **transparent** modda kullanır ve VLAN'ları elle girer (bkz. [Network Hardening](../../03-Network-Security/Network-Hardening.md)). VTPv3 bu riski "primary server" kavramıyla azaltır.

## CLI VLAN
1. VLAN OLUŞTURMA;
    - `Switch(config)#vlan 10`
    - `Switch(config-vlan)#name DATA-VLAN-10`

2. TRUNK HATTI OLUŞTURMAK:
    - `Switch(config)# interface gigabitEthernet 0/1`
    - `Switch(config-if)# switchport trunk encapsulation dot1q` --- sadece ISL de destekleyen modellerde (örn. 3560) gerekir; 2960/3650/9300'de bu komut yoktur
    - `Switch(config-if)# switchport mode trunk`
    - `Switch(config-if)# switchport trunk allowed vlan 10,20,51,99,110,120` --- sadece listelenen VLAN'lar geçer
    - `Switch(config-if)# switchport trunk allowed vlan add 30` --- listeye ekleme (`add` yazmazsanız liste **ezilir**)
    - `Switch(config-if)# switchport trunk allowed vlan remove 20` --- listeden çıkarma
    - `Switch(config-if)# switchport trunk native vlan 99` --- native VLAN 99 oluyor
    - `Switch(config-if)# switchport nonegotiate` --- DTP kapatma

3. VTP:
    - SERVER;
    - `Switch1(config)# vtp domain kemalck`
    - `Switch1(config)# vtp mode server`
    - `Switch1(config)# vtp password cisco`
    - `Switch1(config)# vtp version 2`

    - CLIENT;
    - `Switch2(config)# vtp domain kemalck`
    - `Switch2(config)# vtp mode client`
    - `Switch2(config)# vtp password cisco`
    - `Switch2(config)# vtp version 2`

    - TRANSPARENT;
    - `Switch(config)# vtp mode transparent`

> Domain adı ve parola **büyük/küçük harfe duyarlıdır** ve tüm switch'lerde aynı olmalıdır.

4. PC PORTLARINI VLAN'A DAHİL ETMEK:
    - `Switch(config)#int fa0/1`
    - `Switch(config-if)#switchport mode access`
    - `Switch(config-if)#switchport access vlan 10`
    - `Switch(config-if)#switchport voice vlan 110` --- voice VLAN eklemek (IP telefon + arkasındaki PC)
    - `Switch(config)#int range fastEthernet 0/1-10` --- port aralığı seçmek

5. PORT GÜVENLİĞİ - KULLANILMAYAN PORTLAR
    - `Switch(config)#int range fa0/4-24`
    - `Switch(config-if-range)#switchport mode access` --- modu elle yapılandırdık
    - `Switch(config-if-range)#switchport nonegotiate` --- DTP kapatma
    - `Switch(config-if-range)#switchport access vlan 999` --- karadelik VLAN'ına atadık
    - `Switch(config-if-range)#shutdown` --- portu kapattık

6. Management VLAN (SVI)
    - `Switch(config)# vlan 51`
    - `Switch(config-vlan)# name MANAGEMENT-VLAN`
    - `Switch(config)# interface vlan 51`
    - `Switch(config-if)# ip address 192.168.51.10 255.255.255.0`
    - `Switch(config-if)# no shutdown`
    - `Switch(config)# ip default-gateway 192.168.51.1`
    - `Switch(config)# interface fa0/3`
    - `Switch(config-if)# switchport mode access`
    - `Switch(config-if)# switchport access vlan 51` --- yönetim PC'sinin portu
> SVI'ın `up/up` olması için o VLAN'ın switch'te var olması ve o VLAN'da en az bir portun up olması (veya trunk üzerinden taşınması) gerekir.

## SHOW Komutları
- `Switch#show vlan brief` --- VLAN'ları ve atanmış access portları görmek
- `Switch#show vlan` --- VLAN'ları detaylı görmek
- `Switch#show vlan id 10` --- 10 numaralı VLAN'ı görmek
- `Switch#show interfaces trunk` --- trunk'ları, allowed ve native VLAN'ları görmek
- `Switch#show interfaces gi0/1 switchport` --- portun DTP/mode/VLAN özelliklerini görmek
- `Switch#show interfaces status` --- tüm portların VLAN, durum, hız bilgisi
- `Switch#show vtp status` --- VTP modu, domain, revision number
- `Switch#show vtp password`
- `Switch#show ip interface brief` --- arayüzlerin IP adreslerini görmek
- `Switch#show cdp neighbors` --- komşuları görme

---
<sub>İlgili: [VLAN Troubleshooting](../05-Troubleshooting/VLAN-Troubleshooting.md) · [Switch Security](../04-Guvenlik/SECURITY.md) · [Router on a Stick](../03-Routing/InterVLAN-Router-on-a-Stick.md) · [Layer 3 Switch InterVLAN](../03-Routing/InterVLAN-Layer3-Switch.md)</sub>
