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