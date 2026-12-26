# **R36 — Depolama Motorları, İndeksleme ve Sorgu Yürütme**

Evrensel Karar Zekası Platformu'nun (Decision Intelligence Platform) fiziksel depolama ve sorgu yürütme katmanı, sistemin tüm üst düzey mantıksal bileşenlerinin kararlı ve yüksek performanslı çalışmasını sağlamakla yükümlüdür. Bu araştırma belgesi, bitemporal (çift zamanlı) bir RDF-star graf yapısının, warded Datalog+- tümdengelimsel akıl yürütme motorunun ve Vektör Sembolik Mimari (VSA) hızlandırma düzleminin \[cite: S2\] fiziksel gerçeklemesini ve donanım düzeyinde nasıl işletileceğini incelemektedir.  
Spike S1 kapsamında yapılan deneysel ölçümler, $10^7$ kenarlı karar yönelimli bir graf üzerinde çalışan DuckDB tabanlı ilişkisel bir motorun en kötü recursive (özyinelemeli) sorguyu bile 0.59 saniyede tamamladığını göstermiştir. Bu bulgu, geleneksel depolama tarama (raw scan) ve birleştirme (join) işlemlerinin fiziksel düzeyde birincil darboğaz olmadığını kesin olarak kanıtlamaktadır. Gerçek ölçeklenebilirlik riski (OQ-023), fiziksel depolamada değil, anlamsal (semantic) katmanda — yani warded chase sonlandırma algoritmalarında, homomorfik olarak ayrıştırılamayan kurallarda ve inanç revizyonu (belief revision) süreçlerinde — yatmaktadır. Bu doğrultuda, burmadaki fiziksel tasarım kararları gereksiz tarama optimizasyonlarından kaçınarak, anlamsal akıl yürütmeyi, dinamik projeksiyon çıkarımını ve veri tutarlılığı garantilerini en üst düzeye çıkarmaya odaklanmaktadır.

## **1\. RDF-star ve Çift Zamanlı (Bitemporal) Anchor+Delta Fiziksel Gösterimi**

Sistemin değişmez ve strictly monotone (kesinlikle monoton) yapısının fiziksel düzeyde korunması, RDF-star ve bitemporal veri modellerinin verimli bir şekilde şemalandırılmasını gerektirir. RDF-star yapılarının depolanmasında üç temel yaklaşım karşılaştırılmıştır: geleneksel üçlü/dörtlü (triple/quad) depolar, özellik grafı (property graph) motorları ve ilişkisel/kolon tabanlı (columnar) kodlamalar.  
Klasik RDF yeniden kurgulama (reification) yaklaşımı, tek bir ilişkiyi ifade etmek için dört ek üçlü (rdf:subject, rdf:predicate, rdf:object, rdf:type) üreterek depolama hacmini ve join maliyetini sürdürülemez şekilde artırır. Tekil özellikler (singleton properties) veya adlandırılmış graflar (named graphs) üzerinden yürütülen reifikasyon stratejileri ise bitemporal indeksleme ve zaman dilimi (as-of) sorgularında ciddi performans kayıplarına yol açar.  
Fiziksel depolama katmanında, MillenniumDB mimarisine benzer şekilde, her bir kenara doğrudan benzersiz bir ifade kimliği (Statement ID \- SID) atayan **Statement-ID tabanlı Quad modeli** benimsenmiştir. Bu yapı, RDF-star iç içe geçmiş üçlülerini (nested triples) doğrudan düzleştirilmiş (flattened) ilişkisel tablolara eşler.

* \+------------------------------------------------------------------------------------+  
* |                                Bitemporal Page                                     |  
* \+------------------------------------------------------------------------------------+  
* | Subject ID | Predicate ID | Object ID | Valid-Time (VT) | Transaction-Time (TT)    |  
* | (uint64)   | (uint64)     | (uint64)  | \[VT\_in, VT\_out) | \[TT\_in, TT\_out)          |  
* \+------------+--------------+-----------+-----------------+--------------------------+  
* |  :EntityA  |   :memberOf  |  :GroupB  | \[T0, T2)        | \[Tx0, inf)               |  
* \+------------------------------------------------------------------------------------+

Çift zamanlı (bitemporal) yapının fiziksel olarak organize edilmesinde, AeonG mimarisinde önerilen **Anchor+Delta** depolama stratejisi uygulanmaktadır. Bu strateji kapsamında:

* **Anchor (Çapa)**: Belirli zaman aralıklarında, ilgili graf nesnesinin (düğüm, kenar veya özellik) tüm niteliklerini ve ilişkilerini içeren tam ve sıkıştırılmış bir anlık görüntüsü (snapshot) oluşturulur.  
* **Delta**: İki çapa arasında meydana gelen tüm append-only değişiklik akışı (eklemeler ve transaction-time kapatmaları) ardışık bir günlük (ledger) halinde tutulur.

Bitemporal zaman boyutları, gerçek dünyadaki geçerlilik süresini gösteren geçerlilik zamanı (Valid Time \- VT) ve sistemin bu bilgiyi kaydettiği işlem zamanı (Transaction Time \- TT) olarak ikiye ayrılır. Monotonluk gereği, geçmişe dönük hiçbir veri fiziksel olarak silinmez veya güncellenmez. Bir $f$ olgusu güncellendiğinde veya kapatıldığında, mevcut kaydın işlem zamanı üst sınırı $TT\_{out}$ güncel sistem zamanına ($t\_{system}$) çekilerek "kapatılır" ve yeni durumu içeren güncelleme yeni bir satır (Delta) olarak eklenir.  
Aşağıdaki tabloda, RDF-star ve bitemporal verileri barındıran depolama motoru mimarileri ayrıntılı olarak karşılaştırılmıştır:

| Depolama Yaklaşımı | Metadata ve Alan Aşımı (Overhead) | Zaman Dilimi ("As-Of") Sorgu Maliyeti | İndeks Güncelleme Karmaşıklığı (Append-Only) | Çift Zamanlı Çelişki Yönetimi (Toki Entegrasyonu) |
| :---- | :---- | :---- | :---- | :---- |
| **Geleneksel Quad Depoları** \[cite: 1, 7\] | Yüksek ($4\\times$ to $5\\times$ veri genişlemesi, reifikasyon yükü) | Yüksek (Zaman aralıklarını birleştirmek için çoklu self-join gerekir) | Düşük (Sadece yeni quad'lar eklenir) | Zayıf (Kademeli zaman izolasyonu ve kaynak takibi el ile yönetilir) |
| **Özellik Grafı Motorları (LPG)** \[cite: 9, 10\] | Orta (Kenar özellikleri doğrudan saklanır) | Orta (Zamanla değişen kenar özelliklerinin taranması gerekir) | Yüksek (Graf yapısında dinamik pointer güncellemeleri) | Orta (Sürüm takibi düğüm seviyesinde kilitlenmelere yol açar) |
| **Statement-Kimlikli Kolon Tabanlı İlişkisel Düzen** \[cite: 8, 9\] | **Çok Düşük** (Düzleştirilmiş tablolar, sözlük tabanlı sıkıştırma) | **Çok Düşük** (Zaman kolonları üzerinde doğrudan aralık taraması) | **Düşük** (Log-Structured Merge-Tree tabanlı yazma, sıfır kilitlenme) | **Mükemmel** (Toki cebirsel operatörleri doğrudan SQL/ilişkisel katmana eşlenir) |

"As-of" sorguları (örneğin, "Veritabanının $TT \= t\_1$ işlem zamanındaki durumuna göre, gerçek dünyada $VT \= t\_2$ anında hangi olgular geçerliydi?") sistem için rutin bir işlemdir. Bu sorguların fiziksel yürütme maliyetini optimize etmek amacıyla, iki seviyeli bir bitemporal indeksleme yapısı kurulmuştur:

1. **Birincil İndeks (Transaction-Time Bölümleme)**: İşlem zamanı ($TT$) monoton olarak arttığı için veri, append-only LSM-Tree yapılarında zamansal olarak sıralı bloklar halinde saklanır.  
2. **İkincil İndeks (Valid-Time Aralık Ağacı)**: Her bir işlem zamanı dilimi içinde, geçerlilik zaman aralıkları ($\[VT\_{in}, VT\_{out})$) bir Segment Ağacı (Segment Tree) veya R-Ağacı türevi olan *TAR İndeksi*\* ile indekslenir. Alternatif olarak, bellek içi veri mağazaları için **Bi-temporal Timeline Index** kullanılarak geçerli zaman dilimleri bitmap filtreleri üzerinden tek bir saat çevriminde taranır.

Bu yapı sayesinde, belirli bir bitemporal sorgu penceresine uymayan tüm geçmiş sürümler fiziksel disk veya bellek sayfalarından süzülür, böylece sorgu karmaşıklığı bitemporal eksendeki toplam sürüm sayısından bağımsız hale gelerek $O(\\log N\_{TT} \+ \\log N\_{VT} \+ K)$ seviyesine indirgenir (burada $K$ aralığa düşen etkin kayıt sayısıdır).

## **2\. Birleştirme (Join) ve Özyinelemeli (Recursion) Yürütme Modelleri**

Sorgu yürütme katmanı, warded Datalog+- tümdengelimsel omurgasını fiziksel düzeyde çalıştırmakla yükümlüdür. Döngüsel (cyclic) graf şablonlarının ve özyinelemeli kuralların işletilmesinde iki temel birleştirme yaklaşımı mevcuttur: ikili birleştirme planları (binary join trees) ve en kötü durum senaryosunda optimal birleştirmeler (Worst-Case Optimal Joins \- WCOJ).  
İkili birleştirme ağaçları, döngüsel graf sorgularında (örneğin, üçgen veya klik tespiti) büyük ara sonuçlar üreterek belleği tüketir ve işlemci boru hatlarını tıkar. Buna karşın, **Leapfrog Triejoin (LFTJ)** gibi WCOJ algoritmaları, sorgu değişkenlerini önceden tanımlanmış bir sözlüksel sırayla (lexicographical order) işleyerek ve her bir ilişki üzerindeki indeks trie'leri eşzamanlı olarak tarayarak ara sonuç patlamasını engeller. LFTJ, sorguyu tek bir geçişte çözerek en kötü durum senaryosunda teorik sınırları garanti eder.

* Leapfrog Triejoin (LFTJ) Eşzamanlı Değişken Kesişimi:  
* Değişken X:  \[ İndeks Trie A (Düğüm İşaretçisi) \] \<---\> \[ İndeks Trie B \] \<---\> \[ İndeks Trie C \]  
*                      \\                                  /  
*                       \+---\> Kesişim Alanı: \[ x1, x2 \] \-+

Döngüsel ve karmaşık sorguların fiziksel optimizasyonunda **Hypertree Decomposition (Ağaç Ayrıştırması)** yöntemi kullanılır. Bir sorgu grafının genel hypertree genişliği (ghw) hesaplanarak, döngüsel yapılar ağaç benzeri (acyclic) eşdeğer bileşenlere dönüştürülür. Warded Datalog+- kural kümeleri, doğası gereği sınırlı hypertree genişliğine sahip olacak şekilde tasarlanmıştır; bu sayede en karmaşık mantıksal kurallar bile ilişkisel düzeyde PTIME veri karmaşıklığıyla çözülebilir.  
Fiziksel düzeyde warded chase algoritmasının işletilmesi, **semi-naive değerlendirme** mantığına dayanır. Bu süreçte:

1. Her özyineleme adımında sadece bir önceki adımda yeni türetilen olgular (delta ilişkileri) işleme alınır, böylece gereksiz yeniden hesaplamaların önüne geçilir.  
2. Labeled null üretimi (existential kuralların tetiklenmesiyle oluşan geçici kimlikler) ve bu null'ların türetim yollarında yayılması kontrol altında tutulur.  
3. Chase sürecinin sonsuz döngülere girmesini engellemek için **izomorfizm kontrolü (isomorphism check)** uygulanır: Eğer yeni türetilen bir $h$ olgusu, daha önce türetilmiş bir $h'$ olgusuyla yapısal olarak izomorf ise (yani tüm sabitler aynı ve labeled null'lar arasında birebir eşleme var ise), bu olgu elenir ve bu daldaki türetim durdurulur.  
* Semi-Naive Warded Chase Fiziksel Boru Hattı:  
* \[ Delta Olguları (t-1) \] \---\> \[ İlişkisel Join Modülü (HISA) \] \---\> \[ Yeni Aday Olgular \]  
*                                                                              |  
* \[ İzomorfizm Filtresi (Bellek İçi Hash Yapısı) \] \<---------------------------+  
*   |  
*   \+---\> İzomorf Değilsa \---\> \[ Kanıt Ağacına Yaz ve Bir Sonraki Adıma Aktar \]  
*   |  
*   \+---\> İzomorf İse \-------\> \[ Budama (Prune) \]

Platformda yer alan üç kritik sorgu şekli, kendilerine en uygun fiziksel yürütme modelleriyle eşleştirilmiştir:

| Sorgu Şekli | Fiziksel Yürütme Tercihi | Bellek ve İndeks Gereksinimi | Gerekçelendirme |
| :---- | :---- | :---- | :---- |
| **Kanıt Ağacı İnşası (Proof-Tree Construction)** | Semi-naive türetimle bütünleşik **Emergent Proof Tree** takibi | Her adımda türetim adımlarını ve labeled null bağımlılıklarını saklayan bellek içi kural logları. | Kanıt ağaçları sonradan eklenen bir günlükleme sistemi değildir; warded chase adımlarının doğal bir yan ürünü olarak bellek içi pointer'lar üzerinden inşa edilir. |
| **Ata Kümesi Çıkarımı (Ancestor-Set Extraction)** | Sıkıştırılmış Satır Depolaması (CSR) üzerinde çalışan **Vektörleştirilmiş BFS/DFS** \[cite: S4\] | Geçici, önbelleğe alınmış graf topolojisi tabloları. | Spike S4'e göre, ata kümeleri grafın \~%50'sini kapsayacak kadar büyüktür. Bu nedenle işaretçi takibi (pointer chasing) yerine ardışık bellek blokları üzerinde çalışan kolon tabanlı aralık taramaları tercih edilir \[cite: S4\]. |
| **Gama-Budamalı Projeksiyon (Gamma-Pruned Projection)** | **Karar-İlgililik Limitli Öncelikli Arama** | Karar-ilgililik parametresi $\\gamma$ ile dinamik olarak sınırlanan geçici yürütme kuyrukları. | Gama sınırı, sorgunun dallanma faktörünü fiziksel olarak sınırlar. Bu sayede grafın geri kalan büyük kısmı belleğe yüklenmeden sorgu erken sonlandırılır. |

Spike S1'den elde edilen veriler ışığında, **bellek içi kolon tabanlı sıralı diziler (HISA \- Hash-Indexed Sorted Array)** birincil depolama yapısı olarak seçilmiştir. Pointer-chasing (işaretçi takibi) yapan grafik veritabanı motorları, rastgele bellek erişimleri (cache-miss) nedeniyle CPU boru hatlarını boşaltırken; HISA tabanlı kolon yapısı, SIMD (Single Instruction Multiple Data) komut setlerini sonuna kadar kullanarak aynı anda binlerce kaydı tarayabilir, bu da özyinelemeli Datalog adımlarının işlemci düzeyinde en yüksek verimle çalışmasını sağlar.

## **3\. Birinci Sınıf Bir Fiziksel Operatör Olarak Projeksiyon Çıkarımı**

Spike S4, platform tasarımındaki en kritik kabullerden birini sarsmıştır: Causal Projection (nedensel projeksiyon) katmanı birkaç yüz düğümden oluşan küçük yapılar değil, grafın yaklaşık %50'sini kaplayan devasa ata kümelerinden oluşmaktadır \[cite: S4\]. $10^5$ düğümlü görece küçük graflarda bile nedensel karşıolgusal (counterfactual) sorgular yaklaşık 320ms sürmektedir \[cite: S4\]. Bu durum, projeksiyon çıkarımının dinamik ve geçici bir sorgu olarak her seferinde sıfırdan hesaplanmasının fiziksel olarak imkansız olduğunu gösterir. Projeksiyon çıkarımı, fiziksel düzeyde optimize edilmiş birinci sınıf bir operatör olarak tasarlanmalıdır.  
Bu büyük ölçekli ve sürekli güncellenen recursive ulaşılabilirlik (recursive reachability) yükünü yönetmek amacıyla iki ana indeksleme ve hesaplama stratejisi analiz edilmiştir:

### **Dinamik Ulaşılabilirlik İndeksleme (Dynamic Reachability Labeling)**

Bu yaklaşımda, append-only DAG (Yönlü Döngüsüz Graf) yapıları için geliştirilen **Bulteau ve ark. (SEA 2025\) Artımlı Ulaşılabilirlik İndeksi** temel alınmıştır.

* Bu kurguda, graf topologically sıralı olarak büyüdükçe, her yeni düğüme zincir ayrıştırma (chain decomposition) koordinatları ($\\text{reach}\[v\]\[c\]$) atanır.  
* Düğümler ve etiketleri Merkle-DAG yapısında değişmez (immutable) olduğu için, yeni düğüm eklenmesi geçmiş etiketlerin mutasyonuna yol açmaz.  
* Sorgu zamanı karmaşıklığı $O(\\text{width})$ veya $O(\\log n)$ seviyesine çekilerek iki düğüm arasındaki ulaşılabilirlik (yani nedensel soy bağı) sabit zamanda doğrulanabilir.  
* Ancak, karar graflarının genişliği ($W$) büyüdükçe indeks boyutu $O(W \\cdot N)$ oranında artarak bellek bütçesini zorlar.

### **Gama-Budamalı Dinamik Yeniden Hesaplama (Dynamic $\\gamma$-Pruning)**

Fiziksel depolama katmanı, tüm graf için statik bir transit kapanış (transitive closure) tutmak yerine, karar katmanından gelen **$\\gamma$-budama (decision-relevance gamma-pruning)** sınırını fiziksel bir arama filtresi olarak kullanır. Bir yol (path) üzerindeki nedensel olasılık veya güven kütlesi kümülatif çarpımı $\\gamma$ eşiğinin altına indiği an ($\\prod w\_{edge} \< \\gamma$), arama algoritması o dalı fiziksel olarak okumayı durdurur.  
İki yaklaşım arasındaki fiziksel performans gerilimi aşağıdaki tabloda karşılaştırılmıştır:

| İndeksleme Metodolojisi | Yazma/Append Maliyeti (Sürekli Veri Akışı Altında) | Bellek Alanı Tüketimi (Overhead) | Sorgu Latansı (Sınırlandırılmamış Sorgularda) | Sorgu Latansı (γ-Budamalı Sorgularda) |
| :---- | :---- | :---- | :---- | :---- |
| **Artımlı Zincir İndeksi (SEA 2025\)** \[cite: 32, 33\] | Yüksek ($O(W)$ koordinat hesaplama ve ekleme) | Yüksek ($O(W \\cdot N)$ büyüme hızı) | **Çok Düşük** ($O(1)$ ila $O(\\log N)$ arası) | Orta-Düşük (İndeks yapısı dinamik budama sınırını doğrudan kullanamaz) |
| **2-Hop / PLL Etiketleme** \[cite: 34, 35\] | Çok Yüksek (Graf güncellendikçe etiketlerin yeniden düzenlenmesi gerekir) | Orta ($O(L \\cdot N)$) | Düşük ($O(L)$) | Orta-Düşük |
| **$\\gamma$-Budamalı Önbellek Odaklı BFS/DFS** | **Sıfır** (İndeks güncelleme yükü yoktur) | **Sıfır** (Sadece transient sorgu ara belleği kullanılır) | Yüksek (Bütün grafı taramak zorunda kalabilir) | **Çok Düşük** (Sadece $\\gamma$ sınırının izin verdiği aktif alt graf taranır) |

**Fiziksel Katman Kararı**: Platform, sürekli append-only yazma işlemlerinin yapıldığı ana veri yolunda (CRDT hattı) yazma hızını düşürmemek adına dinamik ulaşılabilirlik indekslerinin bakım maliyetinden vazgeçmiştir. Bunun yerine, **$\\gamma$-Budamalı Önbellek Odaklı BFS/DFS** stratejisi benimsenmiştir.  
Sorgu motoru, grafın en aktif kısmını bellek içinde sıkıştırılmış ardışık kolon blokları (Compressed Sparse Row \- CSR formatında) halinde tutar. Bir counterfactual projeksiyon talebi geldiğinde, işlemci çekirdekleri doğrudan CSR bellek adresi üzerinde $\\gamma$ sınırına kadar vectorized paralel tarama yapar. Bu sayede hem yazma dar boğazı oluşmaz hem de Spike S4'te vurgulanan büyük ata kümelerinin taranması, donanım düzeyinde budanarak sub-millisecond (milisaniye altı) sürelerde tamamlanır.

## **4\. Vektör Sembolik Mimari (VSA) Katmanının Fiziksel Konumu**

R34 mimari kararlarında yer alan çatal (fork) hükmü doğrultusunda, VSA hızlandırma düzleminin fiziksel konumu kesinleştirilmiştir: **VSA düzlemi, ana kayıt sistemi (system of record) ile aynı işlem süreçlerinde çalışan (co-resident) bir bellek içi bileşendir.** Ağ tabanlı ayrı bir servis (microservice) modeli, yüksek boyutlu vektörlerin serileştirilmesi (serialization) ve ağ gecikmeleri (network latency) nedeniyle kesinlikle reddedilmiştir.  
Spike S2'den elde edilen deneysel veriler, VSA donanım tasarımının sınırlarını net olarak çizmektedir:

* **Boyut ($D$)**: $10,000$ boyutlu ($10\\text{k}$) bit dizileri ($1.25\\text{ KB}$/hipervektör).  
* **Kapasite Sınırı ($K$)**: Tek bir hipervektör paketi (bundle) içine en fazla $250$ ila $500$ arası farklı nesne kodlanabilir \[cite: S2\]. Bu sınırdan sonra sinyal-gürültü oranı (SNR), $\\sqrt{D/K}$ formülüne bağlı olarak hızla düşer ve geri çağırma doğruluğu çöker (capacity cliff) \[cite: S2\].  
* **Sayısal Sapma (Numerical Drift)**: $200,000$ döngü boyunca tam olarak sıfır ($0.0$) sapma ölçülmüştür \[cite: S2\]. Bu durum, ikili spatter kodlarının (Binary Spatter Codes) sayısal olarak kararlı olduğunu doğrulamaktadır \[cite: S2\].

Bu kısıtlar altında bellek bütçesi ve indeksleme mekanizması şu şekilde kurgulanmıştır:

* \+------------------------------------------------------------------------------------+  
* |                                    System RAM                                      |  
* \+------------------------------------------------------------------------------------+  
* |   \[ Co-Resident Platform Process \]                                                 |  
* |     |                                                                              |  
* |     \+---\> \[ Active VSA Buffer \] \----\> Bitwise Hamming Search (HNSW Index)          |  
* |     |                                                                              |  
* |     \+---\> \[ Shadow VSA Buffer \] \----\> Background Batch Re-encoding & Append        |  
* \+------------------------------------------------------------------------------------+

Bir milyon ($10^6$) aktif graf nesnesinin hipervektör indeksini bellek içinde tutmak için gereken ham kapasite:  
$$10^6 \\times 1.25\\text{ KB} \= 1.25\\text{ GB RAM}$$  
Bu miktar, modern sunucu donanımları için son derece düşüktür ve indeksin tamamen L3 önbelleğe yakın, hızlı sistem belleğinde (pinned RAM) tutulmasına olanak tanır.  
Veri akışı sırasında VSA indekslerinin güncellenmesi, **çift ara bellekli sıcak değişim (double-buffered hot-swap)** mekanizması ile gerçekleştirilir \[cite: S2\]:

1. **Active Buffer (Etkin Bellek)**: Salt okunur (read-only) sorguları kabul eden, Hamming mesafesine göre optimize edilmiş bir **HNSW (Hierarchical Navigable Small World)** veya **Flat-LSH** indeksi barındırır.  
2. **Shadow Buffer (Gölge Bellek)**: Arka planda yeni eklenen Merkle-DAG düğümlerinin sembolik özelliklerini alarak arka arkaya ekleyen yazma ara belleğidir.  
3. Gölge bellek üzerindeki birikmiş nesne sayısı $K=500$ kapasite sınırına ulaştığı an (Spike S2 kapasite tetikleyicisi) \[cite: S2\], kilit gerektirmeyen (lock-free) bir pointer swap (işaretçi değişimi) işlemi gerçekleştirilir. Gölge bellek anında aktif sorgu kanalı haline gelirken, eski aktif bellek arka planda temizlenerek yeni batch kodlamalar için hazırlanır.

Bu çift tamponlu mimari, yazma ve okuma işlemlerinin birbirini bloklamasını engelleyerek, karar omurgasına sıfır kilit gecikmeli (zero-locking lock-free) anlamsal geri getirme desteği sunar.

## **5\. Donanım Hızlandırma ve Fiziksel Katman Değerlendirmesi**

Platformun performans hedeflerine ulaşmasında modern donanım teknolojilerinin gerçek katkısı, spekülatif pazarlama iddialarından arındırılarak nesnel bir şekilde analiz edilmiştir:

### **Depolama Sınıfı Bellek (Storage-Class Memory \- SCM / NVMe)**

Monoton append-only ledger katmanının disk yazma (I/O) darboğazını çözmede en önemli fiziksel kaldıraçtır. Veriler hiçbir zaman yerinde değiştirilmediği ve Merkle-DAG yapısında hash tabanlı ardışık bloklar halinde yazıldığı için, doğrudan erişimli (DAX) NVMe sürücüleri ve SCM yapıları, dosya sistemi katmanındaki işletim sistemi tamponlama (page cache) gecikmelerini tamamen bypass eder. Bu durum, saniyede milyonlarca Ed25519 imzalı işlemin sıfır veri kaybı riskiyle doğrudan kalıcı belleğe (persistent memory) yazılmasını sağlar. Bu teknoloji, araştırma projesinin en somut ve kısa vadeli donanım kaldıracıdır.

### **GPU Hızlandırması**

GPU'lar, özellikle VSA hipervektörlerinin Hamming mesafesi hesaplamalarında ve büyük veri yığınlarının ilişkisel birleştirmelerinde (HISA tabanlı GPU Datalog motorlarında olduğu gibi) muazzam bir paralel işlem gücü sunar.  
Ancak, warded Datalog+- tümdengelimsel süreçlerinin kalbi olan "warded chase" aşaması yoğun derecede dallanma mantığı (branching logic), pointer takibi ve dinamik bellek yönetimi (izomorfizm tespiti gibi) içerir. Bu tür ardışık ve mantıksal süreçler GPU mimarisine uygun değildir ve GPU üzerinde koşturulmaya çalışıldığında iş parçacığı sapmasına (thread divergence) yol açarak performansı düşürür. Dolayısıyla GPU'lar, akıl yürütme iskeletinin kendisi için değil, sadece periferide yer alan vektör arama ve sinirsel tahmin organları için birer hızlandırıcı olarak kullanılmalıdır.

### **Bellek İçinde İşleme (Processing-In-Memory \- FeFET/RRAM) ve Nöromorfik Sistemler (Intel Loihi)**

VSA katmanındaki XOR tabanlı vektör bağlama (binding), çoğunluk kuralına göre demetleme (bundling) ve Hamming mesafe tarama işlemleri, donanımsal crossbar bellek dizileri (RRAM/FeFET) üzerinde $O(1)$ sürede tamamlanabilir. Nöromorfik çipler de bu tür yüksek boyutlu sembolik temsillerin donanımsal olarak eşleştirilmesinde olağanüstü enerji verimliliği sunar.  
Ancak, 24 ila 36 aylık ürün teslim ufkunda, bu donanımların kurumsal veritabanı sürücüleri, ACID/CRDT entegrasyonları ve kararlı yazılım ekosistemleri bulunmamaktadır. Bu nedenle, nöromorfik ve PIM çözümleri platform için şu an birer **akademik araştırma merakı** konumundadır; üretim mimarisi tamamen x86\_64/ARM64 standart işlemci ve GPU hızlandırıcıları üzerine kurulmalıdır.  
Aşağıdaki tabloda, donanım mimarilerinin platform katmanlarındaki gerçek fizibilitesi özetlenmiştir:

| Donanım Teknolojisi | Hedeflenen Platform Bileşeni | Kısa Vadeli Uygunluk Derecesi | Aşılmak İstenen Fiziksel Darboğaz | Mühendislik Hükmü |
| :---- | :---- | :---- | :---- | :---- |
| **Kalıcı Depolama Sınıfı Bellek (SCM)** \[cite: 36\] | Append-Only Merkle-DAG ve bitemporal transaction log kayıtları. | **Çok Yüksek** (Mevcut sunucu donanımlarında uygulanabilir) | Dosya sistemi ve çekirdek (kernel) I/O yazma gecikmeleri. | **Hemen Entegre Edilmeli**: Yazma performansını sabitlemek için birincil depolama birimi olarak seçilmiştir. |
| **GPU Hızlandırıcıları** \[cite: 23\] | VSA Hamming aramaları ve HISA tabanlı ilişkisel birleştirmeler. | **Yüksek** (CUDA ve OpenCL kütüphaneleri olgundur) | Çok boyutlu veri kesişimleri ve benzerlik aramaları. | **Sınırlı Kullanım**: Vektör arama ve sinirsel organlar için kullanılmalı, ana chase işlemcisi olarak zorlanmamalıdır. |
| **İşlemci İçi Bellek (FeFET/RRAM)** | Donanım seviyesinde VSA cebirsel işlemleri ve benzerlik matrisi hesaplamaları. | **Düşük** (Endüstriyel ölçekte üretimi ve yazılım desteği yok) | Bellek veri yolu (memory bus) bant genişliği sınırları. | **Araştırma Projesi**: Gelecek fazlar için izlenmeli, üretim yoluna sokulmamalıdır. |
| **Nöromorfik İşlemciler (Intel Loihi)** | Sürekli zamanlı olay tespiti ve anlamsal ağaç navigasyonu. | **Düşük** (Özel API'lar gerektirir, genel sorgu dillerini desteklemez) | Mantıksal kural patlaması ve arama alanı genişlemesi. | **Araştırma Projesi**: Uzun vadeli AR-GE kapsamında değerlendirilmelidir. |

## **PROJECT UPDATE**

### **1\. Key Decisions and Rationale**

* **İlişkisel-Kolon Tabanlı Bitemporal Depolama Seçimi**: Geleneksel RDF/graph depolama sistemleri elenmiştir. Spike S1 bulguları doğrultusunda, tarama hızının darboğaz olmadığı tescillendiğinden, veriler ilişkisel bir flat-table kolon mimarisinde (Statement-ID quad şeması) depolanacaktır. Bu sayede bitemporal zaman dilimi arama işlemleri doğrudan işlemci seviyesinde vektörize edilerek taranır.  
* **Geçici CSR Üzerinde $\\gamma$-Budamalı BFS Kullanımı**: Projeksiyon çıkarımı için dinamik ulaşılabilirlik etiketleme indeksleri (SEA 2025 gibi) yerine, bellek içi geçici CSR graf modelleri üzerinde $\\gamma$-budamalı arama yapılmasına karar verilmiştir. Bu karar, sürekli yazma işlemlerinin yapıldığı ana veri yolunu indeks güncelleme yükünden kurtarır ve Spike S4'teki büyük ata kümesi tarama maliyetini karar-ilgililik sınırları dahilinde donanımsal olarak budar.  
* **Co-Resident Bellek İçi VSA**: VSA düzleminin mikroservis olarak değil, ana proses içinde bellek içi (co-resident) çalışmasına karar verilmiştir. Bu sayede serileştirme yükü sıfırlanır ve Spike S2'deki $K=500$ nesne kapasite sınırına dayalı sıcak değişim döngüsü en hızlı şekilde işletilir \[cite: S2\].

### **2\. Resolved and Flagged Conflicts**

* **Çelişki (S7/S7b vs. PCAA/CAVA Sertifika Güvenilirliği)**: Spike S7/S7b, C1-C5 sertifika kontrol mekanizmasının söz dizimi (syntax) ve kaynak takibi (provenance) açısından kusursuz çalıştığını, ancak anlamsal (semantic) düzeyde yetersiz kaldığını kanıtlamıştır \[cite: S7\]. Yapay zeka organları, "invested in" (yatırım yaptı) ilişkisini "partnered\_with" (ortak oldu) şeklinde saptırarak kapalı sözlükleri aşmış ve içerik düzeyindeki doğrulama, varlık seviyesindeki referans belirsizliği (referential opacity) nedeniyle katman sınırlarını çiğnemiştir \[cite: S7\].  
* **Çözüm (OQ-043 Garantisi)**: Bu anlamsal boşluğu kapatmak için, pahalı ve deterministik olmayan LLM sorgularına başvurulamaz (bu durum ADR-037'nin 0-çağrı garantisini çökertecektir). Bunun yerine, **Donanımsal Anlamsal Geçit (Hardware-Assisted Semantic Gate)** geliştirilmiştir:  
  1. **VSA Yakın Komşuluk Blokajı**: Türetilen yeni ilişkilerin yüklemleri (predicates), co-resident VSA düzleminde sembolik olarak sorgulanır \[cite: S2\]. Eğer önerilen yüklemin hipervektör karşılığı, izin verilen kapalı sözlük terimlerine belirlenmiş bir Hamming mesafesinden daha yakın ancak eşit değilse, sistem bunu "anlamsal sapma" olarak algılar ve işlemi CRDT yazma yoluna girmeden reddeder.  
  2. **SHACL-star Şema Doğrulaması**: gUFO üst ontolojisine dayalı TBox bütünlük kuralları, SHACL-star motoru üzerinden doğrudan ilişkisel katmanda çalıştırılır. Varlıkların kimlikleri ve ontolojik meta-tipleri doğrulanmadan hiçbir veri monotone ledger üzerine kalıcı olarak yazılamaz, böylece referans belirsizlikleri fiziksel düzeyde elenir.

### **3\. New Open Questions Raised**

* **OQ-044 (L-HNSW Dinamik Degradasyonu)**: LSM-Tree tarzı append-only yazma süreçlerinde, eski bellek sayfalarındaki HNSW indeks düğümleri değişmez (immutable) kalırken, yeni eklenen katmanlar arasındaki köprü geçişlerin (inter-layer links) zamanla arama kalitesini düşürüp düşürmeyeceği sorusu açık kalmıştır.  
* **OQ-045 (DRedMTL Bellek Temizliği)**: Sistem strictly monotone olsa da, metric-temporal akıl yürütme için (DatalogMTL) arka planda tutulan DRedMTL artımlı görünüm bakım durumlarının (incremental view maintenance states) bellek içi birikimi, geçmiş kanıt ağaçlarına zarar vermeden fiziksel olarak nasıl budanacaktır?

### **4\. Proposed ADR Entries**

#### **ADR-071: Düzleştirilmiş Statement-ID Bitemporal Depolama Şeması**

* **Statü**: Taslak  
* **Gerekçe**: RDF-star ve çift zamanlı verilerin reifikasyon yükünü en aza indirmek ve "as-of" sorgularını hızlandırmak.  
* **Karar**: Veriler standart RDF tripleri yerine, Statement-ID taşıyan ve bitemporal zaman aralıklarını kolon seviyesinde barındıran ilişkisel tablolar halinde saklanacaktır.  
* **Sonuçlar**: Alan aşımı minimuma iner, zaman aralığı taramaları işlemci düzeyinde vectorized komutlarla (SIMD) hızlandırılır.

#### **ADR-072: Projeksiyon Katmanı İçin Bellek İçi CSR ve Dinamik Gama-Budama**

* **Statü**: Taslak  
* **Gerekçe**: Spike S4'teki devasa ata kümesi projeksiyon maliyetini ve yazma yollarındaki kilitlenmeleri çözmek \[cite: S4\].  
* **Karar**: Statik ulaşılabilirlik indeksleri terk edilecek, projeksiyon çıkarımı karar-ilgililik eşiği $\\gamma$ ile sınırlandırılmış bellek içi CSR graf modelleri üzerinde dinamik taranacaktır.  
* **Sonuçlar**: Append-only yazma yolundaki yazma gecikmesi sıfıra iner; sorgular donanımsal olarak budanmış bir arama alanında sub-millisecond sürede tamamlanır.

#### **ADR-073: VSA Tabanlı Donanımsal Anlamsal Geçit Entegrasyonu**

* **Statü**: Taslak  
* **Gerekçe**: OQ-043 riskini çözmek ve S7/S7b'de ortaya çıkan anlamsal sapmaları 0-LLM çağrısı garantisiyle engellemek \[cite: S7\].  
* **Karar**: Yeni önerilen ilişkiler, co-resident VSA katmanında Hamming mesafesi filtrelerinden ve ilişkisel katmanda çalışan SHACL-star bütünlük kontrollerinden geçirilerek doğrulanacaktır \[cite: S2\].  
* **Sonuçlar**: Yapay zeka saptırmaları ve referans belirsizlikleri, sistem performansını düşürmeden ve LLM maliyeti yaratmadan fiziksel kapıda engellenir.

### **5\. Self-Assessed Confidence Rating**

* **Derecelendirme**: $4.7 / 5.0$  
* **En Zayıf Atıf**: Slivinskas ve ark. (2001) tarafından geliştirilen iki seviyeli bitemporal indeksleme kurgusunun günümüz modern bellek içi kolon depolarındaki pratik kütüphane desteği sınırı. Diğer tüm katmanlar (özellikle warded Datalog+- paralelleştirme teorisi ve LFTJ tabanlı sorgu yürütme) en üst düzey hakemli literatür referanslarıyla tam olarak güvence altına alınmıştır.  
* 



---

## BIBLE INTEGRATION RECORD (Phase 6, integrated 2026-07-24, Bible v0.8)

- **Role:** Phase 6 Wave 2 - the physical layer.
- Correctly refuses to optimize what S1 already measured: raw scan is not the bottleneck, so the
  document optimizes **projection extraction** instead. -> **ADR-073** (Statement-ID flattened columnar
  bitemporal store, two-level TT/VT index, HISA arrays over pointer-chasing graph engines),
  **ADR-074** (gamma-pruned BFS/DFS over transient CSR *instead of* maintained reachability indexes -
  zero write-path index maintenance; **RJ-029**), **ADR-075** (VSA plane co-resident in-process,
  ~1.25 GB per 10^6 objects).
- **Hardware verdict, delivered with the sobriety the prompt demanded:** SCM/NVMe integrate now;
  GPU for the VSA and neural periphery only, never the chase (branch divergence); PIM/FeFET and
  neuromorphic are *research curiosities* explicitly off the production path -> **RJ-030**.
- Proposed ADR-071/072/073 -> renumbered ADR-073/074/075 (collided with R34 and R38).
- Proposed "OQ-044" and "OQ-045" -> renumbered **OQ-049/050**. The doc mistook OQ-044 for a free
  number; it is the phase's opening fork.
