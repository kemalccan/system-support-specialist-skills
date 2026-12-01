<sub>[🏠 Ana Sayfa](../README.md) › [Network Temelleri](README.md) › Subnetting Alıştırmaları</sub>

# 🧮 Binary, Hex ve Subnetting Alıştırmaları

> Konu anlatımı: [IP Adresleme ve Subnetting](05-IP-Adresleme-ve-Subnetting.md). Bu sayfa pratik yapmak içindir; cevaplar her bölümün altındaki açılır kutudadır.

## 1. Sayı Sistemleri
| Ondalık | Binary (8 bit) | Hex |
|---|---|---|
| 0 | 00000000 | 00 |
| 1 | 00000001 | 01 |
| 10 | 00001010 | 0A |
| 15 | 00001111 | 0F |
| 128 | 10000000 | 80 |
| 192 | 11000000 | C0 |
| 224 | 11100000 | E0 |
| 240 | 11110000 | F0 |
| 248 | 11111000 | F8 |
| 252 | 11111100 | FC |
| 254 | 11111110 | FE |
| 255 | 11111111 | FF |

**Bit değerleri:** `128 64 32 16 8 4 2 1`
**Ondalık → Binary:** Soldan başlayarak sığan değerleri çıkar. Örn. **172** = 128 + 32 + 8 + 4 → `10101100`
**Binary → Ondalık:** 1 olan bitlerin değerlerini topla. Örn. `01100100` = 64 + 32 + 4 = **100**
**Hex:** Her hex basamağı 4 bit'tir (nibble). `A=10 B=11 C=12 D=13 E=14 F=15` → `0xC0` = `1100 0000` = 192. MAC ve IPv6 adresleri hex'tir.

### Alıştırma 1
1. 200'ü binary'e çevirin.
2. `10111001`'i ondalığa çevirin.
3. 255.255.255.240 maskesi kaç bit (/?)?
4. `0x3F` ondalık kaçtır?

<details><summary>Cevaplar</summary>

1. 200 = 128 + 64 + 8 → `11001000`
2. 128 + 32 + 16 + 8 + 1 = **185**
3. 8 + 8 + 8 + 4 = **/28**
4. 3×16 + 15 = **63**
</details>

## 2. Ağ Bilgilerini Bulma
Her soru için: **Network ID, ilk host, son host, broadcast, kullanılabilir host sayısı**.

1. `192.168.1.77/26`
2. `10.10.50.200/27`
3. `172.16.100.5/21`
4. `192.168.200.130/30`
5. `10.0.0.1/8`

<details><summary>Cevaplar</summary>

| # | Network ID | İlk host | Son host | Broadcast | Host |
|---|---|---|---|---|---|
| 1 | 192.168.1.64 | .65 | .126 | 192.168.1.127 | 62 |
| 2 | 10.10.50.192 | .193 | .222 | 10.10.50.223 | 30 |
| 3 | 172.16.96.0 | 172.16.96.1 | 172.16.103.254 | 172.16.103.255 | 2046 |
| 4 | 192.168.200.128 | .129 | .130 | 192.168.200.131 | 2 |
| 5 | 10.0.0.0 | 10.0.0.1 | 10.255.255.254 | 10.255.255.255 | 16.777.214 |

Çözüm yöntemi (#3): /21 → 3. oktet maskesi 248 → blok 256−248 = **8** → 100, 96-103 aralığında → network 172.16.**96**.0, broadcast 172.16.**103**.255.
</details>

## 3. İhtiyaca Göre Maske Seçme
1. Her alt ağda en az **500** host gerekiyor. Hangi prefix?
2. **60** host için en küçük alt ağ?
3. `192.168.10.0/24` ağını **6** eşit alt ağa bölmek gerekiyor. Yeni prefix ve her alt ağdaki host sayısı?
4. Router'lar arası point-to-point link için en verimli maske?

<details><summary>Cevaplar</summary>

1. 2⁹ − 2 = 510 ≥ 500 → 9 host biti → **/23**
2. 2⁶ − 2 = 62 ≥ 60 → **/26**
3. 6 alt ağ için 3 bit ödünç (2³ = 8 ≥ 6) → **/27**, her birinde **30** host
4. **/30** (2 host) veya destekleniyorsa **/31** (RFC 3021)
</details>

## 4. VLSM Planlama
`10.20.0.0/24` bloğundan şu ağları planlayın (büyükten küçüğe):
- Üretim: 100 host · Ofis: 50 host · Misafir Wi-Fi: 25 host · Yönetim: 10 host · 2 adet router linki

<details><summary>Cevap</summary>

| Ağ | İhtiyaç | Prefix | Network | Host aralığı | Broadcast |
|---|---|---|---|---|---|
| Üretim | 100 | /25 | 10.20.0.0 | .1 - .126 | .127 |
| Ofis | 50 | /26 | 10.20.0.128 | .129 - .190 | .191 |
| Misafir | 25 | /27 | 10.20.0.192 | .193 - .222 | .223 |
| Yönetim | 10 | /28 | 10.20.0.224 | .225 - .238 | .239 |
| Link 1 | 2 | /30 | 10.20.0.240 | .241 - .242 | .243 |
| Link 2 | 2 | /30 | 10.20.0.244 | .245 - .246 | .247 |
Kalan: 10.20.0.248/29 ileride kullanılabilir.
</details>

## 5. Aynı Ağda mı?
Hangi çiftler aynı alt ağdadır (doğrudan, router olmadan haberleşebilir)?
1. `192.168.1.10/25` ve `192.168.1.130/25`
2. `172.16.5.1/22` ve `172.16.6.200/22`
3. `10.1.1.1/30` ve `10.1.1.3/30`

<details><summary>Cevaplar</summary>

1. ❌ Hayır: .0-.127 ve .128-.255 farklı alt ağlar.
2. ✅ Evet: /22 → blok 4 → 172.16.4.0 - 172.16.7.255 aynı ağ.
3. ✅ Evet ama `10.1.1.3` bu /30 ağın **broadcast** adresidir, bir cihaza verilemez! (Kullanılabilir: .1 ve .2)
</details>

## 6. Route Summarization (Özetleme)
`192.168.0.0/24`, `192.168.1.0/24`, `192.168.2.0/24`, `192.168.3.0/24` ağlarını tek route ile nasıl özetlersiniz?

<details><summary>Cevap</summary>

3. oktetler binary: 0 = `000000`**00**, 1 = `000000`**01**, 2 = `000000`**10**, 3 = `000000`**11** → ilk 6 bit ortak → 16 + 6 = **/22** → **192.168.0.0/22**
</details>

## Pratik Kaynakları
- https://subnettingpractice.com
- https://www.subnettingquestions.com
- Cisco Packet Tracer ile kendi topolojinizde IP planlayıp test edin.

---
<sub>İlgili: [IP Adresleme ve Subnetting](05-IP-Adresleme-ve-Subnetting.md) · [IPv6](07-IPv6.md) · [Ağ Tasarımı](17-Ag-Tasarimi.md)</sub>
