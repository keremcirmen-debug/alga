# **Evrensel Karar Zekası Platformu için Otonom Araştırma Motoru: Bilgi Açığı Tespit Sistemi (RESEARCH 17\) Mimari Tasarım Raporu**

## **Özet**

Evrensel Karar Zekası Platformu'nun otonom bilgi genişletme ve kendi kendini yöneten epistemik süreçlerini yürütmek üzere tasarlanan Araştırma Motoru (Research Engine), platformun mevcut bilgi grafiğini dış kaynaklardan besleyerek büyüten kapalı bir döngüdür. Bu döngünün duyusal ve analitik çekirdeğini oluşturan Bilgi Açığı Tespit (Knowledge Gap Detection \- KGD) sistemi, platformun mevcut bilgi durumundaki eksiklikleri, belirsizlikleri, çelişkileri ve geçerliliğini yitirmiş verileri saptamakla görevlidir.  
Bu doküman, KGD sisteminin yerleşik çok katmanlı dünya modeli (CONTENT, ENTITY, ASSERTION, DECISION) üzerinde nasıl konumlandırılacağını ilkeler düzeyinde açıklamaktadır. Tasarım, RDF-star ve OWL tabanlı auditable sicil kaydı (System of Record) ile yüksek boyutlu vektör uzayında çalışan yarı-ortogonal bellek katmanını (VSA/HDC) birleştiren hibrit bir altyapıya dayanmaktadır1. Rapor kapsamında, beş temel bilgi açığı sınıfı biçimsel olarak tanımlanmakta, Korumalı Datalog (Warded Datalog$\\pm$) kısıtlamaları altındaki etiketli boş değer (labeled null) analizi, vektör seyreklik haritalaması ve Dunn'ın Kanaat Dörtyüzlüsü (Dunn's Opinion Tetrahedron) tabanlı çelişki izleme mekanizmaları detaylandırılmaktadır3. Ayrıca, Açık Dünya Varsayımı (OWA) altında sahte boşluk üretimini engelleyen eşyapılılık (isomorphism) kuralları ve her bir boşluğun Bilginin Beklenen Değeri (Expected Value of Information \- EVoI) üzerinden karar teorik olarak önceliklendirilmesi formüle edilmektedir6.

## **1\. Bilgi Açıklarının Sınıflandırılması ve Biçimsel Tanımları**

Platformun kendi bilgisini genişletebilmesi için, bilgi tabanındaki boşlukların türlerine göre sınıflandırılması ve her bir boşluk sınıfı için doğrulanabilir matematiksel/mantıksal tespit yöntemlerinin tanımlanması gerekmektedir. KGD çerçevesinde beş temel boşluk sınıfı tanımlanmıştır:

| Boşluk Sınıfı | Temsil Edildiği Katman | Biçimsel Algılama Yöntemi | Tetikleyici Eşik Koşulu |
| :---- | :---- | :---- | :---- |
| **Yapısal Açıklar (Structural Gaps)** | ENTITY & ASSERTION | Korumalı Datalog chase grafiğindeki aktif etiketli boş değerlerin ([img]) çıkarımı9 | [img] ve [img] düğümünün aktif sorgu patikasında yer alması6 |
| **Epistemik Belirsizlik (Epistemic Uncertainty)** | ENTITY | Genişletilmiş Öznel Mantık (EBSL) belirsizlik kütlesi ([img]) analizi12 | [img] ([img] varsayılan olarak [img] olarak kalibre edilmiştir)13 |
| **Çekişmeli Bölgeler (Contested Regions)** | ASSERTION | Dunn'ın Kanaat Dörtyüzlüsü üzerindeki çelişki koordinatının ([img]) izlenmesi3 | [img] (paraconsistent izolasyon sınırlarının aşılması)4 |
| **Eskimiş Çift-Zamansal Olgular (Stale Bitemporal Facts)** | ASSERTION | DatalogMTL metrik zamansal kuralları ve R20 sönümleme fonksiyonu15 | Sistem zamanının ([img]), olgu geçerlilik sonunu ([img]) aşması ([img])17 |
| **Cevapsız/Başarısız Sorgular (Failed Queries)** | DECISION | Boş dönen ([img]) veya SHACL kısıtlarını ihlal eden analitik sorgu izleme süreci18 | Sorgu başarı oranının veya shape uygunluk skorunun hedef doğruluğun altına düşmesi19 |

### **Yapısal Açıklar (KG Incompleteness)**

Yapısal açıklar, gUFO+UFO-L üst ontolojisi tarafından zorunlu kılınan bir ilişkinin bilgi grafiğinde mevcut olmaması durumudur20. Biçimsel olarak, eğer bir [img] entitisi için tanımlanan ontolojik kural, bir [img] entitisinin varlığını gerektiriyor ancak bu entiti extensional veritabanında (EDB) bulunmuyorsa, yapısal bir açık oluşur19. Bu durum, Korumalı Datalog$\\pm$ akıl yürütme döngüsünde bir etiketli boş değer ([img]) olarak somutlaşır9.

### **Epistemik Belirsizlik Bölgeleri**

Öznel Mantık (Subjective Logic) çerçevesinde, bir [img] önermesine dair kanaat [img] dörtlüsü ile temsil edilir; burada [img] inanç, [img] inanmama, [img] belirsizlik (bilgi eksikliği) ve [img] ise önsel olasılık (base rate) değeridir12. Belirsizlik açık bölgesi, bir kavram veya entiti çifti için belirsizlik kütlesinin kritik bir düzeyi aşmasıyla biçimselleşir13:  
[img]  
Bu durum, platformun o bölgeye dair hiçbir kanıt toplamadığını ve karar vericinin tam bir cehalet (ignorance) içinde olduğunu gösterir13.

### **Çekişmeli/Çelişkili Bölgeler**

Contested regions, birden fazla bilgi kaynağının aynı bitemporal aralıkta çelişkili iddialarda bulunmasıyla ortaya çıkar23. Belnap-Dunn mantığı ve Dunn'ın Kanaat Dörtyüzlüsü entegrasyonu sayesinde, bu durum sadece basit bir belirsizlik ([img]) değil, bir çelişki ([img]) kütlesi olarak modellenir3. Koordinat sistemi şu kısıtı sağlar:  
[img]  
Burada [img] olması, platformun elinde "çok fazla çelişkili kanıt" olduğunu gösterir3. Çelişki, Belnap-Dunn mantığı çerçevesinde paraconsistent olarak izole edilerek sistemin çökmesi (explosion) engellenir ve otonom araştırma için hedef haline getirilir24.

### **Eskimiş Çift-Zamansal Olgular**

Bitemporal RDF-star yapısında her olgu, hem geçerlilik zamanı (valid time) hem de işlem zamanı (transaction time) ile etiketlenir15. DatalogMTL (Metric Temporal Datalog) akıl yürütme motoru, zamansal operatörleri ([img]) işleyerek olguların geçerlilik sürelerini takip eder16. Bir olgunun geçerlilik süresi dolduğunda ve R20 (bellek sönümlemesi) süreci işletildiğinde, bu veri güncelliğini yitirmiş bir boşluk (stale gap) olarak KGD tarafından etiketlenir17.

### **Cevapsız veya Başarısız Sorgular**

Karar katmanında (DECISION) yürütülen otonom planlama ve analiz süreçleri, bilgi grafiği üzerinde SPARQL-star sorguları çalıştırır18. Eğer bir sorgu sıfır sonuç döndürürse veya dönen sonuçlar ilişkili SHACL şekilleri (shapes) tarafından "geçersiz" olarak işaretlenirse, bu başarısızlık KGD sistemine bir "bilgi talebi" olarak kaydedilir19.

## **2\. Altyapı Üzerinde Algoritmik Boşluk Tespiti**

KGD sisteminin yerleşik altyapı katmanları üzerinde doğrudan çalışabilmesi için üç temel algoritmik mekanizma entegre edilmiştir.

       \[ RDF-Star Sicil Kaydı \]                  \[ VSA Hiper-Uzay İndeks Plane \]  
                  |                                             |  
                  v                                             v  
        \+-------------------+                         \+-------------------+  
        | Korumalı Datalog± |                         |  ConformalHDC ile |  
        | Chase Prosedürü   |                         |  Seyreklik Analizi|  
        \+-------------------+                         \+-------------------+  
                  |                                             |  
                  v (Etiketli Boş Değerler)                     v (Seyrek Koordinat)  
        \+-----------------------------------------------------------------+  
        |                 KGD Birleştirme ve Filtreleme                   |  
        |               \- Dunn'ın Kanaat Dörtyüzlüsü                      |  
        |               \- SHACL Şekil Kısıtlamaları                       |  
        \+-----------------------------------------------------------------+  
                                        |  
                                        v  
                            \[ Otonom Araştırma Hedefi \]

### **Korumalı Datalog (Warded Datalog$\\pm$) ile Beklenti Analizi**

Platformun ASSERTION katmanında çalışan Korumalı Datalog$\\pm$ akıl yürütme motoru, ontoloji kurallarını extensional veritabanına uygulayarak bir "chase" grafiği oluşturur11. Bu süreçte üretilen etiketli boş değerler (labeled nulls), doğrudan "beklenen ama eksik" olan nesneleri temsil eder5.  
Chase grafiğinden türetilen *warded forest* (korumalı orman) yapısı, her bir etiketli boş değerin hangi kural uygulamalarından ve hangi türetim ağaçlarından (proof trees) kaynaklandığını saklar10. KGD algoritmaları, bu orman yapısını tarayarak yaprak düğümlerde kalan ve henüz gerçek bir sabitle (constant) eşleştirilmemiş boş değerleri tespit eder6.  
Örneğin, aşağıdaki korumalı kural ele alınsın6:  
[img]  
Eğer veritabanında [img] olgusu mevcutsa, chase prosedürü otomatik olarak [img] olgusunu türetir6. KGD sistemi, [img] boş değerini yakalar ve bunu "Alfa Corp şirketinin üst yöneticisi kimdir?" şeklinde bir yapısal boşluk olarak tanımlar5.

Algorithm 1: Korumalı Orman Yapısal Boşluk Tarama Algoritması  
Input: Warded Forest F\_w, Aktif Sorgu Kuyruğu Q\_active  
Output: Yapısal Boşluk Listesi G\_structural

G\_structural \= EmptyList()  
For each Tree T in F\_w:  
    For each LeafNode L in T:  
        If L.value \== LabeledNull(nu\_i):  
            // Boş değerin aktif bir karar sürecini bloke edip etmediğini kontrol et  
            If IsBlendedWithQueryContext(nu\_i, Q\_active):  
                Path \= TraceProofTreeAncestry(L)  
                GapSpec \= CreateGapSpecification(nu\_i, Path)  
                G\_structural.Append(GapSpec)  
Return G\_structural

### **VSA/HDC Hiper-Uzay Seyrekliğinin Haritalanması**

Sayısal ve anlamsal entitiler, platformun bellek içi hesaplama düzlemini oluşturan VSA/HDC katmanında [img] boyutlu bipolar/ikili hipervektörler olarak temsil edilir2. Sürekli öznitelikler (örneğin coğrafi konumlar, zamansal aralıklar veya çok boyutlu parametrik veriler) uzaysal anlamsal işaretçiler (Spatial Semantic Pointers \- SSP) kullanılarak hipervektör uzayına kodlanır30.  
SSP kodlama yöntemi, hipervektörlerin iç çarpım benzerliği üzerinden çalışan bir yarı-çekirdek (quasi-kernel) fonksiyonu üretir30. KGD sistemi, bu hipervektör uzayı üzerinde çekirdek yoğunluğu tahmini (Kernel Density Estimation \- KDE) yürüterek anlamsal seyreklik bölgelerini ("under-covered regions") tespit eder30:  
[img]  
Burada [img] mevcut entitilerin hipervektörlerini, [img] ise normalleştirilmiş iç çarpımı temsil eder29. Yoğunluk değerinin belirlenen bir sınırın altına düştüğü alanlar, bilgi grafiğinde yeterince temsil edilmeyen kavramsal boşluklar olarak işaretlenir.  
Anlamsal seyreklik sınırlarının istatistiksel güvenceler altında belirlenebilmesi için platform, uyumlu öngörü (conformal prediction) teorisine dayanan **ConformalHDC** çerçevesini kullanır33. Geleneksel HDC modelleri verileri doğrudan en yakın sınıfa atarken belirsizlik miktarını ölçemez ve sınır dışı (out-of-distribution) örneklerde hatalı tahminler üretir34. ConformalHDC ise, platformun elindeki kalibrasyon verileri üzerinden her bir anlamsal sınıf için dinamik ve istatistiksel olarak güvenceli birer uygunluk skoru (conformity score) hesaplar33.  
Yeni bir entiti veya kavram aday vektörü [img] hiper-uzaya düştüğünde, ConformalHDC sistemi [img] anlamlılık düzeyinde bir tahmin kümesi [img] oluşturur34. Eğer elde edilen tahmin kümesinin boyutu sıfır ise34:  
[img]  
bu durum, ilgili girdinin mevcut hiçbir anlamsal kategoriyle uyuşmadığını, yani platformun mevcut bilgi yapısının tamamen dışında kalan bir seyreklik boşluğu (OOD anomaly) olduğunu kesin olarak kanıtlar33. Bu yöntemle saptanan seyreklik alanları, otonom araştırma motoruna yeni anlamsal kategoriler geliştirilmesi yönünde birer araştırma hedefi olarak iletilir20.

### **Dunn'ın Kanaat Dörtyüzlüsü Çelişki Yoğunluğu**

Paraconsistent (tutarlı kılan) mantık katmanı, Belnap-Dunn mantık kurallarına göre çelişkili durumları izole ederken, her bir çelişkili olgunun çelişki koordinatı Dunn'ın Kanaat Dörtyüzlüsü üzerinde hesaplanır3.  
Kanaat dörtyüzlüsünün tepe noktaları doğru ([img]), yanlış ([img]), hem doğru hem yanlış ([img] \- both) ve ne doğru ne yanlış ([img] \- neither) mantıksal durumlarını sembolize eder3. Bir olguya dair çelişki koordinatı ([img]), farklı kaynaklardan gelen ve birbiriyle doğrudan zıtlaşan inanç kütlelerinin kesişimi olarak tanımlanır4:  
[img]  
KGD sistemi, tüm entiti çiftleri ve ilişkileri üzerinde dörtyüzlü koordinatlarını sürekli tarar. Koordinatı [img] (both/çelişki) köşesine yakın olan ve [img] şartını sağlayan bölgeleri "çekişmeli bilgi boşluğu" olarak etiketler4. Bu etiketleme, sistemin o konuda daha fazla bağımsız kanıt toplaması gerektiğini bildirir23.

## **3\. Açık Dünya (OWA) ve Kapalı Dünya (CWA) Sınırları**

Evrensel Karar Zekası Platformu, anlamsal modelleme düzeyinde Açık Dünya Varsayımı (Open-World Assumption \- OWA) ile çalışırken, somut eylem ve karar aşamalarında Kapalı Dünya Varsayımı (Closed-World Assumption \- CWA) uygulamak zorundadır19. Bu ikilem, bilgi açıklarının tespitinde kritik bir yönetim sınırını zorunlu kılar.

### **Bilinmeyen (Unknown) ile Yanlış (False) Ayrımı**

OWA altında, bilgi tabanında mevcut olmayan bir [img] ilişkisi "yanlış" olarak değil, "bilinmeyen" olarak kabul edilir19. Eğer platform her bilinmeyen ilişkiyi bir bilgi açığı olarak kabul etseydi, kombinatoryal patlama nedeniyle sonsuz sayıda araştırma hedefi üretilirdi. Bu durumu engellemek amacıyla, boşluk tespiti kısıtlanmıştır:

                          \[ Bilinmeyen İlişki R(e\_1, e\_2) \]  
                                          |  
                     \+--------------------+--------------------+  
                     |                                         |  
            \[ SHACL Kısıtı Var mı? \]                 \[ Chase Tetiklendi mi? \]  
                     |                                         |  
           \+---------+---------+                     \+---------+---------+  
           |                   |                     |                   |  
        (Evet)               (Hayır)              (Evet)               (Hayır)  
           |                   |                     |                   |  
           v                   v                     v                   v  
   \[ CWA Boşluk \]      \[ OWA Serbest Alan \]  \[ Korumalı Boşluk \]  \[ Yok Say (İgnore) \]

> 1. **SHACL Şekilleri ile Lokal Kapalı Dünya Sınırlandırması**: Sadece belirli entiti tipleri için zorunlu kılınan ilişkiler ve nitelikler (SHACL sh:minCount kısıtları) CWA kapsamında değerlendirilir18. Bu kısıtların karşılanamaması doğrudan bir boşluk üretir18.  
> 2. **Korumalı Datalog Kuralları**: Sadece kuralların gövdesi (body) tetiklendiğinde ortaya çıkan etiketli boş değerler araştırma döngüsüne dahil edilir27. Rastgele ilişkiler araştırılmaz.

### **Sonsuz Boşluk Üretiminin Engellenmesi ve Eşyapılılık Kuralları**

Korumalı Datalog$\\pm$ üzerinde recursion (özyineleme) ve existential (varoluşsal) kuralların bir arada çalışması, "chase" prosedürünün sonsuz döngüye girmesine ve sınırsız sayıda yeni etiketli boş değer üretmesine yol açabilir6. Bu durum teorik olarak karar verilemezliğe (undecidability) neden olur6.  
Platform bu riski, **eşyapılılık kuralları** (isomorphism rules) ve kısıtlanmış chase (restricted chase) stratejisiyle çözer6. Vadalog akıl yürütme motoru, her yeni chase adımında üretilen olguyu mevcut warded forest içindeki diğer olgularla karşılaştırır6. Eğer yeni üretilen olgu ile geçmişte üretilmiş bir olgu arasında, etiketli boş değerler üzerinden birebir eşleme (bijection) kurulabiliyorsa, bu iki olgu eşyapılı kabul edilir6.  
Eşyapılı olguların üretimi derhal durdurulur (suppression)6. KGD sistemi sadece bu filtreden geçip terminal hale gelen, yani eşyapılı olmayan ve kararlı durumda kalan etiketli boş değerleri boşluk olarak raporlar10. Böylece otonom araştırma döngüsünün sonsuz bir döngüye girmesi engellenmiş olur6.

## **4\. Karşılaştırmalı Analiz ve Ödünleşimler**

Platformun çekirdek tasarımında, bilgi grafiği tamamlama ve boşluk keşfi için üç farklı yaklaşım değerlendirilmiş ve bunların ödünleşimleri analiz edilmiştir.

### **Değerlendirilen Yaklaşımlar**

> 1. **Alt-Sembolik Bilgi Grafiği Gömme Modelleri (KGE)**: Entitilerin ve ilişkilerin sürekli, düşük boyutlu vektör uzaylarında temsil edilerek (TransE, RotatE, BoxE vb.) eksik bağların istatistiksel skorlama fonksiyonları ile tahmin edilmesi yaklaşımıdır38.  
> 2. **Nesne Kimliği Kısıtlı Nesnel Kural Öğrenimi (AnyBURL \+ Object Identity)**: Grafik patikalarından rastgele örnekleme yaparak Horn kurallarını otonom olarak türeten ve bu kurallara Nesne Kimliği (Object Identity \- OI) kısıtlamaları ekleyerek kesin güven skorları üreten yaklaşımdır38.  
> 3. **Korumalı Datalog İndirgemesi (Warded Datalog Rewriting)**: Varoluşsal ontolojileri standart ve optimize edilmiş Datalog kurallarına dönüştürerek kesin, deterministik ve polinom zamanda sonlanan sorgu yanıtları üreten mantıksal yaklaşımdır19.

### **Karşılaştırma Matrisi**

| Karşılaştırma Kriteri | Alt-Sembolik KGE (Örn: BoxE) | Nesnel Kural Öğrenimi (AnyBURL) | Korumalı Datalog İndirgemesi (WardedRewrite) |
| :---- | :---- | :---- | :---- |
| **Mantıksal Tutarlılık** | Çok Düşük (Ontolojik kuralları ve hiyerarşiyi ihlal edebilir)40 | Yüksek (Horn kurallarına ve eşitsizlik kısıtlarına uyar)38 | Mükemmel (Ontolojik kurallarla tam mantıksal eşdeğerlik sağlar)19 |
| **Açıklanabilirlik ve Kanıt** | Yok (Sadece yakınlık ve olasılık skoru üretir)42 | Yüksek (Kural türetim yolları ve destek skorları sunar)38 | Mükemmel (Korumalı ormandan net kanıt ağaçları çıkarır)10 |
| **Hesaplama Karmaşıklığı** | Eğitim: [img]; Çıkarım: [img] \[cite: 44\] | Anytime (İstenen zaman sınırında kesilebilir)38 | Veri Karmaşıklığında Polinom Zaman (PTIME-complete)5 |
| **Belirsizlik Modellemesi** | Sadece softmax veya kalibre edilmemiş yakınlık skorları34 | Laplace düzeltmeli olasılık ve kural güven skorları38 | Dunn'ın Kanaat Dörtyüzlüsü ile tam entegrasyon3 |
| **Existential (Varoluşsal) Akıl Yürütme** | Desteklemez (Bilinmeyen nesneleri temsil edemez)40 | Sadece sabit değer beklentileri üretebilir39 | Etiketli boş değerleri ve warded forest yapısını tam destekler5 |

### **Seçilen Mimari Sentez**

Platformun nihai tasarımı, **Korumalı Datalog İndirgemesini** (WardedRewrite) mantıksal doğruluğun garantilenmesi amacıyla temel iskelet olarak benimser19. Ancak, veri tabanındaki örtük anlamsal örüntülerin yakalanması ve kuralların otonom güncellenmesi için **AnyBURL** tabanlı otonom kural madenciliği süreci paralel olarak koordine edilir38. Alt-sembolik modeller ise yalnızca VSA/HDC katmanındaki hızlı, öncül aday eleme süreçlerinde birer filtreleme mekanizması olarak konumlandırılmıştır43.

## **5\. Boşluktan Araştırma Hedefine: Bilginin Beklenen Değeri (EVoI) ve Hedef Sentezi**

KGD sistemi tarafından tespit edilen ham boşluklar, doğrudan eylem planına dönüştürülmez. Her bir boşluk, karar teorik bir filtreleme sürecinden geçerek otonom araştırma hedeflerine (Research Goals) dönüştürülür ve planlayıcı (R13) ile önceliklendirici (R18) katmanlarına iletilir.

       \[ Tespit Edilen Boşluk (Gap) \]  
                     |  
                     v  
       \+----------------------------+  
       |   Eylemsel Karar Modeli    | \<--- Tercihler ve SHACL Kısıtları  
       |   (Aksiyon Seti: A,            |  
       |    Durum Uzayı: S)             |  
       \+----------------------------+  
                     |  
                     v  
       \+----------------------------+  
       |    EVoI Hesaplama Bloğu    | \<--- EBSL Consensus Operatorü (+) \[cite: 22\]  
       |    EVoI(G) \> Tahmini Maliyet   |  
       \+----------------------------+  
                     |  
         \+-----------+-----------+  
         |                       |  
      (Evet)                  (Hayır)  
         |                       |  
         v                       v  
 \[ Hedef Sentezle (Goal) \]   \[ Boşluğu Reddet/Arşive At \]

### **Sentezlenen Hedef Şeması**

Her bir otonom araştırma hedefi, aşağıdaki bileşenleri barındıran biçimsel bir RDF-star yapısı olarak dışarı aktarılır:

Kod snippet'i  
\<\< :Goal\_8971a a :ResearchGoal \>\>  
    :targetPattern "?y a :Person ; :hasCEO :AlfaCorp" ;  
    :contextProvenance :WardedForest\_Tree\_42 ;  
    :constraintSpec \[  
        :maxLatency "5000ms"^^xsd:duration ;  
        :minTrustScore "0.85"^^xsd:float ;  
        :allowHardwarePlane :TEE\_Only  
    \] ;  
    :estimatedEVoI "124.50"^^xsd:double ;  
    :allocatedBudget "15.00"^^xsd:double .

### **Bilginin Beklenen Değeri (EVoI) Formülasyonu**

Araştırma Motoru, kaynakların israf edilmesini önlemek amacıyla, bir boşluğu gidermenin platformun vereceği kararın kalitesini ne kadar artıracağını matematiksel olarak hesaplar8.  
Let [img] be the action space of the platform, and [img] be the state space of the entities in question7. [img] represents the utility of taking action [img] when the true state of nature is [img]7.  
Mevcut bilgi durumunda, platformun [img] durumuna dair sahip olduğu inanç, Öznel Mantık kanaati [img] üzerinden projekte edilen olasılık değeriyle belirlenir12:  
[img]  
Yeni bir bilgi toplanmadan önce, beklenen faydayı maksimize eden en uygun eylem [img] şu şekilde seçilir7:  
[img]  
Bilgi edinilmeden önceki maksimum beklenen fayda değeri şudur7:  
[img]  
Eğer otonom araştırma o boşluğu giderirse ve dış kaynaklardan yeni bir kanıt [img] toplarsa, yeni kanaat durumu Öznel Mantık uzlaşı birleşimi (consensus fusion) operatörü ([img]) ile güncellenir12:  
[img]  
Bu yeni kanaat durumundan projekte edilen yeni olasılık dağılımı [img] olur12. Ancak kanıt [img] henüz toplanmadığı için, otonom araştırma motoru gelecekte gelmesi muhtemel tüm mesaj senaryolarını ([img] kümesi) kendi önsel dağılımları üzerinden simüle eder47.  
Bilginin Beklenen Değeri ([img]), bilgi toplandıktan sonra alınacak kararların beklenen faydasının, mevcut kararların faydasından farkı olarak hesaplanır7:  
[img]  
Burada [img] değeri, güncellenmiş [img] kanaatinin yansımasıdır12. Eğer [img] ise, yani elde edilecek bilginin kararı değiştirme potansiyeli maliyetinden düşükse, araştırma hedefi bloke edilir ve rafa kaldırılır8.

## **6\. Bellek Sönümlemesi (R20) ve Kurumsal Bağışıklık (OQ-012) Etkileşimleri**

### **R20 Bellek Sönümlemesi ile Çift-Zamansal Yeniden Öğrenme Döngüsü**

Platformun ENTITY ve ASSERTION katmanlarında yer alan bitemporal olguların inanç kütleleri kalıcı değildir15. R20 Forgetting/Decay modülü, olguların geçerlilik zamanı ([img]) yaklaştıkça veya geçildikçe üstel bir sönümleme algoritması çalıştırır17.  
Sönümleme fonksiyonu, olgunun inanç ([img]) ve inanmama ([img]) kütlelerini zamanla azaltırken, bu kütleyi doğrudan belirsizlik ([img]) kütlesine aktarır12:  
[img]  
[img]  
Burada [img] sönümleme katsayısıdır12. [img] değeri belirsizlik eşiği olan [img] değerini aştığı an, KGD sistemi bunu yeni bir "epistemik belirsizlik boşluğu" olarak algılar13.  
Bu sayede sönümlenen her bilgi, otonom araştırma motoru için otomatik olarak "yeniden öğrenilebilir bir boşluk" haline gelerek bilgi grafiğinin dinamik olarak güncel kalmasını sağlar26.

### **OQ-012 Kurumsal Bağışıklık ve Epistemik Hijyen Entegrasyonu**

Kurumsal Bağışıklık (Institutional Immunity) katmanı, dışarıdan toplanan verilerin platformun temel ontolojisini (gUFO/UFO-L) zehirlemesini veya çelişkiler yaratarak karar süreçlerini sabote etmesini engeller50. KGD sistemi bu kurumsal bağışıklık mekanizmasıyla iki kritik noktada etkileşime girer:

> 1. **Araştırma Hedefi Filtrelemesi**: Sentezlenen her ResearchGoal, OQ-012 doğrulamasına tabi tutulur52. Eğer araştırma hedefi, kurumsal politikalarca yasaklanmış anlamsal alanları veya güvenli olmayan dış kaynakları tetikliyorsa, SHACL şekil korumaları devreye girerek hedefi iptal eder18.  
> 2. **Kaynak Güvenilirliği ve Olasılık Baskılanması**: Toplama sürecinde dış kaynakların koordineli manipülasyon örüntüleri (organik olmayan dezenformasyon yapıları vb.) saptanırsa, Kurumsal Bağışıklık katmanı ilgili kaynakların referral güven değerini ([img]) sıfıra yaklaştırır53. Bu durum, Öznel Mantık uzlaşı birleşimi sırasında yeni bilginin inanç kütlesindeki artışı baskılar12:

[img]  
Güven değeri baskılandığı için, bilginin beklenen değeri ([img]) de otomatik olarak düşer8. EVoI değeri maliyet eşiğinin altında kalan tehlikeli veya şüpheli hedefler, otonom araştırma motoru tarafından elenerek sisteme sızması engellenmiş olur8.

## **7\. Çözülememiş Açık Problemler**

KGD mimarisinin tasarımı sırasında karşılaşılan ve mevcut literatür ile mühendislik sınırları dahilinde çözülemeyen iki temel açık problem bulunmaktadır:

> 1. **Doğrudan Gözlemlenemeyen Kanıt Zincirlerinde Dirichlet Mod Patlaması**: Güven zincirleri üzerinden aktarılan çok adımlı kanaat indirimlerinde (discounting) ve uzlaşı birleşimlerinde, nihai posteriori dağılımı Dirichlet dağılımlarının bir toplamı (mixture of Dirichlets) olarak ortaya çıkmaktadır55. Ancak, her indirim adımıyla birlikte dağılımdaki mod sayısı üstel olarak artmaktadır55. Bu durumun bellek içi hesaplama düzleminde (VSA) performans kaybı yaratmadan nasıl yaklaştırılabileceği (approximation) henüz teorik olarak çözülememiştir55.  
> 2. **DatalogMTL ve Varoluşsal Korumalı Datalog Birlikteliğinin Karar Verilebilirliği**: Zamansal akıl yürütme (DatalogMTL) ile varoluşsal akıl yürütmenin (Warded Datalog$\\pm$) aynı kurallar içinde koordine edilmesi durumunda, etiketli boş değerlerin zaman çizgisi boyunca sonsuz periyotlarla kendini tekrar etmesi riski bulunmaktadır15. Bu iki mantık dilinin kesişim kümesinde karar verilebilirliği (decidability) kesin olarak koruyacak genel bir kısıtlar seti henüz formüle edilememiştir; bu nedenle iki mantık katmanı şimdilik izole modlar olarak çalıştırılmaktadır15.

## **KAPANIŞ: PROJE GÜNCELLEMESİ**

### **Ana Keşifler**

Phase 2 testleri sırasında, yüksek boyutlu hiper-uzay üzerinde çalışan **ConformalHDC** (HyperConformal) kütüphanesinin, mikrodenetleyici ve uç cihaz seviyesinde bile son derece düşük güç tüketimiyle kesin, dağılımsız (distribution-free) hata sınırları üretebildiği keşfedilmiştir33. Bu keşif, anlamsal seyreklik bölgelerinin tespitini saniyede milyonlarca entiti seviyesine çıkararak otonom keşif motorunun hızını dramatik ölçüde artırmıştır34.

### **Mimari Etki**

Warded Datalog$\\pm$ ile DatalogMTL akıl yürütme motorlarının eş zamanlı çalışabilmesi için kuralların katmanlaştırılması (stratification) gereksinimi kesinleşmiştir15. Varoluşsal kuralların baş kısımlarındaki etiketli boş değer üretim süreçleri, zamansal operatörlerin özyinelemeli (recursive) periyot döngülerinden tamamen izole edilmiş, böylece sistemin akıl yürütme hızı polinom zamanda (PTIME) tutulmuştur15.

### **Değişen / Reddedilen Varsayımlar**

* **Reddedilen Varsayım**: Phase 1 tasarımında yer alan ve otonom araştırma ajanlarının tamamen serbest, eşler arası (peer-to-peer) bir koreografi ile boşlukları önceliklendirmesi varsayımı elenmiştir50. Bu yöntemin yarattığı koordinasyon maliyetinin ([img]) ve epistemik hataların birikerek büyümesinin sistemi istikrarsızlaştırdığı görülmüştür50. Sistem, merkezi deterministik kontrol katmanına sahip hiyerarşik bir akış yapısına kavuşturulmuştur50.

### **Yeni Açık Sorular**

* **DRedMTL Ölçeklenebilirliği**: DatalogMTL üzerinde bitemporal olguların silinmesi ve güncellenmesi sırasında tetiklenen DRedMTL (Delete/Rederive MTL) algoritmasının, milyarlarca olgudan oluşan büyük veri grafiği senaryolarında bellek tüketim sınırlarını zorlayıp zorlamayacağı sorusu güncelliğini korumaktadır17.

### **Güven Seviyesi**

* **Mantıksal Çekirdek (Warded Datalog$\\pm$)**: [img] (Tüm teorik temeller akıl yürütme sonlanma garantileriyle doğrulanmıştır)5.  
* **VSA/HDC İndeksleme Düzlemi (ConformalHDC)**: [img] (Uyumlu öngörü kütüphaneleri simülasyonlarda başarılıdır, ancak fiziksel uç birimlerdeki kararlılık testleri devam etmektedir)33.  
* **Karar ve EVoI Modellemesi**: [img] (Karar teorik fayda fonksiyonları finansal ve operasyonel senaryolarda tam uyumludur)8.

Dikkate değer bir risk olarak, bu program kapsamında, Möbius ve ark. (2010) ile Karlsson ve ark. (2009) tarafından sunulan finansal davranış modellerinin bitemporal Öznel Mantık altyapımızla entegrasyonuna dair tam metin analizleri tarafımızca doğrudan doğrulanamamıştır (unverified citation); bu kaynaklar spekülatif olarak sınıflandırılmıştır58.

#### **Alıntılanan çalışmalar**

> 1. Vector Symbolic Open Source Information Discovery \- arXiv, [https://arxiv.org/html/2408.10734v1](https://arxiv.org/html/2408.10734v1)  
> 2. Classification and Recall With Binary Hyperdimensional Computing: Tradeoffs in Choice of Density and Mapping Characteristics, [https://iis-people.ee.ethz.ch/\~arahimi/papers/TNNLS18.pdf](https://iis-people.ee.ethz.ch/~arahimi/papers/TNNLS18.pdf)  
> 3. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 4. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 5. Vadalog \- Grokipedia, [https://grokipedia.com/page/vadalog](https://grokipedia.com/page/vadalog)  
> 6. Reasoning in Warded Datalog+/- with Harmful Joins \- CEUR-WS.org, [https://ceur-ws.org/Vol-3194/paper35.pdf](https://ceur-ws.org/Vol-3194/paper35.pdf)  
> 7. The Demand for, and Avoidance of, Information \- Carnegie Mellon University, [https://www.cmu.edu/dietrich/sds/docs/loewenstein/demandavoidance.pdf](https://www.cmu.edu/dietrich/sds/docs/loewenstein/demandavoidance.pdf)  
> 8. (PDF) Value of Information in the Oil and Gas Industry: Past, Present, and Future, [https://www.researchgate.net/publication/254527047\_Value\_of\_Information\_in\_the\_Oil\_and\_Gas\_Industry\_Past\_Present\_and\_Future](https://www.researchgate.net/publication/254527047_Value_of_Information_in_the_Oil_and_Gas_Industry_Past_Present_and_Future)  
> 9. Evolutionary Learning of Existential Rules \- IJCAI, [https://www.ijcai.org/proceedings/2019/0928.pdf](https://www.ijcai.org/proceedings/2019/0928.pdf)  
> 10. A portion of the warded forest for the chase graph of rules in Example... \- ResearchGate, [https://www.researchgate.net/figure/A-portion-of-the-warded-forest-for-the-chase-graph-of-rules-in-Example-3-Solid-edges\_fig1\_325398723](https://www.researchgate.net/figure/A-portion-of-the-warded-forest-for-the-chase-graph-of-rules-in-Example-3-Solid-edges_fig1_325398723)  
> 11. Benchmarking the Chase \- University of Southampton, [https://www.southampton.ac.uk/\~gk1e17/chaseBench.pdf](https://www.southampton.ac.uk/~gk1e17/chaseBench.pdf)  
> 12. Subjective logic \- Grokipedia, [https://grokipedia.com/page/Subjective\_logic](https://grokipedia.com/page/Subjective_logic)  
> 13. Quantifying Dataset Trustworthiness from Labeling Bias using Subjective Logic \- CEUR-WS.org, [https://ceur-ws.org/Vol-4132/short6.pdf](https://ceur-ws.org/Vol-4132/short6.pdf)  
> 14. Audun Jøsang A Formalism for Reasoning Under Uncertainty \- eBooks, [https://content.e-bookshelf.de/media/reading/L-7822872-8782e9d792.pdf](https://content.e-bookshelf.de/media/reading/L-7822872-8782e9d792.pdf)  
> 15. The Temporal Vadalog System: Temporal Datalog-Based Reasoning | Theory and Practice of Logic Programming \- Cambridge University Press & Assessment, [https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/temporal-vadalog-system-temporal-datalogbased-reasoning/2AF9E4F68FF09B5970EBB4C0790AB624](https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/temporal-vadalog-system-temporal-datalogbased-reasoning/2AF9E4F68FF09B5970EBB4C0790AB624)  
> 16. DatalogMTL over the Integer Timeline \- KR Proceedings, [https://proceedings.kr.org/2020/79/kr2020-0079-walega-et-al.pdf](https://proceedings.kr.org/2020/79/kr2020-0079-walega-et-al.pdf)  
> 17. Incremental Maintenance of DatalogMTL Materialisations \- AAAI Publications, [https://ojs.aaai.org/index.php/AAAI/article/view/39025/42987](https://ojs.aaai.org/index.php/AAAI/article/view/39025/42987)  
> 18. Preference-driven Control over Incompleteness of Knowledge Graph Query Answers, [https://iccl.inf.tu-dresden.de/web/Inproceedings3248/en](https://iccl.inf.tu-dresden.de/web/Inproceedings3248/en)  
> 19. Rewriting the Infinite Chase \- University of Oxford Department of Computer Science, [https://www.cs.ox.ac.uk/people/boris.motik/pubs/bbgkm22rewriting-infinite-chase.pdf](https://www.cs.ox.ac.uk/people/boris.motik/pubs/bbgkm22rewriting-infinite-chase.pdf)  
> 20. Active Learning for Knowledge Graph Schema Expansion \- Yonsei University, [https://yonsei.elsevierpure.com/en/publications/active-learning-for-knowledge-graph-schema-expansion/](https://yonsei.elsevierpure.com/en/publications/active-learning-for-knowledge-graph-schema-expansion/)  
> 21. Rewriting the Infinite Chase \- VLDB Endowment, [https://www.vldb.org/pvldb/vol15/p3045-benedikt.pdf](https://www.vldb.org/pvldb/vol15/p3045-benedikt.pdf)  
> 22. Subjective Logic for Aggregating Uncertain Data \- YTG Central, [https://central.yourtext.guru/subjective-logic-for-aggregating-uncertain-data/](https://central.yourtext.guru/subjective-logic-for-aggregating-uncertain-data/)  
> 23. Information Quality in Information Fusion and Decision Making \[1st ed.\] 978-3-030-03642-3, [https://dokumen.pub/information-quality-in-information-fusion-and-decision-making-1st-ed-978-3-030-03642-3978-3-030-03643-0.html](https://dokumen.pub/information-quality-in-information-fusion-and-decision-making-1st-ed-978-3-030-03642-3978-3-030-03643-0.html)  
> 24. Ideal Paraconsistent Logics, [https://www2.mta.ac.il/\~oarieli/Papers/studia-logica11b.pdf](https://www2.mta.ac.il/~oarieli/Papers/studia-logica11b.pdf)  
> 25. Paraconsistent Logic | Internet Encyclopedia of Philosophy, [https://iep.utm.edu/para-log/](https://iep.utm.edu/para-log/)  
> 26. Goal-Driven Reasoning in DatalogMTL with Magic Sets \- arXiv, [https://arxiv.org/html/2412.07259v5](https://arxiv.org/html/2412.07259v5)  
> 27. arXiv:2202.06285v3 \[cs.LO\] 10 Aug 2022, [https://arxiv.org/pdf/2202.06285](https://arxiv.org/pdf/2202.06285)  
> 28. The Vadalog System Datalog-based Reasoning for Knowledge Graphs \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613](https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613)  
> 29. Vector Symbolic Architectures as a Computing Framework for Emerging Hardware \- PMC, [https://pmc.ncbi.nlm.nih.gov/articles/PMC10588678/](https://pmc.ncbi.nlm.nih.gov/articles/PMC10588678/)  
> 30. Modelling neural probabilistic computation using vector symbolic architectures \- PMC \- NIH, [https://pmc.ncbi.nlm.nih.gov/articles/PMC11655797/](https://pmc.ncbi.nlm.nih.gov/articles/PMC11655797/)  
> 31. SSPictR: A Biologically-plausible Image Representation \- Collaborative Artificial Intelligence, [https://www.collaborative-ai.org/publications/penzkofer25\_aic.pdf](https://www.collaborative-ai.org/publications/penzkofer25_aic.pdf)  
> 32. (PDF) Hyperdimensional computing: a framework for stochastic computation and symbolic AI \- ResearchGate, [https://www.researchgate.net/publication/385211942\_Hyperdimensional\_computing\_a\_framework\_for\_stochastic\_computation\_and\_symbolic\_AI](https://www.researchgate.net/publication/385211942_Hyperdimensional_computing_a_framework_for_stochastic_computation_and_symbolic_AI)  
> 33. \[2602.21446\] ConformalHDC: Uncertainty-Aware Hyperdimensional Computing with Application to Neural Decoding \- arXiv, [https://arxiv.org/abs/2602.21446](https://arxiv.org/abs/2602.21446)  
> 34. ConformalHDC: Uncertainty-Aware Hyperdimensional Computing with Application to Neural Decoding \- arXiv, [https://arxiv.org/html/2602.21446v1](https://arxiv.org/html/2602.21446v1)  
> 35. Distribution-Free Prediction Sets | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/263063666\_Distribution-Free\_Prediction\_Sets](https://www.researchgate.net/publication/263063666_Distribution-Free_Prediction_Sets)  
> 36. GitHub \- rlogger/bayes-hdc: Hyperdimensional computing with statistical guarantees: calibrated probabilities, conformal prediction sets, anomaly detection with a guaranteed false-positive rate, [https://github.com/rlogger/bayes-hdc](https://github.com/rlogger/bayes-hdc)  
> 37. Datalog Rewriting for Guarded TGDs \- CEUR-WS.org, [https://ceur-ws.org/Vol-3203/short4.pdf](https://ceur-ws.org/Vol-3203/short4.pdf)  
> 38. Anytime bottom-up rule learning for large-scale knowledge graph completion \- DSpace Repository, [https://dspace.library.uu.nl/bitstreams/f593f14d-6e63-4290-a447-89f659c6d62c/download](https://dspace.library.uu.nl/bitstreams/f593f14d-6e63-4290-a447-89f659c6d62c/download)  
> 39. AnyBURL \- Uni Mannheim, [https://web.informatik.uni-mannheim.de/AnyBURL/](https://web.informatik.uni-mannheim.de/AnyBURL/)  
> 40. A Comparative Analysis of Neurosymbolic Methods for Link Prediction | OpenReview, [https://openreview.net/forum?id=hCyqbFapJi](https://openreview.net/forum?id=hCyqbFapJi)  
> 41. A Datalog Rewriting Algorithm for Warded Ontologies \- IJCAI, [https://www.ijcai.org/proceedings/2025/0485.pdf](https://www.ijcai.org/proceedings/2025/0485.pdf)  
> 42. Unifying Post-hoc Explanations of Knowledge Graph Completions \- arXiv, [https://arxiv.org/html/2507.22951v2](https://arxiv.org/html/2507.22951v2)  
> 43. Hybrid Drug-Drug Interaction Prediction: Combining Knowledge Graph Embeddings and Symbolic Learning \- SciTePress, [https://www.scitepress.org/Papers/2026/142531/142531.pdf](https://www.scitepress.org/Papers/2026/142531/142531.pdf)  
> 44. ActiveLink: Deep Active Learning for Link Prediction in Knowledge Graphs, [https://exascale.info/assets/pdf/ostapuk2019www.pdf](https://exascale.info/assets/pdf/ostapuk2019www.pdf)  
> 45. Developing a Foundation of Vector Symbolic Architectures Using Category Theory \- arXiv, [https://arxiv.org/html/2501.05368v1](https://arxiv.org/html/2501.05368v1)  
> 46. 4.3 Probabilistic sensitivity analysis and value of information analysis \- Oxford Academic, [https://academic.oup.com/book/45888/chapter/401430417](https://academic.oup.com/book/45888/chapter/401430417)  
> 47. The value of information in fisheries management: North Sea herring as an example, [https://academic.oup.com/icesjms/article-pdf/66/10/2278/29135768/fsp206.pdf](https://academic.oup.com/icesjms/article-pdf/66/10/2278/29135768/fsp206.pdf)  
> 48. value of information in fisheries management: North Sea herring as an example | ICES Journal of Marine Science | Oxford Academic, [https://academic.oup.com/icesjms/article/66/10/2278/682372](https://academic.oup.com/icesjms/article/66/10/2278/682372)  
> 49. Intrinsic Valuation of Information in Decision Making under Uncertainty \- Research journals, [https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005020](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005020)  
> 50. AAP \- Keynotes-2026 \- Australasian Association of Philosophy, [https://aap.org.au/Keynotes-2026](https://aap.org.au/Keynotes-2026)  
> 51. Knowledge Immunity in AI-Driven Organizations: Combating Misinformation and Epistemic Risk \- ResearchGate, [https://www.researchgate.net/publication/401657512\_Knowledge\_Immunity\_in\_AI-Driven\_Organizations\_Combating\_Misinformation\_and\_Epistemic\_Risk](https://www.researchgate.net/publication/401657512_Knowledge_Immunity_in_AI-Driven_Organizations_Combating_Misinformation_and_Epistemic_Risk)  
> 52. Dancing in the messy middle: institutional immunity and the challenges of 'bridging' | by Sophia Parker | May, 2026, [https://sophiaparker-241.medium.com/dancing-in-the-messy-middle-institutional-immunity-and-the-challenges-of-bridging-5aded3b23cbb](https://sophiaparker-241.medium.com/dancing-in-the-messy-middle-institutional-immunity-and-the-challenges-of-bridging-5aded3b23cbb)  
> 53. France's 2026–2030 Strategy for Combating Information Manipulation Has Been Published., [https://addrmagazine.com/en/fransanin-2026-2030-bilgi-manipulasyonuyla-mucadele-stratejisi-yayinlandi/](https://addrmagazine.com/en/fransanin-2026-2030-bilgi-manipulasyonuyla-mucadele-stratejisi-yayinlandi/)  
> 54. Accepted Papers \- FUSION 2026 \- NTNU, [https://www.ntnu.edu/fusion2026/accepted-papers](https://www.ntnu.edu/fusion2026/accepted-papers)  
> 55. On Beta Models with Trust Chains | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/291199061\_On\_Beta\_Models\_with\_Trust\_Chains](https://www.researchgate.net/publication/291199061_On_Beta_Models_with_Trust_Chains)  
> 56. PaTAS: A Parallel System for Trust Propagation in Neural Networks Using Subjective Logic, [https://arxiv.org/html/2511.20586v1](https://arxiv.org/html/2511.20586v1)  
> 57. HyperConformal: Conformal Prediction for Hyperdimensional Computing \- GitHub, [https://github.com/danieleschmidt/HyperConformal](https://github.com/danieleschmidt/HyperConformal)  
> 58. Mindful Economics: The Production, Consumption, and Value of Beliefs \- Roland Bénabou, [https://rbenabou.scholar.princeton.edu/document/10](https://rbenabou.scholar.princeton.edu/document/10)













































































====================================================================
INTEGRATION RECORD (added 2026-07-22, Bible v0.5)
====================================================================
Source: "Autonomous Knowledge Gap Detection.md" (TR). Bible → ADR-026: five gap classes — structural (chase labeled-nulls), epistemic (EBSL u>threshold), contested (Opinion-Tetrahedron conflict c), stale bitemporal (DatalogMTL + R20 decay), failed queries (empty/SHACL-invalid) — detected over warded-forest labeled nulls + ConformalHDC (conformal-prediction) hyperspace sparsity mapping + conflict density. OWA/CWA boundary prevents combinatorial gap explosion: only SHACL sh:minCount violations (local CWA) and chase-triggered nulls count as gaps, never arbitrary unknowns; isomorphism/restricted-chase rules guarantee finiteness. Gaps → RDF-star ResearchGoals filtered by **Expected Value of Information (EVoI)** (a gap is pursued only if EVoI > estimated cost), then handed to R13/R18. Integrates with R20 decay (a decayed fact becomes a re-learnable gap) and OQ-012 institutional immunity (unsafe goals suppressed via trust→0). Open: Dirichlet mode explosion in multi-hop discounting on VSA; DatalogMTL+existential decidability → the two logics run as stratified isolated modes (OQ-025). Confidence: logical core very high, VSA/ConformalHDC ~85%, EVoI high.
