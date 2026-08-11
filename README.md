# Alga — Doğrulanmış Araştırma ve Analiz Motoru

Bu depo **kod değil, karar kaydıdır.** Yedi araştırma fazı, elli küsur araştırma raporu, sekiz mimari inceleme ve bunlardan çıkan kararların tamamı burada.

## Bu proje ne yapıyor

Sisteme belge, veri ve kayıt girer. Yapay zekâ bunlardan bir bulgu **önerir**, kurallardan oluşan bir kapı bu bulguyu kaynağa karşı **doğrular**, doğrulanan her şey silinmeyen bir deftere gerekçesiyle **yazılır**. Sistem ispatlayamadığında **"bilmiyorum" der**, ve ürettiği her bulguyu yıllar sonra aynı biçimde yeniden üretebilir.

Hedef kitle, işi *kanıt okuyup savunulabilir bir sonuç üretmek* olan herkes: nicel fonların araştırma masaları, spor kulüplerinin analiz birimleri, şirket içi analiz ve strateji departmanları, gazetecilik, danışmanlık, düzenleyici kurumlar, araştırma birimleri, ve yüksek bahisli kurumsal kararlar. **Bu liste açık uçludur.**

## Nereden başlamalı — okuma sırası

| Sıra | Belge | Ne için |
|---|---|---|
| 1 | [SISTEM_GENEL_BAKIS.md](SISTEM_GENEL_BAKIS.md) | Sistemin ne olduğu, sade Türkçe. **Buradan başla.** |
| 2 | [URUN_RAPORU.md](URUN_RAPORU.md) | Önerilen ilk gelir kapısı (CBAM) ve ticari plan |
| 3 | [MANIFESTO.md](MANIFESTO.md) | Projenin çalışma kuralları ve yönetişimi |
| 4 | [COMPANY_BIBLE.md](COMPANY_BIBLE.md) | **Tek doğru kaynak.** Tüm kararlar, açık sorular, riskler, reddedilen fikirler. Uzun. |
| 5 | `ARCHITECTURE_REVIEW_PHASE*.md` | Her fazın sonunda yapılan eleştirel inceleme |
| 6 | `R1..R51-*.md` | Ham araştırma raporları. Referans, baştan sona okunmaz. |

**Çelişki olursa `COMPANY_BIBLE.md` geçerlidir.** Diğer her belge onun bir özetidir.

## Dürüst durum

- **Ortada satılabilir bir ürün yok.** Müşteri yok, demo yok.
- Bu depoda **çalışan kod yok** — sadece belgeler var.
- Bible'da geçen ölçümler (28 milyon kayıt, doğrulama kapısı süreleri) başka bir ortamda yapıldı ve buraya dahil değil.
- Bazı kritik sayılar hâlâ **tahmin**, ölçüm değil. Belgelerde hangisinin hangisi olduğu tek tek işaretli.
- `old wolf mem.txt` iç çalışma notudur: yapılan hataların ve süreç aksaklıklarının açık kaydı. Cilalanmamıştır, bilerek.

## Uyarı

Depo **gizlidir ve gizli kalmalıdır.** İçinde maliyet modeli, fiyatlandırma, iş kolu seçim gerekçeleri ve sistemin zayıf noktaları var.
