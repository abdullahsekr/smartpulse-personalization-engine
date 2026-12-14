# SmartPulse — Müşteri Segmentasyonu ve Kampanya Önizleme Prototipi

E-ticaret sitelerinde tüm kullanıcılara aynı indirimi göstermek yerine, anlık davranış sinyallerine göre dönüşüm ihtimalini puanlayan ve kanala özel kampanya metni oluşturan tek sayfalık bir simülasyon arayüzü.

## Ne Yapar?
Kullanıcı panelinden girilen değişkenlere göre arka planda ağırlıklı bir dönüşüm skoru hesaplar ve ziyaretçiyi dört segmentten birine atar:

- **Girdi Parametreleri:** Sepet tutarı, son 30 gündeki ziyaret sayısı, ilgilenilen kategori ve ödeme adımında sepet terk etme durumu.
- **Puanlama Mantığı:** Taban puan üzerine sepet tutarı (maks. +35), ziyaret sıklığı (maks. +25) ve sepet terk sinyali (+18) ağırlıkları eklenerek %99 tavanıyla dönüşüm eğilimi hesaplanır.
- **Segmentler:** *VIP Sadık Müşteri*, *Sepet Terk Eden*, *Yüksek Potansiyel* ve *Yeni Ziyaretçi*.
- **Kanal Çıktısı:** Seçilen kanala (WhatsApp, Web Push veya Site İçi Banner) göre teklif metnini ve tahmini ROAS çarpanını anlık günceller.

## Çalıştırma
Herhangi bir kurulum veya paket yüklemesi gerektirmez:
1. Repoyu indirin veya `index.html` dosyasını açın.
2. Dosyayı doğrudan tarayıcıda çalıştırarak sol paneldeki değerlerle farklı senaryoları test edin.
