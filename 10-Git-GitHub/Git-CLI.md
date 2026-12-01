<sub>[🏠 Ana Sayfa](../README.md) › [Git & GitHub](README.md) › Git CLI</sub>

# Git Komutları

## Windows CLI (Temel)
- `mkdir "klasor"` --- klasör oluştur
- `cd klasor` --- klasöre gitmek (`cd ..` bir üst klasör)
- `dir` --- klasör içeriğini listele (Linux/macOS: `ls`)
- `cls` --- ekranı temizle (Linux/macOS: `clear`)

## Kurulum ve İlk Ayar
- İndirme: https://git-scm.com/downloads (Windows: Git for Windows, Git Bash ile gelir) veya `winget install Git.Git`
- `git --version` --- versiyon kontrolü
- `git config --global user.name "Kemal Can"` --- commit'lerde görünecek isim
- `git config --global user.email "mail@ornek.com"` --- commit e-postası (GitHub'daki e-posta ile aynı olmalı)
- `git config --global init.defaultBranch main` --- yeni repolarda varsayılan branch adı
- `git config --list` --- ayarları görme

## Git Kontrolleri
- `git status` --- dosyaların durumu: değiştirilmiş, stage edilmiş, takip edilmeyen (untracked) dosyalar
- `git remote -v` --- bağlı uzak repo (origin) adresleri
- `git log --oneline --graph` --- commit geçmişi (kısa)
- `git diff` --- henüz stage edilmemiş değişiklikler

## Mevcut Repoyu Bilgisayara Almak
- `git clone [URL]` --- repoyu indirir (örn. `git clone https://github.com/kemalcankrlsn/system-support-specialist-skills.git`)

## Yeni Repo Oluşturup GitHub'a Göndermek
```bash
git init                                  # klasörde .git oluşturur (yerel repo)
git add .                                 # tüm dosyaları stage'e ekle
git commit -m "Ilk commit"
git branch -M main                        # branch adını main yap
git remote add origin [URL]               # GitHub'da oluşturduğunuz boş reponun URL'si
git push -u origin main                   # ilk gönderim; -u ile sonrakilerde sadece "git push" yeterli
```

## Günlük Kullanım - Git Push Adımları
```bash
git pull                                  # önce GitHub'daki son değişiklikleri al (çakışmayı önler)
git status                                # dosyaları kontrol etme
git add .                                 # tüm değişiklikleri ekle (tek dosya: git add README.md)
git commit -m "WSUS sayfasi guncellendi"  # anlamlı bir güncelleme başlığı
git push                                  # GitHub'a gönder
```
> `git add *` yerine `git add .` kullanın: `*` gizli dosyaları (`.gitignore` gibi) ve silinen dosyaları eklemez.
> Commit mesajı ne değiştiğini anlatmalı ("up", "asd" yerine "VLAN.md native VLAN açıklaması düzeltildi").

## Branch ile Çalışma
```bash
git checkout -b yeni-ozellik              # yeni branch oluştur ve geç (yeni sözdizimi: git switch -c yeni-ozellik)
git push -u origin yeni-ozellik           # branch'i GitHub'a gönder → GitHub'da Pull Request aç
git checkout main                         # main'e dön
git merge yeni-ozellik                    # branch'i main'e birleştir
git branch -d yeni-ozellik                # branch'i sil
```

## Geri Alma
| Komut | Açıklama |
|---|---|
| `git restore dosya.md` | Dosyadaki commit edilmemiş değişiklikleri geri al |
| `git restore --staged dosya.md` | Stage'den çıkar (değişiklik kalır) |
| `git commit --amend -m "yeni mesaj"` | Son commit mesajını düzelt (push edilmediyse) |
| `git revert <commit_id>` | Bir commit'i geri alan **yeni** commit oluşturur (push edilmiş commit'ler için güvenli yol) |
| `git reset --hard HEAD~1` | ⚠️ Son commit'i ve değişiklikleri tamamen siler |

## Hassas Veri Commit Edildiyse
Bir parola/anahtar yanlışlıkla commit edildiyse dosyayı silmek yetmez, **git geçmişinde kalır**. Önce o parolayı/anahtarı **değiştirin (iptal edin)**, sonra geçmişten temizleyin: `git filter-repo` aracı veya BFG Repo-Cleaner ile → `git push --force`. GitHub'ın rehberi: https://docs.github.com/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository

## Kimlik Doğrulama
GitHub, `git push` için hesap parolasını kabul etmez. Seçenekler:
- **Git Credential Manager** (Git for Windows ile gelir) → ilk push'ta tarayıcıdan giriş
- **Personal Access Token (PAT)** → parola yerine
- **SSH anahtarı:** `ssh-keygen -t ed25519 -C "mail@ornek.com"` → `~/.ssh/id_ed25519.pub` içeriğini GitHub → Settings → SSH and GPG keys'e ekleyin.

---
<sub>İlgili: [Markdown Rehberi](Markdown-Rehberi.md) · [Git & GitHub](README.md)</sub>
