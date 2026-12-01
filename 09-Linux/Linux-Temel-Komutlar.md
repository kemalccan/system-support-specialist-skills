<sub>[🏠 Ana Sayfa](../README.md) › [Linux](README.md) › Temel Komutlar</sub>

# Linux Temel Komutlar

## Dosya ve Dizin
| Komut | Açıklama |
|---|---|
| `pwd` | Bulunduğun dizin |
| `ls -lah` | Gizli dosyalar dahil detaylı liste |
| `cd /var/log` · `cd ..` · `cd ~` | Dizin değiştirme |
| `mkdir -p /opt/app/logs` | İç içe dizin oluşturma |
| `cp -r kaynak hedef` · `mv eski yeni` · `rm -r dizin` | Kopyala / taşı-yeniden adlandır / sil (⚠️ `rm -rf` geri alınamaz) |
| `cat` · `less` · `head -n 20` · `tail -f` | Dosya okuma; `tail -f` canlı log takibi |
| `nano dosya` · `vi dosya` | Metin düzenleyici (vi: `i` yaz, `Esc` → `:wq` kaydet çık) |
| `find / -name "*.conf" 2>/dev/null` | Dosya arama |
| `grep -ri "error" /var/log/` | İçerikte arama |
| `tar -czvf yedek.tar.gz /etc` · `tar -xzvf yedek.tar.gz` | Arşivleme / açma |

## Kullanıcı ve İzinler
| Komut | Açıklama |
|---|---|
| `whoami` · `id` | Mevcut kullanıcı ve grupları |
| `sudo <komut>` | Yönetici (root) yetkisiyle çalıştır |
| `useradd -m kemal` · `passwd kemal` | Kullanıcı oluştur / parola ver |
| `usermod -aG wheel kemal` | Kullanıcıyı gruba ekle (RHEL'de `wheel` = sudo yetkisi; Debian'da `sudo` grubu) |
| `chmod 750 script.sh` | İzin: sahip rwx(7), grup r-x(5), diğer ---(0) |
| `chown kemal:kemal dosya` | Sahiplik değiştir |

İzin değerleri: **r=4, w=2, x=1** → `rwxr-x---` = 750

## Servisler (systemd)
| Komut | Açıklama |
|---|---|
| `systemctl status sshd` | Servis durumu |
| `systemctl start / stop / restart sshd` | Başlat / durdur / yeniden başlat |
| `systemctl enable --now httpd` | Açılışta başlat + şimdi başlat |
| `systemctl list-units --type=service --state=running` | Çalışan servisler |
| `journalctl -u sshd -f` | Servis logunu canlı izle |
| `journalctl -p err -b` | Bu açılıştaki hatalar |

## Ağ
| Komut | Açıklama |
|---|---|
| `ip a` | IP adresleri (eski: `ifconfig`) |
| `ip r` | Routing tablosu, default gateway |
| `ping -c 4 8.8.8.8` | 4 paket ping |
| `ss -tulpn` | Dinleyen portlar ve işlemler (eski: `netstat -tulpn`) |
| `curl -I https://site.com` | HTTP başlık testi |
| `dig google.com` · `nslookup google.com` | DNS sorgusu |
| `traceroute 8.8.8.8` · `tracepath 8.8.8.8` | Yol izleme |
| `nmcli con show` · `nmtui` | NetworkManager ile IP yapılandırma (RHEL/AlmaLinux) |
| `cat /etc/resolv.conf` | DNS ayarları |
| `ssh kullanici@sunucu` · `scp dosya kullanici@sunucu:/tmp/` | Uzak bağlantı / dosya kopyalama |

## Disk ve Sistem
| Komut | Açıklama |
|---|---|
| `df -h` | Disk doluluk oranları |
| `du -sh /var/log/*` | Klasör boyutları |
| `lsblk` | Diskler ve bölümler |
| `free -h` | RAM kullanımı |
| `top` / `htop` | Canlı CPU/RAM/işlem izleme |
| `uptime` | Açık kalma süresi ve yük ortalaması |
| `uname -r` · `cat /etc/os-release` | Kernel sürümü / dağıtım bilgisi |
| `hostnamectl set-hostname srv01` | Hostname değiştirme |
| `timedatectl set-timezone Europe/Istanbul` | Saat dilimi |
| `reboot` · `shutdown -h now` | Yeniden başlat / kapat |

## Önemli Dizinler ve Loglar
- `/etc` --- yapılandırma dosyaları
- `/var/log` --- loglar (`/var/log/messages` RHEL, `/var/log/syslog` Debian, `/var/log/secure` RHEL SSH girişleri, `/var/log/auth.log` Debian)
- `/home` --- kullanıcı dizinleri, `/root` --- root'un dizini
- `/tmp` --- geçici dosyalar

---
<sub>İlgili: [AlmaLinux](AlmaLinux.md) · [SSH Hataları](../02-Cisco/05-Troubleshooting/SSH-Hatalari.md) · [Nmap](../03-Network-Security/Nmap.md)</sub>
