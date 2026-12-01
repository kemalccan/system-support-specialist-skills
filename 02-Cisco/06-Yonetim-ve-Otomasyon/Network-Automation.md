<sub>[🏠 Ana Sayfa](../../README.md) › [Cisco](../README.md) › Network Automation</sub>

# Network Automation (Ağ Otomasyonu) Giriş

Onlarca switch'e tek tek SSH ile bağlanıp aynı komutu yazmak hem yavaş hem hataya açıktır. Otomasyon; yapılandırmayı **kod olarak** tanımlayıp tekrarlanabilir, test edilebilir ve sürümlü (git) hale getirir. CCNA sınavında da önemli bir alandır (CCNA v2.0'da, Şubat 2027'den itibaren, Ansible'ın uygulamalı kullanımı beklenmektedir).

## Temel Kavramlar
| Kavram | Açıklama |
|---|---|
| **Controller-based networking / SDN** | Merkezi bir controller cihazları yönetir (Cisco Catalyst Center (eski DNA Center), Meraki Dashboard) |
| **Northbound API** | Controller'ın uygulamalara/scriptlere sunduğu API (genelde REST) |
| **Southbound API** | Controller'ın cihazlarla konuştuğu arayüz (NETCONF, RESTCONF, SSH, OpenFlow) |
| **REST API** | HTTP metotlarıyla (GET oku, POST oluştur, PUT/PATCH güncelle, DELETE sil) kaynak yönetimi; cevaplar genelde JSON |
| **NETCONF / RESTCONF** | Ağ cihazlarını yapılandırmak için standart protokoller (NETCONF: SSH 830, XML; RESTCONF: HTTPS, JSON/XML), **YANG** veri modelleriyle |
| **Idempotent** | Aynı işlemi tekrar çalıştırmak sonucu değiştirmez (Ansible'ın temel özelliği) |
| **Infrastructure as Code (IaC)** | Altyapının kod/metin dosyalarıyla tanımlanması |

## Veri Formatları
**JSON** (en yaygın):
```json
{
  "hostname": "SW1",
  "vlans": [
    {"id": 10, "name": "KULLANICI"},
    {"id": 20, "name": "SUNUCU"}
  ],
  "ssh_enabled": true
}
```
**YAML** (Ansible playbook'ları; girinti önemlidir, tab değil boşluk):
```yaml
hostname: SW1
vlans:
  - id: 10
    name: KULLANICI
  - id: 20
    name: SUNUCU
ssh_enabled: true
```
XML: NETCONF'ta kullanılır.

## Araçlar
| Araç | Açıklama |
|---|---|
| **Ansible** | Ajansız (SSH ile), YAML playbook'lar; `cisco.ios`, `fortinet.fortios` gibi koleksiyonlar |
| **Python + Netmiko** | Çoklu üretici SSH kütüphanesi; komut gönderme/çıktı alma |
| **Python + NAPALM** | Üreticiden bağımsız soyutlama (config al/karşılaştır/uygula) |
| **Terraform** | Bulut ve bazı ağ platformları (Fortigate, Meraki) için IaC |
| **Postman / curl** | REST API test |
| **Git** | Yapılandırma ve scriptlerin sürüm takibi → [Git](../../10-Git-GitHub/README.md) |

## Örnek 1: Python + Netmiko ile Toplu Komut
```python
from netmiko import ConnectHandler
import getpass

kullanici = input("Kullanıcı: ")
parola = getpass.getpass("Parola: ")
switchler = ["192.168.99.11", "192.168.99.12", "192.168.99.13"]

for ip in switchler:
    cihaz = {"device_type": "cisco_ios", "host": ip, "username": kullanici, "password": parola}
    with ConnectHandler(**cihaz) as baglanti:
        cikti = baglanti.send_command("show version | include uptime")
        print(f"{ip}: {cikti}")
        baglanti.send_config_set(["ntp server 192.168.1.1", "logging host 192.168.1.50"])
        baglanti.save_config()
```
Kurulum: `pip install netmiko`

## Örnek 2: Ansible Playbook ile VLAN Oluşturma
`inventory.ini`:
```ini
[switchler]
sw1 ansible_host=192.168.99.11
sw2 ansible_host=192.168.99.12

[switchler:vars]
ansible_network_os=cisco.ios.ios
ansible_connection=ansible.netcommon.network_cli
ansible_user=admin
```
`vlan.yml`:
```yaml
- name: VLAN'lari olustur
  hosts: switchler
  gather_facts: false
  tasks:
    - name: VLAN 10 ve 20
      cisco.ios.ios_vlans:
        config:
          - vlan_id: 10
            name: KULLANICI
          - vlan_id: 20
            name: SUNUCU
        state: merged
    - name: Kaydet
      cisco.ios.ios_config:
        save_when: modified
```
Çalıştırma: `ansible-playbook -i inventory.ini vlan.yml --ask-pass` (önce `--check` ile deneme modu)
Kurulum: `pip install ansible` → `ansible-galaxy collection install cisco.ios`

## Örnek 3: REST API (Fortigate)
```bash
curl -k -H "Authorization: Bearer <API_TOKEN>" https://192.168.1.99/api/v2/monitor/system/status
```
> Fortigate'te REST API için **System → Administrators → Create New → REST API Admin** ile token oluşturulur; "Trusted Hosts" ile kısıtlayın. `-k` sertifika doğrulamasını atlar, sadece lab'da kullanın.

## Güvenlik
- Parolaları scriptlere **gömmeyin**: `getpass`, ortam değişkenleri, **Ansible Vault**, gizli kasa (HashiCorp Vault).
- API token'larına en az yetki verin, IP ile kısıtlayın.
- Önce lab'da ve `--check`/dry-run ile test edin.

## Öğrenme Kaynakları
- Cisco DevNet (ücretsiz lab ve sandbox): https://developer.cisco.com
- Ansible Network Automation: https://docs.ansible.com/ansible/latest/network/index.html
- Netmiko: https://github.com/ktbyers/netmiko

---
<sub>İlgili: [Cihaz Yönetimi](Cihaz-Yonetimi.md) · [WAN, SDN ve Bulut](../../01-Network-Temelleri/14-WAN-VPN-SD-WAN-ve-Bulut.md) · [Git CLI](../../10-Git-GitHub/Git-CLI.md)</sub>
