# 📁 Ağ Servisleri Enumeration (SMB, FTP, SSH, SNMP)

**Amaç:** Web dışındaki açık ağ servislerinin yanlış yapılandırmalarını (anonim giriş, açık dosya paylaşımları, bilgi sızdıran servisler) istismar ederek sisteme sızmak için kritik veri toplamak.

---

## 1. SMB Enumeration (Port 139 / 445)

Windows ve Samba (Linux) dosya paylaşım servisidir. CTF makinelerinde ve kurumsal ağlarda en çok bilgi sızdıran servistir.

### Paylaşımları Listeleme ve Bağlanma
```bash
# Hedef makinedeki paylaşıma açık klasörleri parolasız (-N) listeler
smbclient -L //<HEDEF_IP>/ -N

# Bulunan bir paylaşıma (örn: 'Users' veya 'Public') bağlanma
smbclient //<HEDEF_IP>/Public -N
# Bağlandıktan sonra içeride: 'ls' ile listele, 'get dosya.txt' ile kendi makinene indir.
```

### Otomatik Derinlemesine SMB Taraması
```bash
# Sistemdeki kullanıcı adlarını, grupları, parola politikasını ve paylaşımları döker
enum4linux -a <HEDEF_IP>

# Hangi paylaşımlarda Okuma (READ) veya Yazma (WRITE) yetkimiz olduğunu tablo halinde gösterir
smbmap -H <HEDEF_IP>
```

---

## 2. FTP Enumeration (Port 21)

Dosya transfer protokolüdür. İlk kontrol edilecek şey **Anonymous (Anonim)** girişin açık olup olmadığıdır.

```bash
# Hedef FTP sunucusuna bağlanma (Kullanıcı adına 'anonymous', şifreye boş veya herhangi bir şey yazılır)
ftp <HEDEF_IP>
```

**FTP İçerisinde Kullanılan Temel Komutlar:**
* `ls -la` : Gizli dosyalar dahil dizini listeler.
* `binary` : Dosyaları bozulmadan (özellikle `.zip`, `.exe` veya görselleri) indirmek için aktarım modunu binary yapar.
* `get dosya.zip` : Dosyayı kendi makinene indirir.
* `put shell.php` : Eğer yazma yetkin varsa hedef sunucuya dosya yükler.

---

## 3. SSH Enumeration (Port 22)

Uzaktan güvenli bağlantı servisidir. Doğrudan zafiyet barındırması nadirdir; genellikle diğer servislerden (SMB, FTP, Web) elde edilen kullanıcı adı, parola veya özel anahtar (`id_rsa`) ile giriş için kullanılır.

```bash
# Standart kullanıcı adı ve parola ile bağlanma
ssh kullanici@<HEDEF_IP>

# Ele geçirilen özel SSH anahtarı (Private Key) ile bağlanma (İzin 600 olmak zorundadır!)
chmod 600 id_rsa
ssh -i id_rsa kullanici@<HEDEF_IP>
```

---

## 4. NFS (Network File System - Port 2049)

Linux sistemler arasında dosya paylaşımı sağlar. Yanlış yapılandırılmışsa hedef sunucunun diskini kendi makinene bağlayabilirsin.

```bash
# Hedefte dışarıya paylaşıma açılmış dizinleri gösterir
showmount -e <HEDEF_IP>

# Paylaşılan dizini kendi makinendeki /mnt/hedef klasörüne bağlama (Mount)
sudo mkdir /mnt/hedef
sudo mount -t nfs <HEDEF_IP>:/paylasilan_dizin /mnt/hedef -o nolock
```

---

## 5. SNMP (Port 161 - UDP)

Ağ cihazlarını ve sunucuları izlemek için kullanılır. Varsayılan topluluk adı (`public`) değiştirilmemişse çalışan süreçler ve kullanıcı adları dahil tüm sistem bilgisi çekilebilir.

```bash
# 'public' topluluk adını kullanarak hedefin sistem bilgilerini ve çalışan süreçlerini döker
snmpwalk -v 2c -c public <HEDEF_IP>
```