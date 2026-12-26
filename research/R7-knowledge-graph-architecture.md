# Çok Katmanlı Dünya Modelleri İçin Mantıksal Bilgi Grafiği Mimarisi

Karmaşık ve dinamik sistemlerin davranışlarını modellemek, veri yapılarının yalnızca anlık durumları değil, aynı zamanda bu durumların zaman içindeki değişimini, neden-sonuç ilişkilerini ve taşıdıkları belirsizlik derecelerini de temsil etmesini gerektirir1. Bu gereksinimleri karşılamak amacıyla tasarlanan bu rapor; yapısal, zamansal, nedensel ve anlamsal katmanları barındıran dört katmanlı bir dünya modelini taşımak üzere geliştirilmiş mantıksal bir bilgi grafiği mimarisi sunmaktadır1. Fiziksel depolama katmanından bağımsız olarak kurgulanan bu mantıksal tasarım, verinin çift zamanlı (bitemporal) geçerliliğini, özyinelemeli (recursive) alt grafikleri, tutarlılık ötesi (paraconsistent) çelişki yönetimini ve kaynak sınırlı çok adımlı sorgulama mekanizmalarını içermektedir2.

## 1. Mantıksal Veri Modeli ve Sav Katmanı

Bilgi grafiğinin en temel katmanını oluşturan Sav (Assertion) Katmanı, gerçek dünyaya dair olguların herhangi bir yapısal veya anlamsal bozulmaya uğramadan sisteme aktarılabileceği kayıpsız bir veri modeli üzerinde yükselmelidir4. Yapısal olarak eksiksiz bir bilgi temsili sağlamak için veri modelinin; -erli (n-ary) ilişkileri, çift zamanlı geçerlilik aralıklarını, olasılıksal belirsizlik derecelerini ve ilişkiler arasındaki nedensel ağları eş zamanlı olarak ifade edebilmesi gerekmektedir4.

### Grafik Veri Modellerinin Karşılaştırmalı Analizi

Sav Katmanı için aday olan üç temel grafik paradigması—RDF 1.2 / RDF-star, Etiketli Özellik Grafikleri (LPG) ve Hipergraf/N-erli Modeller—belirtilen yapısal gereksinimler doğrultusunda karşılaştırılmıştır:

RDF 1.2 / RDF-star: W3C standartlaşma sürecindeki bu model, klasik RDF üçlülerini (triples) nesne konumunda başka bir üçlünün içine gömebilen "üçlü terimleri" (triple terms) ve somutlaştırmayı kolaylaştıran rdf:reifies özelliğini sunmaktadır6. Bu sayede, ifadelere doğrudan kaynak ve güvenilirlik gibi üst veriler bağlanabilmektedir6.

Etiketli Özellik Grafikleri (LPG): Düğümlere ve ilişkilere doğrudan anahtar-değer (key-value) çiftleri şeklinde özellikler atanmasına izin veren, endüstride yaygın olarak kullanılan bir modeldir9.

Hipergraf ve N-erli Modeller (ATCH): Nitelikli Geçici Nedensel Hipergraf (Attributed Temporal Causal Hypergraph - ATCH) gibi çerçeveler, ilişkileri doğrudan çok uçlu hiperkenarlar (hyperedges) olarak tanımlar ve bir hiperkenarın başka bir hiperkenarı sarmalamasına izin verir4.

Aşağıdaki karar matrisi, bu üç modelin Sav Katmanı gereksinimlerini karşılama yeteneklerini detaylandırmaktadır:

| Değerlendirme Kriteri | RDF 1.2 / RDF-star | Etiketli Özellik Grafiği (LPG) | Hipergraf / ATCH Modeli |
|---|---|---|---|
| Temel Soyutlama Seviyesi | Üçlü terimler barındıran grafik yapısı8 | Özellik atanmış düğüm ve kenarlar9 | Birinci sınıf nesne niteliğinde hiperkenarlar4 |
| Üst Veri ve Köken (Provenance) | rdf:reifies ve üçlü terimleri ile yerleşik ve standart6 | İlişki özellikleri ile yerleşik; düğüm düzeyinde dolaylı10 | Hiperkenar özellikleri () ile yerleşik4 |
| N-erli İlişkilerin Temsili | İlişkilendiriciler (relators) veya nesneleşmiş üçlü terimler11 | Sanal düğümler aracılığıyla dolaylı ve hiyerarşik bozulmaya açık9 | Doğal çok noktalı hiperkenar kümesi4 |
| Çift Zamanlı Geçerlilik | İsimlendirilmiş Grafikler (Named Graphs) veya reifikasyon ile dolaylı10 | İlişki özellikleri ile yerleşik ancak karmaşık sorgularda yüksek maliyetli10 | Hiperkenara atanan çift zamanlı () fonksiyonlar4 |
| İç İçe / Yüksek Dereceli Savlar | Standart gömülü üçlüler (<<( :s :p :o )>>)7 | Kenarlar doğrudan kenarlara bağlanamadığı için yapısal olarak yetersiz4 | Özyinelemeli hiperkenar yapısı (kenar içinde kenar)4 |
| Sorgu ve Akıl Yürütme Uyumu | Standart SPARQL 1.2 ve formal ontolojik çıkarım desteği6 | Cypher/GQL ile hızlı dolaşım ancak formal mantıksal şema eksikliği9 | Yüksek sorgu karmaşıklığı; sınırlı standart kütüphane desteği17 |

### Sav Katmanı İçin Model Seçimi ve Gerekçesi

Sav Katmanı için W3C RDF 1.2 tabanlı, Özyinelemeli Dünyalar (Recursive Worlds) yaklaşımıyla yapılandırılmış hibrit bir hipergraf modeli seçilmiştir2.

Bu seçimin en temel gerekçesi, Etiketli Özellik Grafiklerinin (LPG) "birinci sınıf ilişki" (first-class relationship) statüsünü tam olarak sağlayamamasıdır4. LPG modellerinde bir ilişki çizgisi (kenar), başka bir ilişkinin uç noktası olamaz; bu durum, ilişkiler arası nedensellik bağlarının kurulmasını engeller4. RDF 1.2 ise sunduğu gömülü üçlü terimler sayesinde, ilişkileri başka ilişkilerin konusu haline getirerek bu sınırlamayı yapısal olarak aşmaktadır7.

ATCH mimarisinin teorik üstünlüğü yadsınamaz olsa da, endüstriyel olgunluk ve standartlaşma eksikliği nedeniyle doğrudan kullanımı risk taşımaktadır17. Bu nedenle, ATCH'nin sunduğu çok noktalı ilişkiler ve nedensel grafik yapıları, RDF 1.2 mantıksal modeli üzerinde "ilişkilendiriciler" (relators) ve reifiye edilmiş üçlüler aracılığıyla simüle edilmektedir4.

Bu mimaride her düğüm bir "dünya" (world) olarak kabul edilir2. Dünyalar, sadece basit veriler içeren satırlar değil, kendi iç grafiklerine, bağımsız ontoloji kapsamlarına ve zamansal sınırlara sahip özyinelemeli kapsayıcılardır2. Nesne düzeyindeki tüm somut savlar, bu dünyaların sınırları içinde RDF 1.2 sözdizimiyle reifiye edilerek tutulur2.

Örneğin, "Bob'un, Alice'in Factory_A'dan parça tedarik ettiğine dair iddiası" şeklindeki yüksek dereceli bir iddia, RDF 1.2 Full profili altında şu şekilde somutlaştırılır8:

Kod snippet'i

# Orijinal tedarik ilişkisinin iddia olarak tanımlanması (doğrudan deklare edilmez):tedarik_iddiasi rdf:reifies <<( :Factory_A :supplies :Component_Y )>> .# İddiaya köken, zaman ve güvenilirlik verilerinin bağlanması:tedarik_iddiasi prov:wasAttributedTo :Alice ;                 :confidence 0.85 ;                 :validFrom "2026-01-01T00:00:00Z"^^xsd:dateTime .# Bob'un bu iddia hakkındaki değerlendirmesi:bob_degerlendirmesi rdf:reifies <<( :Bob :believes :tedarik_iddiasi )>> .:bob_degerlendirmesi :recordedAt "2026-02-15T10:00:00Z"^^xsd:dateTime .

Bu mantıksal tasarım, doğruluğu kesinleşmemiş veya birbiriyle çelişen iddiaların, bilgi grafiğinin ana gövdesini kirletmeden, izole edilmiş savlar olarak güvenle saklanmasını ve sorgulanmasını sağlar.

## 2. Akıl Yürütme ve Çıkarım Katmanı

Akıl Yürütme (Reasoning) Katmanı, bilgi grafiğindeki eksik verileri tamamlamak, şema uyumluluğunu denetlemek ve veri akışları sırasında ortaya çıkan çelişkileri yönetmekle yükümlüdür22.

### Gerekli ve Uygulanabilir Çıkarım Türleri

Grafik ölçeğinde çıkarım yaparken hesaplama karmaşıklığı ile mantıksal ifade gücü arasında bir denge kurulmalıdır24. Bu doğrultuda sistemde üç farklı akıl yürütme motoru entegre edilmiştir:

┌────────────────────────────────────────────────────────────────────────┐│                        Akıl Yürütme Katmanı                            │└────────────────────────────────────┬───────────────────────────────────┘                                     │         ┌───────────────────────────┼───────────────────────────┐         ▼                           ▼                           ▼┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐│ Korumalı Datalog │       │      SHACL       │       │Olasılıksal Esnek ││ (Warded Datalog) │       │ (Closed-World    │       │   Mantık (PSL)   ││  [Sonsuz Döngü  │       │  Doğrulama ve    │       │  [Belirsizlik ve ││    Denetimi]     │       │   Kısıtlar]      │       │     Ağırlık]     │└──────────────────┘       └──────────────────┘       └──────────────────┘

#### Korumalı Datalog (Warded Datalog±)

OWL-DL çıkarım motorlarının (açık dünya varsayımı altında çalışan betimleyici mantıklar) veri ölçeklendiğinde karar verilemez (undecidable) hale gelmesi veya  karmaşıklığına ulaşması, onları canlı sistemler için elverişsiz kılar24. Bunun yerine, mantıksal çekirdekte Korumalı Datalog (Warded Datalog±) tercih edilmiştir24. Korumalı Datalog, kuralların baş (head) kısmında varoluşsal nicelleyicilerin () kullanımına izin verirken, etiketli boş değerlerin (labeled nulls) kural zincirleri boyunca kontrolsüz yayılımını "koruma" (warding) kısıtıyla engeller24. Bu kısıt sayesinde, grafik üzerinde sonsuz çıkarım döngülerine girmeden tam özyinelemeli sorgular çalıştırılabilir ve veri karmaşıklığı polinom zamanda () sınırlandırılır24. Kural tabanında parça-bazlı doğrusal özyineleme (piece-wise linear recursion) tercih edilerek bellek gereksinimi  seviyesinde tutulur28.

#### SHACL (Shapes Constraint Language)

Veri kalitesini korumak ve şema uyumsuzluklarını engellemek amacıyla kapalı dünya varsayımı (Closed-World Assumption) altında çalışan SHACL kuralları uygulanır29. SHACL şemaları, grafik yazma aşamasında bir kapı görevi görerek kurallara uymayan verilerin (örneğin, zaman aralığı belirtilmemiş bir tedarik ilişkisinin) grafiğe girmesini engeller29.

#### Olasılıksal Esnek Mantık (Probabilistic Soft Logic - PSL)

Açık kaynaklardan çıkarılan gürültülü verilerin doğruluğunu derecelendirmek için olasılıksal esnek mantık kuralları devreye girer22. PSL, mantıksal kuralları Łukasiewicz mantığına dayanarak  aralığında sürekli optimizasyon problemlerine dönüştürür31. Böylece "eğer tedarikçi güvenilmez ise tedarik ettiği parçanın hatalı olma olasılığı yüksektir" gibi yumuşak kısıtlar (soft constraints) grafiğe uygulanarak çıkarılan verilere nihai bir güven skoru atanır22.

### Tutarlılık Ötesi (Paraconsistent) Çelişki Yönetimi

Geleneksel veritabanları, çelişkili iki ifadeyle () karşılaştıklarında mantıksal patlama (explosion principle) yaşarlar32. Bilgi grafiğinin farklı kaynaklardan sürekli veri beslemesi aldığı dinamik senaryolarda bu durumun engellenmesi için Kanıt ve Gerçeklik Mantığı (Logic of Evidence and Truth - LET) tabanlı bir tutarlılık ötesi yaklaşım benimsenmiştir3.

Belnap-Dunn mantığı veriyi dört doğruluk değeriyle (True (), False (), Both (), Neither ()) modelleyerek tutarsızlığın yayılmasını önler35.  mantığı ise bu modele ek olarak bir klasiklik operatörü () ve tutarsızlık operatörü () tanımlar3.

Bir önerme için  deklare edildiğinde, bu önermeye dair verinin güvenilir olduğu ve çelişki barındıramayacağı sisteme bildirilmiş olur3. Bu durumda sistem klasik iki değerli mantık kurallarına geri döner3. Klasiklik operatörünün bulunmadığı durumlarda ise sistem tutarsızlığı  değeriyle yerel olarak izole eder ve çıkarım motorunun kilitlenmesini önler3.

### Datalog Tarafında Çelişki Yalıtımı ve Program Dönüşümü

Bu paraconsistent sistemin standart, monoton bir Datalog motoru üzerinde performans kaybı yaşamadan çalışabilmesi için pozitif-negatif yüklem program dönüşümü (positive/negative predicate program transformation) uygulanır38.

Grafikteki her  yüklemi için çıkarım derleyicisi iki yeni yüklem üretir: olumlu kanıtları toplayan  ve olumsuz/reddedici kanıtları toplayan 38. Bu sayede, Datalog içindeki yıkıcı olumsuzlamalar (negation) ortadan kaldırılarak güvenli bir bottom-up hesaplama süreci başlatılır38.

Belnap-Dunn doğruluk değerleri, pozitif ve negatif yüklemlerin durumuna göre dinamik olarak şu şekilde çözümlenir35:

Sistemdeki kurallar, olumsuzlamanın yıkıcı etkisini devre dışı bırakmak amacıyla otomatik olarak dönüştürülür38. Örneğin, orijinal kural şu şekildedir:

Derleyici bu kuralı iki ayrı kurala dönüştürerek pozitif ve negatif kanıt akışlarını birbirinden ayırır38:

Eğer sistem hem  hem de  kanıtlarına aynı anda ulaşırsa,  önermesi çelişkili () hale gelir35. Pozitif kural  üzerinden, negatif kural ise  üzerinden çalışmaya devam edeceği için, çelişki çıkarım sürecini kilitlemez veya veritabanından veri silinmesine yol açmaz; sadece ilgili kural kollarından paralel çıkarımların türetilmesini sağlar38. Çelişki yerel düğümde hapsedilir ve grafik genelinde bir çıkarım patlaması yaşanması engellenir32.

## 3. Sorgulama, Dolaşma ve Arama Uzayı Sınırlandırması

Çok adımlı sorguların büyük ölçekli grafikler üzerinde çalıştırılması, grafik dolaşım algoritmalarının doğası gereği üssel bir arama uzayı genişlemesi riskini beraberinde getirir39.

### Sorgu Dillerinin Karşılaştırmalı Analizi

Grafik üzerindeki çok adımlı karar sorgularını yürütmek için SPARQL, Cypher/GQL ve Datalog dillerinin yetenekleri değerlendirilmiştir:

| Sorgu Yeteneği | SPARQL 1.2 | Cypher / GQL | Datalog (Recursive) |
|---|---|---|---|
| Temel Sözdizimi | Üçlü kalıp eşleme ve grafik desenleri41 | Görsel yol desenleri (ASCII-art benzeri)41 | Mantıksal kurallar ve yüklem bildirimleri24 |
| Özyinelemeli Dolaşım | Özellik yolları (property paths) ile sınırlı destek13 | Değişken uzunluklu yol eşleme (örn. -[*1..5]->)42 | Tam özyinelemeli kural zincirleri ve hesaplama gücü24 |
| Yuvalanmış Yapı Desteği | Üçlü terimler ve rdf:reifies ile yerleşik6 | Dolaylı (ilişki içi özellikler veya sanal düğümler ile)10 | Terim eşleme kuralları ile yapılandırılabilir |
| İfade Gücü Sınıfı | İlişkisel Cebir / nr-Datalog$\neg$ ile eşdeğer45 | İlişkisel Cebir ve yol filtreleme kısıtları | Sabit noktalı tam özyineleme sınıfı ()24 |

### Üssel Patlama (Exponential Blowup) Problemi

düğüm içeren yoğun grafiklerde, düğümler arası bağlantıların (derecelerin) yüksek olması, kontrolsüz dolaşım algoritmalarını (BFS/DFS) işlevsiz kılar39. Örneğin, biyomedikal bilgi grafiklerinde (UMLS veya PubMedKG gibi) bazı popüler düğümlerin derece sayısı  seviyesini aşabilmektedir39. Bu tür yoğun bir düğümden başlayan ve kısıt konulmamış iki adımlı bir dolaşım (-hop traversal), anlık olarak  üzerinde kenarın taranmasını gerektirir; bu da bellek tükenmesine, sunucu kilitlenmelerine ve yüksek gecikme sürelerine yol açar39.

### Arama Uzayını Sınırlandırma ve Bütçelendirme Stratejileri

Bu patlamayı önlemek ve milisaniye seviyesinde sorgu yanıt süreleri elde etmek amacıyla mimaride üç aşamalı bir kontrol mekanizması uygulanmaktadır:

[Gelen Çok Adımlı Sorgu]                          │                          ▼     ┌───────────────────────────────────────────┐     │ 1. Yapısal Sınırlandırma (WorldDB)       │     │    - Sorgu sadece belirli dünyaya kısılır │     └─────────────────────┬─────────────────────┘                           │ (Sorgu dünyayla sınırlı)                           ▼     ┌───────────────────────────────────────────┐     │ 2. Sembolik Paralel Hesaplama (LogosKG)  │     │    - Matris çarpımları ile SIMD dolaşımı │     └─────────────────────┬─────────────────────┘                           │ (Yollar elde edildi)                           ▼     ┌───────────────────────────────────────────┐     │ 3. Ajan Tabanlı Budama (CLAUSE)          │     │    - LC-MAPPO ile bütçe aşımında durma    │     └───────────────────────────────────────────┘

#### 1. Özyinelemeli Dünyalar ile Yapısal Tecrit (WorldDB)

Grafik topolojisi özyinelemeli kapsayıcı "dünyalar" halinde paketlenmiştir. Bir dünya () içindeki sorgu yürütülürken, dışarıdaki diğer dünyaların () verileri arama uzayına dahil edilmez. Dünyalar arası geçiş sadece açıkça tanımlanmış refers_to ilişkileriyle sınırlıdır. Böylece küresel grafik arama uzayı, daha işleme başlanırken yerel ve yönetilebilir alt grafik ölçeğine düşürülür.

#### 2. Seyrek Matris Ayrıştırması ve SIMD Dolaşımı (LogosKG)

Grafik dolaşımı, bilgisayar belleğinde nesneden nesneye işaretçiler (pointers) üzerinden atlamak yerine, sembolik matris işlemlerine dönüştürülür39. Grafik yapısı üç ana seyrek matris (sparse matrix) olarak belleğe yerleştirilir40:

Özne Matrisi (): Düğümler ile üçlü ilişkiler arasındaki özne bağını temsil eder40.

Nesne Matrisi (): Üçlü ilişkiler ile düğümler arasındaki nesne bağını kurar40.

İlişki Matrisi (): Her bir üçlünün hangi ilişki türüne (predikata) ait olduğunu kodlar40.

Bu matris yapısı sayesinde, bir düğüm kümesinden () belirli bir  ilişkisi boyunca bir adım ilerlemek, işlemci veya grafik kartı düzeyinde paralel bir vektör-matris çarpım işlemine indirgenir39:

Bu sembolik yaklaşım, dolaşım maliyetini donanım seviyesinde optimize ederek üssel düğüm patlamalarının bellek üzerindeki baskısını ortadan kaldırır39.

#### 3. Ajan Tabanlı Bütçelendirme ve Dinamik Budama (CLAUSE)

Sorgu planlayıcı katmanında çalışan CLAUSE nöro-sembolik çerçevesi, sorgu sürecini kısıtlı bir ardışık karar alma problemi olarak ele alır46. Sistem, takviyeli öğrenmeyle eğitilmiş üç yapay zekâ ajanı (Alt Grafik Mimarı, Yol Gezgini ve Bağlam Küratörü) tarafından yönetilir46.

Sorgu ile birlikte gelen kenar limiti, işlem adımı bütçesi ve token tavanı gibi kısıtlar, Lagrange Kısıtlı Çoklu Ajan Yakınsal Politika Optimizasyonu (LC-MAPPO) algoritmasına girdi olarak verilir46. Yol Gezgini ajanı, grafikte ilerlerken elde edilecek bilginin marjinal faydasını hesaplar; bütçenin tükenmeye yaklaştığı veya ulaşılan yeni düğümlerin alaka düzeyinin belirlenen eşiğin altında kaldığı durumlarda dolaşımı dinamik olarak sonlandırır veya geriye doğru iz sürer (backtracking)46.

## 4. Zaman Gezgini Grafik Sürümleme ve Evrim

Sürekli değişen bilgi dünyasında, geçmişte inanılan gerçekler ile bugün kabul edilen doğrular arasındaki farkların denetlenebilmesi için grafik yapısının çift zamanlı ve yalnızca ekleme yapılabilir (append-only) bir mimaride evrilmesi gerekir29.

### Çift Zamanlı Çapa ve Fark (Anchor+Delta) Sürümleme Modeli

Zaman boyutunu kayıpsız yönetmek amacıyla grafikteki her bir ilişkiye ve dünyaya iki farklı zaman ekseni atanır30:

Geçerlilik Zamanı (): Olayın gerçek dünyada doğru olduğu zaman dilimi 30.

İşlem Zamanı (): İfadenin bilgi sistemine kaydedildiği ve geçerli bilgi olarak kabul edildiği sistem zamanı dilimi 30.

Sistemin geçmiş durumlarını sorgularken depolama maliyetini optimize etmek amacıyla AeonG Çapa + Fark (Anchor+Delta) modeli uygulanır15. Sistem belirli zaman aralıklarıyla grafiğin tam bir anlık görüntüsünü (çapa/anchor) oluşturur; iki çapa arasındaki tüm güncellemeleri, silmeleri ve düzeltmeleri ise sıralı fark paketleri (delta) halinde append-only bir günlüğe (ledger) ekler15. SirixDB benzeri bir sliding snapshot algoritması kullanılarak, verinin kopyalanmasına gerek kalmadan sadece değişen sayfa fragmanları yazılır ve WAL (Write-Ahead Log) maliyeti ortadan kaldırılır48.

Grafik verilerinin değişmezliğini ve audite edilebilirliğini garanti altına almak için, düğümler içerik-adresli (content-addressed) Merkle ağaçları olarak yapılandırılır2. Düğümün kriptografik özeti, sahip olduğu verilerin ve alt bağlantılarının karmasından üretilir2.

Ancak zaman bilgilerindeki güncellemelerin Merkle yapısında sürekli hash değişimine ve yazma patlamasına (cascade write amplification) yol açmasını engellemek amacıyla, düğümlerin bitemporal zaman sınırları ( ve ), içerik özetinin hesaplandığı ana gövdeden ayrılarak değiştirilebilir (mutable) ilişkisel üst veri indeks tablolarında tutulur2.

### Zaman Yolculuğu (Time-Travel) Sorgu Örnekleri

Sistemden, "25 Şubat 2024 tarihinde sistemde kayıtlı olan bilgilere göre, 1 Ocak 2024 tarihinde geçerli olan tedarik ilişkilerini getir" talebinde bulunulduğunda, sorgu motoru her iki zaman eksenine de kısıt uygular47.

#### SPARQL-star Zaman Yolculuğu Sorgusu

Üçlü terim reifikasyonu ve üst veri indeksleri üzerinden bitemporal filtreleme şu şekilde gerçekleştirilir13:

Kod snippet'i

PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>PREFIX : <http://example.com/ontology/>SELECT ?tedarikci ?parca ?alici ?guvenWHERE {  # İlişkinin reifikasyon düğümünü yakala  ?reifier rdf:reifies <<( ?tedarikci :supplies ?parca )>> .  ?reifier :toRecipient ?alici .    # Üst veri indeksinden bitemporal zaman sınırlarını oku  ?reifier :valid_start ?vs ;           :valid_end ?ve ;           :trans_start ?ts ;           :trans_end ?te ;           :confidence ?guven .             # Çift zamanlı filtre kısıtlarını uygula  FILTER (?vs <= "2024-01-01T00:00:00Z"^^xsd:dateTime && ?ve > "2024-01-01T00:00:00Z"^^xsd:dateTime)  FILTER (?ts <= "2024-02-25T00:00:00Z"^^xsd:dateTime && ?te > "2024-02-25T00:00:00Z"^^xsd:dateTime)}

#### Datalog Çelişki Önlemeli Zaman Yolculuğu Sorgusu

Pozitif-negatif program dönüşümü altında, belirlenen bitemporal kısıtlar doğrultusunda sadece geçerli ve çelişkisiz (olumlu kanıtı olan) ilişkilerin sorgulanması şu şekilde formüle edilir:

Prolog

% Zaman yolculuğu sorgusunun kural tanımıaktif_tedarik_sorgusu(Tedarikci, Parca, Alici, Guven Skoru) :-    tedarik_plus(ReifierID, Tedarikci, Parca, Alici),    valid_time_limits(ReifierID, Vs, Ve),    trans_time_limits(ReifierID, Ts, Te),    meta_confidence(ReifierID, Guven Skoru),        % Zaman yolculuğu parametrelerinin eşleşmesi (1 Ocak 2024 geçerlilik, 25 Şubat 2024 işlem zamanı)    Vs <= 20240101, Ve > 20240101,    Ts <= 20240225, Te > 20240225,        % Negatif kanıtın (retraksiyon veya iptal) bu zaman diliminde aktif olmadığını doğrula    not aktif_retraksiyon(ReifierID, 20240101, 20240225).% İptal/Retraksiyon durum kontrolüaktif_retraksiyon(ReifierID, TargetValid, TargetTrans) :-    tedarik_minus(ReifierID, _, _, _),    valid_time_limits(ReifierID, Vs, Ve),    trans_time_limits(ReifierID, Ts, Te),    Vs <= TargetValid, Ve > TargetValid,    Ts <= TargetTrans, Te > TargetTrans.

## 5. Önerilen Mantıksal Grafik Mimarisi ve Entegrasyon Stratejisi

Tüm katmanların bir arada uyum içinde çalışabilmesi için mantıksal mimari, veri girişinden sorgu yanıtına kadar uçtan uca kontrol edilen bir akış şemasına sahiptir.

[Veri Giriş Akışı]                             │                             ▼ ┌────────────────────────────────────────────────────────┐ │ 1. Çözümleme Katmanı (Resolver)                       │ │    - Jaro-Winkler, Soundex, HNSW Vektör Eşlemesi      │ ├────────────────────────────────────────────────────────┤ │ 2. Uzlaştırma Katmanı (Reconciler)                     │ │    - Yazma Zamanlı Kenar Programlarının Çalıştırılması │ ├────────────────────────────────────────────────────────┤ │ 3. Çıkarım ve Akıl Yürütme Katmanı                    │ │    - Korumalı Datalog ve Paraconsistent LET Dönüşümü   │ ├────────────────────────────────────────────────────────┤ │ 4. Sorgu Katmanı (LogosKG & CLAUSE)                   │ │    - SIMD Matris Dolaşımı ve Bütçeli Yol Budama       │ └───────────────────────────┬────────────────────────────┘                             │                             ▼                    [Sorgu Çıktısı]

### Bilgi Grafiği Entegrasyon Süreci ve Adımları

Yeni bir verinin grafiğe entegre edilmesi ve sorgulanması süreci ardışık beş adımdan oluşur:

Ayıklama (Extract): Gelen ham metinler veya yapısal olmayan olay verileri, yapay zekâ modelleri veya kural tabanlı ayrıştırıcılar aracılığıyla aday düğümlere ve yönlü ilişki taslaklarına dönüştürülür2.

Çözümleme (Resolve): Aday düğümlerin grafikteki mevcut düğümlerle eşleşip eşleşmediği, katmanlı çözümleme mekanizmasıyla (Tiered Resolver) sırayla kontrol edilir2:

1. Katman: İsim veya takma adların birebir büyük-küçük harf duyarsız eşleşmesi2.

2. Katman: Jaro-Winkler benzerlik katsayısı () testi2.

3. Katman: Yazım hatalarını tolere eden Soundex tabanlı fonetik eşleme2.

4. Katman: HNSW indeksi üzerinden anlamsal vektör benzerliği () taraması2. Eşleşen düğümler birleştirilir, eşleşmeyenler için yeni içerik-adresli düğümler oluşturulur2.

Uzlaştırma (Reconcile): Eklenmek istenen kenarlar doğrudan grafik tabanına yazılmaz; işlem yazma zamanlı kenar programları (on_insert/on_delete handlers) tarafından yakalanır2. Eğer yeni kenar eski bir bilgiyi geçersiz kılıyorsa, SUPERSEDES kuralı tetiklenerek eski kenarın geçerlilik zamanı () otomatik olarak kapatılır2. Eğer yeni bilgi mevcut bir veriyle çelişiyorsa, CONTRADICTS kuralı çalıştırılarak her iki tarafın verisi de korunur ve sistem çelişki bayrağıyla işaretlenir2.

Çıkarım (Infer): Uzlaştırılmış temiz savlar, Korumalı Datalog motoruna beslenir24. LET program dönüşüm kuralları uygulanarak, olası tutarsızlıklar paraconsistent biçimde yalıtılır3. Güvenilir klasik veriler ile çelişkili veya eksik veriler doğruluk değerlerine göre ayrıştırılarak çıkarım tabloları sabit noktaya ulaşana kadar güncellenir24.

Sorgulama (Query): Kullanıcı veya dış sistemlerden gelen çok adımlı anlık durum ve geçmişe yönelik analiz sorguları, LogosKG'nin seyrek matris çarpım kütüphaneleriyle donanım üzerinde optimize edilmiş olarak çalıştırılır40. CLAUSE bütçe denetleyicisi, sorguların grafik içinde üssel olarak büyüyen yollara sapmasını engelleyerek her sorgunun belirlenen milisaniye limitleri ve token bütçeleri dahilinde güvenle tamamlanmasını sağlar46.

Bu yapılandırılmış mimari, dinamik verilerin yüksek doğrulukla ve yapısal kayba uğramadan ölçeklenebilir bir biçimde işlenmesini sağlayarak, dört katmanlı dünya modelinin operasyonel düzeyde başarıyla sürdürülmesine olanak tanır1.

#### Alıntılanan çalışmalar

Antimetal - Oleksandr Zalizniak, https://zalizniak.com/teardowns/antimetal/

WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation - arXiv, https://arxiv.org/html/2604.18478v1

THE POTENTIALITIES OF NON-STANDARD THEORIES OF PROBABILTY The Logic of Evidence and Truth LET F , an extension of the Belnap-Dun - SCAN 2023, https://scan2023.mi-ras.ru/files/carnielli-abstract.pdf

The Equivalence Theorem: First-Class Relationships for Structurally Complete Database Systems - arXiv, https://arxiv.org/html/2603.13603

(PDF) The Equivalence Theorem: First-Class Relationships for Structurally Complete Database Systems - ResearchGate, https://www.researchgate.net/publication/402481915_The_Equivalence_Theorem_First-Class_Relationships_for_Structurally_Complete_Database_Systems

Ora Lassila and Adrian Gschwend: RDF 1.2 Working Group Update – Episode 50, http://knowledgegraphinsights.com/rdf12/

Foundations of triple terms and reification - W3C, https://www.w3.org/Talks/2025/iswc-tutorial-rdfsparql-12/slides/2-foundations.pdf

RDF 1.2 Concepts and Abstract Data Model - W3C, https://www.w3.org/TR/rdf12-concepts/

GETL: An Extract-Transform-Load Framework Across Graph Models in Graph Warehouse, https://www.computer.org/csdl/journal/tk/2026/03/11359045/2dr2mKi6oko

TrieDF: Efficient In-memory Indexing for Metadata-augmented RDF - CEUR-WS.org, https://ceur-ws.org/Vol-3225/paper4.pdf

Knowledge graph - Grokipedia, https://grokipedia.com/page/Knowledge_graph

Defining N-ary Relations on the Semantic Web - ResearchGate, https://www.researchgate.net/publication/200034270_Defining_N-ary_Relations_on_the_Semantic_Web

Aalborg Universitet How Does Knowledge Evolve in Open Knowledge Graphs? Polleres, Axel; Pernisch, Romana, https://vbn.aau.dk/ws/portalfiles/portal/645431833/TGDK.1.1.11.pdf

On the Implementations of the BiTemporal RDF Model: An Experimental Approach - MDPI, https://www.mdpi.com/2227-9709/13/4/61

Bitemporal Property Graphs: Dealing with Both Valid and Transaction Time - ResearchGate, https://www.researchgate.net/publication/399586452_Bitemporal_Property_Graphs_Dealing_with_Both_Valid_and_Transaction_Time

An introduction to graph query languages - Linkurious, https://linkurious.com/graph-query-languages/

[2603.13603] The Equivalence Theorem: First-Class Relationships for Structurally Complete Database Systems - arXiv, https://arxiv.org/abs/2603.13603

The Equivalence Theorem: First-Class Relationships for Structurally Complete Database Systems - arXiv, https://arxiv.org/pdf/2603.13603

WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation - arXiv, https://arxiv.org/pdf/2604.18478

(PDF) WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation - ResearchGate, https://www.researchgate.net/publication/404020915_WorldDB_A_Vector_Graph-of-Worlds_Memory_Engine_with_Ontology-Aware_Write-Time_Reconciliation

RDF 1.2 Interoperability - W3C, https://www.w3.org/TR/rdf12-interop/

Marrying Uncertainty and Time in Knowledge Graphs, https://ojs.aaai.org/index.php/AAAI/article/view/10495/10354

Reasoning in Knowledge Graphs: Methods and Techniques - reposiTUm, https://repositum.tuwien.at/bitstream/20.500.12708/17187/1/Jahn%20Rebecca%20-%202021%20-%20Reasoning%20in%20knowledge%20graphs%20Methods%20and%20techniques.pdf

Vadalog - Grokipedia, https://grokipedia.com/page/vadalog

(PDF) Data Science with Vadalog: Bridging Machine Learning and Reasoning, https://www.researchgate.net/publication/326569859_Data_Science_with_Vadalog_Bridging_Machine_Learning_and_Reasoning

The Need to Move beyond Triples, https://ceur-ws.org/Vol-2593/paper12.pdf

A Datalog Rewriting Algorithm for Warded Ontologies - IJCAI, https://www.ijcai.org/proceedings/2025/0485.pdf

The Space-Efficient Core of Vadalog - arXiv, https://arxiv.org/pdf/1809.05951

Blog | The Data Praxis, https://thedatapraxis.com/blog/

Time Travel with the BiTemporal RDF Model - MDPI, https://www.mdpi.com/2227-7390/13/13/2109

MV-Datalog+/-: Effective Rule-based Reasoning with Uncertain Observations (Extended Abstract) - IJCAI, https://www.ijcai.org/proceedings/2023/0718.pdf

Sound and Complete Neurosymbolic Reasoning with LLM-Grounded Interpretations - arXiv, https://arxiv.org/html/2507.09751v3

Paraconsistent OWL and Related Logics - Semantic Web Journal, https://semantic-web-journal.net/sites/default/files/swj139.pdf

Probability and Evidence on Non-Standard Logics Juliana Bueno-Soler School of Technology and CLE, https://www.mi.fu-berlin.de/phdsinlogic2020/abstracts/juliana.pdf

Queries With Exact Truth Values in Paraconsistent Description Logics - KR Proceedings, https://proceedings.kr.org/2024/14/kr2024-0014-bienvenu-et-al.pdf

arXiv:2408.07283v2 [cs.LO] 15 Aug 2024, https://arxiv.org/pdf/2408.07283

First-order logics of evidence and truth with constant and variable domains - ResearchGate, https://www.researchgate.net/publication/358753315_First-order_logics_of_evidence_and_truth_with_constant_and_variable_domains

Handling Negation in General Deductive Databases: A Program Transformation Method - SciSpace, https://scispace.com/pdf/handling-negation-in-general-deductive-databases-a-program-4t2juplkpo.pdf

LogosKG: Hardware-Optimized Scalable and Interpretable Knowledge Graph Retrieval - ACL Anthology, https://aclanthology.org/2026.acl-long.1966.pdf

Scaling Biomedical Knowledge Graph Retrieval for Interpretable Reasoning: Applications to Clinical Diagnosis Prediction - PMC, https://pmc.ncbi.nlm.nih.gov/articles/PMC12870703/

What Are Graph Query Languages? - PuppyGraph, https://www.puppygraph.com/blog/graph-query-language

Introduction to Graph Query Languages. From SPARQL to Gremlin., https://graph.build/resources/graph-query-languages

Knowledge Graphs - Lecture 9: Complexity of SPARQL and Datalog - TU Dresden, https://iccl.inf.tu-dresden.de/w/images/9/90/KG2025-Lecture-09-print.pdf

Foundations of RDF and SPARQL (An Alternative Approach to Statement-Level Metadata in RDF) - ResearchGate, https://www.researchgate.net/publication/316686429_Foundations_of_RDF_and_SPARQL_An_Alternative_Approach_to_Statement-Level_Metadata_in_RDF

The Expressive Power of SPARQL - DCC UChile, https://dcc.uchile.cl/cgutierr/ftp/expressive-power-sparql.pdf

CLAUSE: Agentic Neuro-Symbolic Knowledge Graph Reasoning via Dynamic Learnable Context Engineering | OpenReview, https://openreview.net/forum?id=97Qk741ih6

Bitemporal modeling - Grokipedia, https://grokipedia.com/page/Bitemporal_modeling

SirixDB - A Bitemporal, Evolutionary Document Store, https://sirix.io/

Bitemporal History - Martin Fowler, https://martinfowler.com/articles/bitemporal-history.html

(PDF) Incremental Multi-source Entity Resolution for Knowledge Graph Completion, https://www.researchgate.net/publication/341726570_Incremental_Multi-source_Entity_Resolution_for_Knowledge_Graph_Completion


====================================================================
PROJECT UPDATE (integration record — added 2026-07-22, Bible v0.3)
====================================================================
- Source: "Knowledge Graph Architecture Design.docx" (Turtle/SPARQL/Datalog snippets and formulas partly degraded in extraction; original docx is the reference).
- Executive Summary: Specifies the logical KG architecture carrying the four-layer world model, independent of physical storage.
- DATA MODEL: RDF 1.2 / RDF-star chosen for the Assertion Layer, structured as a "Recursive Worlds" hybrid hypergraph — every node is a "world" (nested container with its own inner graph, ontology scope, and temporal bounds; this operationalizes R2's cognitive worlds). Decision matrix rejects LPG (no first-class relationships — an edge cannot be the endpoint of another edge, breaking inter-relation causality) and rejects raw ATCH hypergraph (theoretically superior but industrially immature); ATCH's n-ary/causal features are simulated on RDF 1.2 via relators + reified triples.
- REASONING: three-engine stack — (1) Warded Datalog± as the core (PTIME data complexity, decidable full recursion; chosen over OWL-DL which is undecidable/intractable at scale); (2) SHACL for closed-world write-time validation (a gate blocking malformed data); (3) Probabilistic Soft Logic (Lukasiewicz, [0,1]) for soft/uncertain rules. Paraconsistency is implemented by positive/negative predicate program transformation (each predicate P split into P+ / P-), so Belnap-Dunn/LET values fall out of the Datalog evaluation and contradictions are locally isolated without exploding or deleting data.
- QUERY & TRAVERSAL: three-stage containment of exponential blowup — (1) structural confinement to a world (WorldDB); (2) sparse-matrix SIMD traversal instead of pointer-chasing (LogosKG: subject/object/relation matrices, a hop = vector-matrix product); (3) agentic budget pruning (CLAUSE / LC-MAPPO: edge/step/token budgets, relevance-threshold early stopping and backtracking).
- VERSIONING: bitemporal Anchor+Delta append-only ledger (AeonG-style snapshots + delta log, SirixDB-style sliding snapshots), with content-addressed Merkle nodes; crucially, mutable bitemporal bounds are held in a separate metadata index so timestamp updates don't cascade-rewrite content hashes. Time-travel queries shown in SPARQL-star and contradiction-aware Datalog.
- Architecture Impact: strongly resolves OQ-001/OQ-007; refines ADR-005 (RDF-star + Recursive Worlds) and ADR-008 (paraconsistency via program transformation); feeds ADR-012 (reasoning stack) and ADR-013 (versioning). Converges with R6 (RDF-star) and R12b (RDF-star as record).
- Confidence: Medium. Core standards (RDF 1.2, SPARQL 1.2, SHACL, Warded Datalog±/Vadalog, PSL, bitemporal modeling, LET) are solid; but several load-bearing systems (WorldDB, LogosKG, CLAUSE) are cited from very recent / future-dated arXiv preprints that cannot be verified here — see risk R-1 / OQ-016.
- Recommended Next: verify the WorldDB/LogosKG/CLAUSE citations before any implementation; reconcile belief-revision (R6) vs paraconsistent-isolation (R7) contradiction handling (C5).
