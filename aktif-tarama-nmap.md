# 📡 Aktif Keşif ve Port Taraması (Nmap)

**Amaç:** Hedef ağdaki canlı makineleri tespit etmek, açık portları belirlemek ve bu portların arkasında çalışan servislerin tam sürümlerini ortaya çıkarmak.

> [!WARNING]
> **Dikkat:** Aktif tarama aşamasında hedef sisteme doğrudan paket gönderilir. Bu işlemler hedefin güvenlik duvarında (Firewall / IDS / IPS) log ve alarm üretir.

---

## 1. Ağdaki Canlı Cihazları Bulma (Host Discovery)

Yerel bir ağa sızdığımızda veya bir alt ağ (subnet) verildiğinde önce hangi IP'lerin ayakta olduğunu buluruz.

```bash
# Yerel ağda ARP paketleri göndererek canlı cihazları ve MAC adreslerini bulur (En güvenilir yöntem)
sudo netdiscover -i eth0 -r 192.168.1.0/24

# Port taraması yapmadan sadece Ping (ICMP) ile aktif IP'leri listeler
nmap -sn 192.168.1.0/24
```

---

## 2. Altın Standart: 2 Aşamalı Nmap Tarama Stratejisi

Tüm 65.535 porta aynı anda versiyon ve script taraması yapmak dakikalarca sürer ve zaman kaybettirir. Bunun yerine şu iki adımı uygula:

### Adım 1: Tüm Portları Hızlıca Tara (Açık Kapıları Bul)
```bash
nmap -p- --min-rate 2000 -T4 <HEDEF_IP>
```

### Adım 2: Sadece Bulduğun Açık Portlara Detaylı Gir
```bash
nmap -sC -sV -p 21,22,80,445 -oN nmap_detay.txt <HEDEF_IP>
```

---

## 3. Kritik Nmap Parametreleri ve Kullanım Alanları

| Parametre | Açılımı / İşlevi | Ne Zaman Kullanılır? |
| :--- | :--- | :--- |
| `-sS` | **SYN (Stealth) Scan** | Varsayılan hızlı ve gizli TCP taramasıdır (`sudo` gerektirir). |
| `-sT` | **TCP Connect Scan** | `root` yetkimiz yoksa veya stabil bağlantı gerekiyorsa kullanılır. |
| `-sU` | **UDP Scan** | DNS (53), SNMP (161), TFTP (69) gibi UDP servislerini taramak için (`--top-ports 20` ile hızlandırılır). |
| `-sV` | **Service Version** | Portta çalışan yazılımın tam sürümünü bulur (Örn: `OpenSSH 8.2p1`). |
| `-sC` | **Default Scripts** | Nmap'in temel keşif scriptlerini çalıştırır (Anonymous FTP, HTTP başlıkları vb.). |
| `-A` | **Aggressive Scan** | `-sV`, `-sC`, `-O` (OS tespiti) ve traceroute özelliklerini tek seferde açar. |
| `-Pn` | **No Ping** | Hedef makine Ping (ICMP) paketlerini engelliyorsa (Firewall arkasındaysa) taramaya zorlar. |
| `-oN` | **Output Normal** | Çıktıyı daha sonra incelemek üzere metin dosyasına kaydeder. |

---

## 4. Nmap Scripting Engine (NSE) ile Zafiyet Tespiti

Nmap sadece port tarayıcı değil, aynı zamanda güçlü bir zafiyet tarama aracıdır. Scriptler `/usr/share/nmap/scripts/` dizininde bulunur.

```bash
# Hedef portlardaki bilinen güvenlik açıklarını (CVE) otomatik kontrol eder
nmap --script vuln -p <PORT> <HEDEF_IP>

# Sadece SMB (Port 445) zafiyetlerini (MS17-010 EternalBlue vb.) kontrol eder
nmap --script smb-vuln* -p 445 <HEDEF_IP>

# HTTP servisindeki gizli dizin ve güvenlik başlıklarını kontrol eder
nmap --script http-enum -p 80 <HEDEF_IP>
```

---

## 5. Firewall / IDS Atlatma Teknikleri (Evasion)

Tarama sırasında portlar `filtered` dönüyorsa veya güvenlik duvarı paketleri düşürüyorsa başvurulan yöntemlerdir:

```bash
# Paketleri 8 byte'lık küçük parçalara bölerek (Fragmentation) gönderir
sudo nmap -f -sS -Pn <HEDEF_IP>

# Kaynak portu 53 (DNS) gibi güvenilir bir portmuş gibi göstererek Firewall'u kandırır
sudo nmap --source-port 53 -sS <HEDEF_IP>

# Gerçek IP'mizi gizlemek için araya sahte (Decoy) IP adresleri karıştırır
sudo nmap -D RND:5 <HEDEF_IP>
```

> [!NOTE]
> **Port Durumlarının Anlamı:**
> * **`open`:** Port açık ve arkada bir servis dinliyor (Hedefimiz burası).
> * **`closed`:** Makine ayakta ama bu portta çalışan bir servis yok.
> * **`filtered`:** Araya bir Firewall girmiş ve paketin porta ulaşmasını engelliyor.