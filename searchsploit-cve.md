# 🔍 Searchsploit ve Manuel CVE İstismarı

**Amaç:** Keşif ve enumeration aşamalarında tespit edilen servis ve yazılım sürümlerine (Örn: `Apache 2.4.49`, `vsftpd 2.3.4`) ait bilinen güvenlik açıklarını (CVE) ve hazır exploit kodlarını bulup çalıştırmak.

---

## 1. Searchsploit Kullanımı (Lokal Exploit-DB)

Kali Linux üzerinde Exploit-DB veritabanının çevrimdışı kopyasını saniyeler içinde aramayı sağlar.

```bash
# Yazılım adı ve sürümüne göre exploit arama
searchsploit apache 2.4.49
searchsploit vsftpd 2.3.4

# Sadece başlıkta (-t) tam eşleşme arayarak gereksiz sonuçları eleme
searchsploit -t WordPress 5.0

# Bulunan exploit'in tam yolunu ve içeriğini inceleme (-p: yol, -x: içeriği aç)
searchsploit -p 50383
searchsploit -x 50383

# Exploit dosyasını bulunduğun çalışma dizinine kopyalama (-m: mirror)
searchsploit -m 50383
```

---

## 2. Manuel Exploit Düzenleme ve Çalıştırma

İndirilen exploit'ler genellikle doğrudan çalıştırılmaz; içindeki hedef IP, port veya payload alanlarının düzenlenmesi gerekir.

### Python Exploitleri (`.py`)
```bash
# Önce kodun içini oku (Zararlı kod var mı ve hangi parametreleri istiyor?)
cat 50383.py

# Çalıştırma (Genellikle hedef IP ve port argüman olarak verilir)
python3 50383.py http://<HEDEF_IP> 80
```

### C / C++ Exploitleri (`.c`)
Özellikle çekirdek (Kernel) yetki yükseltme exploit'leri C dilinde yazılır ve derlenmesi gerekir:
```bash
# Linux üzerinde derleme
gcc exploit.c -o exploit

# Hedef sistem 32-bit ise çapraz derleme (Cross-compile)
gcc -m32 exploit.c -o exploit

# Windows hedefler için Linux üzerinde .exe olarak derleme
x86_64-w64-mingw32-gcc exploit.c -o exploit.exe
```

> [!TIP]
> **Nmap Çıktısından Otomatik Arama:** Nmap taramasını `-oX sonuc.xml` parametresiyle kaydettiysen, tek komutla tüm açık servisler için toplu exploit araması yapabilirsin:
> ```bash
> searchsploit --nmap sonuc.xml
> ```