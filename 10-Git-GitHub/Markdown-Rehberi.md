<sub>[🏠 Ana Sayfa](../README.md) › [Git & GitHub](README.md) › Markdown Rehberi</sub>

# Markdown Rehberi (GitHub Flavored Markdown)

Bu repodaki tüm sayfalar Markdown (`.md`) ile yazılmıştır. GitHub, `.md` dosyalarını otomatik olarak biçimlendirilmiş sayfa olarak gösterir.

## Başlıklar
```markdown
# Başlık 1
## Başlık 2
### Başlık 3
```
> `#` işaretinden sonra **boşluk** bırakılmalıdır (`###Başlık` çalışmaz, `### Başlık` çalışır).

## Metin Biçimlendirme
| Yazım | Sonuç |
|---|---|
| `**kalın**` | **kalın** |
| `*italik*` | *italik* |
| `~~üstü çizili~~` | ~~üstü çizili~~ |
| `` `kod` `` | `kod` |
| `X<sub>2</sub>` / `X<sup>2</sup>` | X<sub>2</sub> (alt simge) / X<sup>2</sup> (üst simge) |

## Listeler
```markdown
- Madde
- Madde
  - Alt madde (2 boşluk girinti)

1. Birinci
2. İkinci

- [x] Tamamlanan görev
- [ ] Yapılacak görev
```

## Linkler ve Görseller
```markdown
[Link metni](https://ornek.com)
[Repodaki başka bir sayfa](../02-Cisco/README.md)
[Sayfa içi başlığa link](#tablolar)
![Görsel açıklaması](images/topoloji.png)
```
> Repo içi linklerde **göreli yol** (relative path) kullanın; böylece fork'larda ve branch'lerde de çalışır. Başlık linkleri küçük harfe çevrilir, boşluklar `-` olur.

## Kod Blokları
````markdown
```powershell
Get-Service | Where Status -eq "Running"
```
````
Dil adı (`powershell`, `bash`, `cisco` yerine `text`, `yaml`, `json`) renklendirme sağlar.

## Tablolar
```markdown
| Komut | Açıklama |
|---|---|
| `ipconfig` | IP bilgisi |
```
Hizalama: `|:---|` sola, `|:---:|` ortaya, `|---:|` sağa.

## Alıntı ve Uyarı Kutuları
```markdown
> Normal alıntı

> [!NOTE]
> Bilgi notu

> [!WARNING]
> Uyarı
```
GitHub `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]` kutularını renkli gösterir.

## Diğer
- Yatay çizgi: `---`
- Satır sonu: Satır sonuna iki boşluk veya boş satır
- Özel karakter kaçışı: `\*yıldız\*`
- Daraltılabilir bölüm:
```html
<details>
<summary>Detayları göster</summary>

Gizli içerik

</details>
```
- Diyagram: GitHub ` ```mermaid ` kod bloklarını çizer.

## Editörler
- **VS Code** (önizleme: `Ctrl+Shift+V`), **Obsidian**, **Typora**, GitHub web editörü (`.` tuşuna basınca github.dev açılır).

## Kaynak
- GitHub Docs - Basic writing and formatting syntax: https://docs.github.com/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax

---
<sub>İlgili: [Git CLI](Git-CLI.md)</sub>
