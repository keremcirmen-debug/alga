# Ürün Raporu — İlk Gelir Kapısı ÖNERİSİ: Sınır Ötesi Gümrük & CBAM Uyum Denetimi

**Kim için:** Sistemi ticari olarak temsil edecek, mühendis olmayan ortak.
**Ne için:** "Ne inşa ediyoruz"u değil, **"ilk parayı nereden almayı öneriyoruz"u** anlatmak.
**Tarih:** 27 Temmuz 2026 · **Kapsam düzeltmesi:** 11 Ağustos 2026 (Bible v0.20) · **Kaynak:** Bible v0.8.5 + R50 Faz 7 Kapstone Sentezi
**İlişki:** `SISTEM_GENEL_BAKIS.md` sistemin ne olduğunu ve kimlere hitap ettiğini anlatır. **Bu belge onun üzerine gelen, tek bir iş koluna dair ticari katmandır.** İkisi çelişirse `COMPANY_BIBLE.md` geçerlidir.

> ### ⚠️ Bu belgenin sınırı — önce bunu oku
>
> **CBAM sistemin kimliği değil, önerilen ilk kapısıdır.** Faz 7'de altı aday iş kolu ekonomik olarak tarandı ve CBAM **paranın en erken geleceği yer** olduğu için seçildi — sistemin "aslında bu iş için yapılmış olması" nedeniyle değil.
>
> Sistem, işi *kanıt okuyup savunulabilir bir bulgu üretmek* olan **her yerde** çalışacak şekilde kuruldu: nicel fonların araştırma masaları, spor kulüplerinin izleme ve performans analizi, şirket içi analiz/strateji departmanları, gazetecilik, danışmanlık, düzenleyici kurumlar, araştırma birimleri — ve klasik kurumsal kararlar. **Bu liste açık uçludur** (bkz. `SISTEM_GENEL_BAKIS.md` §1b).
>
> Ortağa düşen kural: **sistemi anlatırken §1b'yi anlat, CBAM'i teklif ederken bu belgeyi kullan.** Sistemi bir gümrük ürünü gibi tanıtmak, ürünü yanlış tarif etmektir.
>
> **Değişmeyen uyarı:** bu rapor bir satış vaadi değil, **savunulabilir bir ticari plan**dır. Bir müşteriye bugün hazır bir ürün gibi anlatılırsa program biter.

---

## 1. Tek paragrafta: ilk olarak ne satmayı öneriyoruz

Türkiye'den Avrupa'ya ihracat yapan sanayi şirketlerine, her sevkiyat partisi için **AB CBAM (Sınırda Karbon Düzenleme Mekanizması) uyumluluğunu ispatlayan, imzalı ve denetlenebilir bir sertifika** satacağız. Sertifika, şirketin zaten devlete gönderdiği e-Fatura, e-İrsaliye, GTİP beyanı ve MERSİS kayıtlarından otomatik üretilir; sistem doğrulayamadığı bir noktada sertifika vermez, **"bu partide şu bilgi eksik" der.** İhracatçının aldığı şey bir rapor değil, **AB gümrüğüne karşı savunulabilir bir belge**dir.

---

## 2. Neden bu iş — beş ayrı gerekçe aynı yeri gösteriyor

Faz 7'de altı aday iş kolu ekonomik olarak tarandı. CBAM üçünde birden zirvede çıktı ve dördüncü bir nedenle seçildi.

**1. Kararın değeri yüksek, sıklığı düşük — bizim ekonomimizin tam ortası.**
Uyumsuz tek bir ihracat partisi, AB tarafında **15.000–250.000 dolar** arası vergi yükü, ceza ve sevkiyat gecikmesi riski taşıyor. Bizim sertifika ücretimiz **parti başına 150–300 dolar** — yani korunan değerin **%2'sinden azı.** Bu, satış konuşmasında tartışma bitiren orandır.

**2. Verinin %80'i zaten makine okunur.**
e-Fatura ve e-İrsaliye UBL-TR formatında XML, GTİP tarife beyanı yapılandırılmış, MERSİS'ten tedarikçi sahiplik zinciri çekilebiliyor. Bu verilerin **yapay zekâ çıkarım maliyeti sıfır** — doğrudan sicile giriyor. Yapay zekâya sadece menşe şahadetnamesi ve konşimento ekleri gibi serbest metinler için ihtiyaç var.

**3. Zamanlaması regülasyon tarafından belirlenmiş.**
AB CBAM kesin rejimi **tarihli bir yasal takvimle** yürürlüğe giriyor; Ticaret Bakanlığı'nın yeşil dönüşüm mevzuatı aynı yöne bakıyor. Bu, "keşke olsa" değil **"olmak zorunda"** kategorisinde bir ihtiyaç. Müşteriyi ikna etmek zorunda değiliz; müşterinin bir tarihi var.

**4. "Bilmiyorum" demek burada avantaj.**
Diğer alanlarda çekimserliğimiz savunulması gereken bir zayıflık. Burada değil: bir ihracatçı, AB limanında el konulacak yanlış bir uygunluk beyanı yerine **"bu parti için doğrulayamadım"** demeyi tercih eder. Ürünün en tartışmalı özelliği, bu dikeyde satış argümanına dönüşüyor.

**5. Satın alma yolu kısa.**
Alıcı: orta-büyük sanayi ihracatçısı (otomotiv yan sanayi, çelik, tekstil, kimya) ve lojistik entegratörleri. Doğrudan B2B, **3–6 ay satış döngüsü.** Karşılaştırma: tier-1 banka veya bakanlık satın alması yıllarla ölçülür. İlk gelir için bankayı beklemeyiz.

---

## 3. Alıcı kim — tek bir kişiyi hedefliyoruz

**Persona: İhracat Uyum Müdürü**, Almanya'ya ihracat yapan tier-1 Türk otomotiv yan sanayi üreticisinde.

Bu kişinin bugünkü hali: CBAM raporlamasını Excel ve danışman faturasıyla yürütüyor, verinin doğruluğundan kişisel olarak sorumlu, ve bir hata AB gümrüğünde ortaya çıktığında savunacak belgesi yok. Ona sattığımız şey yazılım değil, **imzasının arkasında duran bir kayıt.**

**Ortağın ilk görüşmede soracağı üç soru:**
1. CBAM raporlamasını bugün kim yapıyor, kaç saat sürüyor, ne kadar ödüyorsunuz?
2. Bir partide veri eksik çıktığında ne oluyor — kim karar veriyor, nasıl belgeliyorsunuz?
3. AB tarafından bir itiraz geldiğinde geriye dönüp "o gün elimizde ne vardı" sorusunu cevaplayabiliyor musunuz?

Üçüncü soru bizim ürünümüzü tarif eder. Cevap "hayır"sa görüşme başlamıştır.

---

## 4. Birim ekonomi — sayılarla

| Kalem | Değer | Notu |
|---|---|---|
| Karar (sertifika) başına işlem maliyetimiz | **~8,80 $** | Yapılandırılmış veri baypası dahil hesaplandı |
| Sertifika ücreti | **150–300 $** | Korunan riskin %2'sinden azı |
| Müşterinin parti başına risk maruziyeti | **15.000–250.000 $** | Vergi + ceza + gecikme |
| ABD baz senaryosuna göre net maliyet | **−%55** | Türkiye'nin zorunlu dijital altyapısı sayesinde |

**Bu tablo ürünün ticari tezidir:** maliyetimiz Amerika'da aynı işi yapacak bir rakipten yarı yarıya düşük, çünkü rakip aynı veriyi PDF'ten okumak zorunda, biz XML'den alıyoruz.

### Türkiye'nin matematiği: bir aleyhte, iki lehte

**Aleyhte:** Türkçe metin, aynı içerik için İngilizceden **1,68–1,94 kat fazla token** harcıyor. Yapay zekâ maliyeti dolar bazlı olduğu için serbest metin işleme maliyetimiz yaklaşık iki katı.

**Lehte 1 — işgücü:** İstanbul'da nitelikli bilgi mühendisi saati **25–35 $**, ABD teknoloji merkezlerinde 100–140 $. **%70–75 daha ucuz.**

**Lehte 2 ve asıl kaldıraç — zorunlu yapılandırılmış devlet altyapısı:** GİB e-Fatura / e-Arşiv / e-İrsaliye / e-Defter, MERSİS, KAP, EKAP, MEDULA. Karara esas bilginin **%75–80'i** bu kanallardan yapılandırılmış geliyor ve **yapay zekâ çıkarımını tamamen atlıyor.**

**Net sonuç:** yapılandırılmış oranı %70'in üzerindeki işlerde **%48–55 maliyet avantajı**; %30'un altındaki işlerde **%35–64 dezavantaj.** Bu yüzden iş seçimi keyfi değil, aritmetik.

---

## 5. Hangi işler açık, hangileri kapalı — ezberlenecek tablo

**Önce sınırı: bu tablo taranan altı adayı gösterir, sistemin çalışabileceği işlerin tamamını değil.** Fon araştırma masaları, spor analizi, gazetecilik, şirket içi analiz birimleri gibi alanlar bu taramaya hiç girmedi — dışlandıkları için değil, Faz 7'nin sorusu "para en erken nereden gelir" olduğu için. Yeni bir aday geldiğinde aynı üç sütuna bakılır.

| İş kolu | Karar değeri | Yapılandırılmış veri | Net maliyet | Durum |
|---|---|---|---|---|
| **Sınır ötesi gümrük & CBAM denetimi** | 15.000–250.000 $ | **%80** | **−%55** | ✅ **ÖNERİLEN İLK KAPI** |
| **Ticari kredi tahsisi** | 50.000–500.000 $ | **%75** | **−%48** | ✅ Açık — ikinci sırada |
| **SGK / MEDULA ödeyici denetimi** | 2.000–50.000 $ | **%75** | **−%42** | ✅ Açık — hacimli, tek alıcı |
| Regülasyon uyum izleme | 5.000–20.000 $ | %30 | **+%35** | ❌ Dışlandı |
| M&A veri odası incelemesi | 10.000–100.000 $ | %15 | **+%64** | ❌ Dışlandı |
| Gerçek zamanlı endüstriyel kontrol | < 500 $ | %0 | — | ❌ Dışlandı (gecikme) |

> **Kapanan tartışma:** M&A dikeyi konusundaki iki büyüklük mertebelik anlaşmazlık **kapandı — M&A resmen reddedildi** (RJ-036). Veri odası okumak Türkçe token çarpanı altında marjı yok ediyor. Ortaklık/kontrol grafiği kurmak (MERSİS'ten, ucuz) ise zaten kredi tahsisi paketinin içinde kalıyor. Artık ilk dikey sorusu açık değil.

> **Gerçek zamanlı kontrolün neden dışlandığı önemli:** maliyet yüzünden değil, **gecikme ve kayıt hacmi** yüzünden. Yani "ucuzlarsak yaparız" değil, **yapısal olarak bizim işimiz değil.** Bir müşteri fabrika otomasyonu isterse hayır demeliyiz.

---

## 6. Bu bir platform mu, danışmanlık mı — şirketin değerini belirleyen soru

Bir yatırımcının soracağı asıl soru: ikinci müşteri birinci kadar pahalıya mı mal oluyor?

Yeni bir sektörü sisteme tanıtmanın maliyeti ölçüldü:

| Sıra | Mühendislik | İstanbul maliyeti | ABD maliyeti | Neden düşüyor |
|---|---|---|---|---|
| 1. alan paketi | 1.600 saat | **48.000 $** | 192.000 $ | Sıfırdan: ontoloji, GİB/MERSİS adaptörleri, temel kurallar |
| 2. alan paketi | 850 saat | **25.500 $** | 102.000 $ | −%47: bağlantılar ve finansal yapılar yeniden kullanılıyor |
| 3. alan paketi | 520 saat | **15.600 $** | 62.400 $ | −%38: UBL-TR ayrıştırma ve açıklama yapıları hazır |
| 5+ alan paketi | 450 saat | **~13.500 $** | 54.000 $ | **Asimptotik taban — toplam %72 azalma** |

> **Bu tablo bizim bütçemiz değil — yanlış okunmaya çok müsait, o yüzden açıkça yazıyorum.** Buradaki rakamlar **ticari kalitede** bir paketin, işe alınmış bilgi mühendisi saatiyle fiyatlandırılmış hâli. İşlevi bir yatırımcıya *"ikinci sektör birincinin yarısına mal oluyor"* diyebilmek. **Bizim yakın vadeli harcama planımız değil, ve o parayı kimseden aramıyoruz.** Bugünkü gerçek kaynağımız §7'de.

**Kapsam açısından bu tablonun asıl anlamı:** sistemin ucunun açık bırakılabilmesinin nedeni tam olarak bu eğridir. Yeni bir alan eklemek **kodu değiştirmek değil, bir alan paketi yazmak** demek — ve o paket her seferinde daha ucuza yazılıyor. Bir spor kulübü ya da bir fon araştırma masası, sisteme yeni bir ürün olarak değil, **yeni bir paket** olarak girer. *(Uyarı: bu maliyet eğrisi, o alanın motorun sahip olduğu akıl yürütme tipleriyle çözülebildiği varsayımına dayanır — hukuk alanında bu varsayım tutmadı ve motora yeni bir tip eklemek gerekti. Yani ucuz olan paket yazımı; yeni bir akıl yürütme tipi gerekirse fiyat bu tablonun dışına çıkar.)*

**Yorum:** Maliyet sıfıra gitmiyor, **13.500 dolarlık bir tabana oturuyor** — sözlük bakımı ve sektöre özel kural yazımı hiçbir zaman tamamen ortadan kalkmıyor. Ama 48.000'den 13.500'e inen bir eğri **platform eğrisidir**, danışmanlık eğrisi değil. Türkiye'nin zorunlu standart şemaları (UBL-TR, e-Defter) bu yeniden kullanımı mümkün kılan şey.

*(Not: tablodaki sıralama araştırma belgesinde CBAM'i üçüncü sırada modellemiş; ilk dikey kararı sonradan CBAM'e döndü. Rakamların taşıdığı bilgi **eğrinin şekli**dir — hangi paketin ilk yazıldığından bağımsız olarak birinci paket ~48.000 $, beşinci ~13.500 $.)*

---

## 7. İlk inşa: en dar dilim

Tüm ürünü inşa etmiyoruz. **Mimariyi en hızlı çürütecek tek dilimi** inşa ediyoruz.

**Girdi:** 1 adet UBL-TR e-Fatura XML, 1 adet e-İrsaliye XML, 2 alt kademe tedarikçi için MERSİS sahiplik kaydı, 1 adet serbest metin (PDF) alüminyum menşe beyanı.

**Karar:** Bu ihracat partisi AB CBAM Ek-III karbon yoğunluk eşiklerini karşılıyor mu, ve Türk ihracat vergi kredisine uygun mu?

**Çıktı:** İmzalı uygunluk sertifikası — ya da hangi bilginin eksik olduğunu söyleyen gerekçeli bir ret.

**Ne zaman "yanıldık" diyeceğiz — önceden yazılı kriterler:**
1. Üç kademeli tedarik zinciri üzerinden çıkarım **1,5 saniyeyi aşarsa** → ölçeklenme varsayımımız çürük.
2. Türkçe çözümleyici menşe beyanındaki tedarikçi rollerini **karıştırırsa** → dilbilgisel avantaj iddiamız çürük.
3. Türk vergi kredisi kuralları ile AB CBAM kuralları çakıştığında sistem **çözemezse** → çok alanlı çalışma iddiamız çürük.

### Bu dilim gerçekte neye mal oluyor

**Ortağın bilmesi gereken en önemli operasyonel gerçek: bu proje sıfır bütçeyle yürüyor ve dilim için buna ihtiyacı da yok.**

Gereken her bileşenin ücretsiz karşılığı var: RDF deposu (Oxigraph), matematiksel çözücü (Z3), mantık çözücü (clingo), ontoloji sınıflandırıcı (ELK, HermiT), ve Türkçe çözümleyici — **onu zaten kendimiz yazdık.** UBL-TR örnek belgeleri GİB'de, CBAM Ek-III yayımlanmış AB mevzuatı. **Nakit maliyet: birkaç dolarlık yapay zekâ çağrısı.** Geri kalanı zaman.

Tek pürüz, çıkarım motorunun (Vadalog) açık kaynak olmaması — akademik erişim istenecek; gelmezse ücretsiz bir alternatifle devam edilir ve **bunun neyi test edilmemiş bıraktığı sonuçlara yazılır.**

**Kapsam dışı, açıkça:** güvenli bölge (TEE) mimarisi ve egemen bulut barındırma. Google Cloud'un bir defalık ~300 $ kredisiyle bunun **küçük ölçekli bir ölçümü** yapılabilir, ama gerçek dağıtım koşullarında değil. Yani bu iki iddia çürütülmüş olmayacak — **test edilmemiş kalacak, ve öyle beyan edilecek.**

**Kaybımız sanıldığından az:** mimarinin özgün kısmı mantıkta ve mantığın tamamı bedava test edilebiliyor. Güvenli bölge ödünç alınmış bir bileşen.

**Bu üç kriterin önceden yazılmış olması ürünün en ciddi tarafıdır.** Kendi tezimizi çürütecek testi kendimiz tanımladık. Bir yatırımcı görüşmesinde bu, hazırlıklı olmanın kanıtıdır.

---

## 8. NE İDDİA EDEBİLİRİZ / NE EDEMEYİZ

**Raporun en önemli bölümü budur ve hiçbir düzenlemede kısaltılmaz.**

> **Kendi güven notumuz: %88.** Kapstone araştırması, mimari çekirdeğin beş ayrı uygulama alanında sınandıktan sonra **yapılandırılmış veriyle beslendiğinde** dayanıklı olduğunu tespit etti ve kendine bu notu verdi. **En zayıf halka olarak kendi belirlediği yer:** belirsizliği ve çelişkiyi temsil eden matematiksel model (Dunn Görüş Dörtyüzlüsü) — programın en az doğrulanmış teorik bileşeni, ve aynı zamanda §9'daki 6. riskin saldırı yüzeyi. Bir yatırımcı "en zayıf noktanız ne" diye sorarsa **cevap budur ve önceden hazırdır.**

### ✅ Söyleyebileceklerimiz

- "Her sertifikanın gerekçe zinciri kalıcı kaydedilir ve yıllar sonra aynı şekilde yeniden üretilebilir."
- "Sistem, doğrulayamadığı bir iddiayı sicile geçirmeden durdurur ve neyi doğrulayamadığını söyler."
- "Doğrulama katmanı yapay zekâ kullanmaz; kural tabanlıdır, tekrarlanabilirdir, denetçiye gösterilebilir."
- "Kararın hangi bilgiye dayandığı, o bilginin **ne zaman öğrenildiğiyle birlikte** sorgulanabilir."
- "Türkiye'nin zorunlu dijital altyapısı sayesinde bu iş tipinde maliyetimiz batılı muadillerinden yaklaşık yarı yarıya düşük."
- "Açıklama, ispatın sadık bir özetidir; sistem aleyhte kanıtı gizleyen bir özet **üretemez**."
- "Türkçe metinde 'kim kimi' bilgisi ek olarak taşındığı için, rol tespitini olasılıklı bir modele sormadan yapabiliyoruz."

### ❌ Asla söyleyemeyeceklerimiz

| Söylenmemesi gereken | Neden |
|---|---|
| "Hata yapmaz / %100 doğru" | Ölçüldü: görmediği örneklerde 6'da 1. Yanlış kabul mümkün. |
| "Yapay zekâ halüsinasyonunu ortadan kaldırır" | Model yine uydurur. İddiamız uydurmanın **sicile geçmeden** yakalanmasıdır — o da kısmen. |
| **"KVKK / GDPR uyumludur"** | **Açık hukuki sorun.** Silme yükümlülüğü ile BDDK/VUK'un 10 yıllık, İYUK'un 10–30 yıllık yeniden üretilebilirlik zorunluluğu çelişiyor. **Avukat görüşü alınmadan uyum vaadi verilemez.** |
| "Her sektörde çalışır" | Hukuk ve bilimsel çıkarım, çekirdeğin sahip olmadığı iki ayrı akıl yürütme türü gerektirdi. |
| "Gerçek zamanlı karar verir" | Hayır — gecikme ve kayıt hacmi yapısal olarak engelliyor. |
| "Tüm belgelerinizi okur" | Hayır — bütçeye göre en ilgili kanıtı okur ve **neyi okumadığını beyan eder**. |
| "AB gümrüğü bu sertifikayı tanır" | **Henüz hiçbir otorite nezdinde akredite değiliz.** Sertifika teknik olarak doğrulanabilir; hukuken tanınırlığı ayrı bir iştir. |
| "Ürünümüz hazır / demo verebiliriz" | **Kod yok.** |

---

## 9. Dürüst riskler — ciddi bir alıcı bunları soracak

**1. Kural düzenleme performans uçurumu (kritik, çözülmemiş).**
Sistemin kural motorunda küçük bir kural değişikliği, saniyenin altında çalışan bir sorguyu üstel sürelere çıkarabiliyor. Bu, bizim tezimize en yakın tarihsel örnek olan LogicBlox şirketini batıran üç sebepten biri. **Biz daha fazla açıktayız,** çünkü tasarımımız kural yazımını sektör analistine veriyor. Kural derleyicisine statik karmaşıklık denetimi eklenmesi planlandı, henüz yapılmadı.

**2. Kur uyumsuzluğu (finansal, yüksek).**
Yapay zekâ maliyetlerimiz **dolar**, gelirimiz **TL**. Kur hareketi doğrudan marjımızı yiyor. Tasarımdaki savunmamız şu: yapılandırılmış veri oranı yüksek işlere odaklanarak dolar bazlı maliyeti mümkün olduğunca sıfıra indirmek. **CBAM'in %80 yapılandırılmış olması bu riskin de en iyi cevabıdır** — dikey seçimimiz aynı anda kur riskini de düşürüyor.

**3. Devlet altyapısına bağımlılık (operasyonel, yüksek).**
Ekonomimiz GİB/MERSİS erişimine dayanıyor; erişim şartları değişirse doğrudan etkileniriz. Savunma: canlı devlet API'sine bağlanmak yerine **müşterinin kendi ERP'sinden çıkardığı standart UBL-TR/e-Defter XML'ini** okuyoruz. Böylece bağımlılık formata kalıyor, bir kuruma değil.

**4. KVKK–BDDK çelişkisi (hukuki, çözülmemiş).**
Yukarıda. Çözümü teknik değil hukuki. Mimari iki ayrı denetim sınıfı destekleyecek şekilde tasarlandı (finansal kayıtlar için tam yeniden üretilebilirlik, kişisel veri için sertifika doğrulamalı denetim), ama **hangi sınıfın KVKK'yı karşıladığını bir avukat söylemeli.** CBAM dikeyinin avantajı: kişisel veri yoğunluğu düşük, bu yüzden riski en az taşıyan giriş noktası.

**5. Evrensellik iddiasının aşınması (orta).**
"Tek platform her karar alanına hizmet eder" iddiası test edildi. Beş alandan **ikisi** çekirdeğin sahip olmadığı bir akıl yürütme türü istedi (hukukta istisnalar, bilimde varsayım üretimi). Mimari çökmedi — bunu karşılayacak şekilde kuruluydu — ama **sayaç sıfırdan ikiye çıktı.** Her yeni alan bir motor eklerse "evrensel platform" değil, "çekirdek + büyüyen motor listesi" oluruz. Bu farklı bir şirket demektir. Yeni motor eklenmesi artık yönetim onayına bağlandı.

**6. Kasıtlı çekimserliğe saldırı (orta, çözülmemiş).**
Kötü niyetli bir taraf, sisteme bilerek çelişkili ve belirsiz veri akıtarak sistemi sürekli "karar veremiyorum" durumuna sokabilir — yani güvenlik özelliğimizi bir hizmet kesintisi silahına çevirebilir. Kaynak itibarına göre ağırlıklandırma planlandı, henüz yapılmadı.

**7. Uygulama kapasitesi — ve bu artık en olası başarısızlık sebebi.**
Yedi araştırma fazından sonra mimarinin riskleri büyük ölçüde *bilinen ve adı konmuş* durumda. Asıl açık sessizce başka yere kaydı: **tasarlanan şey ile bir-iki kişinin ücretsiz inşa edebileceği şey arasındaki fark.** Ticari CBAM paketi ~1.600 mühendislik saati; haftada 20 saatle bu ~18 ay. Bu bir tasarım hatası değil, ama **28 Temmuz 2026 öncesinde yazılmış her planın fonlanmış bir ekip varsaydığı** anlamına geliyor. Kural: her adım saat cinsinden ölçülecek ve **çürütücü dilimin ticari pakete doğru büyümesine izin verilmeyecek.** 18 ay süren bir çürütme testi tek işinde başarısız olmuştur.

**8. Ölçülmemiş sayı kaldı.**
Türkçe çözümleyicinin **%25 çekimserlik** öngörüsü hâlâ **tahmin.** Kendi ölçtüğümüz kısım (kelime düzeyinde belirsizlik) çok daha düşük çıktı (%0–5), ama cümle düzeyindeki iki kaynak — belirtisiz nesne ve özne düşürme — **gerçek bir Türkçe kurumsal metin derlemi olmadan ölçülemez.** Müşteriye ölçüm gibi sunulmamalı.

---

## 10. Yol haritası — sıralama gerekçesiyle

**Şimdi (araştırma kapanışı):** Faz 7 son belgesi geldi. Kalan iş: Bible'a entegrasyon ve faz mimari incelemesi.

**Paranın nereden geleceği — özsermayeden değil.** Ticari paketin 48.000 dolarını biriktirmeye çalışmak yanlış hamle. Sıra şu: **dilimi bedavaya yap → çalışan dilim + bu doküman iziyle hibe başvurusu → ticari paket.** Türkiye'de bu profile uygun yol TÜBİTAK 1512 (BiGG) ve KOSGEB Ar-Ge destekleri; erken aşama teknoloji girişimlerinden istedikleri şey tam olarak elimizde olan şey — gerekçelendirilmiş teknik doküman, önceden yazılmış çürütme kriterleri, pazar analizi. *(Güncel tutarları ve çağrı takvimini ortağın doğrulamalı; bizde güncel rakam yok.)*

**Sonra (ilk inşa):** §7'deki dar dilim. Uygulamaya geçiş için kapatılması gereken altı kapı tanımlı — en kritikleri: doğrulama kapısının **tasarımını görmemiş 50 gerçek ihracat partisinde** sıfır rol hatasıyla çalışması, ve hesaplamanın güvenli bölge bellek sınırına sığması.

**Sonrası (ikinci dikey):** **Ticari kredi tahsisi.** Neden ikinci: %75 yapılandırılmış, −%48 maliyet, karar değeri 50.000–500.000 $, ve CBAM'de kurulan MERSİS/e-Defter bağlantılarını doğrudan devralıyor — **maliyeti 48.000'den 25.500 dolara düşüren şey tam olarak bu.** Ama alıcısı banka; satış döngüsü uzun. Bu yüzden ikinci, birinci değil.

**Üçüncü aday:** SGK/MEDULA ödeyici denetimi. Hacim çok yüksek, veri %75 yapılandırılmış — ama **tek bir hâkim alıcı** var. Az sayıda, çok büyük satış demek; ayrı bir ticari strateji gerektirir.

**Sıralama burada bitmiyor — ve kapanmış bir liste değil.** Yukarıdaki üçü, *bugünkü kaynakla en hızlı gelir* ölçütüne göre dizildi. Sistemin hitap ettiği alan bundan geniş (`SISTEM_GENEL_BAKIS.md` §1b): fon araştırma masaları, spor kulüpleri, şirket içi analiz departmanları, gazetecilik, danışmanlık. Bunlar sıraya bilerek alınmadı, çünkü sıralamayı belirleyen soru "sistem burada işe yarar mı" değil, **"ilk paraya en hızlı nereden ulaşırız"**. İkisi karıştırılmamalı. Yeni bir alan öne geçmek isterse ölçüt aynıdır: verinin ne kadarı makine okunur, aynı kanıt kaç soruya hizmet ediyor, yanılmanın bedeli ne.

### Yurt dışı: sıralamayı pazarlama değil, dilbilgisi belirliyor

Bu, ürünün en sık yanlış anlaşılacak stratejik kararı: **Amerika'ya en son gideceğiz, ve bu bir çekingenlik değil.**

Sistemin doğrulama zinciri, "kim kimi" bilgisinin **ek olarak** taşındığı dillerde kural tabanlı kalabiliyor. Kelime sırasına dayanan dillerde bu bilgiyi çıkarmak için eğitilmiş istatistiksel bir bileşen gerekiyor — yani doğrulama zincirinin **içine** olasılıklı bir parça girmek zorunda kalıyor, ki bu tam olarak satmadığımız şey. Sıralama buradan çıkıyor:

1. **Türkiye** — hem dil hem zorunlu dijital altyapı avantajı bir arada.
2. **Ek yapılı diller** — Türk cumhuriyetleri, Macarca, Fince, Lehçe, Çekçe, Almanca. Doğrulama mekanizması buralara **olduğu gibi** taşınıyor.
3. **İngilizce pazarlar** — en son, ve ancak olasılıklı ayrıştırmanın doğrulanabilirlik seviyesine çıkması hâlinde.

**Satış konuşmasındaki karşılığı:** "Ürünümüz Türkiye'de çalıştıktan sonra Amerika'ya taşınacak" değil; **"ürünümüz mimari nedenlerle bu dillerde daha sağlam çalışıyor, o yüzden büyüme yönümüz batı değil doğu ve orta Avrupa."** İkincisi doğru ve daha güçlü bir hikâye.

---

## 11. Ortağın bu ay yapabileceği en değerli üç şey

1. **Üç ihracatçıyla konuş** (otomotiv yan sanayi, çelik, tekstil). Tek soru: CBAM raporlamasına bugün kim, kaç saat, ne kadar ödeyerek bakıyor? Bizim maliyet modelimiz sağlam; **eksik olan gelir tarafı** ve fiyat aralığımız (150–300 $) bu görüşmelerle ya doğrulanacak ya düzeltilecek.

2. **Bir gümrük müşavirliği veya lojistik entegratörüyle görüş.** Bunlar potansiyel müşteri değil, potansiyel **kanal**. Yüzlerce ihracatçıya tek sözleşmeyle ulaşmanın yolu buradan geçiyor.

3. **Bir KVKK avukatı bul.** Somut soru: "Şifreleme anahtarını imha ederek verinin geri getirilemez hale getirilmesi, KVKK'nın silme yükümlülüğünü karşılar mı — ve bu, VUK/BDDK'nın 10 yıllık saklama yükümlülüğüyle nasıl bağdaşır?" **İsimli Kurul kararlarına dayalı bir görüş istiyoruz**, genel yorum değil. Bu soru kapanmadan regüle sektöre satış yapılamaz.

---

## 12. Terimler — tek satırlık karşılıkları

| Terim | Ne demek |
|---|---|
| **CBAM** | AB'nin sınırda karbon vergisi mekanizması; ihracatçıdan karbon yoğunluğu beyanı ister |
| **UBL-TR** | Türkiye'de e-fatura/e-irsaliyenin zorunlu standart XML formatı |
| **GTİP** | Gümrük tarife istatistik pozisyonu — ürünün gümrük kodu |
| **MERSİS** | Merkezî ticaret sicil sistemi; şirket sahiplik ve yetki yapısı |
| **Sicil / ledger** | Hiçbir şeyin silinmediği ana kayıt defteri |
| **Ekle-yalnızca** | Düzeltme, üzerine yazarak değil yeni kayıt ekleyerek yapılır |
| **Çift zamanlı** | "Olay ne zaman oldu" ile "biz ne zaman öğrendik" ayrı tutulur |
| **Sertifika** | Bir iddianın doğrulama kapısından geçtiğini gösteren imzalı mühür |
| **Çekimserlik** | Sistemin "doğrulayamadım" demesi — hata değil, tasarım |
| **Alan paketi** | Bir sektörü sisteme tanıtan, kod değil **veri** olan tanım kümesi |
| **Yapılandırılmış veri oranı** | Bir kararın kaçta kaçının makine okunur kaynaktan geldiği — kârlılığımızı bu belirliyor |

---

*Kaynak: `COMPANY_BIBLE.md` v0.8.5 ve `research/R50-phase7-capstone.md`. Sistemin nasıl çalıştığı için `SISTEM_GENEL_BAKIS.md`. Çelişki halinde Bible esastır.*
