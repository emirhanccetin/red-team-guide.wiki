# 🌐 Web Enumeration (Web Uygulama Derinleştirme)

**Amaç:** Nmap taramasında `80`, `443`, `8080` veya `8443` gibi HTTP/HTTPS portları açık bulunduğunda; sitenin kullandığı altyapıyı, gizli yönetim panellerini, unutulmuş yedek dosyaları ve sanal alan adlarını (Virtual Host) ortaya çıkarmak.

---

## 1. Teknoloji ve WAF (Güvenlik Duvarı) Tespiti

Tarama yapmadan önce karşımızdaki sitenin hangi dilde yazıldığını (PHP, ASP.NET, Node.js), hangi CMS'i (WordPress, Joomla) kullandığını ve önünde bir koruma olup olmadığını anlarız.

```bash
# Sitenin sunucu yazılımını, CMS sürümünü ve kullanılan kütüphaneleri tespit eder
whatweb -v http://<HEDEF_IP>

# Hedef sitenin önünde Cloudflare, ModSecurity gibi bir WAF olup olmadığını kontrol eder
wafw00f http://<HEDEF_IP>
```

> [!TIP]
> **İlk Kontrol Noktaları (Manuel):** Tarayıcıdan veya `curl` ile mutlaka **`/robots.txt`** ve **`/sitemap.xml`** dosyalarına bak. Yöneticilerin arama motorlarından gizlemek istediği `/admin`, `/backup` veya `/secret` dizinleri genellikle `robots.txt` içinde `Disallow:` satırında yazar.
> ```bash
> curl -s http://<HEDEF_IP>/robots.txt
> ```

---

## 2. Gizli Dizin ve Dosya Taraması (Directory Brute-Forcing)

Sitede linki verilmeyen ama sunucuda duran gizli sayfaları ve uzantıları (`.php`, `.bak`, `.zip`, `.txt`) wordlist yardımıyla bulma aşamasıdır.

### Gobuster (Klasik ve Kararlı)
```bash
# Temel dizin ve dosya uzantısı taraması
gobuster dir -u http://<HEDEF_IP> -w /usr/share/wordlists/dirb/common.txt -x php,txt,html,bak -t 40

# SSL sertifika hatası veren HTTPS sitelerinde (-k ile sertifika doğrulamasını atlar)
gobuster dir -u https://<HEDEF_IP> -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -k
```

### Ffuf (Çok Hızlı Fuzzing Aracı)
```bash
# FUZZ kelimesinin yerine wordlist'teki satırları koyarak tarama yapar (-fc 404 ile bulunamayanları gizler)
ffuf -u http://<HEDEF_IP>/FUZZ -w /usr/share/wordlists/dirb/common.txt -fc 404
```

---

## 3. Virtual Host (VHost) Keşfi

Aynı IP adresi üzerinde birden fazla web sitesi barındırılıyor olabilir (Örn: `admin.hedef.htb` veya `dev.hedef.htb`). DNS'te görünmeyen bu alt alan adlarını HTTP `Host` başlığını değiştirerek yakalarız.

```bash
# Subdomain / VHost taraması (-fs ile standart ana sayfa boyutunu filtreleyerek sadece farklı dönenleri gösterir)
ffuf -u [http://hedef.htb](http://hedef.htb) -H "Host: FUZZ.hedef.htb" -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -fs <STANDART_BOYUT>
```

> [!NOTE]
> **HTTP Durum Kodları Ne Anlama Gelir?**
> * **`200 OK`:** Sayfa açık ve erişilebilir.
> * **`301 / 302`:** Yönlendirme var (Genellikle `/admin` dizininin `/login.php`'ye yönlendirdiğini gösterir).
> * **`403 Forbidden`:** Sayfa orada **var** ama yetkin yok (Bypass yöntemleri veya alt dizinleri denenir).

---

## 4. WordPress Özel Taraması (WPScan)

`WhatWeb` çıktısında sitenin WordPress olduğu görülürse doğrudan `wpscan` çalıştırılır:

```bash
# Zafiyetli eklentileri (plugins), temaları ve sistemdeki kullanıcı adlarını listeler
wpscan --url http://<HEDEF_IP> --enumerate u,vp,vt
```