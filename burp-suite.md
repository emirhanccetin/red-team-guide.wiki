# 🕷️ Burp Suite Kullanımı ve Web Proxy Mantığı

**Amaç:** Tarayıcı ile web sunucusu arasına girerek (Man-in-the-Middle) giden-gelen tüm HTTP/HTTPS paketlerini yakalamak, incelemek, değiştirmek ve otomatize saldırılar düzenlemek.

---

## 1. Temel Kurulum (Proxy & Sertifika)
* **Dinleme Adresi:** `Proxy -> Proxy Settings` altında varsayılan olarak `127.0.0.1:8080` aktiftir.
* **Tarayıcı Ayarı:** Firefox'ta **FoxyProxy** eklentisi ile `127.0.0.1:8080` profili seçilir.
* **HTTPS Sertifikası:** SSL hatası almamak için Proxy açıkken tarayıcıdan `http://burpsuite` adresine gidip **CA Certificate** indirilir ve tarayıcı ayarlarından *Authorities (Sertifika Yetkilileri)* kısmına içe aktarılır.

---

## 2. En Çok Kullanılan Burp Suite Sekmeleri

| Sekme | Kısayol | Ne İşe Yarar? |
| :--- | :--- | :--- |
| **Proxy (Intercept)** | - | Tarayıcıdan çıkan isteği havada dondurur; parametreleri veya başlıkları değiştirip `Forward` ile sunucuya iletmeni sağlar. |
| **HTTP History** | - | Gezindiğin tüm sayfaların arka planda attığı GET/POST isteklerini ve sunucu yanıtlarını kronolojik listeler. |
| **Repeater** | `Ctrl + R` | Yakaladığın bir isteği defalarca manuel olarak düzenleyip (`SQLi`, `XSS`, `IDOR` testleri için) tekrar tekrar göndermeni sağlar. |
| **Intruder** | `Ctrl + I` | Bir parametrenin yerine wordlist koyarak otomatik Brute-Force veya Fuzzing yapar (Community sürümünde hız kısıtlıdır). |
| **Decoder** | `Ctrl + Shift + B` | Yakalanan Base64, URL, HTML veya Hex kodlu verileri tek tıkla çözer veya şifreler. |

---

## 3. Saha İpuçları (Pratik Kullanım)

* **IDOR (Yetkisiz Erişim) Testi:** Kendi profiline girerken giden istekte `?user_id=105` parametresi görüyorsan, isteği **Repeater (`Ctrl + R`)** sekmesine atıp `105` yerine `104` veya `1` yazarak başka kullanıcıların verilerine erişip erişemediğini kontrol et.
* **İstemci Taraflı Kısıtlamaları Aşma:** Tarayıcıda pasif (tıklanamayan) butonlar veya karakter sınırı varsa hiç uğraşma; isteği **Intercept** ile yakala ve doğrudan ham HTTP paketinin içindeki veriyi değiştir.
* **Cookie & JWT Analizi:** Oturum açtıktan sonra `Cookie` veya `Authorization: Bearer` başlığındaki değerleri kopyalayıp **Decoder** sekmesinde çözerek içinde kullanıcı rolü (`role=user`) gibi manipüle edilebilir alanlar olup olmadığına bak.