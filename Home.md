# 💻 Linux ve Windows İşletim Sistemi Temelleri

Sızma testlerinde hedef makineye sızdıktan sonra sistemde kaybolmamak, yetkileri anlamak ve dosya transferi yapabilmek için işletim sistemi komutlarına hakim olmak şarttır.

---

## 🐧 Linux Temelleri (Saldırgan ve Hedef Makine)

### 1. Sistem ve Kullanıcı Bilgisi
Hedef makineye ilk girdiğimizde "Ben kimim ve burası neresi?" sorularının cevabıdır.

```bash
whoami              # Mevcut kullanıcı adını gösterir
id                  # Kullanıcının UID, GID ve dahil olduğu grupları (örn: sudo, docker) gösterir
uname -a            # Çekirdek (Kernel) sürümünü ve sistem mimarisini verir
cat /etc/os-release # Dağıtım adını ve versiyonunu (Ubuntu, Debian vb.) gösterir
pwd                 # Şu an hangi dizinde olduğunu gösterir
```

### 2. Dosya İzinleri (`chmod` ve `chown`)
Linux'ta izinler **Okuma (r=4)**, **Yazma (w=2)** ve **Çalıştırma (x=1)** olarak üçe ayrılır.

| Rakam | İzin | Anlamı |
| :--- | :--- | :--- |
| `7` | `rwx` | Okuma + Yazma + Çalıştırma (Tam Yetki) |
| `6` | `rw-` | Okuma + Yazma |
| `5` | `r-x` | Okuma + Çalıştırma |
| `4` | `r--` | Sadece Okuma |

```bash
chmod +x exploit.sh       # Bir scripte çalıştırma yetkisi verir
chmod 777 dosya.txt       # Herkese tam yetki verir (Tehlikelidir, CTF'lerde sık görülür)
chown root:root dosya     # Dosyanın sahibini root yapar
```

> [!TIP]
> **Saha İpucu:** `ls -la` çıktısında izinlerin başında `rws` görüyorsan (örneğin `-rwsr-xr-x`), o dosyada **SUID biti** aktiftir; yani dosyayı çalıştırdığında dosyanın sahibi (genellikle `root`) yetkisiyle çalışır. Yetki yükseltmede altın madeni değerindedir.

### 3. Süreç ve Ağ Yönetimi
```bash
ps aux              # Sistemde çalışan tüm arka plan programlarını listeler
kill -9 <PID>       # İstenmeyen bir süreci zorla kapatır
ip a                # Ağ arayüzlerini (eth0, tun0) ve IP adreslerini gösterir
ss -tulpn           # Sistemde dinlemede olan açık portları listeler
```

---

## 🪟 Windows Temelleri (Hedef Makine & PowerShell)

### 1. Sistem ve Kullanıcı Keşfi
```cmd
whoami /all         # Kullanıcı adı, SID ve sahip olunan kritik yetkileri (SeImpersonatePrivilege vb.) gösterir
systeminfo          # İşletim sistemi sürümü, yüklü yamalar (Hotfix) ve mimari bilgisini verir
net user            # Sistemdeki tüm yerel kullanıcıları listeler
net localgroup administrators # Yönetici (Admin) grubundaki kullanıcıları gösterir
```

### 2. Ağ ve Dosya İşlemleri
```cmd
ipconfig /all       # IP, Alt Ağ Maskesi, Gateway ve DNS bilgilerini gösterir
netstat -ano        # Açık portları ve bu portları kullanan PID numaralarını listeler
dir /a              # Gizli dosyalar dahil dizin içeriğini listeler
type dosya.txt      # Linux'taki 'cat' gibi dosya içeriğini ekrana basar
```


# 🌐 Ağ Protokolleri, OSI ve Kritik Portlar

Siber güvenlikte her saldırı ve savunma ağ paketleri üzerinden gerçekleşir. Hangi portun arkasında hangi servisin çalıştığını bilmek, Nmap çıktısını okumanın temelidir.

---

## 1. OSI ve TCP/IP Katman Mantığı

| OSI Katmanı | Adı | Ne İşe Yarar? / İlgili Araçlar |
| :--- | :--- | :--- |
| **7. Uygulama** | Application | Kullanıcının gördüğü servisler (HTTP, DNS, FTP, SSH) |
| **6. Sunum** | Presentation | Veri şifreleme ve formatlama (SSL/TLS, ASCII, JPEG) |
| **5. Oturum** | Session | İki cihaz arasındaki oturumu başlatma ve yönetme |
| **4. Taşıma** | Transport | Verinin nasıl gideceğini belirler (**TCP** ve **UDP**, Port numaraları) |
| **3. Ağ** | Network | Mantıksal adresleme ve yönlendirme (**IP Adresi**, Router, ICMP/Ping) |
| **2. Veri Bağı** | Data Link | Fiziksel adresleme (**MAC Adresi**, Switch, ARP) |
| **1. Fiziksel** | Physical | Kablolar, fiber optik, Wi-Fi radyo dalgaları (Bitler: 0 ve 1) |

---

## 2. TCP Üçlü El Sıkışma (Three-Way Handshake)

TCP bağlantısı güvenilirdir; veri göndermeden önce karşı tarafın hazır olduğundan emin olur. Nmap'in temel tarama mantığı da bu 3 adıma dayanır:

```mermaid
sequenceDiagram
    participant Saldırgan
    participant Hedef
    Saldırgan->>Hedef: 1. SYN (Bağlantı kurmak istiyorum, port açık mı?)
    Hedef-->>Saldırgan: 2. SYN-ACK (Port açık, hazırım!)
    Saldırgan->>Hedef: 3. ACK (Tamam, veri alışverişine başlıyoruz.)
```

> [!NOTE]
> **Nmap `-sS` (SYN Scan) Mantığı:** Saldırgan 1. adımda `SYN` gönderir, hedef `SYN-ACK` dönerse portun açık olduğunu anlar ama 3. adımda `ACK` yerine `RST` (Reset) gönderip bağlantıyı kapatır. Böylece bağlantı tam kurulmadığı için bazı eski sistemlerin loglarına yakalanmaz.

---

## 3. Bilinmesi Zorunlu Kritik Portlar Tablosu

Sınavlarda ve CTF makinelerinde karşına en sık çıkacak portlar ve ilk bakılacak zafiyet noktaları:

| Port | Protokol | Servis | Siber Güvenlik Açısından Önemi |
| :--- | :--- | :--- | :--- |
| **21** | TCP | **FTP** | Dosya transferi. İlk olarak `anonymous` (şifresiz) giriş var mı diye bakılır. |
| **22** | TCP | **SSH** | Güvenli uzak bağlantı. Brute-force veya ele geçirilen `id_rsa` anahtarıyla girilir. |
| **23** | TCP | **Telnet** | Şifresiz uzak bağlantı. Ağ trafiği dinlenirse (Wireshark) şifreler düz metin görünür. |
| **25** | TCP | **SMTP** | E-posta gönderimi. `VRFY` komutuyla sistemdeki geçerli kullanıcı adları tespit edilebilir. |
| **53** | TCP/UDP | **DNS** | Alan adını IP'ye çevirir. *Zone Transfer* zafiyeti varsa tüm alt alan adları dökülür. |
| **80 / 443** | TCP | **HTTP / HTTPS** | Web sunucusu. Dizin tarama (`Gobuster`), SQLi, XSS ve dosya yükleme testleri yapılır. |
| **139 / 445** | TCP | **SMB** | Windows dosya paylaşımı. Parolasız paylaşım kontrolü ve *EternalBlue* zafiyeti aranır. |
| **161** | UDP | **SNMP** | Ağ cihazı izleme. Varsayılan `public` topluluk adıyla sistem bilgileri çekilebilir. |
| **3306** | TCP | **MySQL** | Veritabanı. Zayıf parolalar (`root:root`) veya SQL enjeksiyonu hedeflenir. |
| **3389** | TCP | **RDP** | Windows Uzak Masaüstü. Parola saldırıları veya *BlueKeep* zafiyeti kontrol edilir. |
