# 🕵️ Pasif Keşif ve OSINT (Passive Reconnaissance)

**Amaç:** Hedef sisteme doğrudan hiçbir ağ paketi göndermeden (iz bırakmadan), internet üzerindeki açık kaynaklardan alan adı, alt alan adı (subdomain), IP adresi ve teknoloji bilgisi toplamak.

---

## 1. Alan Adı ve DNS İstihbaratı

Bir hedefin hangi sunucularda barındığını ve mail/isim sunucularını tespit etmek için ilk atılan adımlardır.

```bash
# Alan adının kayıt sahibini, kayıt tarihini ve Name Server (NS) bilgilerini gösterir
whois hedefsite.com

# Hedefin IP adresini (A kaydı) sorgular
nslookup hedefsite.com

# Tüm DNS kayıtlarını (A, AAAA, MX, NS, TXT) detaylı döker
dig hedefsite.com ANY +noall +answer
```

---

## 2. Alt Alan Adı (Subdomain) Keşfi

Ana domain (`hedefsite.com`) genellikle çok iyi korunur; ancak unutulmuş test veya geliştirme alt alan adları (`dev.hedefsite.com`, `test.hedefsite.com`, `vpn.hedefsite.com`) sızma testlerinde en zayıf halkadır.

### Terminal Araçları (Pasif Kaynaklardan Çeker)
```bash
# Subfinder ile pasif kaynaklardan hızlı subdomain bulma
subfinder -d hedefsite.com -silent

# Assetfinder ile ilişkili tüm alt alan adlarını listeleme
assetfinder --subs-only hedefsite.com
```

### Web Tabanlı Pasif Kaynaklar
* **crt.sh:** SSL/TLS sertifika şeffaflık kayıtlarından hedefe ait tüm alt alan adlarını listeler (`%.hedefsite.com` şeklinde aranır).
* **Shodan (`shodan.io`):** İnternete açık sunucuları, açık portları ve servis banner'larını hedefe dokunmadan gösterir (Örn: `hostname:"hedefsite.com"` veya `org:"Kurum Adı"`).
* **Wayback Machine (`web.archive.org`):** Hedef sitenin geçmiş yıllardaki arşivlenmiş sayfalarını ve eski dizin yapılarını inceler.

---

## 3. Hızlı Google Dorking Referansı

Arama motoru indekslerinde unutulmuş hassas dosya ve panelleri yakalamak için temel operatörler:

| Operatör | Kullanım Amacı | Örnek Sorgu |
| :--- | :--- | :--- |
| `site:` | Aramayı sadece hedef domain ile sınırlar | `site:hedefsite.com` |
| `filetype:` / `ext:` | Belirli uzantıdaki dosyaları (PDF, SQL, LOG, ENV) bulur | `site:hedefsite.com ext:sql \| ext:env \| ext:log` |
| `inurl:` | URL adresinde kritik kelimeler geçen sayfaları getirir | `site:hedefsite.com inurl:admin \| inurl:login` |
| `intitle:` | Açık kalmış dizin listelemelerini (Directory Listing) yakalar | `site:hedefsite.com intitle:"index of"` |

> [!TIP]
> **Saha İpucu:** Pasif keşif aşamasında bulduğun tüm subdomain'leri `subdomains.txt` adlı bir dosyada topla. Aktif tarama aşamasına geçtiğinde bu listeyi doğrudan Nmap veya HTTPX aracına vererek sadece canlı olanları ayıklayabilirsin.