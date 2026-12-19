# İstanbul Senin · Yeniden tasarım

İBB'nin İstanbul Senin uygulamasının Ana Sayfa, Tüm Uygulamalar, kategori ve arama ekranları için Gestalt ilkelerine dayanan yeniden tasarım çalışması: tıklanabilir prototipler, A/B karşılaştırmaları, Senin UI tasarım sistemi, developer handoff ve ölçüm planı.

**HMW:** Arayüzü karışık bulup yine de kullanmaya devam eden kullanıcının, aradığı hizmeti kısa sürede bulma ihtiyacını, hizmetler uygulamanın içinde kayboluyor gerçeğine rağmen nasıl karşılayabiliriz?

## İçerik

| Yol | Ne |
| --- | --- |
| `index.html` | **Güncel prototip (8 Aralık 2026).** 69 uygulama, resmî logolar gömülü, 8 kategori, renkli İstanbul motifli kategori ikonları, Sık kullandıklarım (en çok açılan 8 uygulama, yana kaydırmalı, kendiliğinden sıralanır; yeni kullanıcı "Sık kullanılanlar" ile başlar, masaüstünde fare tekerleğiyle kayar), A–Z listeler, Keşfet'te etkinlik afişleri. Tek dosya, internet olmadan da açılır |
| `sunum/demo-day-sunumu.html` | **Insider One Design Camp Demo Day sunumu (31 Ekim 2026).** 27 slayt (22. slayt jüri geri bildiriminden sonra, 8 Aralık'ta eklendi), görseller ve video gömülü; `E` tuşu düzenleme modunu açar |
| `sunum/demo-day-presentation-en.html` | Aynı sunumun İngilizcesi: slayt metinleri ve konuşmacı notları çevrildi; ekran görüntüleri ve video prototipin İngilizce arayüzünü gösterir |
| `sunum/yeni-ozellikler-reels.mp4` | Yeni özellikler videosu: 1080×1920, 19,9 sn. Prototipten kaydedildi; sentez müzik. 8 Aralık sürümü (Sık kullandıklarım) |
| `sunum/new-features-reels-en.mp4` | Yeni özellikler videosunun İngilizcesi (aynı müzik ve kurgu; yazılar ve uygulama ekranları İngilizce). İngilizce sunuma gömülü |
| `sunum/yeni-ozellikler-reels-demo-day.mp4` | Demo Day'de (31 Ekim) gösterilen favorili sürüm |
| `logo/` | Outsiders takım logosu: `kit/` (SVG, PNG, web ikonları, kullanım sayfası) ve seçim aşamasındaki üç yön |
| `prototip/surumler/` | Önceki sürümler: `v00-ilk-hal` (mevcut uygulama, 23 Eylül 2026 ekran görüntülerinden birebir), `v0-eylul` (ilk prototip), `v1-senin-ui` (Senin UI ve ses tonuna göre), `v1-1-tema-qr` (tema butonu, QR düzeltmesi), `v2-24-ekim` (69 uygulama ve logolar; kısayollar ve yıldız ile), `v3-29-ekim` (Demo Day'de sunulan hal: Favorilerim, en fazla 3, kalp) |
| `ab/` | A/B karşılaştırmaları: `tum-uygulamalar-ab` (yalnızca Tüm Uygulamalar), `metin-odakli-ab`, `enerjik-ab` (B: hızlı işlemler, dolgun renkler) |
| `design-system/senin-ui.html` | Senin UI gezgini: açık ve koyu temada token'lar, 13 bileşen |
| `design-system/kaynak/` | Senin UI kaynak projesi (Vite, vanilla JS). Token'ların tek kaynağı `src/tokens/` |
| `handoff/developer-handoff.docx` | Developer handoff: kararlar, bileşenler, state'ler, uç durumlar, etkileşimler, erişilebilirlik, ölçüm planı, açık sorular, v2 değişiklikleri, 8 Aralık güncellemesi (Sık kullandıklarım) |
| `handoff/olcum-plani.docx` | Ölçüm planı: metrik kartları, ölçüm yöntemi, test görevleri, tracking plan, hipotez |
| `handoff/analiz-ve-aksiyon.docx` | Kullanıcı görüşmesi ile yapay session replay karşılaştırması ve v2 aksiyonu |
| `ikonlar/renkli/` | **Prototipte kullanılan kategori ikonları:** renkli, İstanbul motifli düz set (vapur, Bozdoğan kemeri, Galata, Kız Kulesi…). `svg/` büyük, `svg/kucuk/` ≤32px sürümler; `make.py` hepsini üretir: `python make.py svg index.html` |
| `ikonlar/cizgi`, `ikonlar/izometrik` | Önceki ikon denemeleri (prototipe girmedi) |
| `skills/` | Çalışmada kullanılan Claude skill'leri: `istanbul-senin-tov` (ses tonu), `outsider-design-review` (heuristic review), `outsiders-metric-coach` (ölçüm planı) |

## Çalıştırma

HTML dosyalarını tarayıcıda açman yeterli. Masaüstünde telefon çerçevesi içinde, 760 px'in altındaki ekranlarda tam ekran görünür.

Tasarım sistemi kaynağı için:

```bash
cd design-system/kaynak
npm install
npm run dev
```

## Notlar

- Developer handoff'un canlı hali claude.ai'deki belgede. `developer-handoff.docx` 29 Ekim 2026 dışa aktarımı (başında "29 Ekim 2026 güncellemesi" tablosu ve "Arama: bilinen sorunlar" bölümü var); 8 Aralık 2026'da "Sık kullandıklarım" güncellemesi eklendi. `olcum-plani.docx` aynı tarihte event'ler için güncellendi; `analiz-ve-aksiyon.docx` 25 Ekim 2026'dan.
- **8 Aralık 2026 · jüri geri bildirimi:** Favorilerim'in 3 uygulaması az bulundu, "Favori ekle" hücresi boşuna yer kaplıyordu, dolunca önce silmek gerekiyordu. Favorileme kaldırıldı; yerine açılış sayısına göre kendiliğinden sıralanan Sık kullandıklarım geldi.
- Yapay session replay'ler tahmindir, veri değildir. Aksiyonlar yalnızca gerçek kullanıcıyla doğrulanan bulgulara dayanır.

## Kaynaklar ve haklar

Uygulama adları ve logoları [istanbulsenin.istanbul/uygulamalarimiz](https://istanbulsenin.istanbul/uygulamalarimiz/) sayfasından alındı. Keşfet'teki etkinlik afişleri İBB etkinlik duyurularından alındı. Logolar, afişler ve İstanbul Senin markası İstanbul Büyükşehir Belediyesi'ne ve hak sahiplerine aittir; bu repo yalnızca tasarım çalışması içindir.
