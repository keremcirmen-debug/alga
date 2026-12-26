# Karar Zekâsı Platformu — Sistem Genel Bakışı

**Kim için:** Sistemi ticari olarak temsil edecek, mühendis olmayan bir ortak.
**Amaç:** Ne inşa ettiğimizi, neden zor olduğunu, kime satılabileceğini ve **neyi vaat edemeyeceğimizi** tek okumada anlatmak.
**Tarih:** 25 Temmuz 2026 · **Kapsam güncellemesi:** 11 Ağustos 2026 · **Durum:** Bible v0.20.
**Uyarı:** Bu belge `COMPANY_BIBLE.md`'nin sadeleştirilmiş özetidir. Çeliştiklerinde **Bible geçerlidir**.

> **En baştan net olsun: program tasarım aşamasını tamamladı, inşa aşaması bilinçli olarak kapıya bağlı.** Yedi araştırma fazı bitti, dokuz atılabilir teknik deney koşuldu, mimari kararların tamamı gerekçesiyle kayıtlı. Kod yazımı tesadüfen değil, **kural gereği** başlamadı: mimari oturmadan inşaya geçilmesi yasak (ADR-100 kapı koşulları). Bu belge "bugün ne satıyoruz"u değil, **"neyi inşa etmeyi hedefliyoruz ve iddiamız neye dayanıyor"u** anlatır. Hedeflenen ilk gelir kapısı CBAM’dir ve ekonomisi hesaplanmıştır. Bir müşteriye bugün hazırmış gibi anlatılırsa program biter — anlatılacak şey hazır ürün değil, **savunulabilir plan**dır.

---

## 1. Tek paragrafta

Bir **doğrulanmış araştırma ve analiz motoru** kuruyoruz. Sisteme belge, veri, kayıt girer; makine bunlardan bir bulgu *önerir*, kurallardan oluşan bir kapı bu bulguyu kaynağa karşı *doğrular*, ve doğrulanan her şey silinmeyen bir deftere gerekçesiyle *yazılır*. Sistem cevabı sadece üretmez; **cevabı ispatıyla birlikte verir**, ispatlayamadığında **"bilmiyorum" der**, ve ürettiği her bulguyu yıllar sonra aynı biçimde yeniden üretebilir. Büyük ve geri dönülmesi zor kurumsal kararlar — şirket satın alma, büyük kredi onayı, tedarik zinciri kurulumu — bunun **bir kullanım biçimidir**, tamamı değil.

---

## 1b. Kapsam: bu bir "karar ürünü" değil, bir motor

**Sistemin ürettiği temel birim bir karar değil, bir iddiadır: kaynağına bağlanmış, kural kapısından geçmiş, sonradan yeniden üretilebilen bir bulgu.** Bu birimin nerede kullanıldığı bize bağlı değil, alıcıya bağlı.

Bu yüzden hedef kitle şu kalıba uyan **herkes**tir: *işi kanıt okuyup savunulabilir bir sonuç üretmek olan*. Örneğin:

- **Nicel fonlar ve piyasa araştırma masaları** — kurum kayıtları, bildirimler, sahiplik zincirleri, tarihsel veri üzerinde çalışan analiz. (Bu yön zaten var: Bible'ın `borsa/` eki bu iş kolunu ayrı tutuyor.)
- **Spor kulüpleri** — oyuncu izleme, transfer değerlendirmesi, performans ve sakatlık geçmişi analizi; "bu kararı neye dayanarak verdik" sorusunun kulüp yönetimine cevaplanması.
- **Şirket içi analiz, strateji ve araştırma departmanları** — kendi verisi üzerinde tekrar tekrar soru soran birimler.
- **Araştırmacı gazetecilik ve veri gazeteciliği** — iddianın kaynağa bağlı olması zorunlu olan alan.
- **Danışmanlıklar, düzenleyici kurumlar, akademik ve endüstriyel araştırma birimleri.**
- **Kurumsal kararlar** — bankalar, holdingler, sanayi; yukarıda anlatılan klasik kullanım.

**Bu liste kapalı değil, açıktır.** Sistem bir sektöre göre değil, bir işin şekline göre kurgulandı. Sonraki her alan, kod değil **veri** olan bir "alan paketi" ile ekleniyor (§11).

**Ama kapsamın açık olması bir vaat değildir — iki sınırı yanında taşır:**

1. **Ekonomik filtre değişmedi.** Sistem, kanıtın **yapılandırılmış**, **birden çok soru için tekrar tekrar kullanılabilir** ve **yanılmanın pahalı** olduğu yerde kârlıdır. Bu bir sektör filtresi değil, bir iş şekli filtresi — ve reddedilen işler (veri odası okuma, gerçek zamanlı kontrol döngüleri) sektör oldukları için değil **ölçülmüş ekonomileri tutmadığı** için reddedildi. Kapsamın açılması onları geri getirmez.
2. **Her yeni alan motora yeni bir akıl yürütme tipi dayatabilir.** İlk denenen alanda (hukuk) tam olarak bu oldu. Yani "her alanda çalışır" **hâlâ söylenemez.** Doğru cümle şudur: *mimari yeni alan eklemek üzere kuruldu, ama her alan test edilmeden sayılmaz.*

---

## 2. Çözdüğümüz problem

Bugün ciddi analiz ve araştırma işi iki tür araçla yapılıyor ve ikisi de bahis yükseldiğinde yetmiyor. (Aşağıda "karar" diyoruz; aynısı bir yatırım tezinin, bir transfer raporunun, bir haberin ya da bir bilimsel bulgunun arkasındaki iş için de geçerli.)

**Klasik iş zekâsı ve raporlama.** Geçmişi gösterir, geleceği söylemez, "neden" sorusuna cevap vermez. Bir grafiğe bakıp yatırım kararı vermek zorunda kalırsınız.

**Büyük dil modeli sarmalayıcıları (LLM wrapper).** Akıcı, hızlı, ikna edici — ve **denetlenemez**. Model kaynakta olmayan bir şeyi uydurduğunda bunu size söyleyecek bir mekanizma yoktur. Bir denetçi "bu kararı neye dayandırdınız" diye sorduğunda elinizde bir sohbet geçmişi vardır, gerekçe değil.

İkisinin ortak açığı aynı: **hesap verilebilirlik**. Kararın 3 yıl sonra denetlenmesi gerektiğinde, o gün elde hangi bilginin olduğunu, hangi kuralın uygulandığını ve sonucun neden o olduğunu kimse yeniden kuramaz.

Biz bu açığı kapatan bir altyapı kuruyoruz. Ve şunu bilerek yapıyoruz: **bu, her karar için gerekli değil.** Ucuz ve sık kararlar için fazla pahalıyız (bkz. §7). Pazarımız, yanlış çıkması pahalıya patlayan, seyrek alınan kararlar.

---

## 3. Sistem nasıl çalışıyor — bir belgenin karara dönüşme hikâyesi

Sistemi dört katman olarak düşün. Her katman bir öncekinden **doğrulanarak** beslenir.

**1. İÇERİK — "ne yazıyor"**
Bir sözleşme, bir KAP açıklaması, bir e-fatura sisteme girer. Metin **hiç değiştirilmeden**, parmak izi (kriptografik özet) alınarak saklanır. Bu ilk kural: kaynağa asla dokunulmaz.

**2. VARLIK — "kimden bahsediyor"**
Metindeki "Anadolu Yatırım", sicilde kayıtlı gerçek tüzel kişiye bağlanır. Bağlanamıyorsa — mesela "Seattle merkezli o perakendeci" gibi belirsiz bir ifadeyse — sistem **bunu uydurmaz**, "çözümlenmemiş referans" olarak işaretler. Bu, ölçülmüş bir hatadan sonra eklenen bir mekanizma.

**3. İDDİA — "ne söylüyor"**
"Alfa Holding, Anadolu Yatırım'ı devraldı" gibi yapılandırılmış bir iddia üretilir. **Burası sistemin kalbi**: iddiayı yapay zekâ önerir, ama kabul edip etmemeye **kural motoru** karar verir (§4).

**4. KARAR — "ne yapmalı"**
Doğrulanmış iddialar üzerinde optimizasyon, senaryo, tahmin ve oyun teorisi motorları çalışır. Çıkan karar, kaydın **üzerine yazılmaz** — yeni bir kayıt olarak eklenir.

### Kaydın kendisi: noter defteri mantığı

Sicil **ekle-yalnızca**. Hiçbir şey silinmez, hiçbir şey değiştirilmez. Bir hata düzeltilecekse eskisinin üzeri çizilmez; **yeni bir kayıt eklenir ve ikisi de görünür kalır.** Tapu sicili gibi.

Buna bir de **çift zaman** ekliyoruz — pazarlamada anlatması en kolay ve en etkileyici özelliklerden biri:

- **Geçerlilik zamanı:** olay gerçekte ne zaman oldu?
- **İşlem zamanı:** biz bunu ne zaman öğrendik?

İkisi ayrı tutulunca şu soru cevaplanabilir hale gelir: *"2023 Mart'ında bu krediyi onaylarken elimizde hangi bilgi vardı?"* Sonradan öğrenilen hiçbir şey o sorgunun cevabını kirletmez. **Bir denetçi için bu, tartışmayı bitiren özelliktir.** Ve bunu Türkiye'de test ettik: enflasyon muhasebesi (TMS-29) geçmiş rakamları yeniden ifade ettiğinde bile, 2026'daki bir BDDK denetimi 2023 kararını o günkü haliyle görebiliyor.

---

## 4. Merkezî fikir: makine önerir, kural doğrular

Programın altı fazdır ayakta duran ana fikri bu. Kısaca:

> **Yapay zekâ bir organdır, iskelet değildir.**

Yapay zekâ modeli metni okur ve bir iddia **önerir**. Ama o iddia sicile girmeden önce, **hiç yapay zekâ kullanmayan**, tamamen kurallara dayalı bir kapıdan geçer. Kapı sorar: bu iddia kaynakta gerçekten var mı? Öne sürülen ilişki bu cümlenin kurduğu ilişki mi? Bahsedilen taraflar sicilde çözümlenebiliyor mu? Yüzde, tarih, tutar tutuyor mu?

Geçemezse iddia **reddedilir veya askıya alınır** — ve bu bir hata değil, tasarımın çalışmasıdır.

**Neden bu kadar önemli:** kapı hiç model çağırmadığı için (a) maliyeti sıfıra yakın, (b) her seferinde aynı sonucu verir, (c) denetçiye "işte kural, işte uygulanışı" diye gösterilebilir. Modeli yarın değiştirsek de kapı aynı kapıdır.

**Benzetme:** yapay zekâ gümrükte beyanname dolduran acente; kural motoru beyannameyi kontrol eden gümrük memuru. Memur acenteye güvenmez, **evrağa bakar.** Ve memurun kural kitabı herkese açıktır.

### Bunun ölçülmüş sınırı — pazarlamanın bilmesi şart

Bu mekanizmanın **çalıştığını** iki ayrı sağlayıcıyla test ettik: kapı gerçekten sıfır model çağrısı yapıyor, gerçekten deterministik. **Ama yeterli olmadığını da ölçtük.** Kapıyı kendi tasarım örnekleri üzerinde denediğimizde 17/17 doğru sonuç verdi; **daha önce hiç görmediği 6 örnekte 1/6.**

Bulunan iki yeni hata tipi de güvensiz tarafa düşüyordu — sistem yanlış iddiayı reddetmek yerine **kabul ediyordu**:
- **Rol tersine dönmesi:** "A, B tarafından satın alındı" cümlesinden "A, B'yi satın aldı" çıkarımı tüm kontrollerden geçiyordu. Kapı *hangi ilişkinin* iddia edildiğini doğruluyor, *kimin hangi rolde olduğunu* hiç doğrulamıyordu.
- **Kapsam körlüğü:** "%12 hissesini satın aldı" cümlesinden "satın aldı" çıkarımı geçiyordu.

Bunları çözmek üzerine çalışıyoruz (§5'teki Türkçe avantajı ve yeni kapsam kuralları) — ama **bugün itibarıyla sistem yanlış kabul yapabilir ve bunu biliyoruz.** Bir müşteriye "hata yapmaz" denemez.

---

## 5. Neden kopyalanması zor — savunulabilirlik

Dört maddede, satış konuşmasında kullanılabilecek haliyle:

**1. Kayıt yapısının kendisi.** Ekle-yalnızca + çift zamanlı + kriptografik imzalı sicil sonradan eklenebilen bir özellik değil, en baştan böyle kurulmayı gerektirir. Rakip bir ürün "denetlenebilirlik" modülü ekleyemez; mimarisini baştan yazması gerekir.

**2. Doğrulama kapısı.** Sektörün geri kalanı "modeli daha iyi modelle kontrol edelim" yolunda ilerliyor. Bu yol pahalı, yavaş ve yine denetlenemez. Bizim kapımız kural tabanlı; maliyeti yok ve savunulabilir.

**3. Türkçenin dilbilgisel avantajı — beklenmedik ve gerçek.** İngilizcede "kim kimi satın aldı" bilgisi **kelime sırasında** taşınır, bu yüzden çıkarmak için eğitilmiş istatistiksel bir ayrıştırıcı gerekir — yani doğrulama zincirinin içine yine olasılıklı bir bileşen girer. Türkçede bu bilgi **ek olarak** taşınır:

> "Northwind, **Fabrikam'ı** satın aldı." · "**Fabrikam'ı** Northwind satın aldı."

İki cümle de aynı şeyi söyler; **-ı** eki hedefi her ikisinde de işaretler. Bu ek, tamamen kurallara dayalı bir çözümleyiciyle okunabiliyor. Yani **ticari nedenlerle seçtiğimiz pazar, teknik olarak en derin problemimizi hafifletiyor.** Bu, ürünün Türkiye'de İngilizce konuşan pazarlardan *daha sağlam* çalıştığı anlamına geliyor — ve doğal büyüme yönünü de gösteriyor: benzer ek yapısına sahip diller.
*(Dürüstlük notu: bu mekanizmanın yaklaşık %25 oranında "emin olamadım" diyeceğini öngörüyoruz, ve bu oran **henüz ölçülmedi** — ölçecek deneyi tasarladık.)*

**4. Türkiye'nin zorunlu dijital altyapısı.** Bkz. §6 — bu, hem maliyet hem de savunma avantajı.

---

## 6. Türkiye stratejisi ve arkasındaki matematik

Programı Türkiye/İstanbul odaklı kurmamızın nedeni sadece burada olmamız değil. Rakamlar burada farklı çalışıyor.

**Aleyhimize olan:** Türkçe metin, aynı içeriği ifade etmek için İngilizceden **1,85–1,94 kat daha fazla token** harcıyor (ölçüldü, beş farklı tokenizer üzerinde). Yapay zekâ maliyeti dolar bazlı olduğu için **çıkarım maliyetimiz yaklaşık iki katı.**

**Lehimize olan iki şey:**

**(a) İşgücü.** Alan modeli yazımı, kural bakımı ve analist inceleme saatleri TL bazlı. İstanbul'da nitelikli mühendis/uzman saati **25–35 dolar**, ABD'de 100–140 dolar. İnsan emeği maliyetimiz **%70-75 daha düşük.**

**(b) Ve asıl kaldıraç: zorunlu yapılandırılmış devlet altyapısı.** Türkiye'de ticari verinin çok büyük kısmı zaten **makine okunur** halde ve zorunlu: GİB e-Fatura / e-Arşiv / e-İrsaliye / e-Defter, MERSİS ticaret sicili, KAP açıklamaları, EKAP kamu ihaleleri, UYAP ve Yargıtay kararları, TÜİK, MEDULA.

**Yapılandırılmış veri, yapay zekâ çıkarımını tamamen atlar.** Doğrudan sicile aktarılır, token maliyeti sıfırdır. Yani en büyük maliyet kalemimiz, ABD'de olmayan bir şekilde **kökünden budanıyor.** Bu avantajın Amerika'da bir muadili yok.

### Sonuç: hangi işler açık, hangileri kapalı

Bu, ortağın ezberlemesi gereken tablo. Sol sütun ne kadar yüksekse iş o kadar bizim işimiz. **Tablo bir örnek kümesidir, tam liste değil** — yeni bir iş kolu geldiğinde (bir fonun araştırma masası, bir kulübün analiz birimi) sorulacak soru aynıdır: *verinin ne kadarı zaten makine okunur, ve aynı kanıt kaç soruya hizmet ediyor?*

| Karar tipi | Yapılandırılmış veri payı | Maliyet etkisi | Durum |
|---|---|---|---|
| **Tedarik zinciri denetimi** (e-Fatura/e-İrsaliye) | %80 | **−55%** | ✅ **Açık, yüksek marj** |
| **Ticari kredi tahsisi** (e-Defter, MERSİS) | %75 | **−48%** | ✅ **Açık, yüksek marj** |
| M&A hukuki durum tespiti (veri odası) | %15 | +64% | ❌ Ekonomik değil |
| Regülasyon uyum izleme (iç yazışma ağırlıklı) | %30 | +35% | ❌ Çok yüksek değer yoksa hayır |

Birim maliyet, insan inceleme süresi dahil bağımsız olarak da hesaplandı:

- **Tedarik zinciri denetimi:** karar başına ~$8,80 maliyet, ~$120 ücret → marjın %7'si
- **Ticari kredi tahsisi:** karar başına ~$13,20 maliyet, ~$350 ücret → marjın %4'ü

**Bu iki iş, bugün itibarıyla en savunulabilir giriş noktalarımız.**

> **Açık bir tartışma var, kapatmadan ilerlemiyoruz:** İki farklı araştırma belgesi M&A işinin değeri konusunda **iki büyüklük mertebesi** farklı sonuca vardı (biri karar başına $210 diyor ve dışlıyor, diğeri $5M–$500M işlem değeri varsayıp birincil hedef yapıyor). Kısmen uzlaştı — *ortaklık/kontrol grafiğini kurmak* MERSİS'ten ucuz, *veri odasını okumak* pahalı, ve "M&A" ikisini birden paketliyor. Ama ücret sorusu açık. **İlk dikey seçilmeden bu kapanacak.**

---

## 7. Kime satılır

Ekonominin dayattığı profil net ve **sektörden bağımsız**: *bulgunun yanlış çıkması pahalı olmalı, kanıt yapılandırılmış olmalı, ve aynı kanıt birden çok soruya hizmet etmeli.* Bu üçü tuttuğu her yerde satılır. §1b'deki liste bu yüzden açık uçlu.

Bugün en yakın duran adaylar:

- **Bankalar** — kurumsal kredi tahsisi, karşı taraf riski (BDDK model yönetişimi zaten denetlenebilirlik istiyor; bizim doğal müttefikimiz)
- **Holdingler** — iştirakler arası sermaye tahsisi, ortaklık/kontrol yapısı çözümü
- **Büyük sanayi/ihracatçı** — tedarikçi denetimi, tedarik zinciri riski, sınırda karbon uyumu
- **Nicel fonlar ve araştırma masaları** — kurum kayıtları ve bildirimler üzerinde tekrar eden analiz; aynı kanıt tabanı yüzlerce soruya hizmet ettiği için birim maliyet en hızlı burada düşer
- **Spor kulüpleri ve analiz departmanları** — izleme, transfer ve performans değerlendirmesi; kararın gerekçesinin yönetime karşı savunulması
- **Gazetecilik, danışmanlık, araştırma birimleri** — iddiayı kaynağa bağlama zorunluluğu işin kendisi olan alanlar
- **Kamu / düzenleyici kurumlar** — idari kararların gerekçelendirilmesi

**Satmayacağımız yerler — bunlar sektör değil, iş şekli:** yüksek frekanslı işlem ve gerçek zamanlı kontrol döngüleri (gecikme ve kayıt hacmi nedeniyle, maliyet nedeniyle değil), perakende kredi skorlama, günlük operasyonel otomasyon, "her belgeyi okuyan asistan". Bunlar maliyet modelimize aykırı ve teklif edilirse batarız. Dikkat: bir fona satmak, **fonun araştırma tarafına** satmaktır — işlem tarafına değil.

**Rekabet karşısındaki asıl konum:** rakip, denetimsiz bir LLM sarmalayıcısıyla gelip **%100 tamamlama oranı** vaat edecek. Biz zaman zaman "doğrulayamadım" diyeceğiz. Bunu bir zayıflık gibi savunmaya çalışma — **çerçeveyi değiştir**: onların ürünü %100 cevap veriyor çünkü emin olmadığında uyduruyor ve bunu size söylemiyor. Bizimki, hukuken savunulamayacak bir taahhüdün altına imza attırmadan önce duruyor. **Bir bankacıya, bir hukukçuya ve bir denetçiye satılan şey budur.**

---

## 8. NE İDDİA EDEBİLİRİZ / NE EDEMEYİZ

**Bu bölüm belgenin en önemli kısmı.** Programın tüm değeri dürüstlük disiplininde; yanlış bir vaat hem müşteriyi hem programı yakar.

### ✅ Söyleyebileceklerimiz

- "Her kararın gerekçe zinciri kalıcı olarak kaydedilir ve yıllar sonra aynı şekilde yeniden üretilebilir."
- "Sistem, doğrulayamadığı bir iddiayı sicile geçirmeden durdurur."
- "Doğrulama katmanı yapay zekâ kullanmaz; kural tabanlıdır, tekrarlanabilirdir ve denetçiye gösterilebilir."
- "Kararın hangi bilgiye dayandığı, o bilginin ne zaman öğrenildiğiyle birlikte sorgulanabilir."
- "Sistem emin olmadığında bunu açıkça söyler."
- "Türkiye'nin zorunlu dijital altyapısı sayesinde belirli iş tiplerinde maliyetimiz batılı muadillerinden anlamlı ölçüde düşük."
- "Açıklama, ispatın sadık bir özeti olmak zorundadır; sistem, aleyhte kanıtı gizleyen bir özet üretemez." *(Bu mekanik olarak zorlanıyor — güçlü ve doğru bir iddia.)*

### ❌ Asla söyleyemeyeceklerimiz

| Söylenmemesi gereken | Neden |
|---|---|
| "Hata yapmaz / %100 doğru" | Ölçtük: görmediği örneklerde 6'da 1. Yanlış kabul yapabiliyor. |
| "Yapay zekâ halüsinasyonunu ortadan kaldırır" | Model yine uydurur. İddiamız uydurmanın **sicile geçmeden** yakalanmasıdır — ve bu da **kısmen**. |
| "KVKK / GDPR uyumludur" | **Açık hukuki sorun.** Silme yükümlülüğü ile BDDK/VUK'un 10 yıllık, İYUK'un 10–30 yıllık yeniden üretilebilirlik zorunluluğu **çelişiyor** ve hiçbir teknik şema ikisini birden karşılamıyor. Avukat görüşü alınmadan uyum vaadi verilemez. |
| "Her sektörde çalışır" | Hukuk alanı motorun sahip olmadığı bir akıl yürütme türü gerektirdi. Her alanın yeni bir motor istemesi ihtimali açık bir risk. |
| "Gerçek zamanlı karar verir" | Hayır. Yüksek değerli, seyrek kararlar için. |
| "Tüm belgelerinizi okur" | Hayır — bütçeye göre en ilgili kanıtı okur ve **neyi okumadığını beyan eder**. |
| "Ürünümüz hazır / demo verebiliriz" | **Kod yok.** Araştırma aşamasındayız. |

---

## 9. Dürüst riskler

Bir yatırımcı ya da ciddi bir müşteri bunları soracak; hazırlıksız yakalanmaktansa önden söylemek daha iyi.

**1. Evrensellik iddiası aşınabilir.** "Tek platform her karar alanına hizmet eder" iddiasını test ettik ve **ilk denenen alan (hukuk) motorun sahip olmadığı bir akıl yürütme türü istedi.** Mimari bunu karşılayacak şekilde kuruluydu, yani çökmedi — ama her alan bir motor eklerse "evrensel platform" değil "çekirdek + büyüyen motor yığını" olur. Bu farklı bir şirket demektir. Kalan dört alanda sayacağız.

**2. Doğrulama kapısı tam sembolik kalamayabilir.** Türkçede çözdük gibi görünüyor (§5), ama İngilizce ve benzeri dillerde doğrulama zincirine eğitilmiş bir bileşen girmek zorunda kalabilir — bu da denetlenebilirlik iddiasını zayıflatır. **Yurt dışına açılırken bu risk geri gelir.**

**3. KVKK–BDDK çelişkisi.** Yukarıda. Hukuki, teknik değil. Çözülmeden regüle sektöre satış yapılamaz.

**4. Ekonomik tavan.** Yaklaşık 100.000 belgenin üstünde, düşük/orta değerli kararlar için sistem ekonomik değil. Bu bir hata değil, yapısal: her belgeyi işlemek para tutuyor, kararın değeri ise belge sayısıyla artmıyor.

**5. Ölçülmemiş sayılar.** Bazı kritik rakamlar (Türkçe çözümleyicinin %25 çekimserlik oranı, kural ayrıştırılabilirlik oranı) henüz **tahmin**, ölçüm değil. Deneyleri tasarlandı. Müşteriye ölçüm gibi sunulmamalı.

---

## 10. Neredeyiz, sırada ne var

**Tamamlanan:** Yedi araştırma fazı — temeller, bilgi temsili, araştırma motoru, akıl yürütme çekirdeği, karar zekâsı, altyapı, ve şu an süren uygulama katmanları. Dokuz teknik deney koşuldu; dördü bizim kendi varsayımlarımızı çürüttü ve mimariyi değiştirdi.

**Şu an:** Faz 7, Dalga 2 tamamlandı. Beş uygulama alanından üçü incelendi (insan arayüzü, finans, hukuk); sağlık, bilimsel keşif ve operasyon sırada.

**Uygulamaya geçiş için kapatılması gereken kapılar:**
1. Doğrulama kapısının, tasarımını görmemiş bağımsız bir test setinde çalıştığının gösterilmesi
2. Kural ayrıştırılabilirlik denetimi
3. KVKK–BDDK çelişkisinin hukuken çözülmesi
4. İlk dikeyin seçilmesi ve uçtan uca en dar dilimin inşası

**Ortağın bugün yapabileceği en değerli şey:** tedarik zinciri denetimi ve kurumsal kredi tahsisi alanlarında, gerçek kurumların bu kararlar için **bugün ne kadar ödediğini** ve süreci kimin sahiplendiğini öğrenmek. Elimizdeki maliyet modeli sağlam; eksik olan gelir tarafı, ve §6'daki açık tartışma tam olarak bu yüzden kapanmıyor.

---

## 11. Duyacağın terimler — tek satırlık karşılıkları

| Terim | Ne demek |
|---|---|
| **Sicil / ledger** | Hiçbir şeyin silinmediği ana kayıt defteri |
| **Ekle-yalnızca (append-only)** | Düzeltme, üzerine yazarak değil yeni kayıt ekleyerek yapılır |
| **Çift zamanlı (bitemporal)** | "Olay ne zaman oldu" ile "biz ne zaman öğrendik" ayrı tutulur |
| **Sertifika** | Bir iddianın doğrulama kapısından geçtiğini gösteren imzalı mühür |
| **Organ / iskelet** | Organ = değiştirilebilir yapay zekâ modeli · İskelet = değişmeyen kural motoru |
| **Çekimserlik (abstention)** | Sistemin "doğrulayamadım" demesi — hata değil, tasarım |
| **İspat ağacı** | Bir sonucun hangi kanıt ve kurallardan türediğinin haritası |
| **Ontoloji** | Sistemin "şirket", "yükümlülük", "sahiplik" gibi kavramları tanımladığı sözlük |
| **Alan paketi (domain pack)** | Bir sektörü sisteme tanıtan, kod değil **veri** olan tanım kümesi |
| **γ-budama** | Bütçeye göre en ilgili kanıtı okuyup gerisini atlama — ve neyi atladığını beyan etme |

---

*Bu belgenin kapsam bölümleri (§1, §1b, §2, §6, §7) Bible v0.20 (11 Ağustos 2026) ile güncellendi; geri kalanı v0.8.3'ten türetilmiştir ve §10 dahil bazı bölümler bayattır (Faz 8 tamamlandı, kod yazıldı). Teknik derinlik gerektiğinde `COMPANY_BIBLE.md` esastır. Mühendis düzeyinde anlatım için `SYSTEM_TECHNICAL_OVERVIEW.md` (şu an v0.7.1'de bayat — güncellenmesi gerekiyor).*
