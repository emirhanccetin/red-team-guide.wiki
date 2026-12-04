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