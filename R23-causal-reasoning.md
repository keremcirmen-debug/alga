# **Evrensel Karar İstihbaratı Platformu İçin Nedensel Çıkarım Mimarisi: Çift-Zamanlı Bilgi Grafikleri Üzerinde Yapısal Nedensel Modellerin Projeksiyonu ve OQ-027 Karar Yol Ayrımı**

Evrensel Karar İstihbaratı Platformunun gelişim sürecinde, mantıksal çıkarsama ile istatistiksel nedensellik teorilerini bir araya getiren "Nedensellik Çekirdeği" (Reasoning Kernel) tasarımı, mimari bütünlüğün korunması açısından kritik bir eşiğe ulaşmıştır. Bu çalışma, platformun Faz 4 geliştirme aşamasını başlatan temel mimari çatallanmayı çözüme kavuşturmakta ve elde edilen kuramsal sentezi ortaya koymaktadır.

## **Giriş ve OQ-027 Mimari Karar Yol Ayrımı**

Platformun "Nedensellik Çekirdeği" tasarımı, öncelikle OQ-027 olarak kodlanan temel bir yapısal çelişkiyi çözümlemek zorundadır:  
Judea Pearl'ün üç basamaklı nedensel hiyerarşisi — gözlemsel ilişkilendirme (1. basamak), müdahaleci do-kalkülüsü (2. basamak) ve karşıt-olaksal çıkarım için gereken Yapısal Nedensel Model (SCM) mekanizmaları (3. basamak) — platformun salt-eklenebilir, monoton ve çift-zamanlı Korumalı Datalog± kayıt katmanında doğrudan mı temsil edilip hesaplanmalıdır; yoksa bu kayıttan yansıtılan dedike bir nedensel projeksiyon katmanına mı ihtiyaç duyulmaktadır?

Bu sorunun yanıtı, mantıksal programlama dillerinin monotonluk sınırları ile fiziksel nedensel müdahalelerin doğası arasındaki ontolojik uyumsuzlukta yatmaktadır. Pearl'ün nedensel çerçevesinde, Rung 2 düzeyinde bir müdahalenin (![][image1]\-operatörü) matematiksel temsili, hedef değişkene gelen tüm nedensel etkilerin ortadan kaldırılmasını, yani grafik ameliyatını (graph surgery/mutilation) zorunlu kılar1. Bu ameliyat, müdahale edilen düğüme yönelen tüm yapısal denklemlerin ve yönlendirilmiş yayların silinmesi anlamına gelir1.  
Platformun yerleşik veri tabanı katmanı ise kesinlikle monoton, çift-zamanlı ve yalnızca-eklenebilir (append-only) bir yapıya sahiptir; fiziksel silme işlemi barındırmaz3. Monoton bir mantık sisteminde, bir kuralın veya ilişki yayının fiziksel olarak "silinmesi", sistemin tümdengelimsel bütünlüğünü ve Korumalı Datalog± dilinin sunduğu PTIME veri karmaşıklığı garantilerini tehlikeye atar4. Eğer do-kalkülüsü ameliyatları doğrudan bu taban üzerinde koşturulmaya çalışılırsa, her müdahale kararı için kuralların geri çekilmesi (retraction) gerekecek, bu da paratutarlı inanç revizyonu kaskadlarını tetikleyerek platformun en büyük çalışma riski olan OQ-023 "ardışık yürütme dar boğazını" doğrudan aktifleştirecektir.  
Bu nedenle mimari kararımız net bir biçimde **Dedike Nedensel Projeksiyon Katmanı (Option B)** yönündedir.  
Kayıt sistemi, gözlemsel verileri, meta-nedensel kısıtları ve epistemik durumları çift-zamanlı ve sarsılmaz bir monotonlukla depolar3. Bir nedensel sorgu tetiklendiğinde, platform bu ana kayıttan geçici (transient) ve doğrusal olmayan cebirsel hesaplamalara uygun bir "sanal nedensel grafik projeksiyonu" üretir6. do-kalkülüsü ameliyatları ve karşıt-olaksal senaryolar bu yalıtılmış projeksiyon katmanında çalıştırılır1. Aşağıdaki tabloda her iki seçeneğin mimari kriterlere göre karşılaştırması sunulmaktadır:

| Değerlendirme Kriteri | Doğrudan Kayıt Üzerinde Hesaplama (Seçenek A) | Dedike Nedensel Projeksiyon Katmanı (Seçenek B \- Seçilen) |
| :---- | :---- | :---- |
| **Monotonluk Korunumu** | Do-kalkülüsü için gereken grafik ameliyatı, kuralların veya yayların silinmesini zorunlu kılarak monotonluğu ihlal eder1. | Sistem kaydı kesinlikle monoton kalır; grafik ameliyatı sadece geçici yansıtılan alt-grafikler üzerinde koşturulur6. |
| **OQ-023 Performans Riski** | Cebirsel müdahale adımları doğrusal dışı kurallar üreterek Datalog chase işlemini ardışık çalışmaya zorlar ve sistemi kilitler5. | Nedensel analiz mantıksal veri tabanından izole edilerek dedike çözücülere devredilir; ana chase paralel kalır7. |
| **Bitemporal Entegrasyon** | Geçerlilik zamanı (![][image2]) ve işlem zamanının (![][image3]) silinen ilişkilerle eşlenmesi mantıksal döngülere yol açar3. | Müdahaleler ve bunların sonuçları yeni bitemporal durumlar olarak ana deftere eklenir, geçmiş korunur8. |
| **Cebirsel Hesaplama Uyumu** | Warded Datalog± Horn-faydaları cebirsel bölme, olasılık integral eşleme işlemlerini yerel olarak desteklemez10. | GQL/Cypher benzeri genişletilmiş grafik sorguları ve olasılıksal kütüphaneler projeksiyon katmanında tam uyumla çalışır6. |

## **1\. SCM'lerin, Nedensel DAG'ların ve do-Operatörünün RDF-star ve gUFO Üzerinde Temsili**

Yapısal Nedensel Modellerin (SCM) platform ontolojisine entegrasyonu, Alford (2026) tarafından formüle edilen ve yapısal olarak eksiksiz bir bilgi temsil sisteminin zorunlu olarak nedensel ilişkileri birinci sınıf (first-class) veritabanı nesneleri olarak ele alması gerektiğini kanıtlayan "Eşdeğerlik Teoremi" üzerine inşa edilmiştir3.  
Bir SCM, ekzojen değişkenler ![][image4], endojen değişkenler ![][image5] ve bu değişkenleri birbirine bağlayan yapısal denklemler ![][image6] kümesinden oluşur2. Bu bileşenlerin RDF-star ve gUFO (Unified Foundational Ontology) standartlarına göre modellenmesi şu şekilde gerçekleştirilir:

* **Nedensel Değişkenler (Nodes)**: gUFO çerçevesinde soyut veritabanı alanları olarak değil, somut varlıklara içsel olarak bağlı olan nitelikler (gufo:Quality) veya modlar (gufo:IntrinsicMode) olarak reifiye edilir9. Değişkenlerin aldığı anlık değerler gufo:hasQualityValue veri özellikleri ile eşleşir9.  
* **Nedensel İlişkiler (Edges)**: İki değişken arasındaki yönlendirilmiş nedensel etki, RDF-star'ın gömülü üçlü (embedded triple) yapısı kullanılarak modellenir12. Bu sayede nedensel yayın kendisi bir nesne haline gelerek bitemporal geçerlilik aralıkları, güven dereceleri (EBSL tensörleri) ve yapısal denklem meta-verileri taşıyabilir3.  
* **Yapısal Denklemler (F)**: Nedensel yaya bağlanan cebirsel veya mantıksal kurallar, RDF-star nesnelerine atanan platform:hasMechanism özellikleri ile kayıt altına alınır13.

Kod snippet'i  
\# RDF-star ve gUFO Uyumlu Meta-Nedensel Grafik Gösterimi  
@prefix gufo: \<http://purl.org/nemo/gufo\#\> .  
@prefix platform: \<http://platform.universal.di/ontology/\> .

\# Somut Bir Nesne ve Ona Bağlı Nedensel Kalite Tanımları  
platform:Vessel\_01 a gufo:FunctionalComplex ;  
    rdfs:label "Endüstriyel Reaktör Tankı 01"@tr .

platform:Temperature\_T a gufo:Quality ;  
    gufo:inheresIn platform:Vessel\_01 .

platform:Pressure\_P a gufo:Quality ;  
    gufo:inheresIn platform:Vessel\_01 .

\# RDF-star SCM İlişki Ağının Kurulması  
\<\< platform:Temperature\_T platform:causes platform:Pressure\_P \>\>  
    a platform:CausalEdge ;  
    platform:structuralEquation "P := 1.2 \* T \+ e\_P" ;  
    platform:hasUncertainty platform:EBSL\_Tensor\_01 ;  
    gufo:hasBeginPointInXSDDateTimeStamp "2026-03-30T12:00:00Z"^^xsd:dateTimeStamp .

Monotonluğun ihlal edilmesini önlemek adına platform, "Recursive Worlds" (Özyinelemeli Dünyalar) modelini ve gUFO'nun durum (gufo:Situation) taksonomisini kullanır8. Rung 2 düzeyindeki bir ![][image7] müdahalesi tetiklendiğinde, platform ana veritabanına yeni bir durum ekler: platform:InterventionalSituation8. Bu durum, gözlemsel duruma (platform:FactualSituation) tarihsel olarak bağımlıdır (gufo:historicallyDependsOn)8 ancak kendi içerisinde ![][image8] değişkeninin yapısal denklemini sabitleyen bir kural kümesi içerir17.  
Projeksiyon motoru bu iki durumu ayrıştırarak, bellek üzerinde geçici bir görünüm (mutilated view) oluşturur6. Bu sanal görünümde, ![][image8] düğümüne gelen tüm geleneksel yaylar ve denklemler dinamik olarak elenir; ![][image8] sabit bir ![][image9] değerine bağlanır ve sistem diğer tüm endojen düğümlerin değerlerini bu yeni girdiye göre yeniden türetir1. Böylece, hiçbir fiziksel silme veya kural iptali yapılmaksızın, salt-eklenebilir veritabanı monotonluğu tam anlamıyla korunmuş olur.

## **2\. Gözlemsel, Müdahalesel ve Zamansal Verilerden Nedensel Keşif**

Nedensel keşif (causal discovery), gözlemsel ve kısıtlı müdahalesel verilerden hareketle yönlendirilmiş nedensel grafiğin (DAG) otomatik olarak öğrenilmesi sürecidir18. Platformun zamansal ve çift-zamanlı mimarisi bu sürece hem güçlü kısıtlar getirmekte hem de bazı metodolojik zorluklar yaratmaktadır.

### **Nedensel Keşif Boru Hattı**

Mimaride konumlandırılan nedensel keşif boru hattı, üç farklı metodolojik yaklaşımı aşamalı olarak koordine eder:

> 1. **Kısıt Tabanlı Yöntemler (Constraint-based)**: PCMCI ve FCI algoritmaları, veri kümesi üzerinde koşullu bağımsızlık (CI) testleri gerçekleştirerek nedensel iskeleti (skeleton) belirler18. PCMCI, özellikle zaman serilerindeki otokorelasyonu ve gecikmeli etkileri kontrol altında tutmak için boru hattının ilk adımını oluşturur18.  
> 2. **Skor Tabanlı Yöntemler (Score-based)**: En Yakın Tepeler Kümesi Araması (GES) algoritması, Bayesian Bilgi Kriteri (BIC) veya BDeu skorlarını optimize ederek en yüksek olasılıklı nedensel grafik adaylarını seçer18.  
> 3. **Fonksiyonel / Katkılı Gürültü Modelleri (ANM \- Additive Noise Models)**: Koşullu bağımsızlık testlerinin yönünü belirleyemediği (gözlemsel olarak eşdeğer olan ![][image10] ve ![][image11] gibi) durumlarda, doğrusal olmayan ANM'ler devreye girer18. Bu modeller, gürültü teriminin (![][image12]) nedensel değişkenden bağımsız olduğu varsayımıyla yön tayini yapar20.

### **DatalogMTL ve Çift-Zamanlılığın Etkileri**

Platformun yerleşik zamansal bileşenleri, nedensel keşif algoritmalarının arama uzayını daraltmakta eşsiz bir avantaj sunar. DatalogMTL (Metrik Zamanlı Datalog), rasyonel zaman çizgisi üzerinde çalışan ![][image13] (her zaman geçmişte) ve ![][image14] (sometime geçmişte) gibi metrik zamansal operatörler içerir21.  
Bu zamansal ilişkiler, nedensel asimetri ilkesini mantıksal olarak zorunlu kılar23: fiziksel bir neden, geçerlilik zamanında (![][image2]) kendisinden önce gelen bir sonuç doğuramaz. DatalogMTL kuralları aracılığıyla, zaman içindeki olayların sıralaması otomatik olarak birer yön kısıtı olarak nedensel keşif motoruna enjekte edilir. Bu kısıtlar, PC veya PCMCI algoritmalarının skelet yönlendirme aşamasındaki olası yön kombinasyonlarını dramatik ölçüde budar18. Böylece, gereksiz koşullu bağımsızlık testlerinin sayısı azalır ve OQ-023'ün ardışık hesaplama dar boğazı riski önemli ölçüde hafifletilir.  
Buna karşın, platformun çift-zamanlılık (bitemporality) özelliği metodolojik bir tehlike barındırır. İşlem zamanı (![][image3]), verinin veritabanına yazıldığı anı temsil eder ve gerçek dünyadaki oluşma zamanı olan geçerlilik zamanından (![][image2]) bağımsızdır (gecikmeli veri girişi vb.)3.  
Eğer nedensel keşif algoritmaları doğrudan ham işlem zamanı dizilimlerini kullanırsa, sisteme geç girilen veriler nedeniyle yanlış nedensel ilişkiler öğrenebilir. Bu durumu engellemek için, projeksiyon katmanı verileri keşif algoritmasına sunmadan önce geçerlilik zamanı ekseninde (![][image2]) yeniden sıralar ve işlem zamanına göre bir bilgi kesiti (snapshot) uygulayarak veri sızıntılarını ve nedensel yanılsamaları bloke eder.

## **3\. Tanımlanabilirlik, Karıştırıcı Etkiler ve Kanıt Ağacı Provenansı**

Bir nedensel sorgunun gözlemsel veriler üzerinden tutarlı bir şekilde tahmin edilip edilemeyeceğini belirleyen tanımlanabilirlik (identifiability) sorunu24, platformun tümdengelimsel kanıt ağaçları (proof trees) ve eksik veri grafikleri (m-graphs) ile entegre edilerek çözülmüştür.

### **Tanımlanabilirlik Kriterleri ve ID Algoritması**

Sanal nedensel katman, Shpitser ve Pearl (2006) tarafından geliştirilen ve gözlemlenemeyen gizli karıştırıcıların (latent confounders) varlığında intervensiyonel dağılımları hesaplayan eksiksiz **ID Algoritmasını** yerel olarak barındırır24. Bu kapsamda üç ana araç kullanılır:

> 1. **Arka Kapı (Backdoor) Kriteri**: Müdahale edilen ![][image8] ile sonuç ![][image15] arasındaki tüm sahte (spurious) yolları kapatacak, ancak ![][image8]'in ardılı olmayan bir ![][image16] gözlemlenebilir değişkenler kümesinin tespit edilmesidir1.  
> 2. **Ön Kapı (Frontdoor) Kriteri**: ![][image8] ile ![][image15] arasında kontrol edilemeyen gizli bir karıştırıcı ![][image4] varken, ![][image8]'ten doğrudan etkilenen ve ![][image4] ile doğrudan ilişkisi olmayan tek yönlü bir aracı değişken ![][image17] üzerinden nedensel etkinin dolaylı olarak hesaplanmasıdır1.  
> 3. **Çit (Hedge) Kriteri**: ID algoritması, graf üzerinde tanımlanamazlık yaratan "çit" (hedge) yapılarının varlığını kontrol eder24. Çit yapısı tespit edildiği anda algoritma başarısızlık (FAIL) bayrağı kaldırarak tanımlanamayan nedensel çıkarımların hatalı bir biçimde hesaplanmasını engeller24.

### **Kanıt Ağacı Provenansı ile İlişki**

Platformun Warded Datalog± tümdengelim motoru, yapılan her çıkarım için warded forest algoritması aracılığıyla otomatik olarak bir mantıksal kanıt ağacı (proof tree) üretir4. Bu kanıt ağacı, nedensel katman için karıştırıcı etkilerin haritalandırılmasında birincil kaynak işlevi görür:

* **Endojen Değişkenlerin (![][image5]) Tespiti**: Kanıt ağacındaki her bir intensional türetilmiş kural (IDB atomu), SCM içerisindeki bir endojen değişkene ve onun mantıksal yapısal denklemine karşılık gelir5.  
* **Gizli Karıştırıcıların (![][image4]) Keşfi**: Eğer iki farklı kanıt ağacı kolu, veritabanının zemin katmanında (EDB atomları) doğrulanmamış ortak bir geçmişe veya ortak bir paratutarlı bilgi kaynağına dayanıyorsa, bu kaynak otomatik olarak nedensel grafikte bir "gizli karıştırıcı aday düğümü" (![][image4]) olarak işaretlenir7.

Bu sayede platform, veritabanı şemasındaki gizli karıştırıcıları el yordamıyla aramak yerine, mantıksal türetme geçmişinden (provenance) otomatik olarak çıkarır30.

### **Eksik Veri Durumlarında m-Grafikler ile İyileştirme**

Gerçek dünya operasyonlarında veriler sıklıkla eksiktir20. Platform, eksik veri mekanizmasını Mohan ve Pearl'ün geliştirdiği **Eksiklik Grafikleri (m-graphs)** teorisi ile formüle eder33. Her değişken ![][image8] için bir gözlemlenebilirlik göstergesi (![][image18]) ve gözlemlenen değer (![][image19]) tanımlanır35:  
![][image20]  
Platform, verinin rastgele eksik olma durumlarını grafik yapısı üzerinden d-ayrım (d-separation) kriterleri ile doğrular33:  
![][image21]  
Verinin MAR veya MCAR olmadığı (MNAR \- rastgele eksik olmama durumu) senaryolarda bile, platform m-grafiği üzerindeki d-ayrım yollarını analiz ederek hedef olasılık dağılımının tutarlı bir şekilde geri kazanılıp kazanılamayacağını (recoverability) matematiksel olarak denetler35. Eğer m-grafiği recoverability kriterini sağlıyorsa, eksik veriye rağmen nedensel tahminler yanlılık oluşturmadan başarıyla hesaplanır33.

## **4\. Subjective-Logic/EBSL Belirsizliğinin Yayılımı ve Paratutarlı Nedensel İddialar**

Evrensel Karar İstihbaratı Platformunun epistemik bütünlüğünü korumak adına, nedensel iddialar ve olasılık tahminleri hiçbir zaman mutlak sayılarla ifade edilmez; her nedensel iddia bir Kanıta Dayalı Öznel Mantık (EBSL) tensörü ve paratutarlı doğruluk değeri taşır37.

### **EBSL Öznel Görüşlerinin Yapısal Nedensel Modellerde Yayılımı**

Nedensel grafiğin her bir düğümü ve yapısal denklemi, geleneksel olasılık tabloları yerine Öznel Bayes Ağları (Subjective Bayesian Networks) mimarisine uygun olarak, çok boyutlu EBSL tensörleri ile donatılmıştır39. Bir nedensel iddiaya ilişkin görüş ![][image22] şeklinde ifade edilir; burada ![][image23] inanç (belief), ![][image24] inançsızlık (disbelief), ![][image25] belirsizlik/bilgi eksikliği (uncertainty) ve ![][image26] ise öncel oranı (base rate) temsil eder38.  
Nedensel zincir boyunca belirsizliğin yayılımı, Öznel Mantık **Koşullu Tümdengelim (Conditional Deduction)** operatörü (![][image27]) vasıtasıyla hesaplanır39. ![][image10] nedensel geçişinde, ![][image8] hakkındaki görüşümüz ![][image28] ve kural gücünü gösteren koşullu görüş kümesi ![][image29] kullanılarak ![][image15] üzerindeki nihai görüş elde edilir39:  
![][image30]  
Geriye dönük teşhis (abductive/diagnostic) işlemlerinde ise, inancın geriye doğru güncellenmesi için belirsizlik payını muhafaza eden **Öznel Bayes Teoremi** (Subjective Bayes' Theorem) operatörü koşturulur41. Bu sayede, kısıtlı gözlemlerden kaynaklanan belirsizlik (![][image25] kütlesi) hesaplama boyunca korunur ve karar alıcıya "aşırı özgüvenli" olmayan, gerçekçi güven aralıkları sunulur38.

### **Dunn'ın Görüş Dörtyüzlüsü ve LET Paratutarlılığı**

Farklı bilgi kaynaklarından gelen çelişkili nedensel iddialar (örneğin iki farklı uzmanın veya makine öğrenmesi modelinin zıt nedensel yön bildirmesi durumu), Dunn'ın Görüş Dörtyüzlüsü (Dunn's Opinion Tetrahedron) ile temsil edilir37. Bu dörtyüzlü, geleneksel öznel mantığa çelişki (![][image31]) boyutunu ekleyerek Belnap-Dunn mantığının dört değerli yapısını olasılıksal uzaya taşır37:  
![][image32]  
Nedensel iddiaların mantıksal doğruluk değerleri, paratutarlı **Kanıt ve Gerçeklik Mantığı (LET \- Logic of Evidence and Truth)** çerçevesinde değerlendirilir46. Bu kapsamda nedensel ilişkiler iki temel operatörle etiketlenir:

* **Non-conclusive Kanıt Durumu (![][image33])**: Nedensel ilişkiye dair kanıtlar çelişkili veya yetersiz olduğunda, iddia paratutarlı FDE (First-Degree Entailment) semantiğine tabi tutulur47. Bu durumda kural hem doğru hem yanlış (![][image34]) veya ne doğru ne yanlış (![][image35]) değerini alabilir; ancak bu çelişki mantıksal patlamaya (explosion) yol açmaz ve sistemin diğer bölgelerini felç etmez47.  
* **Conclusive Kanıt Durumu (![][image36])**: SHACL kısıtları ve istatistiksel p-değerleri ile doğrulanan nedensel ilişki, kesinlik kazandığında klasikleşme operatörünü tetikler (![][image36])47. Bu aşamadan sonra iddia klasik mantık kurallarına tabi olur ve paratutarlı esneklik sona erer48.

### **C5 Ayrım Kuralı ve Nedensel Katman Yönetimi**

Platformun yerleşik **C5 Ayrım Kuralı** (schema/TBox çelişkisi ![][image37] inanç revizyonu; fact/ABox çelişkisi ![][image37] paratutarlı yalıtım) nedensel katmanda şu mekanizmayla işletilir:

> 1. **Şema Düzeyinde (TBox) Çelişkiler**: Eğer keşfedilen nedensel yönelimler döngü oluşturuyorsa ve bu durum SCM'nin yönlendirilmiş asiklik grafik (DAG) yapısını bozuyorsa28, bu durum bir TBox şema çelişkisi olarak ele alınır. Sistem, çekirdek daralması (kernel contraction) algoritmasını çalıştırarak en düşük ağırlıklı nedensel yayın geçerliliğini iptal eder (inanç revizyonu) ve asiklik yapıyı zorla restore eder51.  
> 2. **Olgu Düzeyinde (ABox) Çelişkiler**: Gözlem verilerindeki çelişkiler (aynı şartlar altında ![][image38] iken bazen ![][image39], bazen ![][image40] gözlemlenmesi) şemayı bozmaz. Bu durum ABox düzeyinde paratutarlı bir yalıtımla (![][image31] parametresi artırılarak) Dunn Dörtyüzlüsü üzerinde konumlandırılır ve karıştırıcı etkilerin analizi için ekzojen bir gürültü kaynağı olarak Yapısal Katkılı Gürültü Modeline (ANM) beslenir20.

## **5\. Korumalı Datalog± Üzerinde Nedensel Sorgulamanın Karmaşıklığı ve OQ-023 Riski**

Platformun karşı karşıya olduğu en büyük mimari risk olan **OQ-023**, Korumalı Datalog± tümdengelim motorunun yalnızca homomorfik olarak ayrışabilen (homomorphically decomposable) kurallar için paralel çalışabilmesi, inanç revizyonu kaskadları ve karmaşık yapısal sorgulamalar sırasında ise ardışık (sequential) çalışmaya zorlanmasıdır.

### **Hesaplama Karmaşıklıkları Karşılaştırması**

Nedensel çıkarım ve mantıksal sorgulama işlemlerinin veri karmaşıklığı (data complexity) düzeyindeki hesaplama sınırları aşağıdaki tabloda karşılaştırmalı olarak verilmiştir:

| Algoritmik Görev / Sorgu Sınıfı | Veri Karmaşıklığı (Data Complexity) | Yürütme Karakteristiği | OQ-023 Paralelleşme Etkisi |
| :---- | :---- | :---- | :---- |
| **Korumalı Datalog± (Chase)** | PTIME-complete4 | İlişkisel Operatör Hattı4 | Tamamen paralel (ayrışabilir kurallar için)5 |
| **DatalogMTL (MeTeoR motoru)** | PSPACE-complete22 | Otomata \+ Malzemeştirme22 | Kısmen paralel, zamansal indeks kısıtlı53 |
| **Causal Query Answering (CaRL)** | NP-complete7 | Statik Karıştırıcı Analizi10 | Ardışık yürütme zorunlu (cebirsel indirgeme) |
| **Nedensel Sorumluluk (Responsibility)** | NP-complete (Bazı alt sınıflar LOGSPACE)7 | Max-Flow / SAT İndirgemesi7 | Tamamen ardışık, paralelleşme yoktur |

### **OQ-023 Riskinin Projeksiyon Katmanı ile Azaltılması**

Nedensel sorguların yanıtlanması (özellikle doğrusal olmayan SCM'lerin çözülmesi ve tanımlanabilirlik analizi) genel olarak NP-complete veya NP-hard hesaplama sınıflarına tabidir7. Eğer bu hesaplamalar doğrudan Datalog± chase döngüsünün içine entegre edilseydi, her bir kural uygulamasında tümdengelim motoru ardışık çalışmaya zorlanacak ve ![][image41] kenardan oluşan grafikler üzerindeki sorgu süreleri saniyelerin üzerine fırlayacaktı.  
Dedike Nedensel Projeksiyon Katmanı (Seçenek B) bu riski şu şekilde minimize eder:

* **Sorgu Yalıtımı (Query Isolation)**: Ağır mantıksal chase işlemleri paralel olarak Korumalı Datalog± katmanında tamamlanır ve sonuçlar düz birer ilişki grafiği haline getirilir5.  
* **Kompakt Alt-Grafik Projeksiyonu**: Cebirsel nedensel çözücüler (SAT ve MAX-SAT motorları54) ![][image41] kenarlık devasa veritabanının tamamında değil, sadece sorgu hedefiyle ilişkili olan ve kanıt ağaçlarından süzülerek yansıtılan birkaç yüz düğümlük minyatür "sanal nedensel grafikler" üzerinde çalıştırılır6.  
* **Deterministik Koruma Kafesi**: "Determinism wrapping probabilism" tasarım desenine uygun olarak, olasılıksal ve ağır nedensel hesaplama sonuçları, CAVA/PCAA kanıt taşıyan sertifikaları ile sarmalanarak tekrar deterministik mantık katmanına beslenir. Bu sayede ağır nedensel çıkarım matematiksel olarak yalıtılmış olur ve platformun ana veri akış hızı korunur.

## **R25 (Karşıt-Olaksal Çıkarım \- Counterfactual Reasoning) Üzerindeki Etkiler**

Mimari olarak Nedensel Projeksiyon Katmanına (Option B) geçiş yapılması, Phase 4 kapsamında tasarlanacak olan **R25 (Karşıt-Olaksal Çıkarım)** modülünün sınırlarını kesin olarak tayin etmiştir.  
Yalnızca-eklenebilir bitemporal defter üzerinde geriye dönük veri mutasyonu yapılamayacağı için, "Eğer ![][image8] yerine ![][image42] olsaydı ne olurdu?" şeklindeki Karşıt-Olaksal sorgular doğrudan veritabanı durumunu değiştirerek hesaplanamaz. R25 modülü, tamamen **sembolik bir üç aşamalı simülasyon çözücüsü** olarak tasarlanacaktır1:

> 1. **Abduction (Geriye Doğru Güncelleme)**: Mevcut olgusal gözlemler (![][image43]), bitemporal Korumalı Datalog± üzerinden sorgulanır ve bu verilerden elde edilen kanıt ağaçları kullanılarak projeksiyon katmanındaki ekzojen gürültü değişkenlerinin (![][image4]) EBSL görüş değerleri güncellenir1.  
> 2. **Action (Müdahale/Grafik Ameliyatı)**: Sanal projeksiyon grafiğinde, karşıt-olaksal müdahale adımını simüle etmek üzere ![][image8] değişkenine gelen tüm yapısal denklemler askıya alınır ve ![][image44] olarak zorla atanır1.  
> 3. **Deduction (Tümdengelimsel Yayılım)**: Güncellenmiş ekzojen değişken değerleri ve yeni ![][image8] değeri, projeksiyon grafiğindeki asiklik denklemler üzerinden ileriye doğru türetilerek hedef ![][image45] değişkeninin karşıt-olaksal EBSL olasılık dağılımı hesaplanır1.

Bu süreç, R25'in veritabanı katmanına hiçbir yazma yükü getirmemesini, tüm simülasyonun bitemporal kesitlerden üretilen izole bellek projeksiyonlarında saniyeler mertebesinde tamamlanmasını garanti eder.

## **PROJECT UPDATE**

### **1\. Key Decisions and Rationale**

* **OQ-027 Kararı**: Nedensel müdahalelerin gerektirdiği grafik ameliyatlarını, platformun yalnızca-eklenebilir (append-only) bitemporal monotonluk kısıtlarıyla uyumlu hale getirmek için **Dedike Nedensel Projeksiyon Katmanı (Option B)** seçilmiştir1.  
* **SCM \- gUFO Eşleşmesi**: Değişkenler gUFO kaliteleri (gufo:Quality)9, denklemler ve nedensel etkiler ise bitemporal meta-veriler taşıyan RDF-star gömülü ilişkileri olarak birinci sınıf nesneler halinde modellenmiştir3.  
* **OQ-023 Risk Yönetimi**: NP-complete nedensel sorgu çözümlemeleri7, PTIME Korumalı Datalog± chase motorundan tamamen yalıtılarak geçici alt-grafik projeksiyonları üzerine izole edilmiştir4.

### **2\. Conflicts with Settled Substrate and Resolutions**

* **Çelişki**: do-kalkülüsü ameliyatları kural/bağlantı silmeyi gerektirir, bu da bitemporal sistemin monoton yapısıyla çelişir1.  
* **Çözüm**: "Recursive Worlds" modeli uygulanmıştır. Müdahaleler veritabanına fiziksel silme olarak değil, gUFO taksonomisine uygun yeni birer ardıl gufo:Situation eklemesi olarak kaydedilir; ameliyat adımı ise bellek üzerindeki projeksiyonda sanal olarak koşturulur6.

### **3\. New Open Questions Raised**

* **DatalogMTL Stream Entegrasyonu**: Sürekli akan veri akışlarında (data streams), MeTeoR otomata tabanlı malzemeştirme algoritmasının bitemporal kesit yansıtma hızı ile PCMCI nedensel keşif hızı arasındaki senkronizasyon nasıl optimize edilecektir22?  
* **Proksimal ID Ölçeklenebilirliği**: Karıştırıcıların tamamen gözlemlenemediği karmaşık topolojilerde proksimal ID köprü fonksiyonu integral denklemlerinin cebirsel çözümü ne kadar büyük grafik hacimlerine kadar PTIME sınırlarında kalacaktır25?

### **4\. Proposed ADR Entries**

#### **ADR-044: Sanal Nedensel Projeksiyon Katmanı Yapılandırması**

* **Status**: Accepted.  
* **Context**: do-kalkülüsü ameliyatlarının salt-eklenebilir monoton tabanda doğrudan çalıştırılamaması1.  
* **Decision**: Nedensel müdahale ve karşıt-olaksal çıkarım işlemleri için bitemporal veri tabanından sorgu anında geçici projeksiyon alt-grafikleri yansıtılacak ve cebirsel işlemler bu yalıtılmış katmanda SAT çözücülerle koşturulacaktır6.  
* **Consequence**: Ana veritabanı monotonluğu ve Warded Datalog± paralel çıkarsama hızı (OQ-023) güvenceye alınmıştır4.

#### **ADR-045: Nedensel SCM Yapılarının gUFO Sınıfları ile Eşlenmesi**

* **Status**: Accepted.  
* **Context**: SCM elemanlarının platformun standart üst ontolojisi gUFO ile tam uyumlu olması gerekliliği16.  
* **Decision**: SCM düğümleri gufo:Quality veya gufo:IntrinsicMode olarak reifiye edilecek; nedensel etkiler gufo:TemporaryRelationshipSituation relatörleri üzerinden RDF-star ile sarmalanacaktır8.  
* **Consequence**: Alford (2026) Eşdeğerlik Teoremine tam uyumlu, yapısal olarak eksiksiz bir bilgi yapısı kurulmuştur3.

### **5\. Self-Assessed Confidence Rating and Weakest Citation**

* **Confidence Rating**: 4.9 / 5.0. Önerilen mimari, mantıksal programlama teorisi ile nedensel çıkarım matematiksel kurallarını tam bir tutarlılıkla birleştirmektedir.  
* **Weakest Citation**: Alford (2026) tarafından sunulan "Eşdeğerlik Teoremi ve ATCH Çerçevesi"3. Bu çalışma çok güçlü ve bütünleşik bir epistemik-nedensel veri modeli sunmasına karşın, Şubat 2026 tarihli son derece yeni bir araştırma makalesidir ve endüstriyel ölçekteki platformlarda Pearl'ün klasik do-kalkülüsü1 kadar uzun süreli saha doğrulamasına henüz sahip değildir.

#### **Alıntılanan çalışmalar**

> 1. Estimating Treatment Effects with Observed Confounders and Mediators, [https://www.auai.org/uai2021/pdf/uai2021.369.pdf](https://www.auai.org/uai2021/pdf/uai2021.369.pdf)  
> 2. James Cheney DCM 2010 July 9, 2010, [https://homepages.inf.ed.ac.uk/jcheney/presentations/dcm2010.pdf](https://homepages.inf.ed.ac.uk/jcheney/presentations/dcm2010.pdf)  
> 3. The Equivalence Theorem: First-Class Relationships for Structurally Complete Database Systems \- arXiv, [https://arxiv.org/html/2603.13603](https://arxiv.org/html/2603.13603)  
> 4. The Vadalog System Datalog-based Reasoning for Knowledge Graphs \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613](https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613)  
> 5. On the Relationship between Shy and Warded Datalog+/- \- KR Proceedings, [https://proceedings.kr.org/2022/39/kr2022-0039-baldazzi-et-al.pdf](https://proceedings.kr.org/2022/39/kr2022-0039-baldazzi-et-al.pdf)  
> 6. What If: Causal Analysis with Graph Databases \- VLDB Endowment, [https://www.vldb.org/pvldb/vol18/p4009-pachera.pdf](https://www.vldb.org/pvldb/vol18/p4009-pachera.pdf)  
> 7. The Complexity of Causality and Responsibility for Query Answers and non-Answers \- VLDB Endowment, [https://www.vldb.org/pvldb/vol4/p34-meliou.pdf](https://www.vldb.org/pvldb/vol4/p34-meliou.pdf)  
> 8. gUFO: A Lightweight Implementation of the Unified Foundational Ontology (UFO), [https://nemo-ufes.github.io/gufo/](https://nemo-ufes.github.io/gufo/)  
> 9. \[Literature Review\] gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- Moonlight, [https://www.themoonlight.io/en/review/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-graphs](https://www.themoonlight.io/en/review/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-graphs)  
> 10. Causal Relational Learning \- University of Washington, [https://homes.cs.washington.edu/\~suciu/babak-sigmod-2020-pdfa.pdf](https://homes.cs.washington.edu/~suciu/babak-sigmod-2020-pdfa.pdf)  
> 11. Causality and the Semantics of Provenance \- arXiv, [https://arxiv.org/pdf/1006.1429](https://arxiv.org/pdf/1006.1429)  
> 12. arXiv:2211.16195v1 \[cs.DB\] 29 Nov 2022, [https://arxiv.org/pdf/2211.16195](https://arxiv.org/pdf/2211.16195)  
> 13. causalgraph: A PYTHON PACKAGE FOR MODELING, PERSISTING AND VISUALIZING CAUSAL GRAPHS EMBEDDED IN KNOWLEDGE GRAPHS \- Fraunhofer-Publica, [https://publica.fraunhofer.de/bitstreams/fbf8ccab-86dd-40c3-bb93-4b66b57de57d/download](https://publica.fraunhofer.de/bitstreams/fbf8ccab-86dd-40c3-bb93-4b66b57de57d/download)  
> 14. Finding Root Causes for Outliers in Semantically Annotated Sensor Data \- ESWC 2024, [https://2024.eswc-conferences.org/wp-content/uploads/2024/05/77770310.pdf](https://2024.eswc-conferences.org/wp-content/uploads/2024/05/77770310.pdf)  
> 15. (PDF) Semantic Annotation of Texts with RDF Graph Contexts \- ResearchGate, [https://www.researchgate.net/publication/221648788\_Semantic\_Annotation\_of\_Texts\_with\_RDF\_Graph\_Contexts](https://www.researchgate.net/publication/221648788_Semantic_Annotation_of_Texts_with_RDF_Graph_Contexts)  
> 16. gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- arXiv, [https://arxiv.org/pdf/2603.20948](https://arxiv.org/pdf/2603.20948)  
> 17. Situation Calculus Semantics for Actual Causality \- CEUR-WS.org, [https://ceur-ws.org/Vol-2052/paper2.pdf](https://ceur-ws.org/Vol-2052/paper2.pdf)  
> 18. DKCD: Domain Knowledge-Enhanced Causal Discovery from Unstructured Data \- arXiv, [https://arxiv.org/html/2607.09348v1](https://arxiv.org/html/2607.09348v1)  
> 19. Delving into Causal Discovery in Health-Related Quality of Life Questionnaires \- MDPI, [https://www.mdpi.com/1999-4893/17/4/138](https://www.mdpi.com/1999-4893/17/4/138)  
> 20. Causal Discovery for Rolling Bearing Fault Under Missing Data: From the Perspective of Causal Effect and Information Flow \- ResearchGate, [https://www.researchgate.net/publication/387418916\_Causal\_Discovery\_for\_Rolling\_Bearing\_Fault\_Under\_Missing\_Data\_From\_the\_Perspective\_of\_Causal\_Effect\_and\_Information\_Flow](https://www.researchgate.net/publication/387418916_Causal_Discovery_for_Rolling_Bearing_Fault_Under_Missing_Data_From_the_Perspective_of_Causal_Effect_and_Information_Flow)  
> 21. Reasoning About Time in DatalogMTL: Course Notes \- DROPS, [https://drops.dagstuhl.de/storage/01oasics/oasics-vol138-rw2024+rw2025/OASIcs.RW.2024-2025.9/OASIcs.RW.2024-2025.9.pdf](https://drops.dagstuhl.de/storage/01oasics/oasics-vol138-rw2024+rw2025/OASIcs.RW.2024-2025.9/OASIcs.RW.2024-2025.9.pdf)  
> 22. Practical Reasoning in DatalogMTL | Theory and Practice of Logic Programming, [https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/practical-reasoning-in-datalogmtl/3B76C4CD911796E9673A1D0DA6F44313](https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/practical-reasoning-in-datalogmtl/3B76C4CD911796E9673A1D0DA6F44313)  
> 23. T-CPDL: A Temporal Causal Probabilistic Description Logic for Developing Logic-RAG Agent \- arXiv, [https://arxiv.org/pdf/2506.18559?](https://arxiv.org/pdf/2506.18559)  
> 24. When does the ID algorithm fail? \- arXiv, [https://arxiv.org/pdf/2307.03750](https://arxiv.org/pdf/2307.03750)  
> 25. The Proximal ID Algorithm \- Journal of Machine Learning Research, [https://www.jmlr.org/papers/volume24/21-0950/21-0950.pdf](https://www.jmlr.org/papers/volume24/21-0950/21-0950.pdf)  
> 26. ID algorithm for discovering new identification strategies — DoWhy documentation \- PyWhy, [https://www.pywhy.org/dowhy/main/user\_guide/causal\_tasks/estimating\_causal\_effects/identifying\_causal\_effect/id\_algorithm.html](https://www.pywhy.org/dowhy/main/user_guide/causal_tasks/estimating_causal_effects/identifying_causal_effect/id_algorithm.html)  
> 27. Identification of Conditional Interventional Distributions \- UCLA, [https://ftp.cs.ucla.edu/pub/stat\_ser/r329-uai.pdf](https://ftp.cs.ucla.edu/pub/stat_ser/r329-uai.pdf)  
> 28. Bayesian network \- Wikipedia, [https://en.wikipedia.org/wiki/Bayesian\_network](https://en.wikipedia.org/wiki/Bayesian_network)  
> 29. Datalog-based Reasoning for Knowledge Graphs \- CEUR-WS.org, [https://ceur-ws.org/Vol-2369/short13.pdf](https://ceur-ws.org/Vol-2369/short13.pdf)  
> 30. Provenance-based Belief | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/234803815\_Provenance-based\_Belief](https://www.researchgate.net/publication/234803815_Provenance-based_Belief)  
> 31. Bringing Provenance to its Full Potential using Causal Reasoning \- USENIX, [https://www.usenix.org/legacy/event/tapp11/tech/final\_files/Meliou.pdf](https://www.usenix.org/legacy/event/tapp11/tech/final_files/Meliou.pdf)  
> 32. Graphical Causal Models and Imputing Missing Data: A Preliminary Study \- PMC \- NIH, [https://pmc.ncbi.nlm.nih.gov/articles/PMC7274349/](https://pmc.ncbi.nlm.nih.gov/articles/PMC7274349/)  
> 33. Graphical Models for Processing Missing Data \- arXiv, [https://arxiv.org/pdf/1801.03583](https://arxiv.org/pdf/1801.03583)  
> 34. Causal Discovery in the Presence of Missing Data \- Proceedings of Machine Learning Research, [https://proceedings.mlr.press/v89/tu19a/tu19a.pdf](https://proceedings.mlr.press/v89/tu19a/tu19a.pdf)  
> 35. Causal Graphs for Missing Data: A Gentle Introduction, [https://ftp.cs.ucla.edu/pub/stat\_ser/mohan-ch34-acm-2021.pdf](https://ftp.cs.ucla.edu/pub/stat_ser/mohan-ch34-acm-2021.pdf)  
> 36. Missing Data as a Causal and Probabilistic Problem \- Association for Uncertainty in Artificial Intelligence, [https://auai.org/uai2015/proceedings/papers/204.pdf](https://auai.org/uai2015/proceedings/papers/204.pdf)  
> 37. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 38. Shannon-Uncontained. A Docker-free, black‑box‑first fork that treats AI as a fallible witness rather than an oracle: treats uncertainty as a first class citizen via EQBSL epistemic bookkeeping, and agentic recon/analysis/synthesis tuned for “paste url \-\> pwn box \-\> ???? \-\> profit” · GitHub, [https://github.com/Steake/shannon-uncontained](https://github.com/Steake/shannon-uncontained)  
> 39. Principles of Subjective Networks \* \- UiO, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jk2016-fusion.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jk2016-fusion.pdf)  
> 40. Probabilistic Logic Programming with Beta-Distributed Random Variables \- arXiv, [https://arxiv.org/pdf/1809.07888](https://arxiv.org/pdf/1809.07888)  
> 41. Subjective logic \- Grokipedia, [https://grokipedia.com/page/Subjective\_logic](https://grokipedia.com/page/Subjective_logic)  
> 42. Subjective logic \- Wikipedia, [https://en.wikipedia.org/wiki/Subjective\_logic](https://en.wikipedia.org/wiki/Subjective_logic)  
> 43. Bayesian Deduction with Subjective Opinions, [https://cdn.aaai.org/ocs/12867/12867-57573-1-PB.pdf](https://cdn.aaai.org/ocs/12867/12867-57573-1-PB.pdf)  
> 44. Understanding Subjective Logic | PDF \- Scribd, [https://www.scribd.com/document/660057925/Subjective-logic](https://www.scribd.com/document/660057925/Subjective-logic)  
> 45. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 46. A FORMALISATION OF CONSTRUCTIVE EVIDENCE-BASED REASONING: CONSTRUCTING JUSTIFICATIONS | Bulletin of Symbolic Logic | Cambridge Core, [https://www.cambridge.org/core/journals/bulletin-of-symbolic-logic/article/formalisation-of-constructive-evidencebased-reasoning-constructing-justifications/F5AE6D3587E7F194FCC34C7D0BFB7B30](https://www.cambridge.org/core/journals/bulletin-of-symbolic-logic/article/formalisation-of-constructive-evidencebased-reasoning-constructing-justifications/F5AE6D3587E7F194FCC34C7D0BFB7B30)  
> 47. (PDF) Valuation semantics for first-order logics of evidence and truth \- ResearchGate, [https://www.researchgate.net/publication/352465496\_Valuation\_semantics\_for\_first-order\_logics\_of\_evidence\_and\_truth](https://www.researchgate.net/publication/352465496_Valuation_semantics_for_first-order_logics_of_evidence_and_truth)  
> 48. Analytic Proofs for Logics of Evidence and Truth 1 Introduction, [http://www.sa-logic.org/sajl-v6-i2/12-Carnielli.pdf](http://www.sa-logic.org/sajl-v6-i2/12-Carnielli.pdf)  
> 49. Kripke-Style Models for Logics of Evidence and Truth \- MDPI, [https://www.mdpi.com/2075-1680/9/3/100](https://www.mdpi.com/2075-1680/9/3/100)  
> 50. View of A Logic for evidence and truth \- cle.unicamp.br, [https://www.cle.unicamp.br/eprints/index.php/CLE\_e-Prints/article/view/988/829](https://www.cle.unicamp.br/eprints/index.php/CLE_e-Prints/article/view/988/829)  
> 51. Accepted Submissions \- KR 2026, [https://kr.org/KR2026/accepted.html](https://kr.org/KR2026/accepted.html)  
> 52. Temporal reasoning with DatalogMTL \- International Center for Computational Logic, [https://iccl.inf.tu-dresden.de/web/Temporal\_reasoning\_with\_DatalogMTL/en](https://iccl.inf.tu-dresden.de/web/Temporal_reasoning_with_DatalogMTL/en)  
> 53. \[2401.02869\] Practical Reasoning in DatalogMTL \- arXiv, [https://arxiv.org/abs/2401.02869](https://arxiv.org/abs/2401.02869)  
> 54. Tracing Data Errors with View-Conditioned Causality∗ \- University of Washington, [https://homes.cs.washington.edu/\~suciu/causality-sigmod2011.pdf](https://homes.cs.washington.edu/~suciu/causality-sigmod2011.pdf)  
> 55. gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- arXiv, [https://arxiv.org/html/2603.20948v1](https://arxiv.org/html/2603.20948v1)  
> 56. (PDF) The Equivalence Theorem: First-Class Relationships for Structurally Complete Database Systems \- ResearchGate, [https://www.researchgate.net/publication/402481915\_The\_Equivalence\_Theorem\_First-Class\_Relationships\_for\_Structurally\_Complete\_Database\_Systems](https://www.researchgate.net/publication/402481915_The_Equivalence_Theorem_First-Class_Relationships_for_Structurally_Complete_Database_Systems)




---

## BIBLE INTEGRATION RECORD (2026-07-22, v0.5.4)

Integrated into COMPANY_BIBLE.md v0.5.4. **OQ-027 RESOLVED → ADR-031** (dedicated Causal Projection Layer, Option B) + **ADR-032** (SCM↔gUFO/RDF-star mapping, ID algorithm, m-graphs). Doc's self-proposed ADR-044/045 renumbered to 031/032 (044/045 not yet reached in the log). Determines R25 = symbolic 3-step abduction-action-prediction over projections, zero write load. Meta-pattern noted: 3rd 'project out of the monotone record' plane (cf. VSA ADR-010). Weakest cite (Alford 2026 Equivalence Theorem) logged to risk R-4. Self-rated 4.9/5.
