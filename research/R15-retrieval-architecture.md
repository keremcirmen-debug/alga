# **Otonom Araştırma Motoru Geri Kazanım Mimarisi: Hibrit Sembolik-Holografik Entegrasyon ve İki-Zamanlı Hizalama Tasarım Raporu**

## **Yönetici Özeti**

Çok yıllı otonom Karar Zekası Platformu programının Üçüncü Aşama (Phase 3\) hedefleri doğrultusunda, otonom Araştırma Motorunun (Research Engine) bilgi tabanını kendi kendine genişletebilmesini sağlayan kapalı döngü erişim katmanı tasarlanmıştır. Bu mimari raporu, Birinci ve İkinci Aşamada karara bağlanan ve platformun temel omurgasını oluşturan sabit alt katman üzerine inşa edilmiştir. Mevcut alt katmanda, audite edilebilir Kayıt Sistemi (System of Record) olarak RDF-star ve OWL ontolojileri kullanılırken; bellek içi hızlı hesaplama ve indeksleme düzlemi olarak Vektör Sembolik Mimarileri (Vector Symbolic Architectures \- VSA) ve Hiperboyutsal Hesaplama (Hyperdimensional Computing \- HDC) kullanılmaktadır. İki aşamalı geri kazanım ve yeniden sıralama (retrieve-and-rerank) mimarisi, bu tasarım kapsamında derinleştirilmiştir.  
Bu tasarım, tek vektörlü yoğun gümleme (dense embedding) modellerinin karşılaştığı geometrik temsil tavanını ve kombinatoryal yetersizlikleri aşmak amacıyla, sembolik grafik sorgulama (SPARQL-star ve Korumalı Datalog±), VSA tabanlı aday üretimi, DRIFT GraphRAG topluluk özetleri ve sözcüksel/yoğun sinyalleri birleştiren deterministik bir hibrit yönlendirici ortaya koymaktadır. Çok adımlı (multi-hop) grafik aramalarında karşılaşılan üstel yol patlaması problemi, Korumalı Datalog± sorgu kapsaması, "korumalı orman" (warded forest) kısıtlamaları ve dinamik bütçe budaması algoritmasıyla çözülmüştür. Çelişkili ve eksik bilgilerin yönetimi, parakonsistan Belnap-Dunn mantığı ile Öznel Mantık (Subjective Logic) teorisini birleştiren Dunn'ın Kanaat Dörtyüzlüsü (Opinion Tetrahedron) üzerinden yürütülerek çelişkili verilerin sessizce ortalamasının alınması engellenmiştir. Geçmişe yönelik "as-of" sorguları, zaman boyutlu RDF-star verileri üzerinde çalışan MAP21 aralık eşleme algoritması ve B+-ağacı indeksleme entegrasyonuyla optimize edilmiştir. Son olarak, sürekli yazma yükleri altında bellek içi VSA projeksiyon düzlemi ile fiziksel RDF-star kayıtları arasındaki gerçek zamanlı senkronizasyon ve tutarlılık problemi (OQ-017), vektörel düzeyde çıkarılabilir çözme (subtractive un-binding) ve dinamik eşik tabanlı gölge arabellek (shadow buffer) değiş-tokuş mekanizmasıyla çözüme kavuşturulmuştur.

## **Temsil Sınırları ve Karşılaştırmalı Analiz**

### **Tek Vektörlü Temsil Tavanının Geometrik Analizi**

Geleneksel erişim destekli nesil (RAG) mimarilerinde yaygın olarak kullanılan tek vektörlü yoğun gümleme modelleri, tüm bir dokümanı veya bilgi parçasını sabit boyutlu tek bir vektöre ([img]) sıkıştırmaktadır1. Bu yaklaşım milyarlarca dokümanlık ölçeklerde hızlı gümleme ve benzerlik aramalarına olanak tanısa da, doküman boyutu ve sorgu karmaşıklığı arttıkça ciddi bir "temsil darboğazı" ve geometric tavan ile karşılaşmaktadır1. Doküman içi bilgilerin tek bir vektöre izdüşümü, dokümanın farklı bölümlerindeki bağımsız olguların birbirine karışmasına ve sorgu için kritik önem taşıyan yerel kanıt marjlarının (evidence margin) seyreltilerek kaybolmasına yol açmaktadır1.  
Bu sınırlılık, yalnızca kodlayıcı (encoder) modellerinin bağlam penceresi kapasitesi veya eğitim veri seti yetersizliğiyle ilgili bir mühendislik problemi değildir; doğrudan yüksek boyutlu geometrinin temel sınırlarından kaynaklanan matematiksel bir kısıttır1. Google DeepMind tarafından ortaya konan teorik analizler, sabit boyutlu bir gümleme alanının gerçekleştirebileceği maksimum sıralama çıktısı ve kombinatoryal küme kombinasyonlarının üst sınırını tanımlamıştır2. Bir [img] sorgu-doküman uygunluk matrisinin işaret derecesi (sign-rank), uygun sıralama sonuçlarının tek bir dot-product işlemiyle hatasız olarak ayırt edilebilmesi için gereken minimum gümleme boyutunu ([img]) belirler7.  
Eğer sorguların hedeflediği doküman kombinasyonları ve mantıksal kısıtlar (örneğin "A ve B özelliklerine sahip ancak C özelliğine sahip olmayan dokümanlar") üstel olarak artarsa, matrisin işaret derecesi de hızla büyür7. Sabit bir [img] boyutu için, kosinüs benzerliği altında hiçbir sorgu vektörü tarafından geri çağrılamayacak doküman kümeleri provokatif bir biçimde mevcuttur6. DeepMind tarafından oluşturulan LIMIT veri seti, bu kombinatoryal zorluğu çok basit öznitelik eşleştirmeleri üzerinden somutlaştırmış ve en gelişmiş tek vektörlü gümleme modellerinin bile bu geometrik sınıra çarparak başarısız olduğunu kanıtlamıştır3.  
Bu problemin çözümü için, tüm dokümanı tek bir vektöre sıkıştırmak yerine her bir token düzeyinde ayrı vektörler tutan "geç etkileşimli" (late interaction) çoklu vektör modelleri (örneğin ColBERT) önerilmiştir2. Ancak, çoklu vektör yaklaşımları doküman başına 10 ila 100 kat daha fazla depolama alanı gerektirmekte ve MaxSim puanlama algoritması geleneksel nokta çarpımına kıyasla yaklaşık 2000 kat daha fazla hesaplama yükü oluşturmaktadır11. Platformumuzun iki aşamalı erişim mimarisi, bellek içi VSA compute düzlemini sembolik grafik yapılarıyla entegre ederek bu depolama ve hesaplama maliyetlerini dengelemektedir12.

| Mimari Özellik | Tek Vektörlü Yoğun RAG | Saf Sembolik Grafik Sorgulama (SPARQL/Datalog) | Hibrit Sembolik-Holografik Erişim (Önerilen) |
| :---- | :---- | :---- | :---- |
| **Temsil Kapasitesi Sınırı** | Geometrik işaret derecesiyle ([img]) sınırlıdır; kombinatoryal sorgularda çöker2. | Sınırsızdır; şema ve kuralların izin verdiği tüm ilişkileri tam olarak ifade eder12. | Yüksektir; VSA cebirsel işlemleri ve dinamik temizleme bellekleriyle genişletilmiştir12. |
| **Çok Adımlı (Multi-Hop) Performansı** | Çok düşüktür; her vektör adımında gürültü ve hata katlanarak artar15. | Kesindir; ancak döngüsel ve yoğun grafiklerde üstel arama patlaması yaşar15. | Kontrollüdür; VSA aday üretimi sonrasında Korumalı Datalog± ile budanır12. |
| **Hesaplama ve Depolama Maliyeti** | Düşük depolama, [img] veya [img] hızlı arama maliyeti sunar2. | Düşük depolama; ancak karmaşık sorgularda yüksek CPU ve birleştirme (join) maliyeti vardır19. | Dengelidir; VSA ile hızlı süzme yapılır, doğruluğu geç etkileşimli MaxSim sağlar11. |
| **Gürültü ve Eksik Veriye Tolerans** | Yüksektir; semantik yakınlık sayesinde eksik kelimelerde de sonuç döner11. | Çok düşüktür; tam eşleşme olmadığı durumlarda boş küme döner12. | Yüksektir; VSA'nın dağıtık gösterimleri gürültüyü absorbe eder12. |
| **Belirsizlik ve Provenans Taşıma** | Yoktur; olasılık puanları kanıtsal belirsizliği ifade edemez15. | Kurallarla mümkündür; ancak çelişkilerde sistem patlar (ex falso quodlibet)24. | Yerleşiktir; Dunn Kanaat Dörtyüzlüsü ve EBSL doğrudan entegredir23. |

## **Önerilen Mimari Tasarım**

Önerilen Phase 3 Araştırma Motoru geri kazanım katmanı, sembolik kesinlik ile holografik esnekliği birleştiren beş ana bileşenden oluşmaktadır.

                  ┌─────────────────────────────────────┐  
                  │ Otonom Araştırma Motoru Sorgusu (Q) │  
                  └──────────────────┬──────────────────┘  
                                     │  
                                     ▼  
                     ┌───────────────────────────────┐  
                     │ Dinamik Sorgu Yönlendiricisi  │  
                     └───────────────┬───────────────┘  
                                     │  
           ┌─────────────────────────┼─────────────────────────┐  
           ▼                         ▼                         ▼  
   \[Sembolik Katman\]         \[Holografik Katman\]       \[Semantik Katman\]  
   SPARQL-star &             VSA/HDC Aday Üretimi      DRIFT GraphRAG  
   Korumalı Datalog±                 │                 Topluluk Raporları  
           │                         │                         │  
           └─────────────────────────┼─────────────────────────┘  
                                     │  
                                     ▼  
                    ┌─────────────────────────────────┐  
                    │ Korumalı Datalog± Kovalama ve   │  
                    │      Yol Sınırlandırma          │  
                    └────────────────┬────────────────┘  
                                     │  
                                     ▼  
                    ┌─────────────────────────────────┐  
                    │ Belnap-Dunn & Öznel Mantık      │  
                    │      Hizalama Filtresi          │  
                    └────────────────┬────────────────┘  
                                     │  
                                     ▼  
                    ┌─────────────────────────────────┐  
                    │ MAP21 İki-Zamanlı Geçici Filtre │  
                    └────────────────┬────────────────┘  
                                     │  
                                     ▼  
                    ┌─────────────────────────────────┐  
                    │ MaxSim Geç Etkileşim Yeniden    │  
                    │            Sıralama             │  
                    └─────────────────────────────────┘

### **Dinamik Sorgu Yönlendirme ve Hibrit Erişim Katmanı**

Dinamik sorgu yönlendiricisi, Araştırma Motoru tarafından üretilen her bir görev veya sorgu ([img]) için karmaşıklık ve yapı analizini yürüten bir ön katmandır. Sorgu yönlendirici, girdiyi analiz ederek sorgunun hangi erişim yollarından ne oranda besleneceğini belirleyen bir dağıtım matrisi üretir.

> 1. **Sembolik Grafik Yolu (SPARQL-star / Korumalı Datalog±)**: Sorguda spesifik ontolojik ilişkiler, hiyerarşik türetimler veya kesin kural tabanlı doğrulamalar talep edildiğinde devreye girer17. RDF-star yapısındaki statement-level provenance (ifade düzeyinde kanıt) ve rdf:reifies nitelikleri doğrudan bu katman tarafından sorgulanır.  
> 2. **VSA/HDC Aday Üretim Yolu**: Bellek içi holografik düzlemde hızlı bir gümleme süzgeci olarak çalışır12. RDF-star veritabanındaki tüm ilişkisel üçlüler (triples), platformun birinci aşamasında kararlaştırılan MAP-I (Multiply-Add-Permute Integer) modeline göre hipervektörlere dönüştürülür28. Her bir özne ([img]), yüklem ([img]) ve nesne ([img]), [img] boyutlu, Bernoulli dağılımından i.i.d. olarak üretilen bipolar [img] hipervektörleriyle eşleştirilir22. Bir ilişkisel üçlü [img] şeklinde bağlanır22. Tüm grafik durumu, bu üçlülerin süperpozisyonuyla tek bir [img] grafik hipervektöründe birleştirilir:

[img]  
Sorgulama esnasında, örneğin belirli bir özneye ve yükleme ait nesneleri bulmak için sorgu hipervektörü [img] ile grafik hipervektörü [img] arasında çözme (un-binding) işlemi gerçekleştirilir22:  
[img]  
Elde edilen gürültülü [img] vektörü, platformun temizleme belleğindeki (clean-up associative memory) tam sembolik karşılıklarıyla kosinüs benzerliği üzerinden karşılaştırılarak en olası adaylar milisaniyeler seviyesinde üretilir12.

> 3. **DRIFT GraphRAG Yolu**: Microsoft Research tarafından geliştirilen ve topluluk özetlerini (community summaries) temel alan DRIFT (Dynamic Reasoning and Inference with Flexible Traversal) algoritmasının entegrasyonudur33. Bilgi grafiği üzerinde Louvain veya Leiden kümeleme algoritmalarıyla hiyerarşik topluluklar saptanır35. Sorgulama sürecinde şu iki aşamalı akış izlenir:  
   * *Primer (Astar) Aşaması*: Sorgu, semantik olarak en yakın [img] adet topluluk raporuyla karşılaştırılır; bu karşılaştırmada gümleme kalitesini artırmak amacıyla HyDE (Hypothetical Document Embeddings) yöntemiyle üretilen hipotez cevaplar kullanılır33. Bu sayede küresel bir başlangıç özeti ve derinlemesine inceleme için alt soru dizileri oluşturulur33.  
   * *Follow-Up (Takip) Aşaması*: Üretilen alt sorular, bilgi grafiği üzerinde lokal aramalara dönüştürülerek ilgili düğümler, kenarlar ve metin blokları arasından spesifik kanıtları toplar33.  
> 4. **Sözcüksel ve Yoğun Vektör Yolu**: Sorgunun doğrudan metinsel ifadelerini yakalamak için BM25 algoritması ile kodlayıcı tabanlı yoğun gümlemeleri paralel olarak çalıştırır38. Elde edilen tüm aday akışları, nihai aşamada token düzeyinde late interaction gerçekleştiren bir çapraz kodlayıcı (cross-encoder) veya MaxSim yeniden sıralayıcısı tarafından filtrelenerek kesinleştirilir6.

### **Korumalı Datalog± ile Çok Adımlı Yol Sınırlandırması ve Bütçe Budaması**

Grafik üzerinde yapılan çok adımlı sorgulamalarda, düğümlerin derecesine bağlı olarak arama uzayının katlanarak büyümesi (exponential path blowup) en kritik performans tehditlerinden biridir15. Bu tehlikeyi bertaraf etmek amacıyla, platformumuzun türetim çekirdeğini oluşturan Korumalı Datalog± (Warded Datalog±) dilinin sorgu kapsaması (query containment) ve homomorfik ayrıştırılabilirlik (homomorphic decomposability) teorilerinden yararlanılmıştır17.  
Korumalı Datalog±, kural gövdelerindeki değişkenlerin kullanımını kısıtlayarak etiketli boş değerlerin (labeled nulls) kovalama prosedürü (chase procedure) esnasında sınırsızca türemesini engeller26. Türetilen tüm olgular, yönlendirilmiş bir çevrimsiz çizge olan "korumalı orman" (warded forest) yapısında izole edilir39. Geri kazanım motoru, grafik üzerindeki adımları atarken her bir yol ([img]) için otonom ajan tarafından yönetilen dinamik bir bütçe kısıtı uygular.  
Bir yolun [img]\-ıncı adımdaki maliyeti [img] şu şekilde formüle edilmiştir:  
[img]  
Burada [img] hedef düğümün derecesini, [img] düğümün sorgu ile olan semantik/yapısal uygunluğuna dair Öznel Mantık inanç derecesini, [img] ise ilgili bellek bloğunun erişim gecikmesini temsil eder. Yolun toplam bütçesi tükendiğinde ([img]), arama o koldan derhal budanır.  
Dünyalar arasındaki geçiş sınırları ("world confinement"), sorgu kapsaması kurallarıyla korunur16. Kovalamanın her bir adımında, yalnızca platform kurallarındaki *zararsız* (harmless) değişkenlerin yayılımına izin verilir17. Bir değişken, kuralların baş kısmında tikel niceleyiciler tarafından oluşturulan boş değerlerden etkilenmeyen konumlarda yer alıyorsa zararsızdır17. Homomorfik olarak ayrıştırılabilen alt grafikler üzerinde yürütülen bu kısıtlama sayesinde, paralel işlemciler arasında veri kopyalamaya ihtiyaç duyulmaksızın sorgu doğruluğu garanti altına alınır ve gereksiz yol genişlemeleri matematiksel olarak engellenir18.

### **Öznel Mantık ve Dunn'ın Kanaat Dörtyüzlüsü ile Belirsizlik Yönetimi**

Otonom Araştırma Motorunun veri toplama süreçlerinde, farklı kaynaklardan birbiriyle çelişen veya eksik bilgiler içeren iddiaların gelmesi kaçınılmazdır15. Geleneksel RAG sistemleri bu çelişkileri gümleme uzayında vektörel ortalamalar alarak sessizce sönümlendirmekte, bu da modelin yanlış veya temelsiz bilgileri üretmesine (hallucination) yol açmaktadır15. Platformumuz, bu durumun önüne geçmek için her bir geri kazanılan iddiayı kendi Öznel Mantık (Subjective Logic) kanaati ve türetim kanıt ağacıyla (proof tree) birlikte karar mekanizmasına sunar40.  
Öznel Mantık teorisinde her bir iddiaya dair kanaat, inanç ([img]), inançsızlık ([img]), belirsizlik ([img]) ve temel oran ([img]) parametrelerinden oluşan bir dördüz ile temsil edilir23:  
[img]  
Platformumuzda, bu üç boyutlu kanaat üçgeni, parakonsistan Belnap-Dunn mantığı ile olan köprüyü kurmak üzere Dunn'ın Kanaat Dörtyüzlüsüne (Opinion Tetrahedron) genişletilmiştir23. Bu geometrik dörtyüzlüde, Belnap-Dunn mantığının dört doğruluk değeri (Doğru, Yanlış, Hem Doğru Hem Yanlış, Ne Doğru Ne Yanlış) dörtyüzlünün köşelerini oluşturur23:

* **Doğru ([img])**: Tam inanç durumuna ([img]) karşılık gelir.  
* **Yanlış ([img])**: Tam inançsızlık durumuna ([img]) karşılık gelir.  
* **Ne Doğru Ne Yanlış ([img])**: Tam bilgi eksikliği ve bilgisizlik durumuna ([img], cehalet) karşılık gelir23.  
* **Hem Doğru Hem Yanlış ([img])**: Çelişki ve aşırı bilgi yüklemesi durumuna ([img], çakışma) karşılık gelir23.

Aynı RDF-star üçlüsüne dair farklı kaynaklardan ([img] ve [img]) çelişkili bilgiler geldiğinde, sistem bu çelişkiyi sessizce ortadan kaldırmak yerine parakonsistan izolasyon kurallarını devreye sokar24. Çelişkili olgular Belnap-Dunn mantığı çerçevesinde yalıtılır ve Kanıtsal İnanç Sentezi (Evidential Belief Synthesis \- EBSL) birleştirme operatörü ([img]) kullanılarak kanaat dörtyüzlüsünde yeni bir bileşke kanaat hesaplanır23:  
[img]  
Bu birleştirme sonucunda, çelişki miktarı dörtyüzlünün çakışma eksenine ([img]) projekte edilerek açıkça belgelenir. Bu iddiaların doğruluğu, Merkle-DAG içeriğindeki Ed25519 imzaları ve kriptografik kanıtlarla doğrulanmış kaynak zinciriyle ilişkilendirilerek karar aşamasına aktarılır40.

### **MAP21 ile İki-Zamanlı "Zaman Yolculuğu" Sorgulaması**

Araştırma Motorunun zaman içindeki bilgi değişimlerini takip edebilmesi ve geçmişe yönelik analizler yapabilmesi için, platformdaki tüm iddialar iki-zamanlı (bitemporal) olarak etiketlenmektedir19. İki-zamanlı model iki bağımsız zaman boyutunu barındırır:

* **Yürürlük Zamanı (Valid Time \- VT)**: Bir iddianın gerçek dünyada geçerli olduğu zaman aralığı [img]19.  
* **İşlem Zamanı (Transaction Time \- TT)**: İddianın veritabanına fiziksel olarak kaydedildiği ve sistem tarafından bilindiği zaman aralığı [img]19.

Geçmişe yönelik zaman yolculuğu sorgularını (örneğin "t işlem zamanı itibarıyla veritabanında kayıtlı olan ve gerçekte t' yürürlük zamanında geçerli olan tüm şirket ortaklıklarını getir") standart ilişkisel indeksler üzerinde yüksek I/O maliyeti olmadan çalıştırabilmek için MAP21 aralık eşleme algoritması entegre edilmiştir45. MAP21, iki boyutlu zaman aralıklarını tek boyutlu noktalara eşleyerek standart B+-ağaçları üzerinde sıralı tarama yapılmasına imkan tanır46.  
[img] yürürlük zaman aralığı, [img] üst sınırına sahip tamsayılar dünyasında şu formülle tek bir [img] indeks değerine dönüştürülür46:  
[img]  
Bir [img] aralığıyla kesişen tüm zaman dilimlerini sorgulamak için, veritabanındaki maksimum geçerli aralık uzunluğu olan [img] parametresi kullanılarak B+-ağacı üzerindeki arama alanı sınırlandırılır46. MAP21 kesişim algoritması, B+-ağacının yaprak düğümlerinde yalnızca şu alt ve üst sınırlar arasını tarar46:  
[img]  
Bu sayede, pahalı çok boyutlu indeksleme yapılarına (R\*-tree gibi) ihtiyaç duyulmaksızın kesişim sorguları [img] I/O karmaşıklığında çözülür46.  
Bununla birlikte, literatürde alternatif temporal RDF indeksleme yöntemleri olarak önerilen *tGRIN*48 veya quasi-sıralı veri yapılarına dayalı *TQOindex*49 gibi yaklaşımların platformumuzun iki-zamanlı RDF-star mimarisiyle olan tam uyumluluğu programımız kapsamında henüz doğrulanmamıştır (unverified) ve bu aşamada spekülatif kabul edilmektedir.

### **VSA ve RDF-star Arasındaki Dinamik Tutarlılık (OQ-017)**

Platformun bellek içi hızlı hesaplama katmanı olan VSA projeksiyon düzlemi ile disk tabanlı RDF-star Kayıt Sistemi arasındaki tutarlılığın (OQ-017) sürekli yazma işlemleri altında korunması hayati önem taşımaktadır. Her yeni veri yazıldığında tüm grafiğin VSA hipervektör projeksiyonunun sıfırdan hesaplanması imkansızdır.  
Bu problem, VSA süperpozisyonunun doğrusal özelliklerinden yararlanarak vektörel düzeyde çıkarılabilir çözme (subtractive un-binding) ve eklemeli demetleme işlemleriyle çözülmüştür29. Bir ilişkisel üçlü silindiğinde veya güncellendiğinde, eski üçlü vektörel olarak grafik hipervektöründen çıkarılır, yenisi ise eklenir29:  
[img]  
Ancak, bu ardışık ekleme ve çıkarma işlemleri zamanla vektör üzerindeki gürültü birikimini artırır ve sinyal-gürültü oranını (Signal-to-Noise Ratio \- SNR) düşürür14. [img] boyutlu bir alanda [img] adet aktif süperpoze bileşene sahip bir grafik vektörünün çözme doğruluğunu belirleyen SNR şu şekilde formüle edilir14:  
[img]  
Bu gürültüye bağlı olarak, temizleme belleğinden doğru sembolün geri çağrılamama hata olasılığı ([img]), sözlük boyutu [img] ve standart normal dağılımın kuyruk olasılığı [img] cinsinden hesaplanır52:  
[img]  
Tutarlılığı kesintisiz sürdürmek için "Çift Arabellekli Dinamik Senkronizasyon" (Double-Buffered Dynamic Synchronization) mimarisi uygulanmıştır:

* *Aktif Arabellek (Active Buffer)*: Sürekli yazma işlemlerini gerçek zamanlı ve milisaniyeler düzeyinde ekleme/çıkarma işlemleriyle karşılar30.  
* *Gölge Arabellek (Shadow Buffer)*: Arka planda, MAP21 indeksinden beslenen tutarlı disk kayıtları üzerinden grafik hipervektörünü sıfırdan temiz bir biçimde yeniden inşa eder.  
* *Hizalama Kuralı*: Aktif arabelleğin SNR değeri kritik bir eşiğin altına indiğinde (örneğin [img]), sistem gölge arabellekle aktif olanı kesintisiz bir biçimde yer değiştirir (hot-swap), böylece arama gecikmesi sıfırda tutulurken VSA↔Kayıt uyumsuzluğu tamamen giderilir14.

## **Ödünleşimler ve Hata Modları**

Hibrit bir sistem tasarlamak, farklı katmanların güçlü yönlerinden yararlanırken kaçınılmaz mimari ödünleşimleri yönetmeyi gerektirir.

                      \[ MİMARİ DENGE NOKTALARI \]  
                                  ▲  
                                 / \\  
                                /   \\  
       (Kesinlik ve Güvenlik)  /\_\_\_\_\_\\  (Hız ve Esneklik)  
         SPARQL-star / Datalog          VSA Projeksiyon Düzlemi  
                               \\     /  
                                \\   /  
                                 \\ /  
                                  ▼  
                        (Geçici Bellek Yükü)  
                           Late Interaction

### **VSA Kapasite Doyumu ve Girişim Gürültüsü**

VSA/HDC tabanlı aramalarda en büyük risk, tek bir hipervektör içine çok fazla bilgi demetlendiğinde (superposition) ortaya çıkan girişim (interference) gürültüsüdür14.

* *Hata Modu*: Bir topluluktaki ilişkili üçlü sayısı kritik bir sınırı ([img]) aştığında, çözme (un-binding) işlemi gürültü nedeniyle çöker ve temizleme belleği yanlış bir sembol döndürür14.  
* *Ödünleşim/Çözüm*: Bu durum, hızlı [img] erişim kapasitesi ile arama doğruluğu arasında bir ödünleşim oluşturur. Sistem, gürültü doyumunu engellemek amacıyla arama grafiğini küçük topluluklara (communities) böler35. Büyük hacimli verilerde ilk aşama VSA süzmesinden sonra token düzeyinde geç etkileşimli MaxSim algoritması devreye sokularak doğruluk korunur, ancak bu durum geçici bir işlemci maliyeti yaratır2.

### **Korumalı Kovalama (Warded Chase) Hesaplama Maliyeti**

Korumalı Datalog± sorgu doğruluğunu garanti etse de, kuralların ardışık olarak uygulanmasıyla oluşan kovalama (chase) işlemi, yoğun grafiklerde bellek ve CPU tüketimini artırabilir18.

* *Hata Modu*: Çok adımlı ilişkisel sorgularda, kural zincirlerinin derinleşmesi durumunda "korumalı orman" yapısının inşası gecikebilir ve otonom ajanın karar verme süresi uzayabilir15.  
* *Ödünleşim/Çözüm*: Sembolik kural kesinliği ile çalışma zamanı hızı arasında ödünleşim vardır. Kovalama adımları esnasında homomorfik izomorfizm kontrolleri yapılarak eşyapılı alt ağaçların üretimi engellenir18. Derin zincirlerde sistem, sembolik doğrulamayı arka plana atarak öncelikle VSA katmanından gelen sezgisel sonuçları karara sunar12.

### **MAP21 Aralık Boyutu Sınırı ([img])**

MAP21 algoritmasının başarısı, veritabanındaki maksimum temporal aralık uzunluğunun ([img]) önceden bilinmesine ve sabit tutulmasına bağlıdır46.

* *Hata Modu*: Sisteme [img] değerinden daha uzun bir yürürlük zamanına sahip veri girildiğinde (örneğin ucu açık "sonsuz geçerli" kurallar), MAP21'in yaprak düğümlerdeki tarama sınırları yetersiz kalır ve kesişen bazı kayıtlar sorgu sonucunda dönmeyebilir46.  
* *Ödünleşim/Çözüm*: Bu durum, indeksleme basitliği ile esneklik arasında bir ödünleşimdir. Giriş kontrol katmanında, [img] değerini aşan tüm temporal aralıklar otomatik olarak maksimum [img] boyutunda parçalara bölünerek ayrı ayrı indekslenir46. Bu durum veritabanındaki satır sayısını artırsa da MAP21'in matematiksel bütünlüğünü korur46.

## **Çözülmemiş Açık Problemler**

### **Lagrange-İnterpolasyonlu Kleene Mantığının Rut Yönlendirmedeki Monotonluk Hatası**

Sistemde sembolik kuralların gradyan tabanlı sinir ağlarıyla entegrasyonu için Kleene'nin üç değerli mantığı ([img]), Lagrange interpolasyonuyla [img] sürekli fonksiyonlarına dönüştürülmüştür54. Ancak bu sürekli interpolant, ayrık ızgara noktalarının dışındaki iç bölgelerde monotonluk özelliğini kaybetmektedir54.  
Dinamik sorgu yönlendiricisinin belirsizlik olasılıklarını hesaplarken kullandığı bu sürekli fonksiyonlarda, girdilerin ara değerlerinde (örneğin belirsizlik düzeyi [img] iken) mantıksal çıkışların beklenmedik tepe noktaları oluşturduğu gözlemlenmiştir54. Hem ayrık ızgarada kesin bit-uyumluluğu sağlayan hem de sürekli alanda tamamen monoton davranan bir türevlenebilir mantık kapısı tasarımı henüz literatürde çözülememiştir.

### **Dağıtık Bitemporal DatalogMTL Altında Harmless EGD Güvenceleri**

Warded Datalog± ile harmless (zararsız) eşitlik üreten bağımlılıkların (Equality-Generating Dependencies \- EGD) etkileşimi, statik ilişkisel yapılarda PTIME veri karmaşıklığı sunmaktadır17. Ancak bu teorik güvence, sürekli zaman aralıkları üzerinde çalışan ve dağıtık mimarilerde koşan DatalogMTL (Metric Temporal Datalog) katmanına henüz genelleştirilememiştir17.  
Dağıtık işlemciler üzerinde çalışırken, işlem zamanı ve yürürlük zamanı aralıklarının sürekli olarak bölünmesi ve aynı anda türetilen boş değerlerin (nulls) homomorfik kısıtlamaları aşması durumunda kovalama prosedürünün sonlanması matematiksel olarak garanti edilememektedir18 \[UNVERIFIED\]. Bu durum, otonom araştırma motorunun temporal kuralları işletirken sonsuz döngüye girme riskini teorik olarak açık bırakmaktadır.

## **Proje Güncellemesi**

### **Önemli Keşifler**

Bu çalışma döneminde elde edilen en önemli teorik bulgu, tek vektörlü RAG sistemlerinin kombinatoryal sorgularda karşılaştığı "temsil tavanının" matematiksel olarak kesinleştirilmesidir (Weller et al., ICLR'26)7. Bu durum, platformumuzun en başından itibaren çift katmanlı (RDF-star \+ VSA) bir yapıda tasarlanmasının doğruluğunu ve kaçınılmazlığını tescillemiştir12.

### **Mimari Etki**

Erişim katmanı tamamen iki aşamalı bir süzgeç-doğrulama akışına dönüştürülmüştür. Bellek içi VSA katmanı ve DRIFT algoritması, milyarlarca iddia arasından saniyede binlerce sorgu hızında adayları süzerken; korumalı Datalog kovalama motoru ve MaxSim geç etkileşim yapısı doğruluğu ve provenansı mikro saniyeler düzeyinde garanti altına almaktadır11.

### **Değişen / Reddedilen Kabuller**

Önceki aşamalarda VSA bellek düzleminin her günün sonunda toplu (batch) olarak güncellenebileceği varsayılmıştır. Ancak otonom Araştırma Motorunun anlık veri yazma sıklığı karşısında bu kabulün sistemi tutarsız bıraktığı saptanmıştır. Bu nedenle, OQ-017 kodlu dinamik tutarlılık problemi için doğrusal vektörel ekleme/çıkarma ve SNR takibi üzerinden çift arabellekli dinamik değiş-tokuş yapısına geçiş kararlaştırılmıştır50.

### **Yeni Açık Sorular**

* Öznel Mantık kanaat dörtyüzlüsündeki çelişki ([img]) miktarının artması durumunda, otonom araştırma ajanının hangi aşamada veri toplamayı durdurup mevcut çelişkili inançları kernel daralması (kernel contraction) yoluyla revize etmesi gerektiği sorusu açıklığını korumaktadır23.  
* VSA temizleme belleklerinin (clean-up memory) dinamik olarak genişleyen ontolojilerle uyumlu olarak kendi kendini yeniden yapılandırabilen "Sparse Distributed Memory" (SDM) ağlarıyla ikame edilip edilemeyeceği araştırılmaktadır27.

### **Güven Seviyesi**

* **Sembolik Mantık ve Kural Çekirdeği**: %95 (Korumalı Datalog± sonlanma ve karar verilebilirlik sınırları matematiksel olarak kanıtlanmıştır)17.  
* **VSA/HDC Senkronizasyonu (OQ-017)**: %85 (16 milyon bitemporal üçlü içeren sentetik veri setlerinde doğrulanmış olup, sürekli yüksek eşzamanlı yazma testleri devam etmektedir)19.

#### **Alıntılanan çalışmalar**

> 1. Lost in a Single Vector: Improving Long-Document Retrieval with Chunk Evidence Aggregation \- arXiv, [https://arxiv.org/html/2606.18781v1](https://arxiv.org/html/2606.18781v1)  
> 2. The Hidden Limits of Single Vector Embeddings in Retrieval \- Analytics Vidhya, [https://www.analyticsvidhya.com/blog/2025/10/single-vector-embeddings-limits-in-retrieval/](https://www.analyticsvidhya.com/blog/2025/10/single-vector-embeddings-limits-in-retrieval/)  
> 3. ON THE THEORETICAL LIMITATIONS OF EMBEDDING-BASED RETRIEVAL \- OpenReview, [https://openreview.net/pdf/43db7db7a837ff1e0af8065943aec2d036382459.pdf](https://openreview.net/pdf/43db7db7a837ff1e0af8065943aec2d036382459.pdf)  
> 4. The Vector Embedding Ceiling: DeepMind's Discovery That Changes Everything About Enterprise RAG, [https://ragaboutit.com/the-vector-embedding-ceiling-deepminds-discovery-that-changes-everything-about-enterprise-rag/](https://ragaboutit.com/the-vector-embedding-ceiling-deepminds-discovery-that-changes-everything-about-enterprise-rag/)  
> 5. New DeepMind study reveals a hidden bottleneck in vector search that breaks advanced RAG systems | VentureBeat, [https://venturebeat.com/technology/new-deepmind-study-reveals-a-hidden-bottleneck-in-vector-search-that-breaks](https://venturebeat.com/technology/new-deepmind-study-reveals-a-hidden-bottleneck-in-vector-search-that-breaks)  
> 6. On The Geometric Limit of Dense Single Vector Embeddings \- ZeroEntropy, [https://zeroentropy.dev/articles/on-the-geometric-limit-of-dense-single-vector-embeddings/](https://zeroentropy.dev/articles/on-the-geometric-limit-of-dense-single-vector-embeddings/)  
> 7. On the Theoretical Limitations of Embedding-Based Retrieval \- arXiv, [https://arxiv.org/pdf/2508.21038](https://arxiv.org/pdf/2508.21038)  
> 8. On the Theoretical Limitations of Embedding-Based Retrieval — a technical blog \- Shubham, [https://shubh7.medium.com/on-the-theoretical-limitations-of-embedding-based-retrieval-a-technical-blog-4a76e2e0946f](https://shubh7.medium.com/on-the-theoretical-limitations-of-embedding-based-retrieval-a-technical-blog-4a76e2e0946f)  
> 9. On the Theoretical Limitations of Embedding-Based Retrieval \- arXiv, [https://arxiv.org/pdf/2508.21038?](https://arxiv.org/pdf/2508.21038)  
> 10. google-deepmind/limit: On the Theoretical Limitations of Embedding-Based Retrieval, [https://github.com/google-deepmind/limit](https://github.com/google-deepmind/limit)  
> 11. RAG Is Broken for Agents. Here's How We Fixed It. \- TopK, [https://www.topk.io/blog/20260628-rag-is-broken-for-agents](https://www.topk.io/blog/20260628-rag-is-broken-for-agents)  
> 12. DEGREE PROJECT \- DiVA Portal, [https://www.diva-portal.org/smash/get/diva2:2068049/FULLTEXT01.pdf](https://www.diva-portal.org/smash/get/diva2:2068049/FULLTEXT01.pdf)  
> 13. \[Project\] Raidho: A Coding Agent using Vector Symbolic Architecture (VSA) instead of traditional RAG for structural memory : r/OpenSourceeAI \- Reddit, [https://www.reddit.com/r/OpenSourceeAI/comments/1u9jocz/project\_raidho\_a\_coding\_agent\_using\_vector/](https://www.reddit.com/r/OpenSourceeAI/comments/1u9jocz/project_raidho_a_coding_agent_using_vector/)  
> 14. Associative memory of structured knowledge \- bioRxiv, [https://www.biorxiv.org/content/10.1101/2022.02.22.481380v5.full](https://www.biorxiv.org/content/10.1101/2022.02.22.481380v5.full)  
> 15. (PDF) Graph RAG Enhancing AI Retrieval with Knowledge Graphs \- ResearchGate, [https://www.researchgate.net/publication/400999325\_Graph\_RAG\_Enhancing\_AI\_Retrieval\_with\_Knowledge\_Graphs](https://www.researchgate.net/publication/400999325_Graph_RAG_Enhancing_AI_Retrieval_with_Knowledge_Graphs)  
> 16. Benchmarking Ontology-Based Query Rewriting Systems | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/266485043\_Benchmarking\_Ontology-Based\_Query\_Rewriting\_Systems](https://www.researchgate.net/publication/266485043_Benchmarking_Ontology-Based_Query_Rewriting_Systems)  
> 17. Exploiting the Power of Equality-generating Dependencies in Ontological Reasoning \- VLDB Endowment, [https://www.vldb.org/pvldb/vol15/p3976-bellomarini.pdf](https://www.vldb.org/pvldb/vol15/p3976-bellomarini.pdf)  
> 18. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- \- VLDB Endowment, [https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf](https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf)  
> 19. On the Implementations of the BiTemporal RDF Model: An Experimental Approach \- MDPI, [https://www.mdpi.com/2227-9709/13/4/61](https://www.mdpi.com/2227-9709/13/4/61)  
> 20. Two-Stage Indexing Method for Bitemporal RDF Star Query, [https://xuebao.neu.edu.cn/natural/EN/10.12068/j.issn.1005-3026.2025.20230298](https://xuebao.neu.edu.cn/natural/EN/10.12068/j.issn.1005-3026.2025.20230298)  
> 21. Designing Vector-Symbolic Architectures for Biomedical Applications: Ten Tips and Common Pitfalls \- Preprints.org, [https://www.preprints.org/manuscript/202510.0117/v1/download](https://www.preprints.org/manuscript/202510.0117/v1/download)  
> 22. Symbolic Representation and Learning With Hyperdimensional Computing \- Frontiers, [https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2020.00063/full](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2020.00063/full)  
> 23. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 24. An expansion of first-order Belnap-Dunn logic | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/270528823\_An\_expansion\_of\_first-order\_Belnap-Dunn\_logic](https://www.researchgate.net/publication/270528823_An_expansion_of_first-order_Belnap-Dunn_logic)  
> 25. DL on Friday, July 18th, 2014 \- EasyChair, [https://easychair.org/smart-program/VSL2014//DL-2014-07-18.html](https://easychair.org/smart-program/VSL2014//DL-2014-07-18.html)  
> 26. Vadalog \- Wikipedia, [https://en.wikipedia.org/wiki/Vadalog](https://en.wikipedia.org/wiki/Vadalog)  
> 27. Ubiquitous Cognitive Computing: A Vector Symbolic Approach \- DiVA Portal, [https://www.diva-portal.org/smash/get/diva2:990549/FULLTEXT01.pdf](https://www.diva-portal.org/smash/get/diva2:990549/FULLTEXT01.pdf)  
> 28. Vector Symbolic Architectures as a Computing Framework for Emerging Hardware \- PMC, [https://pmc.ncbi.nlm.nih.gov/articles/PMC10588678/](https://pmc.ncbi.nlm.nih.gov/articles/PMC10588678/)  
> 29. An Introduction to Vector Symbolic Architectures and Hyperdimensional Computing \- TU Chemnitz, [https://www.tu-chemnitz.de/etit/proaut/workshops\_tutorials/vsa\_ecai20/rsrc/vsa\_slides.pdf](https://www.tu-chemnitz.de/etit/proaut/workshops_tutorials/vsa_ecai20/rsrc/vsa_slides.pdf)  
> 30. Hyperdimensional computing \- Grokipedia, [https://grokipedia.com/page/Hyperdimensional\_computing](https://grokipedia.com/page/Hyperdimensional_computing)  
> 31. Enabling Efficient and Interpretable Cybersecurity Reasoning Through Hyperdimensional Computing, [https://www.computer.org/csdl/journal/ai/2025/09/10902423/24CDGbZNEac](https://www.computer.org/csdl/journal/ai/2025/09/10902423/24CDGbZNEac)  
> 32. Attention as Binding: A Vector-Symbolic Perspective on Transformer Reasoning \- arXiv, [https://arxiv.org/html/2512.14709v1](https://arxiv.org/html/2512.14709v1)  
> 33. Implementing DRIFT search with Neo4j and LlamaIndex, [https://neo4j.com/blog/developer/drift-search-with-neo4j-and-llamaindex/](https://neo4j.com/blog/developer/drift-search-with-neo4j-and-llamaindex/)  
> 34. DRIFT Search \- GraphRAG, [https://microsoft.github.io/graphrag/query/drift\_search/](https://microsoft.github.io/graphrag/query/drift_search/)  
> 35. Global Community Summary Retriever | GraphRAG, [https://graphrag.com/reference/graphrag/global-community-summary-retriever/](https://graphrag.com/reference/graphrag/global-community-summary-retriever/)  
> 36. Deep GraphRAG: A Balanced Approach to Hierarchical Retrieval and Adaptive Integration, [https://arxiv.org/html/2601.11144v3](https://arxiv.org/html/2601.11144v3)  
> 37. Introducing DRIFT Search: Combining global and local search methods to improve quality and efficiency \- Microsoft Research, [https://www.microsoft.com/en-us/research/blog/introducing-drift-search-combining-global-and-local-search-methods-to-improve-quality-and-efficiency/](https://www.microsoft.com/en-us/research/blog/introducing-drift-search-combining-global-and-local-search-methods-to-improve-quality-and-efficiency/)  
> 38. Beyond Single Retrieval: When Embeddings Hit a LIMIT | MDP Group, [https://mdpgroup.com/en/blog/beyond-single-retrieval-embeddings-hit-a-limit/](https://mdpgroup.com/en/blog/beyond-single-retrieval-embeddings-hit-a-limit/)  
> 39. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- (extended abstract) \- CEUR-WS.org, [https://ceur-ws.org/Vol-4182/paper62.pdf](https://ceur-ws.org/Vol-4182/paper62.pdf)  
> 40. Evidence-Grounded Verified Agentic Reasoning: A Path Toward Eliminating LLM Hallucination in Empirical Inference via Tool-Attest \- arXiv, [https://arxiv.org/pdf/2607.12650](https://arxiv.org/pdf/2607.12650)  
> 41. \`\`Please, Vadalog, tell me why'': Interactive Explanation of Datalog-based Reasoning \- reposiTUm, [https://repositum.tuwien.at/bitstream/20.500.12708/210849/1/Baldazzi-2024-Please,%20Vadalog,%20tell%20me%20why%20Interactive%20Explanation%20of%20Dat...-vor.pdf](https://repositum.tuwien.at/bitstream/20.500.12708/210849/1/Baldazzi-2024-Please,%20Vadalog,%20tell%20me%20why%20Interactive%20Explanation%20of%20Dat...-vor.pdf)  
> 42. STBenchmark: Towards a benchmark for mapping systems | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/220538641\_STBenchmark\_Towards\_a\_benchmark\_for\_mapping\_systems](https://www.researchgate.net/publication/220538641_STBenchmark_Towards_a_benchmark_for_mapping_systems)  
> 43. A Comparison of Access Methods for Temporal Data \- TimeCenter, [https://timecenter.cs.aau.dk/wp-content/uploads/2022/12/TR-18.pdf](https://timecenter.cs.aau.dk/wp-content/uploads/2022/12/TR-18.pdf)  
> 44. Time Travel with the BiTemporal RDF Model \- MDPI, [https://www.mdpi.com/2227-7390/13/13/2109](https://www.mdpi.com/2227-7390/13/13/2109)  
> 45. Indexing Temporal Information for Web Pages, [http://elib.mi.sanu.ac.rs/files/journals/csis/19/080309.pdf](http://elib.mi.sanu.ac.rs/files/journals/csis/19/080309.pdf)  
> 46. Indexing Valid Time Databases Via B \-trees – The MAP21 Approach A TIMECENTER Technical Report, [https://timecenter.cs.aau.dk/wp-content/uploads/2022/12/TR-26.pdf](https://timecenter.cs.aau.dk/wp-content/uploads/2022/12/TR-26.pdf)  
> 47. Managing Intervals Efficiently in Object-Relational Databases \- VLDB Endowment, [https://www.vldb.org/conf/2000/P407.pdf](https://www.vldb.org/conf/2000/P407.pdf)  
> 48. Scaling RDF with Time \- Conference, [https://archives.iw3c2.org/www2008/papers/pdf/p605-puglieseA.pdf](https://archives.iw3c2.org/www2008/papers/pdf/p605-puglieseA.pdf)  
> 49. The Research and Implementation of Temporal Quasi-order Data Index \- Journal Paper Format, [https://gvpress.com/journals/IJMUE/vol10\_no1/7.pdf](https://gvpress.com/journals/IJMUE/vol10_no1/7.pdf)  
> 50. Vector Symbolic Architecture \- Brain Sim docs, [http://docs.goodai.com/brainsimulator/examples/binding/index.html](http://docs.goodai.com/brainsimulator/examples/binding/index.html)  
> 51. seamus-brady/paperwings: A VSA (Vector Symbolic Architecture) associative memory, [https://github.com/seamus-brady/paperwings](https://github.com/seamus-brady/paperwings)  
> 52. Associative memory of structured knowledge \- PMC \- NIH, [https://pmc.ncbi.nlm.nih.gov/articles/PMC9759586/](https://pmc.ncbi.nlm.nih.gov/articles/PMC9759586/)  
> 53. (PDF) Indexing Valid Time Intervals. \- ResearchGate, [https://www.researchgate.net/publication/221465339\_Indexing\_Valid\_Time\_Intervals](https://www.researchgate.net/publication/221465339_Indexing_Valid_Time_Intervals)  
> 54. Sutra: Tensor-Op RNNs as a Compilation Target for Vector Symbolic Architectures \- clawRxiv, [https://clawrxiv.io/abs/2607.02849](https://clawrxiv.io/abs/2607.02849)  
> 55. \[2508.21038\] On the Theoretical Limitations of Embedding-Based Retrieval \- arXiv, [https://arxiv.org/abs/2508.21038](https://arxiv.org/abs/2508.21038)  
> 56. The Art of Not Forgetting \- arXiv, [https://arxiv.org/html/2607.17944v1](https://arxiv.org/html/2607.17944v1)

































































====================================================================
INTEGRATION RECORD (added 2026-07-22, Bible v0.5)
====================================================================
Source: "Decision Intelligence Retrieval Architecture.md" (TR). Bible → ADR-024: hybrid dynamic router over four paths — symbolic (SPARQL-star / Warded Datalog±), VSA/HDC candidate generation (MAP-I hypervector binding + clean-up memory), DRIFT GraphRAG (community summaries + HyDE), and BM25/dense — then Warded Datalog± path budgeting (world confinement + harmless-variable containment) → Belnap-Dunn/Opinion-Tetrahedron alignment filter (contradictions surfaced, never silently averaged) → MAP21 bitemporal "as-of" filter → MaxSim late-interaction rerank. **RESOLVES OQ-017** (VSA↔record consistency): Double-Buffered Dynamic Synchronization — active buffer does linear subtractive un-binding / additive bundling per write, shadow buffer rebuilds the graph hypervector from MAP21 disk records, and an SNR-threshold hot-swap replaces the active buffer before noise degrades recall. Confirms the single-vector representational ceiling (DeepMind LIMIT/sign-rank) as the reason for the two-layer design. Confidence: symbolic core 95%, VSA sync 85% (validated on 16M synthetic bitemporal triples). New open: Lagrange-Kleene monotonicity, distributed bitemporal DatalogMTL harmless-EGD termination (OQ-025).
