# ⚽ Pro Futbol

Pro Futbol, **PeerJS (WebRTC P2P)** ve **Firebase** yedek altyapısıyla çalışan, gerçek zamanlı çok oyunculu tarayıcı futbol oyunudur.

---

## ⚠️ Lisans ve Kullanım Koşulları (Kısıtlı Açık Kaynak)

Bu proje **açık kaynaklıdır (source-available / restricted)**; kaynak kodları incelenebilir, öğrenilebilir ve kişisel kullanım için çatallanabilir (fork). Ancak aşağıdaki **katı kısıtlamalara** tabidir:

* **Ticari Kullanım Yasaktır (Non-Commercial):** Kodun, varlıkların veya oyun mantığının tamamı ya da bir bölümü yazılı izin olmadan ticari amaçla satılamaz, reklamla gelir elde etmek için yayınlanamaz veya ücretli bir ürüne dahil edilemez.
* **Atıf Zorunluluğu:** Projeyi paylaşan, tanıtan veya fork eden her çalışma, orijinal **Pro Futbol** projesine ve geliştiricisine açıkça atıfta bulunmalıdır.
* **Aynı Koşullarla Paylaşım (ShareAlike):** Bu koddan türetilen tüm değiştirilmiş sürümler aynı kısıtlayıcı koşullar altında açık kaynak olarak tutulmak zorundadır.
* **Firebase ve Sunucu Kullanımı:** Kendi kopyanızı (fork) yayınlarken **kendi Firebase projenizi ve yapılandırmanızı** kullanmalısınız. Orijinal oyunun veritabanına, eşleşme odalarına veya PeerJS sinyalleşme altyapısına yetkisiz erişim ve istek göndermek kesinlikle yasaktır.

---

## 🎮 Temel Özellikler

* **Düşük Gecikmeli P2P Ağ:** Çoklu STUN sunucuları (Google, Twilio, Cloudflare) ve otomatik yeniden bağlanma (auto-reconnect) desteği.
* **Hızlı Firebase Yedek Modu:** Doğrudan P2P kurulamayan ağlarda (CGNAT/mobil veri) otomatik devreye giren 60 ms senkronizasyonlu fallback sistemi.
* **Turnuva ve Eşleşme Sistemi:** Aynı anda gelen davetleri otomatik eşleştiren ve çoklu (3+ oyuncu) çakışmaları engelleyen maç kilidi (`isArenaMatchLocked`).
* **Ödül ve Mağaza:** 50 top ve 50 ekipman olmak üzere 100 öğeli mağaza; lig ve kupa bazlı ödül dağılımı.

---

## 🤝 Katkıda Bulunma

Hata bildirimleri ve iyileştirme önerileri için **Issue** veya **Pull Request** açabilirsiniz. Gönderilen tüm katkılar yukarıdaki lisans koşullarını kabul etmiş sayılır.

---

## 📌 Sorumluluk Reddi

Bu yazılım **"olduğu gibi" (as-is)** sunulmaktadır; herhangi bir garanti içermez. Kullanımdan doğabilecek veri kaybı veya bağlantı sorunlarından geliştirici sorumlu tutulamaz.
