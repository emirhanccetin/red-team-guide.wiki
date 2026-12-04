# 🔴 Red Team & Sızma Testi Saha Rehberi

> [!CAUTION]
> **Yasal Uyarı ve Sorumluluk Reddi (Disclaimer)**
> 
> Bu Wiki'de yer alan tüm teknik bilgiler, komutlar ve metodolojiler **yalnızca eğitim, kişisel gelişim ve yetkili siber güvenlik laboratuvar ortamlarında (Siber Vatan, TryHackMe, Hack The Box, Hackviser vb.)** kullanılmak üzere hazırlanmıştır. İzinsiz sistemlere karşı yapılan her türlü işlem yasa dışıdır ve tüm sorumluluk uygulayıcıya aittir.

---

## 🎯 Rehberin Amacı
Bu saha rehberi; bir sızma testi (Penetration Testing) veya CTF laboratuvarı sürecinde **keşif aşamasından yetki yükseltmeye kadar** izlenen adımları, en sık kullanılan terminal komutlarını ve pratik saha ipuçlarını tek bir merkezde toplamak amacıyla oluşturulmuştur.

---

## 🔄 Sızma Testi Metodolojisi (Akış Şeması)

```mermaid
graph LR
    A[01. Keşif / Recon] --> B[02. Enumeration]
    B --> C[03. Web & Zafiyet Analizi]
    C --> D[04. İstismar / Exploitation]
    D --> E[05. Parola Saldırıları]
    E --> F[06. Yetki Yükseltme / PrivEsc]
```

---

## 🧭 Hızlı Başlangıç
Sağ taraftaki menüyü kullanarak ilgili aşamaya doğrudan geçiş yapabilirsin:

* **Yeni Başlayanlar İçin:** [[ag-protokolleri]] ve [[linux-windows-temelleri]]
* **Tarama & Bilgi Toplama:** [[aktif-tarama-nmap]] ve [[web-enumeration]]
* **Sisteme Sızma & Kabuk:** [[metasploit]] ve [[reverse-shell]]
* **Root / SYSTEM Olma:** [[linux-privesc]] ve [[windows-privesc]]