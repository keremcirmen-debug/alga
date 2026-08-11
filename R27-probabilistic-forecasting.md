# **Evrensel Karar Zekası Platformu İçin Olasılıksal Öngörü Mimarisi: Kalibre Edilmiş İnanç Entegrasyonu, Nedensel Füzyon ve Bilgi Değeri Ölçeklendirmesi**

## **Belirlenimcilik Sarmalında Yabancı Bir Hesaplama Organı Olarak Öngörücü**

Evrensel Karar Zekası Platformu, sarsılmaz bir mimari ayrım çizgisi üzerine inşa edilmiştir. Bu ayrım, ampirik ve olasılıksal hesaplama yapan çevre organlar ile platformun mantıksal omurgasını oluşturan belirlenimci sistemler arasındadır1. "Olasılıksallığı sarmalayan belirlenimcilik" meta-deseni uyarınca, istatistiksel modeller, derin öğrenme tabanlı zaman serisi öngörücüleri ve büyük yapay zeka modelleri hiçbir koşulda sistemin doğrudan birincil bilgi kaynağı (source of truth) olamaz1. Platformun yerleşik alt katmanını oluşturan Kayıt Sistemi (System of Record), RDF-star ve OWL 2 DL standartlarına dayalı, çift zamanlı (bitemporal) bir Anchor+Delta kayıt defteri kullanmaktadır3. Bu monoton veri tabanında fiziksel silme ya da doğrudan güncelleme işlemleri tamamen engellenmiştir; veriler yalnızca Merkle-DAG yapıları üzerinden eklemeli (append-only) olarak kaydedilmekte, rdf-canon standardına göre kanonize edilmekte ve Ed25519 kriptografik anahtarlarıyla imzalanmaktadır3.  
Bu katı monoton omurga üzerinde olasılıksal tahminlerin veri bütünlüğünü bozmasını engellemek amacıyla, "yabancı hesaplama rejimi için monoton kayıttan dışarıya izdüşürme" meta-deseni devreye sokulmuştur3. Herhangi bir öngörü iş yükü tetiklendiğinde, korumalı Datalog± (Warded Datalog±) ve DatalogMTL kuralları temelindeki çıkarım omurgası, sorguya konu olan geçmiş zaman dilimlerini ve ilişkili nesne graflarını süzerek geçici (transient) bir projeksiyon halinde dışarı aktarır5. Bu geçici izdüşüm, işlemsel veri tabanından tamamen bağımsız, yüksek performanslı bir bellek içi veri matrisine dönüştürülür.  
Olasılıksal öngörücü organ, bu izole edilmiş yabancı hesaplama rejiminde kendi özel algoritmalarını koşturur. Bu organın nihai çıktısı, tek bir noktasal tahminden ibaret olmayıp, gelecekteki olası durumlar üzerinde dağılmış kalibre bir olasılık dağılımıdır6.  
Olasılıksal öngörülerin belirlenimci omurgaya geri beslenmesi süreci, Proof-Carrying Algorithmic Architecture (PCAA) ve Computer-Aided Verification of Automata (CAVA) kanıt taşıyan sertifikasyon mekanizmalarıyla sıkı bir şekilde denetlenir2. Öngörücü organ, ürettiği olasılık dağılımlarını, ampirik kalibrasyon kanıtlarını, model geçerlilik metriklerini ve yapısal kısıt uygunluk belgelerini içeren makine tarafından doğrulanabilir bir kriptografik kanıt sertifikası ile birlikte sunmak zorundadır2.  
Platformun belirlenimci omurgasında çalışan hafif bir doğrulayıcı (verification validator), bu sertifikayı küresel güvenlik politikaları ve yapısal veri şemaları (SHACL) doğrultusunda inceler9. Doğrulama işlemi başarılı olduğu takdirde, öngörü verisi bir mutasyon olarak değil, yeni bir gUFO:Situation ardılı (successor state) olarak monoton kayıt defterine eklenir11. Bu yeni kayıt, ampirik kalibrasyon kanıtlarını ve kendi öznel belirsizlik parametrelerini içeren bir Kanıta Dayalı Öznel Mantık (EBSL) görüşü olarak mühürlenir12.

## **Sert Bir Sözleşme Olarak Ampirik Kalibrasyon: Konformal Öngörüden Öznel Mantığa Geçiş**

Platformun karar katmanının güvenilirliği, öngörülerin belirsizlik oranlarının gerçeği ne ölçüde yansıttığına bağlıdır14. Bu doğrultuda, platform ile olasılıksal öngörü organı arasında konformal öngörü (conformal prediction) ilkelerine dayanan katı bir kalibrasyon sözleşmesi kurulmuştur14.

### **Konformal p-Değerlerinin EBSL Parametrelerine Matematiksel Dönüşümü**

Gelecekteki olası durumların oluşturduğu ayrık ve kapsayıcı küme ![][image1] olarak tanımlansın13. Henüz gözlemlenmemiş bir ![][image2] girdisi için, olasılıksal öngörücü model ham skorlar veya logit değerleri üretir. İndüktif konformal öngörü (ICP) çerçevesinde, bu skorlar önceden ayrılmış ![][image3] boyutlu bir kalibrasyon kümesi (![][image4]) üzerindeki uyumsuzluk skorları (non-conformity scores) ile karşılaştırılarak kalibre edilmiş p-değerleri vektörüne dönüştürülür12:  
![][image5]  
Burada her bir ![][image6], gerçek ![][image7] etiketinin, aday ![][image8] sınıfı kadar veya ondan daha uyumlu olma olasılığını temsil eder13. Bu p-değerleri, kullanıcı tarafından belirlenen bir ![][image9] hata payı için aşağıdaki konformal kapsama garantisini doğal olarak sağlar12:  
![][image10]  
Burada ![][image11] konformal öngörü kümesidir12.  
Konformal p-değerleri doğrudan bir olasılık ölçüsü olmadığından ve toplamları bire eşit olmak zorunda olmadığından, bu değerler olasılık teorisi yerine imajiner bir imtiyaz dağılımı (possibility distribution) olarak yorumlanır12. Bu mimari, Martin-Bordini kalibrasyon dönüşümünü temel alır12. Öncelikle en yüksek p-değerine sahip olan sınıf tespit edilir:  
![][image12]  
Daha sonra, bu p-değerleri dağılımını normalize etmek ve boş küme dönme riskini bertaraf etmek amacıyla aşağıdaki düzeltilmiş imtiyaz dağılımı (![][image13]) hesaplanır12:  
![][image14]  
![][image15]  
Bu normalizasyon, orijinal konformal güven sınırlarını korurken, en olası durumun her zaman kapsanmasını güvence altına alır12. Elde edilen ![][image13] dağılımı üzerinden, herhangi bir ![][image16] alt durumu için inanç (![][image17]) ve makullük (![][image18]) dereceleri türetilir12:  
![][image19]  
![][image20]  
Eğer durum uzayı iki değerli (binomial) bir karar yapısındaysa (![][image21]), bu sistem doğrudan Kanıta Dayalı Öznel Mantık (EBSL) dörtyüzlüsüne eşlenir18. Bu dörtyüzlü, inanç kütlesi (![][image22]), inançsızlık kütlesi (![][image23]), epistemik belirsizlik (![][image24]) ve önsel taban oranı (![][image25]) parametrelerinden oluşur ve ![][image26] eşitliğini sağlar18. Eşleme denklemleri şu şekildedir:  
![][image27]  
![][image28]  
![][image29]  
Bu formülasyon sayesinde, öngörücü organın epistemik belirsizliği (![][image24]), model tarafından keyfi olarak atanmak yerine, konformal öngörünün ampirik hata payından ve kalibrasyon veri setinin büyüklüğünden matematiksel olarak türetilmiş olur14.

| EBSL Parametresi | Sembol | Matematiksel Karşılığı | Epistemik Anlamı |
| :---- | :---- | :---- | :---- |
| **İnanç Kütlesi** | **![][image22]** | **![][image30]** | Doğrudan kanıtlarla desteklenen doğrulanmış olasılık payı18. |
| **İnançsızlık Kütlesi** | **![][image23]** | **![][image31]** | Karşıt durumu destekleyen ampirik kanıt yoğunluğu18. |
| **Epistemik Belirsizlik** | **![][image24]** | **![][image32]** | Kalibrasyon verisinin eksikliğinden kaynaklanan indirgenebilir bilgi boşluğu18. |
| **Önsel Taban Oranı** | **![][image25]** | Gözlem dışı tarihsel frekans | Bilgi eksikliğinde karar katmanının sığınacağı referans olasılık18. |

### **Skorlama Sözleşmeleri ve Bitemporal Doğrulukla Geri Test Etme**

Olasılıksal öngörücünün performans kalitesi, belirlenimci omurga tarafından sürekli olarak "proper scoring rules" (uygun skorlama kuralları) protokolü üzerinden denetlenir21. Bu denetim, modellerin kendi içsel tahmin güvenlerini yapay olarak şişirmelerini veya saptırmalarını engeller21.

| Skorlama Kuralı | Formül | Optimizasyon Karakteristiği |
| :---- | :---- | :---- |
| **Brier (Karesel) Skoru** | **![][image33]** | Uç tahmin hatalarına karşı daha yumuşak ceza kesen kararlı bir metrik21. |
| **Logaritmik Skor** | **![][image34]** | Gerçekleşen duruma düşük olasılık veren modelleri çok ağır cezalandıran hassas metrik21. |
| **Ağırlıklı Aralık Skoru (WIS)** | **![][image35]** | Çoklu zaman ufku aralık tahminlerinin keskinliğini ve kapsamasını ölçen standart21. |

Geriye dönük testlerin (backtesting) doğruluğu ve veri sızıntısının (look-ahead bias) engellenmesi, bitemporal veri tabanı mimarisi sayesinde mutlak güvence altına alınır3. Bir modelin geçmişteki bir zaman dilimi için başarısı test edilirken, sistem "bilgi saati" (knowledge clock) ile "dünya saati" (world clock) arasındaki farkı koruyan bir zaman yolculuğu sorgusu çalıştırır4. as\_of birleştirme (join) operatörü, sorgu zamanındaki veri tabanı durumunun yalnızca o tarih ve saatte işlenmiş olan delta kayıtlarını görmesine izin verir3:  
![][image36]  
Bu sayede, karar anından sonra sisteme girilen geçmişe dönük düzeltmeler, revizyonlar veya model güncellemeleri geriye dönük test sürecine sızamaz3. Zaman serisindeki yapısal kaymalar (concept drift) ve kalibrasyon bozulmaları, bu bitemporal pencereler üzerinde hesaplanan ampirik Brier skorlarının, konformal sertifikada vaat edilen teorik güven sınırlarını aşmasıyla otomatik olarak tespit edilir21.

## **Nedensel Çekirdek ve Öngörülerin Füzyonu: Gözlemsel ve Müdahaleci Öngörü Ayrımı**

Evrensel Karar Zekası Platformu'nun yerleşik akıl yürütme çekirdeği, Pearl'ün nedensel hiyerarşisinin ikinci ve üçüncü basamaklarında (Müdahale ve Karşıt Gerçeklik) işlem yapabilen özel bir Nedensel İzdüşüm Katmanı içermektedir7. Karar katmanında, gözlemsel öngörüler (Rung 1: İlişkilendirme) ile müdahaleci öngörüler (Rung 2: Politika Öngörüsü) arasındaki ayrım net bir şekilde çizilmeli ve ontolojik olarak izole edilmelidir7.  
Gözlemsel bir öngörü, sisteme müdahale edilmediği varsayımı altında, geçmiş verilerin akış eğilimini hesaplar:  
![][image37]  
Buna karşın, müdahaleci (policy) bir öngörü, sisteme aktif olarak bir ![][image38] eylemi dayatıldığında geleceğin nasıl şekilleneceğini tahmin eder24:  
![][image39]  
Bu iki öngörü türü, platformun monoton kayıt defterinde farklı ontolojik sınıflarla ve katı bir soy kütüğü (provenance) takibiyle saklanır11:

* **gUFO:Situation (Gözlemsel):** Doğal akışında ilerleyen, dışarıdan bir eylemle manipüle edilmemiş gelecek senaryolarını temsil eder.  
* **gUFO:Situation Successors (Müdahale Sonrası):** Nedensel İzdüşüm Katmanı üzerinde gerçekleştirilen do-kalkülüsü grafik ameliyatları ve 3 adımlı (kaçırma, eylem, tahmin) karşıt gerçeklik çözücü algoritmaları neticesinde oluşan spekülatif durum dallarıdır7.

Karar katmanı, eylem planlaması yaparken asla salt gözlemsel öngörülere güvenerek optimizasyon yapmaz. Müdahale içeren her bir alternatif senaryo, geçici bir nedensel alt graf üzerinde simüle edilir, sonuçları bir PCAA doğrulama sertifikası ile mühürlenir ve karar motoruna iletilir2.

## **Graf Üzerinde Hiyerarşik ve Çoklu Zaman Ufku Öngörü Reasüransı: Bilgi Değerine Yayılım**

Gerçek dünya karar sistemlerindeki varlıklar, birbirleriyle doğrusal hiyerarşik veya graf tabanlı konsolidasyon ilişkileriyle bağlıdır (örneğin bölgesel satışların toplamının genel toplama eşit olması gerekliliği)25. Bağımsız öngörü modellerinin ürettiği ham tahminler bu toplamsal kısıtları ihlal eder26. Mimari, bu sorunu çözmek için Minimum Trace (MinT) optimal reasürans çerçevesini kullanır27.

### **Minimum Trace (MinT) ile Hiyerarşik Tutarlılık**

![][image3] elemanlı tüm hiyerarşik varlıkların gözlem vektörü ![][image40], en alt seviyedeki bağımsız ![][image41] varlığın gözlem vektörü ise ![][image42] olsun (![][image43])30. Bu iki vektör, yapıyı kodlayan bir ![][image44] toplama matrisi ile bağlıdır27:  
![][image45]  
Farklı seviyelerdeki modellerden gelen ham, tutarsız baz öngörüler ![][image46] olarak tanımlansın27. MinT algoritması, bu tutarsız öngörüleri belirlenimci kısıt manifolduna projekte eden bir ![][image47] eşleme matrisi bulmayı hedefler27. Reasürans sonrası elde edilen tutarlı öngörüler ![][image48] şöyledir27:  
![][image49]  
Öngörülerin tarafsızlığını (unbiasedness) korumak adına ![][image50] kısıtı altında, tahmin hata kovaryans matrisinin (![][image51]) izini (trace) minimize eden optimal ![][image52] matrisi şu şekilde hesaplanır27:  
![][image53]  
![][image54]  
Burada ![][image55], baz tahmin hatalarının kovaryans matrisidir27. Platform, ![][image55] matrisinin tahmini için veri yoğunluğuna göre dinamik olarak değişen dört farklı yöntem sunar27:

* **OLS Tahmincisi:** ![][image56] kabul eder, hatalar arasındaki korelasyonu ihmal eder27.  
* **Yapısal WLS Tahmincisi:** Hiyerarşik seviyelerin varyanslarını düğüm derinliğine göre ölçeklendirir27.  
* **MinT-Sample Tahmincisi:** Geçmiş kalıntılardan (residuals) elde edilen tam ampirik kovaryans matrisini kullanır27.  
* **MinT-Shrink Tahmincisi:** Schafer-Strimmer büzme (shrinkage) metodunu kullanarak ampirik kovaryansı köşegen hedefe doğru büzüştürür; bu sayede matrisin her zaman pozitif tanımlı ve tersi alınabilir kalmasını sağlar27.

MinT-Shrink, özellikle yüksek boyutlu graflarda ve kısa zaman serilerinde sistemin standart mimari bileşenidir27.

### **Belirsizliğin Bilgi Değeri (VoI) Katmanına Yayılımı**

Elde edilen kalibre edilmiş hiyerarşik olasılık dağılımları ve ilişkili EBSL dörtyüzlüleri, karara bağlanmadan önce Bilgi Değeri (Value of Information \- VoI) analiz katmanına (R26) aktarılır34. Bu süreç, belirsizliğin yüksek olduğu durumlarda kararın ertelenmesi veya ek veri satın alınması gerekip gerekmediğini doğrulamak için kritik bir adımdır36.  
Ayrık aksiyonlar kümesi ![][image57] ve olasılıksal öngörünün tanımladığı gelecek durumlar kümesi ![][image58] olsun38. Her bir durumun gerçekleşme olasılığı ![][image59], ilişkili EBSL parametrelerinden hesaplanır18:  
![][image60]  
Mevcut belirsizlik altında maksimum beklenen fayda (![][image61]) şudur38:  
![][image62]  
Eğer epistemik belirsizlik tamamen çözülürse ve gelecekteki gerçek durum net olarak öğrenilebilirse, beklenen fayda maksimum düzeye çıkar (![][image63])38:  
![][image64]  
Kusursuz Bilginin Beklenen Değeri (EVPI), bu iki değer arasındaki farktır34:  
![][image65]  
![][image66]  
Karar omurgası (R26), EVPI değerini eyleme geçiş aşamasında bir eşik bekçisi olarak kullanır37. Eğer ampirik kalibrasyonun ürettiği epistemik belirsizlik ![][image24] çok yüksekse, bu durum olasılık dağılımının varyansını büyütecek, EVPI değerini yukarı çekecek ve sistemi "Eylemi Ertele ve Ek Bilgi Topla" (Query-More) moduna geçmeye zorlayacaktır15.

## **Maliyet, Hesaplama Karmaşıklığı ve Ölçeklenebilirlik Risklerinin Yönetimi**

Öngörü ve hiyerarşik reasürans mimarisi, platformun yerleşik alt katmanlarından miras kalan iki temel açık ölçeklenebilirlik riskine maruz kalmaktadır.

### **OQ-023 Riskinin Yönetimi**

**OQ-023 (Lider Ölçeklenebilirlik Riski):** Korumalı Datalog± çıkarım mekanizması ve inanç tabanı revizyon işlemleri yalnızca homomorfik olarak ayrıştırılabilen (decomposable) kurallar için paralel çalıştırılabilmektedir; ayrıştırılamayan kurallar sistemi ardışık (sequential) çalışmaya zorlamaktadır \[cite: bilinen açık riskler\].

* **Hafifletme Stratejisi:** Öngörü iş yükleri, tümdengelimsel omurganın iç mantıksal döngüsünden tamamen izole edilmiş yabancı hesaplama rejimlerinde (Polars / PyArrow bellek uzayları) yürütülür39. MinT matris inversiyonu (![][image67] karmaşıklığa sahiptir) ve konformal p-değeri regresyonları, Datalog kovalama (chase) motorunu meşgul etmeden çok çekirdekli BLAS/LAPACK kütüphaneleri üzerinden çözülür13. Karar omurgasına geri beslenen sonuçlar tek bir doğrulanmış işlem paketi (batch-append) olarak yazıldığından, ardışık çalışma darboğazı minimuma indirgenir3.

### **OQ-032 Riskinin Yönetimi**

**OQ-032 (Sınırsız İzdüşüm Riski):** Deneysel bulgular, nedensel veya öngörüsel izdüşümler için oluşturulan alt grafların "birkaç yüz düğüm" sınırını aştığını ve seyrek graflarda bile toplam düğüm sayısının yaklaşık %50'sine (ata düğümler kümesine) kadar genişlediğini kanıtlamıştır \[cite: bilinen açık riskler\].

* **Hafifletme Stratejisi:** Graf izdüşüm işlemi sırasında **Karar-Gerekçeli ![][image68]\-Budama (Decision-Relevance ![][image68]\-Pruning)** uygulanır \[cite: bilinen açık riskler\]. Hedef öngörü düğümü ile olan nedensel etki katsayısı veya karşılıklı bilgi (mutual information) skoru belirlenen ![][image68] eşik değerinin altında kalan tüm düğümler projeksiyondan elenir40. Buna ek olarak, zamanda geriye gidiş ufku (![][image69]) ve öngörü derinliği (![][image70]) için katı sınırlar getirilmiş, alt düğüm sayısı ![][image71]'ü aştığında MinT hata kovaryans matrisi (![][image55]) yalnızca yakın komşuluk ilişkilerini koruyacak şekilde seyrekleştirilmiştir (sparsification)27.

### **Eklemeli Ledger Üzerinde Akışkan ve Artımlı Öngörü**

Kayıt Sistemi monoton ve eklemeli olduğundan, her yeni delta kaydı girildiğinde hiyerarşik öngörü modellerini sıfırdan eğitmek devasa bir hesaplama yükü doğurur3. Bu riski bertaraf etmek adına **Dual-Rate (Çift Hızlı) Akış Mimarisi** tasarlanmıştır:

* **Hızlı Yol (Artımlı Güncelleme):** Yeni gelen işlemler, geçmiş kovaryans matrislerini yeniden hesaplamaksızın, Kalman Filtresi veya Ardışık En Küçük Kareler (RLS) benzeri artımlı algoritmalarla olasılıksal parametreleri ![][image72] sürede günceller3.  
* **Yavaş Yol (Toplu Reasürans):** Ağır MinT optimal projeksiyon matrisi hesaplamaları ve konformal kalibrasyon optimizasyonları, belirli periyotlarla veya hızlı yolda tespit edilen bir kalibrasyon bozulması (concept drift) durumunda asenkron olarak tetiklenir21.

# **PROJECT UPDATE**

### **Key Decisions and Rationale (Kararlar ve Gerekçeler)**

> 1. **MinT-Shrink Algoritmasının Standartlaştırılması:** Platform genelindeki tüm hiyerarşik ve çoklu varlık zaman serisi tutarlılık işlemleri için MinT-Shrink algoritmasının varsayılan reasürans yöntemi olarak kullanılmasına karar verilmiştir27. Bu karar, geleneksel aşağıdan yukarıya (bottom-up) veya yukarıdan aşağıya (top-down) yaklaşımların aksine, MinT-Shrink'in doğrusal kısıtları sıfır hata ile korurken tahmin varyansını teorik olarak minimize etmesi gerekçesiyle alınmıştır27.  
> 2. **Martin-Bordini Normalizasyonunun Zorunlu Kılınması:** Konformal öngörü p-değerlerinin EBSL parametrelerine eşlenmesinde Martin-Bordini yönteminin kullanılması zorunlu hale getirilmiştir12. Bu yöntem, diğer olasılık dışı normalizasyon şemalarına kıyasla, konformal kapsama garantisini ampirik olarak bozmaması ve yüksek güven gereksinimlerinde boş küme üretilmesini engellemesi nedeniyle tercih edilmiştir12.  
> 3. ![][image68]**\-Budama ve Zaman Ufku Sınırlandırmalarının Devreye Alınması:** OQ-032 sınırsız izdüşüm riskini yönetmek amacıyla, nedensel ata grafları oluşturulurken ![][image68] bilgi eşiği altında kalan ilişkilerin budanması ve zaman pencerelerine üst sınır getirilmesi mimari bir zorunluluk olarak sisteme entegre edilmiştir \[cite: bilinen açık riskler\].

### **Conflicts with Settled Substrate and Resolutions (Uyuşmazlıklar ve Çözümler)**

* **Çelişki (Paraconsistent Fact Isolation vs. Coherence Constraints):** Platformun alt katmanlarında yer alan çıkarım omurgası, ABox düzeyindeki çelişkili verileri Belnap-Dunn mantığı ve C5 Ayrım Kuralı ile izole ederek akışın kesilmesini engellemektedir \[cite: SETTLED SUBSTRATE\]. Ancak hiyerarşik sistemlerde alt düğümlerin toplamının üst düğüme eşit olmaması (tutarsızlık), çıkarım omurgası tarafından çözülmesi gereken yapısal bir mantıksal çelişki olarak algılanacaktır26.  
* **Çözüm:** Olasılıksal öngörü organından çıkan tutarsız verilerin doğrudan monoton kayıt defterine yazılması engellenmiştir. Öngörü verileri yalnızca yabancı hesaplama rejiminde çalışan MinT filtresinden geçip tamamen tutarlı ve doğrulanmış bir gUFO:Situation haline geldikten sonra monoton ledger'a yazılabilir11. Böylece çıkarım omurgasının paraconsistent izolasyon mekanizmaları gereksiz yere tetiklenmemiş olur.

### **New Open Questions (Yeni Açık Sorular)**

> 1. **Dışı-Gözlem Verilerde Konformal Geçerlilik Kaybı:** Zaman serisindeki ani rejim değişiklikleri ve yapısal kırılmalar sırasında konformal öngörünün temel dayanağı olan "değiştirilebilirlik" (exchangeability) varsayımı çöktüğünde, EBSL üzerindeki epistemik belirsizliğin (![][image24]) güven sınırları dinamik olarak nasıl düzeltilmelidir14?  
> 2. **Do-Kalkülüsünün EBSL Önsel Taban Oranları Üzerindeki Etkisi:** Causal Projection Layer üzerinde gerçekleştirilen bir ![][image73] müdahalesi, ilişkili alt graflardaki öznel inanç taban oranlarını (![][image25]) ve Dunn Dörtyüzlüsü üzerindeki çelişki (conflict) parametrelerini ne ölçüde manipüle etmektedir18?

### **Proposed ADR Entries (Önerilen ADR Kayıtları)**

#### **ADR-049: Minimum Trace (MinT) ile Hiyerarşik Tutarlılık Standartlaştırması**

* **Durum:** Önerildi  
* **Gerekçe:** Platform içindeki çoklu zaman serisi ve düğüm öngörülerinin hiyerarşik kısıtlar altında tutarlı olmasını sağlamak26.  
* **Karar:** Tüm hiyerarşik zaman serisi projeksiyonlarında ampirik kovaryans büzme (MinT-Shrink) tabanlı reasürans algoritması uygulanacaktır27.  
* **Sonuçlar:** Matematiksel olarak tutarsız olan bağımsız tahminler belirlenimci kısıt manifolduna projekte edilir; tahmin varyansı ve karar aşamasındaki çelişkili durum olasılıkları minimize edilir27.

#### **ADR-050: Konformal İnanç Fonksiyonları İçin Martin-Bordini Entegrasyonu**

* **Durum:** Önerildi  
* **Gerekçe:** Olasılıksal modellerin ürettiği tahminlerin güvensizliğini keyfi olmaktan çıkarıp ampirik ve doğrulanabilir kalibrasyon sınırlarına bağlamak12.  
* **Karar:** Öngörücü organlar, çıktılarını konformal p-değerleri üzerinden hesaplayacak ve bu değerleri Martin-Bordini normalizasyon algoritması ile EBSL dörtyüzlülerine eşleyecektir12.  
* **Sonuçlar:** Güvenlik kritik kararlarda epistemik belirsizlik (![][image24]) matematiksel bir ampirik sözleşmeye bağlanır ve Bilgi Değeri (VoI) hesaplamaları daha gerçekçi güven aralıkları ile beslenir19.

### **Self-Assessed Confidence Rating and Weakest Citation (Güven Derecesi ve En Zayıf Atıf Analizi)**

* **Güven Derecesi:** 9/10  
* **En Zayıf Atıf Analizi:** Bu teknik raporda nedensel öngörülerin ve karşıt gerçeklik analizlerinin ampirik tüketici davranışları üzerindeki rejim kaymalarını modellemek amacıyla başvurulan Moldova Cumhuriyeti tüketici fiyat endeksi analizi, teorik olarak en zayıf ampirik referansı oluşturmaktadır41. Bu çalışma, uluslararası düzeyde kabul görmüş, hakemli ve genel geçer bir istatistiksel veya bilgisayar bilimi metodolojisinden ziyade, yerel makroekonomik veriler üzerinde yapılmış spesifik bir regresyon ve Chow testi analizi içerdiğinden, platformun evrensel matematiksel algoritmalarına referans olma kapasitesi core literatüre kıyasla daha sınırlıdır8.

#### **Alıntılanan çalışmalar**

> 1. Inputs matter …. n'est-ce pas \- Tony Fish, [https://opengovernance.net/inputs-matter-nest-ce-pas-2f1186cac7c5](https://opengovernance.net/inputs-matter-nest-ce-pas-2f1186cac7c5)  
> 2. The Weird Machines in Proof-Carrying Code, [https://www.ieee-security.org/TC/SPW2014/papers/5103a209.PDF](https://www.ieee-security.org/TC/SPW2014/papers/5103a209.PDF)  
> 3. Just-in-Time Historical State Reconstruction for Low-Latency Financial Trading with Large Language Models \- MDPI, [https://www.mdpi.com/2673-2688/7/4/117](https://www.mdpi.com/2673-2688/7/4/117)  
> 4. In finance, time series data is not optional \- Opto Investments Optonaut Blog, [https://thesis.optoinvest.com/posts/time\_series\_data/](https://thesis.optoinvest.com/posts/time_series_data/)  
> 5. Bridging Gaps Between Subjective Logic and Semantic Web, [https://www.cs.vu.nl/\~wanf/pubs/bridging-gaps.pdf](https://www.cs.vu.nl/~wanf/pubs/bridging-gaps.pdf)  
> 6. Calibration of probabilistic predictions, [https://calibration-workshop.github.io/slides/Keynote\_Johanna\_Ziegel.pdf](https://calibration-workshop.github.io/slides/Keynote_Johanna_Ziegel.pdf)  
> 7. Prediction \- Grokipedia, [https://grokipedia.com/page/Prediction](https://grokipedia.com/page/Prediction)  
> 8. Proof-Carrying Code \- George C. Necula \- School of Computer Science Carnegie Mellon University Pittsburgh, Pennsylvania 15213–3891, [https://homes.cs.washington.edu/\~mernst/teaching/6.893/readings/necula-popl97.pdf](https://homes.cs.washington.edu/~mernst/teaching/6.893/readings/necula-popl97.pdf)  
> 9. 5 Proof-Carrying Code \- MIT Press Direct, [https://direct.mit.edu/books/edited-volume/chapter-pdf/2389913/9780262281591\_cae.pdf](https://direct.mit.edu/books/edited-volume/chapter-pdf/2389913/9780262281591_cae.pdf)  
> 10. Proof-Carrying Code with Untrusted Proof Rules \- (EECS) at UC Berkeley, [https://people.eecs.berkeley.edu/\~necula/Papers/sfpol\_isss02.pdf](https://people.eecs.berkeley.edu/~necula/Papers/sfpol_isss02.pdf)  
> 11. Subjective Logic for Aggregating Uncertain Data \- YTG Central, [https://central.yourtext.guru/subjective-logic-for-aggregating-uncertain-data/](https://central.yourtext.guru/subjective-logic-for-aggregating-uncertain-data/)  
> 12. Learning Calibrated Belief Functions from Conformal Predictions, [https://proceedings.mlr.press/v215/martin-bordini23a/martin-bordini23a.pdf](https://proceedings.mlr.press/v215/martin-bordini23a/martin-bordini23a.pdf)  
> 13. Learning calibrated belief functions from conformal predictions, [https://proceedings.mlr.press/v215/martin-bordini23a.html](https://proceedings.mlr.press/v215/martin-bordini23a.html)  
> 14. (PDF) An Uncertainty Quantification Method Based on Evidence Theory and Conformal Prediction \- ResearchGate, [https://www.researchgate.net/publication/398399482\_An\_Uncertainty\_Quantification\_Method\_Based\_on\_Evidence\_Theory\_and\_Conformal\_Prediction](https://www.researchgate.net/publication/398399482_An_Uncertainty_Quantification_Method_Based_on_Evidence_Theory_and_Conformal_Prediction)  
> 15. Evidential Deep Learning \- Amitesh Badkul, [https://amiteshbadkul.github.io/blog/2026/evidential-learning/](https://amiteshbadkul.github.io/blog/2026/evidential-learning/)  
> 16. ICML Poster Conformal Prediction as Bayesian Quadrature, [https://icml.cc/virtual/2025/poster/45390](https://icml.cc/virtual/2025/poster/45390)  
> 17. Evidential Uncertainty Sets in Deep Classifiers Using Conformal Prediction \- GitHub, [https://raw.githubusercontent.com/mlresearch/v230/main/assets/karimi24a/karimi24a.pdf](https://raw.githubusercontent.com/mlresearch/v230/main/assets/karimi24a/karimi24a.pdf)  
> 18. Subjective logic \- Grokipedia, [https://grokipedia.com/page/Subjective\_logic](https://grokipedia.com/page/Subjective_logic)  
> 19. Evidence-based discounting rule in subjective logic \- SciSpace, [https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf](https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf)  
> 20. Reliable Classifications with Guaranteed Confidence using the Dempster-Shafer Theory of Evidence \- AWS, [https://ecmlpkdd-storage.s3.eu-central-1.amazonaws.com/preprints/2024/lncs14941/lncs14941384.pdf](https://ecmlpkdd-storage.s3.eu-central-1.amazonaws.com/preprints/2024/lncs14941/lncs14941384.pdf)  
> 21. Forecast Scoring and Calibration \- Stat.berkeley.edu, [https://www.stat.berkeley.edu/\~ryantibs/statlearn-s23/lectures/calibration.pdf](https://www.stat.berkeley.edu/~ryantibs/statlearn-s23/lectures/calibration.pdf)  
> 22. Backtesting Without Cheating: Bitemporal Joins, As-Of Correctness, and the Sahm Rule | by Kyle Jones | Jun, 2026 | Medium, [https://medium.com/@kyle-t-jones/backtesting-without-cheating-bitemporal-joins-as-of-correctness-and-the-sahm-rule-d762f0d4057d](https://medium.com/@kyle-t-jones/backtesting-without-cheating-bitemporal-joins-as-of-correctness-and-the-sahm-rule-d762f0d4057d)  
> 23. CVPR Poster Conformal Prediction for Zero-Shot Models \- The Computer Vision Foundation, [https://cvpr.thecvf.com/virtual/2025/poster/33189](https://cvpr.thecvf.com/virtual/2025/poster/33189)  
> 24. Modification-Considering Value Learning for Reward Hacking Mitigation in RL \- arXiv, [https://arxiv.org/html/2606.28955v1](https://arxiv.org/html/2606.28955v1)  
> 25. Forecast hierarchical time series with an ARIMA\_PLUS univariate model | BigQuery, [https://docs.cloud.google.com/bigquery/docs/arima-time-series-forecasting-with-hierarchical-time-series](https://docs.cloud.google.com/bigquery/docs/arima-time-series-forecasting-with-hierarchical-time-series)  
> 26. Time Series 20 — Hierarchial Forecasting and Forecast Reconciliation | by Abhishek Jain, [https://medium.com/@abhishekjainindore24/time-series-20-hierarchial-forecasting-and-forecast-reconciliation-4c9900bb75dd](https://medium.com/@abhishekjainindore24/time-series-20-hierarchial-forecasting-and-forecast-reconciliation-4c9900bb75dd)  
> 27. Hierarchical Forecast Reconciliation via Minimum Trace (MinT) \- MetricGate, [https://metricgate.com/docs/hierarchical-forecast-reconciliation-mint/](https://metricgate.com/docs/hierarchical-forecast-reconciliation-mint/)  
> 28. 11.3 Forecast reconciliation | Forecasting: Principles and Practice (3rd ed) \- OTexts, [https://otexts.com/fpp3/reconciliation.html](https://otexts.com/fpp3/reconciliation.html)  
> 29. Optimal Forecast Reconciliation for Hierarchical and Grouped Time Series Through Trace Minimization \- IDEAS/RePEc, [https://ideas.repec.org/a/taf/jnlasa/v114y2019i526p804-819.html](https://ideas.repec.org/a/taf/jnlasa/v114y2019i526p804-819.html)  
> 30. Hierarchical Time Series Forecasting with Robust Reconciliation \- arXiv, [https://arxiv.org/html/2510.20383v1](https://arxiv.org/html/2510.20383v1)  
> 31. An Alternative Proof of Minimum Trace Reconciliation, WP/22/136, July 2022 \- International Monetary Fund, [https://www.imf.org/-/media/files/publications/wp/2022/english/wpiea2022136-print-pdf.pdf](https://www.imf.org/-/media/files/publications/wp/2022/english/wpiea2022136-print-pdf.pdf)  
> 32. How to Forecast Hierarchical Time Series \- Towards Data Science, [https://towardsdatascience.com/how-to-forecast-hierarchical-time-series-75f223f79793/](https://towardsdatascience.com/how-to-forecast-hierarchical-time-series-75f223f79793/)  
> 33. Iterative Trace Minimization for the Reconciliation of Very Short Hierarchical Time Series, [https://arxiv.org/html/2409.18550v2](https://arxiv.org/html/2409.18550v2)  
> 34. Expected Value of Perfect Information (EVPI) | Bohrium, [https://www.bohrium.com/en/sciencepedia/feynman/keyword/expected\_value\_of\_perfect\_information\_(evpi)](https://www.bohrium.com/en/sciencepedia/feynman/keyword/expected_value_of_perfect_information_\(evpi\))  
> 35. Value of information \- Wikipedia, [https://en.wikipedia.org/wiki/Value\_of\_information](https://en.wikipedia.org/wiki/Value_of_information)  
> 36. Value of Information \- SINTEF, [https://www.sintef.no/contentassets/11da6d67207348db98a30ddbdf3b0bba/lecture1\_eidsvik\_geilo.pdf](https://www.sintef.no/contentassets/11da6d67207348db98a30ddbdf3b0bba/lecture1_eidsvik_geilo.pdf)  
> 37. The value of information in fisheries management: North Sea herring as an example, [https://academic.oup.com/icesjms/article-pdf/66/10/2278/29135768/fsp206.pdf](https://academic.oup.com/icesjms/article-pdf/66/10/2278/29135768/fsp206.pdf)  
> 38. A Simplified Method for Value of Information Using Constructed Scales | Decision Analysis, [https://pubsonline.informs.org/doi/10.1287/deca.2023.0474](https://pubsonline.informs.org/doi/10.1287/deca.2023.0474)  
> 39. FAQ'S \- ArcticDB, [https://arcticdb.io/faqs/](https://arcticdb.io/faqs/)  
> 40. Publications | Yusuf Sale, [https://yusufsale.com/publications/](https://yusufsale.com/publications/)  
> 41. “COMPETITIVENESS AND INNOVATION IN THE KNOWLEDGE ECONOMY” \- Conference ASEM, [https://conference.ase.md/files/conferinte/main/Programme\_and\_Abstracts\_2025\_r5.pdf](https://conference.ase.md/files/conferinte/main/Programme_and_Abstracts_2025_r5.pdf)











































































---

## BIBLE INTEGRATION RECORD (2026-07-24, Phase 5 → Bible v0.7)

**Headline:** Forecasting engine specified

**ADRs / OQs / RJs:** ADR-047 (MinT-Shrink hierarchical reconciliation → forecasts enter ledger only as coherent gUFO:Situation), ADR-048 (Martin-Bordini conformal→EBSL calibration; observational-vs-do-conditioned split). Opened OQ-036 (conformal validity under regime change), OQ-037 (do-intervention effect on EBSL base-rates). Source ADR-049/050 renumbered (collided with R33).

**Role in the DECISION layer:** Calibration→EBSL contract makes forecast uncertainty empirical, not asserted; feeds realistic VoI to R26's spine.

**Meta:** base64 images stripped on import. Integrated into COMPANY_BIBLE.md §8 (component status), §11 (ADR log), §16 (open questions), §17 (rejected ideas), Version History v0.7. Phase 5 convergence: this engine projects out of the monotone record through the unified Decision-IR (ADR-042) and is bounded by decision-relevance γ-pruning (ADR-046).
