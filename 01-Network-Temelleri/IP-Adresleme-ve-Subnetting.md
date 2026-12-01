[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › IP Adresleme ve Subnetting

# IP Adresleme ve Subnetting

## IPv4 Adresi
- 32 bit, 4 oktet (8 bit), noktalı ondalık gösterim: `192.168.10.25`
- İki bölümden oluşur: **Network (ağ) kısmı** + **Host kısmı**. Hangi bitlerin ağa ait olduğunu **subnet mask** belirler.
- `192.168.10.25/24` → mask `255.255.255.0` → ilk 24 bit ağ, son 8 bit host.

## Her Ağda Özel Adresler
`192.168.10.0/24` için:
| | Adres | Açıklama |
|---|---|---|
| **Network ID (ağ adresi)** | `192.168.10.0` | Host bitleri tamamen 0. Ağın kendisini temsil eder, cihaza verilmez. |
| **Kullanılabilir host aralığı** | `192.168.10.1` - `192.168.10.254` | 254 cihaz |
| **Broadcast adresi** | `192.168.10.255` | Host bitleri tamamen 1. Ağdaki herkese gider, cihaza verilmez. |
| **Default Gateway** | genelde `.1` veya `.254` | Gelenek; kural değil |

**Formül:** Kullanılabilir host sayısı = **2<sup>h</sup> − 2** (h = host bit sayısı). /31 (point-to-point, RFC 3021) ve /32 (tek host, loopback) istisnadır.

## Private (Özel) IP Aralıkları - RFC 1918
İnternette yönlendirilmez; iç ağlarda kullanılır, internete çıkışta [NAT](../02-Cisco/03-Routing/NAT-PAT.md) gerekir.
| Aralık | CIDR | Eski sınıf |
|---|---|---|
| `10.0.0.0` - `10.255.255.255` | `10.0.0.0/8` | A |
| `172.16.0.0` - `172.31.255.255` | `172.16.0.0/12` | B |
| `192.168.0.0` - `192.168.255.255` | `192.168.0.0/16` | C |

## Diğer Özel Adresler
| Adres | Anlamı |
|---|---|
| `127.0.0.0/8` (`127.0.0.1`) | Loopback (localhost) — kendi bilgisayarın |
| `169.254.0.0/16` | **APIPA** / link-local: DHCP'den IP alınamadığında Windows'un kendine verdiği adres → DHCP sorunu |
| `0.0.0.0/0` | Default route ("her yer") |
| `100.64.0.0/10` | CGNAT (operatörlerin kullandığı paylaşımlı adres alanı) |
| `224.0.0.0/4` | Multicast |
| `255.255.255.255` | Limited broadcast |

## Sınıflı Adresleme (Tarihsel)
| Sınıf | İlk oktet | Varsayılan mask |
|---|---|---|
| A | 1 - 126 | /8 (255.0.0.0) |
| B | 128 - 191 | /16 (255.255.0.0) |
| C | 192 - 223 | /24 (255.255.255.0) |
| D | 224 - 239 | Multicast |
| E | 240 - 255 | Deneysel |
> Günümüzde sınıfsız (**CIDR**) adresleme kullanılır; sınıflar sadece terim olarak geçer.

## CIDR / Subnet Mask Tablosu
| CIDR | Subnet Mask | Wildcard | Toplam adres | Kullanılabilir host |
|---|---|---|---|---|
| /8 | 255.0.0.0 | 0.255.255.255 | 16.777.216 | 16.777.214 |
| /16 | 255.255.0.0 | 0.0.255.255 | 65.536 | 65.534 |
| /22 | 255.255.252.0 | 0.0.3.255 | 1024 | 1022 |
| /23 | 255.255.254.0 | 0.0.1.255 | 512 | 510 |
| /24 | 255.255.255.0 | 0.0.0.255 | 256 | 254 |
| /25 | 255.255.255.128 | 0.0.0.127 | 128 | 126 |
| /26 | 255.255.255.192 | 0.0.0.63 | 64 | 62 |
| /27 | 255.255.255.224 | 0.0.0.31 | 32 | 30 |
| /28 | 255.255.255.240 | 0.0.0.15 | 16 | 14 |
| /29 | 255.255.255.248 | 0.0.0.7 | 8 | 6 |
| /30 | 255.255.255.252 | 0.0.0.3 | 4 | 2 (router-router linkleri) |
| /31 | 255.255.255.254 | 0.0.0.1 | 2 | 2 (point-to-point, RFC 3021) |
| /32 | 255.255.255.255 | 0.0.0.0 | 1 | 1 (tek host, loopback) |

## Subnetting - Hızlı Yöntem (Blok Boyutu)
**Blok boyutu (artış) = 256 − mask'ın ilgili okteti**

**Örnek 1:** `192.168.10.0/24` ağını 4 adet **/26** alt ağa bölelim. Mask `255.255.255.192` → blok = 256 − 192 = **64**
| Subnet | Network ID | Host aralığı | Broadcast |
|---|---|---|---|
| 1 | 192.168.10.0 | .1 - .62 | .63 |
| 2 | 192.168.10.64 | .65 - .126 | .127 |
| 3 | 192.168.10.128 | .129 - .190 | .191 |
| 4 | 192.168.10.192 | .193 - .254 | .255 |

**Örnek 2:** `172.16.35.123/20` hangi ağda?
- /20 → mask `255.255.240.0` → 3. oktette blok = 256 − 240 = **16**
- 3. oktet 35 → 16'nın katları: 0, 16, **32**, 48 → 35, 32-47 aralığında
- Network ID: `172.16.32.0`, Broadcast: `172.16.47.255`, Host aralığı: `172.16.32.1` - `172.16.47.254`, 4094 host

**Örnek 3 - İhtiyaca göre mask seçimi:** 50 cihazlık bir departman → 2<sup>6</sup> − 2 = 62 ≥ 50 → 6 host biti → **/26**

**Örnek 4 - VLSM (değişken uzunlukta mask):** `192.168.1.0/24` bloğundan: Satış 100 host, IT 50 host, Yönetim 20 host, 2 router linki. Büyükten küçüğe dağıtılır:
| Ağ | İhtiyaç | Subnet | Aralık |
|---|---|---|---|
| Satış | 100 | /25 (126) | 192.168.1.0 - .127 |
| IT | 50 | /26 (62) | 192.168.1.128 - .191 |
| Yönetim | 20 | /27 (30) | 192.168.1.192 - .223 |
| Link 1 | 2 | /30 (2) | 192.168.1.224 - .227 |
| Link 2 | 2 | /30 (2) | 192.168.1.228 - .231 |

## İkilik (Binary) Dönüşüm
Oktet bit değerleri: `128 64 32 16 8 4 2 1`
- `192` = 128 + 64 = `11000000`
- `168` = 128 + 32 + 8 = `10101000`
- `255.255.255.192` = `11111111.11111111.11111111.11000000` → 26 adet 1 → **/26**

## Wildcard Mask
Cisco ACL ve OSPF'te kullanılır: **255.255.255.255 − subnet mask**. `0` = eşleşmeli, `1` = önemsiz.
- `/24` → `0.0.0.255`, `/30` → `0.0.0.3`, tek host → `0.0.0.0` (veya `host` anahtar kelimesi)
- Bkz. [ACL](../02-Cisco/04-Guvenlik/ACL.md#wildcard-mask)

## IPv6 Temelleri
- 128 bit, 8 grup hex, `:` ile ayrılır: `2001:0db8:0000:0000:0000:ff00:0042:8329`
- Kısaltma: Baştaki sıfırlar atılır, ardışık sıfır grupları **bir kez** `::` ile yazılır → `2001:db8::ff00:42:8329`
- Broadcast yoktur (multicast kullanılır). NAT genelde kullanılmaz.
| Tür | Önek | Açıklama |
|---|---|---|
| Global Unicast | `2000::/3` | İnternette yönlendirilebilir (public) |
| Link-Local | `fe80::/10` | Her arayüzde otomatik, sadece yerel link |
| Unique Local | `fc00::/7` (pratikte `fd00::/8`) | Private'a benzer |
| Loopback | `::1` | localhost |
- Tipik LAN prefix'i **/64**.

## Hesaplama Araçları
- Windows: Hesap Makinesi → Programcı modu (binary dönüşüm)
- Online: https://www.subnet-calculator.com · https://jodies.de/ipcalc
- Linux: `ipcalc 192.168.10.0/26`

---
İlgili: [OSI ve TCP/IP](OSI-ve-TCP-IP.md) · [Static Routing](../02-Cisco/03-Routing/Static-Routing.md) · [DHCP](../06-Windows-Server/03-Roller/DHCP.md)
