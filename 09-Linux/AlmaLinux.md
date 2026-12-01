<sub>[🏠 Ana Sayfa](../README.md) › [Linux](README.md) › AlmaLinux</sub>

# AlmaLinux (RHEL Tabanlı)

AlmaLinux, Red Hat Enterprise Linux (RHEL) ile ikili (binary) uyumlu, ücretsiz ve topluluk destekli bir dağıtımdır. İndirme: https://almalinux.org

## Sistemi Güncelle
```bash
sudo dnf update -y                 # tüm paketleri güncelle
sudo dnf check-update              # sadece hangi güncellemelerin olduğunu listele
sudo reboot                        # kernel güncellendiyse
```

## Paket Yönetimi (dnf)
```bash
sudo dnf install <paket>           # kur
sudo dnf remove <paket>            # kaldır
dnf search <kelime>                # paket ara
dnf info <paket>                   # paket bilgisi
dnf repolist                       # aktif depolar
```

## EPEL ve HTOP Kurulumu
`htop` resmi depolarda değil, **EPEL** (Extra Packages for Enterprise Linux) deposundadır:
```bash
sudo dnf install epel-release -y   # EPEL deposunu ekler
sudo dnf install htop -y
htop
```

## Firewall (firewalld)
```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

## SELinux
RHEL ailesinde **SELinux** varsayılan olarak `Enforcing` modundadır. Bir servis "izin" hatası veriyorsa sebep SELinux olabilir.
```bash
getenforce                         # Enforcing / Permissive / Disabled
sudo ausearch -m avc -ts recent    # SELinux engelleme kayıtları
```
> SELinux'u tamamen kapatmak yerine doğru context/boolean ayarını yapın (`setsebool`, `semanage`).

## Statik IP (NetworkManager)
```bash
nmcli con show
sudo nmcli con mod "ens192" ipv4.addresses 192.168.1.50/24 ipv4.gateway 192.168.1.1 ipv4.dns "192.168.1.10" ipv4.method manual
sudo nmcli con up "ens192"
```
veya menü tabanlı: `sudo nmtui`

## Web Yönetim Paneli: Cockpit
```bash
sudo dnf install cockpit -y
sudo systemctl enable --now cockpit.socket
sudo firewall-cmd --permanent --add-service=cockpit && sudo firewall-cmd --reload
```
Tarayıcıdan `https://<sunucu-ip>:9090`

## Üçüncü Taraf Kurulum Script'leri (CSA Linux)
Orijinal notlarımda aşağıdaki topluluk script'i vardı (sunucu ilk kurulum/optimizasyon amaçlı):
```bash
wget -O csalinux.sh https://raw.githubusercontent.com/csadigital/Linux/main/csalinux.sh && chmod +x csalinux.sh && sudo ./csalinux.sh
```
> ⚠️ **Dikkat:** İnternetten indirilen bir script'i `sudo` ile çalıştırmak, o script'e sunucunuzda **tam yetki** vermek demektir. Çalıştırmadan önce içeriğini `less csalinux.sh` ile okuyun, ne yaptığını anlayın ve önce test sunucusunda deneyin. Üretim sunucularında resmi paketleri tercih edin.

---
<sub>İlgili: [Linux Temel Komutlar](Linux-Temel-Komutlar.md) · [Hping kurulumu](../03-Network-Security/Hping.md#kurulum)</sub>
