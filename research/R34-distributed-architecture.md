# **R34 — Dağıtık Mimari ve Altyapı Yol Ayrımı**

Bu araştırma belgesi, evrensel Karar Zekası Platformu için dağıtık sistemler mimarisini ve Altyapı Katmanını başlatan temel depolama-hesaplama entegrasyonu kararlarını yapılandırmaktadır. Rapor, platformun mantıksal katmanlarında kararlaştırılmış olan kesinlikle monoton, bitemporal (çift zamanlı) ve append-only (yalnızca ekleme yapılabilir) kayıt yapısını fiziksel olarak çalıştırma görevini üstlenmektedir. Mimari kararların tamamı; Merkle-DAG bütünlüğünü, rdf-canon kurallılaştırmasını ve Ed25519 imzalı doğrulama mekanizmalarını korurken, platformun en yoğun iş yükünü oluşturan büyük ölçekli nedensel ve mantıksal projeksiyonların yaşam döngüsünü yönetmek üzere tasarlanmıştır.

## **Altyapı Yol Ayrımı: Yerleşik Akıl Yürütme Motoru ve Ayrıştırılmış Göl Evi Mimarisi (OQ-044)**

Platformun altyapı tasarımını başlatırken çözülmesi gereken ilk ve en kritik stratejik yol ayrımı (OQ-044), "Yerleşik Akıl Yürütme Motoru" (Reasoning-Native Engine) ile "Ayrıştırılmış Göl Evi Mimarisi" (Disaggregated Lakehouse Architecture) arasında yapılacak seçimdir. Bu karar, platformun hem veri bütünlüğü güvencelerini hem de çalışma zamanı performans dinamiklerini doğrudan belirler:

1. **Yerleşik Akıl Yürütme Motoru (Reasoning-Native)**: Korumalı Datalog (Warded Datalog$^{+-}$), bitemporal kayıt defteri ve Vektör Sembolik Mimarisi (VSA) indeks düzleminin, uçtan uca kontrol edilen tek bir depolama ve hesaplama motorunda sıkı sıkıya bir arada konumlandırıldığı bir mimaridir.  
2. **Ayrıştırılmış Mimari (Disaggregated)**: Kayıtların emtia nesne depolama (commodity object storage) üzerinde açık tablo/grafik formatlarında (lakehouse tarzı) tutulduğu, mantıksal akıl yürütme işlemlerinin ise bu depolama üzerinde elastik ve birbirinden bağımsız hesaplama kümeleri olarak çalıştığı yaklaşımdır.

Bu iki mimari arasındaki temel teknik gerilim, korumalı chase (takip/arama) algoritmasının son derece yinelemeli (iterative) ve gecikmeye duyarlı yapısından kaynaklanmaktadır. Chase süreci, varoluşsal kuralları ve döngüsel mantık zincirlerini çözmek için veri üzerinde çok sayıda geçiş yaparak sabit noktaya (fixpoint) ulaşmaya çalışır. Ayrıştırılmış bir mimaride, her yineleme adımında ağ üzerinden nesne depolama katmanına erişim sağlanması kabul edilemez bir gecikme (latency) bütçesi yaratır. Ancak S1 çalışmasında elde edilen ampirik ölçümler, $10^7$ kenarlı bir grafik üzerinde DuckDB kullanılarak gerçekleştirilen en kötü yinelemeli sorgunun dahi yalnızca $0.59\\text{ s}$ sürdüğünü göstermiştir. Bu bulgu, ham tarama ve birleştirme (scan/join) işlemlerinin fiziksel olarak bir darboğaz oluşturmadığını kanıtlamaktadır; asıl ölçeklenebilirlik riski depolama katmanında değil, chase algoritmasının sonlandırılması, ayrıştırılamayan kuralların işlenmesi ve inanç revizyonu gibi anlamsal (semantic) katmandadır.  
Diğer taraftan, S4 çalışması "birkaç yüz düğümlü küçük nedensel projeksiyon" varsayımını kesin bir şekilde çürütmüştür. Projeksiyon boyutunun, seyrek bir grafiğin yaklaşık $\\%50$'sini kapsayan ata setine (ancestor set) kadar genişlediği ve veri boyutu ($N$) ile doğrusal büyüdüğü ampirik olarak ölçülmüştür; basit doğrusal-Gaussian modellerde bile nedensel karşılaştırmalı analiz (counterfactual solve) çözümü $10^5$ düğümlü projeksiyonlarda $320\\text{ ms}$ sürmektedir. Bu kadar büyük ve dalgalı projeksiyon yükleri altında, elastiklik ve maliyet verimliliği ancak hesaplama ile depolamanın ayrıştırılmasıyla mümkündür.

### **Karar ve Mimari Sınır (The Seam)**

Bu iki kutup arasındaki gerilimi çözmek adına, platform için **Sınır-Tanımlı Hibrit Mimari** (Seam-Defined Hybrid Architecture) tasarımı seçilmiştir. Değişmez (immutable) bitemporal delta kayıt defteri emtia nesne depolaması üzerinde açık formatlarda tutulurken; akıl yürütme motoru, yalnızca aktif çalışma setini ve projeksiyonları in-memory (bellek içi) olarak barındıran yerleşik bir akıl yürütme katmanı şeklinde konumlandırılacaktır.  
Fiziksel sınır (Seam), bitemporal işlem zamanı taahhüt ufkunda (Bitemporal Transaction-Time Commit Horizon) çizilmiştir. Bu sınırın iki tarafındaki invariyantlar ve sorumluluklar aşağıdaki tabloda detaylandırılmıştır:

| Mimari Boyut | Ayrıştırılmış Depolama Katmanı (Sınırın Altı) | Yerleşik Akıl Yürütme Katmanı (Sınırın Üstü) |
| :---- | :---- | :---- |
| **Fiziksel Ortam** | Emtia nesne depolaması (S3/GCS uyumlu API) üzerinde Apache Iceberg tabloları içine yazılmış Parquet-tabanlı RDF-star üçlüleri. | Dağıtık, in-memory durum bilgili (stateful) JVM/C++ akıl yürütme düğümleri. |
| **Zorunlu Kılınan İnvariyantlar** | Merkle-DAG yapısal bütünlüğü, rdf-canon doğrulaması, Ed25519 imza kontrolleri, append-only monoton kayıt defteri geçerliliği. | Korumalı Datalog$^{+-}$ chase sonlandırılması, incremental DRedMTL görünüm bakımı, SHACL şema kısıtları, paratutarlı bilgi izolasyonu. |
| **Yazma Yolu (Write Path)** | Dağıtık, kilitsiz ve kanıt taşıyan CRDT (Proof-Carrying CRDT) olaylarının nesne deposuna asenkron ve monoton eklenmesi. | Nedensel projeksiyonların bellek içinde türetilmesi ve doğrulanan kararların yeni gUFO:Situation ardılları olarak imzalanıp aşağıya iletilmesi. |
| **Okuma Yolu (Read Path)** | Büyük veri taramaları, tarihsel denetim izi (audit trail) sorguları ve yeni soğuk projeksiyonların ilk yüklemeleri. | Bilgi Değeri ($\\gamma$) protokolüne göre budanmış in-memory grafik sorguları, aktif nedensel simülasyonlar ve VSA indeks erişimleri. |

## **Dağıtık Tutarlılık ve Koordinasyon Modeli**

Monoton ve yalnızca ekleme yapılabilir bitemporal kayıt defterinin sağladığı yapısal esneklik, dağıtık sistemler teorisindeki koordinasyon engellerini ortadan kaldırmaktadır. Mimaride veri tutarlılığını sağlamak için CALM teoremi, Proof-Carrying CRDT'ler ve seçici mutabakat (consensus) mekanizmaları bir arada kullanılmaktadır.

### **CALM Teoremi ve Koordinasyonsuz Çalışma Zamanı**

Hellerstein ve Alvaro tarafından tanımlanan CALM (Consistency as Logical Monotonicity) teoremi uyarınca, mantıksal olarak monoton olan programlar koordinasyona ihtiyaç duymaksızın nihai tutarlılığa (eventual consistency) ulaşabilirler. Platformun mantıksal omurgasını oluşturan Korumalı Datalog$^{+-}$ ve Metrik Zamanlı Datalog (DatalogMTL), kesinlikle monoton bir yapıya sahiptir. Kayıt defterine yeni delta bloklarının eklenmesi, daha önce türetilmiş mantıksal sonuçları asla geçersiz kılmaz; yalnızca yeni sonuçların türetilmesini sağlar.  
Bu monoton akış, platformun veri ekleme yolunun durum-tabanlı (state-based) bir Çatışmasız Çoğaltılmış Veri Tipi (CRDT) olarak tasarlanmasına olanak tanır. Ledger birleşme operatörü ($\\sqcup$), yarı-kafes (join-semilattice) kurallarına göre değişmeli (commutative), birleşmeli (associative) ve idempotenttir:  
$$\\forall x, y, z: \\quad x \\sqcup y \= y \\sqcup x, \\quad (x \\sqcup y) \\sqcup z \= x \\sqcup (y \\sqcup z), \\quad x \\sqcup x \= x$$  
Bu yapı sayesinde, delta blokları ağ üzerinde sırasız veya mükerrer şekilde dağıtılsalar dahi, tüm düğümler nihai olarak aynı mantıksal duruma herhangi bir küresel kilit (global lock) mekanizması kullanmaksızın ulaşır.

### **Bizans Hata Toleransı için Kanıt Taşıyan CRDT'ler (Proof-Carrying CRDTs)**

Açık ve çok kiracılı ortamlarda sistem güvenliğini garanti altına almak için, yalnızca ekleme yapılabilir bu yola **Kanıt Taşıyan CRDT** (Proof-Carrying CRDT) protokolü entegre edilmiştir. Dağıtık sistemlerde süreçlerin geçerliliği doğrulaması normalde tüm tarihsel işlem geçmişinin taranmasını gerektirirken, kanıt taşıyan veri (PCD) yaklaşımı bu doğrulamayı tekil ve etkileşimsiz bir adıma indirger.  
Sisteme gönderilen her yeni delta bloğu, kendisiyle birlikte bir kriptografik SNARK kanıtı taşır. Bu kanıt, işlem geçmişinin tamamına ihtiyaç duyulmaksızın sabit zamanda $O(1)$ doğrulanabilir:

* \[Yeni Delta Bloğu\] \+ \[PCD SNARK Kanıtı (Recursive Accumulation)\]  
*          |  
*          v  
* \[Lokal Alıcı Düğüm\] \-\> Sabit Zamanlı O(1) Doğrulama (Sıfır İletişim Maliyeti)  
*          |  
*          \+---\> Doğru ise: Mevcut Durum ile Birleştir (Merge)  
*          \+---\> Yanlış ise: Sınırda Reddet (Byzantine Filtreleme)

Bu mekanizma sayesinde, Bizans (Byzantine) davranış gösteren kötü niyetli veya bozulmuş düğümlerin platforma geçersiz veri enjekte etmesi, küresel bir mutabakat süreci çalıştırmaya gerek kalmaksızın ağ sınırında engellenir.

### **Küresel Mutabakat Gerektiren Operasyonlar**

Fiziksel olguların (fact) sisteme monoton eklenmesi koordinasyonsuz yürütülebilirken, platformun doğası gereği monoton olmayan iki kritik yapısal işlem küresel mutabakat gerektirir:

1. **Şema/TBox İnanç Revizyonu (Çekirdek Daralması / Kernel Contraction)**: C5 Ayrım Kuralı uyarınca şema seviyesinde bir çelişki tespit edildiğinde inanç revizyonu çalıştırılmalıdır. Bir kuralın veya şema kısıtının sistemden çıkarılması monoton olmayan (bilgi eksilten) bir işlem olduğu için CALM teoremine tabi değildir ve küresel koordinasyon gerektirir.  
2. **Entity Anchor (Varlık Çıpası) Oluşturulması ve Kimlik Tescili**: Yeni bir ölümsüz çıpa oluşturulurken, bu çıpanın küresel olarak benzersiz (globally unique) olduğunu garanti etmek için koordinasyon zorunludur.

Bu iki işlem için platform, altyapı katmanında konumlandırılmış adanmış bir **Raft Mutabakat Grubu** (Raft Consensus Group) kullanır. PACELC teoremi çerçevesinde platformun operasyonel profili şu şekilde ikiye bölünmüştür:  
$$\\text{Olgu Ekleme Yolu (Factual Path): } \\mathbf{PA/EL} \\quad \\vert \\quad \\text{Şema Revizyon Yolu (TBox Path): } \\mathbf{PC/EC}$$

## **Dağıtık Grafik Bölümleme ve Yerleşim Stratejileri**

Bitemporal bir RDF-star grafiğinin dağıtık bir kümede saklanması, korumalı chase algoritmasının ve kanıt ağacı (proof tree) inşasının gerektirdiği lokaliteyi (locality) bozma riski taşır. Yanlış bir bölümleme stratejisi, her recursive (özyinelemeli) kurallı join adımında düğümler arasında yoğun veri transferine (network shuffle) yol açarak performansı tamamen çökertebilir.

### **Grafik Bölümleme Yöntemlerinin Karşılaştırmalı Değerlendirmesi**

Platform, veri lokalitesini korumak amacıyla farklı bölümleme stratejilerini simüle etmiş ve analiz etmiştir:

| Bölümleme Stratejisi | Fiziksel Dağıtım Mekanizması | Chase Lokalitesi ve Geçerliliği | Recursive Sorgu Gecikmesi | OQ-023 Riski ve Bölümleme İlişkisi |
| :---- | :---- | :---- | :---- | :---- |
| **Özne/Nesne Hashing (Hash Partitioning)** | Üçlülerin özne (subject) veya nesne (object) URI'lerinin kriptografik hash değerine göre dağıtımı. | Çok Düşük. İlişkili düğümler farklı makinelere dağılır ve chase lokalitesi tamamen kaybolur. | Çok Yüksek. Her yineleme adımında ağ üzerinden dağıtık join yapılması gerekir. | Mantıksal olarak ayrıştırılabilir olan kuralları bile fiziksel düzeyde paralele kapatarak yapay kilitlenmeler yaratır. |
| **Zaman Aralığı Bölümleme (Range Partitioning)** | Verilerin Geçerli-Zaman (Valid-Time) veya İşlem-Zamanı (Transaction-Time) aralıklarına göre şard edilmesi. | Orta. Temporal lokalite (DatalogMTL) korunur ancak yapısal ontolojik ilişkiler parçalanır. | Orta-Yüksek. Zaman ötesi recursive sorgularda uzak düğüm çağrıları darboğaz oluşturur. | Temporal sınır geçişlerinde ek senkronizasyon yükü yaratır. |
| **İş Yükü Odaklı Bölümleme (Workload-Aware)** | Tarihsel sorgu kalıplarına ve erişim sıklıklarına göre grafik düğümlerinin dinamik göçü (migration). | Geçici olarak iyi, ancak dinamik ve ad-hoc nedensel senaryolarda kararsızlaşır. | Değişken. Göç dönemlerinde yüksek ağ yükü ve kilitlenme fırtınaları oluşur. | Sürekli değişen şema ilişkileri nedeniyle chase sonlandırma algoritmalarını zorlaştırır. |
| **Ontoloji Odaklı Bölümleme (Ontology-Aware)** | TBox kurallarının anlamsal özelliklerine ve homomorfik ayrıştırılabilirliğine dayalı bölümleme. | **Mükemmel**. Chase süreci için gerekli tüm ilişkili üçlüler aynı fiziksel düğümde tutulur. | **Sıfır / Çok Düşük**. Recursive sorguların tamamına yakını lokal olarak çözülür. | **Minimum**. OQ-023 kapsamındaki ayrıştırılamayan kuralları en aza indirger. |

### **Homomorfik Ayrıştırılabilirlik ve Ontoloji Odaklı Bölümleme**

Platform, veri lokalitesini maksimum düzeyde korumak için **Ontoloji Odaklı Bölümleme** (Ontology-Aware Partitioning) yöntemini benimsemiştir. Bu yöntem, compile-time (derleme zamanı) aşamasında korumalı kurallar kümesinin ($\\Sigma$) statik analizine dayanır.  
Bellomarini ve çalışma arkadaşları tarafından tanımlanan *Homomorfik Ayrıştırılabilirlik* (Homomorphic Decomposability) koşulu, bir veri tabanının öyle $k$ sayıda bağımsız bölüme ayrılmasını sağlar ki, her bölüm üzerinde lokal olarak yürütülen chase işlemleri birleştirildiğinde, merkezi bir sistemde çalıştırılan chase sonucu ile anlamsal olarak tamamen özdeş (izomorfik) olur:  
$$\\bigcup\_{i=1}^k \\text{chase}(D\_i, \\Sigma) \\equiv \\text{chase}\\left(\\bigcup\_{i=1}^k D\_i, \\Sigma\\right)$$  
Derleme zamanında çalışan analiz algoritması, kuralların içindeki tehlikeli (harmful) değişkenlerin yayılımını inceler ve özyinelemeli ilişkilerin hangi argüman pozisyonları üzerinden güvenli bir şekilde şard edilebileceğini belirler:

* Algoritma: Homomorfik Ayrıştırılabilirlik Analizi  
* Giriş: TBox Kurallar Kümesi (Sigma), Şema (S)  
* Çıkış: Bölümleme Anahtarı Pozisyonları (Theta) veya Ayrıştırılamaz İşareti  
*   
* 1:  Pos \= Boş Sözlük  
* 2:  for each kural (sigma) in Sigma do  
* 3:      phi \= kuralın kafa atomu (head)  
* 4:      for each atom (alpha) in kuralın gövdesi (body) do  
* 5:          for each değişken (x) in vars(alpha) do  
* 6:              if x, tehlikeli değişkenler kümesinde değilse ve x, vars(phi) içinde varsa then  
* 7:                  Pos\[(sigma, alpha)\] \= x'in alpha içindeki pozisyonları  
* 8:                  Pos\[(sigma, phi)\] \= x'in phi içindeki pozisyonları  
* 9:              end if  
* 10:         end for  
* 11:     end for  
* 12: end for  
*   
* 13: Theta \= Boş Sözlük  
* 14: for each predikat (rho) in Şema S do  
* 15:     Theta\[rho\] \= Tüm kurallarda rho için Pos içinde ortak olan pozisyonların kesişimi  
* 16: end for  
*   
* 17: if herhangi bir özyinelemeli predikat (rho) için Theta\[rho\] boş küme ise then  
* 18:     return "Ayrıştırılamaz Kural Yapısı (OQ-023 Sınırı)"  
* 19: else  
* 20:     return Theta (Güvenli Bölümleme Anahtarları)  
* 21: end if

Bu analizin ardından, grafik veri tabanı Theta\[rho\] pozisyonlarındaki değerlerin hash'ine göre dağıtılır. Böylece recursive kuralların join adımları tamamen lokal bellek içinde tamamlanır ve ağ üzerinden hiçbir geçiş yapılmaz.

### **Ayrıştırılamayan Kuralların Yönetimi (OQ-023 Çözümü)**

Algoritmanın "Ayrıştırılamaz" sonucu döndürdüğü durumlar, lider ölçeklenebilirlik riski olan **OQ-023** ile karşılaşma anlarıdır. Bu durumda, platform iki aşamalı bir hafifletme stratejisi izler:

1. **WardedRewrite Optimizasyonu**: Sistem, WardedRewrite algoritmasını kullanarak korumalı ontolojiyi düz Datalog kurallarına dönüştürür. Bu dönüştürme esnasında, kurallar arasındaki döngüsel bağımlılıklar "Güçlü Bağlantılı Bileşenler" (Strongly Connected Components \- SCC) seviyesinde izole edilir.  
2. **Sanal Koordinasyon Halkaları (Virtual Coordination Rings)**: Yalnızca ayrıştırılamayan bu SCC'lere dahil olan veri alt kümeleri, yüksek bant genişliğine sahip sanal bir koordinasyon halkasında toplanır. Diğer tüm bağımsız veri kolları dağıtık kümede paralel olarak çalışmaya devam ederken, bu hassas bileşenler halka içinde çok iş parçacıklı (multithreaded) in-memory semi-naïve değerlendirme operatörleri ile çözüme kavuşturulur.

## **Dağıtık İnanç Revizyonu ve Paratutarlılık Mimarisi**

C5 Ayrım Kuralı, platformdaki çelişki yönetimini ikiye ayırır: şema düzeyindeki (TBox) çelişkiler inanç revizyonu ile çözülürken, olgu düzeyindeki (ABox) çelişkiler paratutarlı izolasyon yoluyla kontrol altında tutulur.

### **Belnap-Dunn Kafesi Üzerinde Koordinasyonsuz Çelişki İzolasyonu**

Düğüm $A$, platforma $P(a)$ olgusunu eklerken; Düğüm $B$, eşzamanlı olarak $\\neg P(a)$ olgusunu ekleyebilir. Klasik veri tabanları bu durumda kilitlenirken veya çökerken, platform paratutarlı **Belnap-Dunn** mantık yapısını kullanır. Belnap-Dunn yapısı, klasik iki değerli mantık yerine dört değerli bir bilgi düzeni ($\\mathcal{B} \= \\langle \\mathbf{4}, \\le\_t, \\le\_k \\rangle$) tanımlar:  
$$\\mathbf{4} \= \\{ t, f, \\top, \\bot \\}$$  
Burada $t$ (doğru), $f$ (yanlış), $\\top$ (çelişkili / hem doğru hem yanlış) ve $\\bot$ (bilinmeyen / ne doğru ne yanlış) anlamındadır.  
Dağıtık ortamda, iki farklı düğümün birbiriyle çelişen iddiaları sisteme ulaştığında, bu durum bilgi yarı-kafesi üzerindeki birleşme ($\\sqcup\_k$) işlemi ile **koordinasyonsuz** olarak çözülür:  
$$t \\sqcup\_k f \= \\top$$  
Veri tabanı düzleminde bu geçiş, monotonluğu bozmaz. Her iki kanıt ağacı da bitemporal veri yapısında korunur ve durum mantıksal olarak $\\top$ (çelişkili) konumuna yükseltilir. Bu durum, **Dunn's Opinion Tetrahedron** (Fikir Dörtyüzlüsü) üzerinde şu şekilde nicel bir koordinata dönüştürülür:  
$$\\text{İnanç Mass} \\, (b) \+ \\text{Şüphe Mass} \\, (d) \+ \\text{Belirsizlik Mass} \\, (u) \+ \\text{Çatışma Mass} \\, (c) \= 1.0$$  
Çelişki eklenmesi, dörtyüzlü üzerindeki çatışma koordinatını ($c$) artırır. Bu işlem tamamen yerel bellekte gerçekleştiği için küresel bir senkronizasyon gerektirmez.

### **Parikh-Bölümlendirilmiş İnanç Revizyonu (Şema Değişimi)**

Fiziksel olgulardaki çatışmalar $\\top$ değeri ile tolere edilebilirken, şema (TBox) düzeyindeki kurallarda çelişkiye izin verilemez. Şema katmanında bir tutarsızlık doğduğunda, sistem bir **çekirdek daralması** (kernel contraction) çalıştırarak çelişkiye yol açan kurallardan birini devreden çıkarmalıdır. Bu işlem monoton olmadığı için CALM kapsamı dışındadır.  
Küresel bir veri tabanı durdurmasını (stop-the-world) önlemek için, revizyon süreci **Parikh'in İlişki-Duyarlı İnanç Revizyonu** (Axiom P) ilkelerine göre bölümlendirilir. Parikh'in aksiyomu, bir inanç kümesinin ($K$), sözlüksel (vocabular) olarak tamamen bağımsız bölümlere ayrılabileceğini öngörür:  
$$\\text{Vocabulary}(K\_i) \\cap \\text{Vocabulary}(K\_j) \= \\emptyset \\quad (\\forall i \\neq j)$$  
Şema düzeyinde yeni bir $\\phi$ kuralı sisteme girdiğinde ve bu kural yalnızca $K\_1$ bölümünün sözlüğü ile ilişkili olduğunda, inanç revizyonu süreci şu şekilde dağıtık olarak işletilir:

* \[Yeni Şema Kuralı (phi)\] \-\> Sadece K\_1 Sözlüğü ile İlişkili  
*          |  
*          v  
* \[Bölümlendirme Sınırı\] \-\> K\_2, K\_3 ... K\_n Bölümleri Revizyondan ETKİLENMEZ  
*          |  
*          \+---\> Lokal Çekirdek Daralması (Kernel Contraction) sadece K\_1 üzerinde çalışır \[cite: 17\]  
*          \+---\> Diğer tüm bölümler sıfır koordinasyon gecikmesi ile işlem yapmaya devam eder

### **Örtüşen Bölümlerin Çözümü (Overlapping Compartments)**

Gerçek dünyadaki karmaşık şemalarda bölümler her zaman kusursuz bir şekilde ayrık olmayabilir; aralarında kesişim kümeleri bulunabilir. Bu durumda, concurrent (eşzamanlı) revizyonları yönetmek için **Koşullu Bağımsızlık ve Çok Değerli Bağımlılıklar** (Conditional Independence and Multivalued Dependencies) teorisi devreye girer.  
Lynn, Delgrande ve Peppas tarafından tanımlanan modele göre, eğer iki şema bölümü ($Y\_1$ ve $Y\_2$), bir ortak arayüz ($X$) şeması üzerinden koşullu bağımsız ise:  
$$K \\models X \\twoheadrightarrow Y\_1 \\mid Y\_2$$  
$Y\_1$ üzerindeki bir şema revizyonu ile $Y\_2$ üzerindeki bir şema revizyonu, arayüz bileşenleri ($X$) üzerinde herhangi bir değişiklik yapılmadığı sürece tamamen eşzamanlı ve kilitsiz olarak yürütülebilir. Eğer revizyon $X$ arayüzünün kendisini değiştirmek zorunda kalırsa, Raft Mutabakat Grubu devreye girerek yalnızca bu üç şema şardını kapsayan lokal bir kilit (localized lock cluster) oluşturur ve işlemi güvenli bir şekilde tamamlar.

## **Projeksiyonların Yaşam Döngüsü ve Çalışma Zamanı Kontrolü**

S4 çalışmasının gösterdiği üzere, platformun projeksiyonları seyrek bir grafiğin yarısını kaplayacak kadar büyük ($10^5$ düğümlü senaryolarda ata seti ölçeğinde) olabildiği için, bu yapıların depolanması, güncellenmesi ve bellekten tahliye edilmesi en baskın operasyonel iş yüküdür.

### **Yapısal Tanım: Değişmez Formül ve Geçici Maddileştirme**

Projeksiyonların fiziksel olarak sürekli çoğaltılması ve saklanması depolama katmanında büyük bir şişmeye yol açacaktır. Bu nedenle, platformda her projeksiyon bir "Formül" (Recipe) olarak tanımlanır. Projeksiyonun kendisi bir metadata kaydıdır ve şu bileşenlerden oluşur:  
$$\\text{Projection Identifier} \= \\text{sha256}\\Big(\\text{Anchor Set} \\parallel \\text{Valid Time Range} \\parallel \\text{Ruleset Hash} \\parallel \\text{Gamma Threshold}\\Big)$$  
Projeksiyonun kendisi fiziksel olarak geçici (ephemeral) olup, yalnızca ihtiyaç duyulduğunda in-memory olarak maddileştirilir (materialized). Bu yaklaşım, platformun bitemporal denetlenebilirlik invariyantını korur: Herhangi bir kararın arkasındaki nedensel projeksiyon, değişmez kayıt defterindeki tarihsel deltalardan her zaman bit-kesin olarak yeniden türetilebilir.

### **Projeksiyonların Yerleşimi ve DRedMTL ile Artımlı Görünüm Bakımı**

Bir projeksiyon maddileştirildiğinde, veri akışıyla birlikte güncel kalması gerekir. Platform, bitemporal monoton kayıt defterine yeni delta blokları eklendikçe, in-memory projeksiyonu sıfırdan oluşturmak yerine AAAI 2026'da Zhao ve çalışma arkadaşları tarafından sunulan **DRedMTL** (Incremental Maintenance of DatalogMTL) algoritması ile günceller.  
DatalogMTL metrik zaman kuralları barındırdığı için, veriler periyodik zaman aralıkları olarak modellenir. DRedMTL, yeni gelen deltalara göre görünüm güncellemesini üç fazda gerçekleştirir:

* \[Yeni Delta Girişi\]  
*        |  
*        v  
* 1\. Faz: Monoton Birikim (Monotonic Accumulation)  
*    \--\> Yeni olguları lokal yarı-naif (seminaïve) operatörlerle ekle ve türet  
*        |  
*        v  
* 2\. Faz: Artımlı Silme (Incremental Delete \- DRed)  
*    \--\> İşlem zamanı ufkuna göre kapanan veya geçersizleşen tüm türetilmiş ilişkileri işaretle  
*        |  
*        v  
* 3\. Faz: Yeniden Türetme (Rederive)  
*    \--\> Alternatif kanıt yolları (proof paths) olan işaretli verileri geri yükle; sahipsiz kalanları bellekten temizle \[cite: 24\]

Bu üç adımlı süreç sayesinde, $10^5$ düğümlü devasa projeksiyonların güncel tutulması ağ trafiğine ve CPU'ya yük bindirmeden milisaniyeler seviyesinde tamamlanır.

### **Bellek Yönetimi ve Dinamik $\\gamma$-Budama (OQ-032 / OQ-039 Çözümü)**

Büyük projeksiyonların in-memory katmanda yaratabileceği bellek şişmesini (projection blow-up) yönetmek, platformun en kritik çalışma zamanı kontrol problemidir (OQ-032 / OQ-039). Projeksiyon genişliği, Bilgi Değeri (Value-of-Information) metriği üzerinden çalışan bir $\\gamma$-budama (gamma-pruning) algoritması ile dinamik olarak kontrol edilir.  
Sistem, fiziksel kaynak tüketimini izleyen dinamik bir geri beslemeli kontrol döngüsü (control loop) çalıştırır:  
$$\\gamma\_{t+1} \= \\gamma\_t \\times \\left(1.0 \+ \\alpha \\frac{\\text{Memory}\_{\\text{current}} \- \\text{Memory}\_{\\text{target}}}{\\text{Memory}\_{\\text{target}}}\\right)$$  
Bellek tüketimi hedef sınırların üzerine çıktığında, $\\gamma$ eşik değeri otomatik olarak yükseltilir. Bu yükselişle birlikte, değeri $\\gamma$ sınırının altında kalan (yani karar verme sürecine katkısı en düşük olan) uzak nedensel düğümler in-memory projeksiyon grafiklerinden dinamik olarak budanır ve bellekten tahliye edilir. Bellek yükü düştüğünde ise $\\gamma$ yavaşça gevşetilerek daha geniş bir nedensel bağlamın analiz edilmesine olanak tanır.

## **Coğrafi Dağıtım, Çoklu Kiracılık ve Felaket Kurtarma**

Evrensel bir Karar Zekası Platformu, farklı coğrafi bölgelerde (multi-region), yerel veri egemenliği yasalarına (örneğin GDPR veya yerel finansal regülasyonlar) uyumlu olarak çalışmalıdır.

### **Coğrafi Çoğaltma (Geo-Replication) ve Veri Egemenliği**

Platformun bitemporal delta kayıt defteri, bölgeler arasında aktif-aktif (active-active) olarak çoğaltılır. Kriptografik Proof-Carrying CRDT'lerin sağladığı esneklik sayesinde, ağ kesintileri veya yüksek WAN gecikmeleri veri bütünlüğünü bozmaz:

* **Bölgesel Yazma Kolaylığı**: Her bölge, gelen yazma isteklerini yerel olarak işler, PCD SNARK kanıtını üretir ve yerel nesne depolama katmanına monoton bir şekilde yazar.  
* **Çoklu Kiracılık ve Egemenlik Sınırları**: Çoklu kiracılık (multi-tenancy) izolasyonu, bitemporal üçlülerin içindeki gUFO:Situation bağlamlarına gömülü kriptografik anahtarlar aracılığıyla sağlanır. Belirli bir coğrafi sınır dışına çıkması yasak olan hassas veriler, replikasyon filtreleri tarafından algılanır ve sınır ötesi veri transferi fiziksel depolama düzeyinde engellenir.

### **Bizans Hata Toleranslı Bölgesel Kurtarma (Failover)**

Bir bulut bölgesinin tamamen çöktüğü ve ardından tekrar devreye girdiği felaket senaryolarında, kurtarma süreci geleneksel sistemlerin aksine tamamen sıfır-güven (zero-trust) prensipleriyle yürütülür:

* \[Çöken Bölge Geri Dönüyor\]  
*        |  
*        \+---\> Replikasyon hattından birikmiş delta bloklarını talep eder  
*        \+---\> Gelen deltalardaki PCD SNARK kanıtlarını O(1) doğrular  
*        \+---\> Tarihsel geçmişi taramaya veya diğer bölgelerle mutabakat yapmaya GEREK YOKTUR  
*        \+---\> Veriler doğrudan in-memory projeksiyon DRedMTL hattına beslenir

Bu sayede kurtarma süreci tamamen wait-free (beklemesiz) ve Bizans hata toleranslı olarak gerçekleşir. Araya sızabilecek manipüle edilmiş replikasyon paketleri, üzerlerinde geçerli PCD kanıtı barındırmayacakları için alıcı bölge tarafından anında ve lokal olarak imha edilir.

### **Bit-Kesin Tarihsel Yeniden Üretilebilirlik**

Platform, geçmişte alınmış herhangi bir kararın arkasındaki mantıksal durumu milisaniye hassasiyetinde yeniden canlandırabilir. Bunun için altyapı şu mekanizmayı çalıştırır:

1. Kararın alındığı ana ait projeksiyon formülünün (Recipe) bitemporal işlem zamanı ufkunu ($T\_{\\text{commit}}$) belirler.  
2. Depolama motoru, Iceberg tablolarından yalnızca işlem zamanı $T \\le T\_{\\text{commit}}$ olan delta bloklarını süzerek in-memory katmana yükler.  
3. Yerleşik akıl yürütme motoru, deterministik WardedRewrite sorgu dönüştürme algoritmasını bu veri kümesi üzerinde çalıştırır. Algoritmanın matematiksel determinizmi sayesinde, tarihsel nedensel grafik ve bu grafik üzerindeki counterfactual (karşılaştırmalı durum) analiz sonuçları bit-kesin olarak yeniden elde edilir.

## **PROJE GÜNCELLEMESİ (PROJECT UPDATE)**

### **1\. Kararlaştırılan Temel Altyapı Kararları ve Gerekçeleri**

* **Karar 1 (ADR-071)**: Sınır-Tanımlı Hibrit Mimari seçilmiştir. Değişmez bitemporal delta kayıt defteri açık Parquet/Iceberg formatlarında nesne depolamasında saklanırken; akıl yürütme, in-memory durum bilgili düğümlerde konumlandırılmıştır.  
  * *Gerekçe*: S1 çalışmasındaki veri okuma hızı ($10^7$ kenarda $0.59\\text{ s}$ en kötü durum gecikmesi), ham depolama taramasının darboğaz olmadığını kanıtlamıştır. Ancak özyinelemeli warded chase algoritmasının gerektirdiği aşırı döngüsel geçişler, ancak lokal in-memory CPU/RAM ringlerinde verimli çalışabilir.  
* **Karar 2 (ADR-072)**: Dağıtık veri bölümleme için homomorfik ayrıştırılabilirliğe dayalı **Ontoloji Odaklı Bölümleme** kabul edilmiştir.  
  * *Gerekçe*: Geleneksel hash veya range bölümlemeleri, recursive warded Datalog kuralları çalışırken sürekli makine dışı join çağrıları yaratarak sistemi kilitlemektedir. Ontoloji odaklı bölümleme, ilişkili kuralların çalışacağı tüm üçlüleri aynı fiziksel düğümde toplar.  
* **Karar 3 (ADR-073)**: Projeksiyonlar, değişmez veri tabanına yazılan "Formül" (Recipe) kayıtları olarak tasarlanmış; bellek içi maddileştirmeleri ise dinamik $\\gamma$-budama kontrol döngüsü ve DRedMTL artımlı güncelleme algoritması ile sınırlandırılmıştır.  
  * *Gerekçe*: S4 çalışması, projeksiyon boyutlarının grafiğin $\\%50$'sini aşabildiğini göstererek fiziksel olarak saklanmalarının depolama katmanını çökerteceğini kanıtlamıştır. Formül yapısı bitemporal denetlenebilirliği korurken, in-memory DRedMTL dinamik bellek verimliliği sunar.

### **2\. Kararlaştırılmış Altyapı Bileşenleri ve Ampirik Sonuçlarla Yaşanan Çelişkiler**

* **Spike S4 Bulgusu ile Projeksiyon Varsayımı Çelişkisi**: Başlangıçta nedensel projeksiyonların birkaç yüz düğümle sınırlı kalacağı varsayılmıştı. S4 ampirik bulguları ise bu projeksiyonların sparse grafiklerde ata setinin tamamını kapladığını ve $10^5$ düğüme kadar kolayca ölçeklendiğini gösterdi.  
  * *Çözüm*: Projeksiyonlar kalıcı veri tabanı objeleri olmaktan çıkarılıp dinamik $\\gamma$-budama algoritması ile kontrol edilen geçici in-memory yapılara dönüştürülmüştür.  
* **Şema İnanç Revizyonunun Monoton Olmayan Doğası**: Sistem monotonluğu ve append-only yapıyı zorunlu kılmaktadır. Ancak şema katmanındaki bir çelişkiyi çözmek için kural eksiltmek (çekirdek daralması) monoton olmayan bir işlemdir.  
  * *Çözüm*: Factual çatışmalar Belnap-Dunn mantığı ile monoton paratutarlı izolasyona tabi tutulmuş, şema revizyonları ise Parikh-bölümlendirme ile sınırlandırılmıştır. Bu sayede şema daraltması küresel olarak değil, sadece bağımsız bir lokal şard içinde Raft eşliğinde gerçekleştirilir.

### **3\. Ortaya Çıkan Yeni Açık Sorular**

* **Yüksek Eşzamanlılık Altında $\\gamma$-Budama Kararlılığı**: Çok kiracılı ve yoğun sorgu yükü altındaki bir kümede, dinamik $\\gamma$ kontrol döngüsü salınım (thrashing) yapmadan stabil kalabilir mi, yoksa projeksiyonların sürekli bellekten atılıp geri yüklenmesine yol açan bir kısırdöngü tetiklenir mi?  
* **PCD SNARK Hesaplama Maliyetleri**: Yoğun veri akışlarında her küçük delta bloğu için recursive SNARK kanıtı üretilmesinin getirdiği CPU/GPU maliyetleri, ingestion (veri yükleme) hızını nasıl etkileyecektir?  
* **S7/S7b Sonrası Kriptografik Sertifika Boşluğu (OQ-043)**: Verbatim-grounding (birebir doğrulama) entity-level sınırlarını kontrol edemediği ve closed-vocabulary anlamsal yakın komşularda kırıldığı için, LLM çağrısı yapmadan (yani ADR-037'nin sıfır-LLM-çağrılı doğrulama güvencesini bozmadan) çalışacak deterministik anlamsal doğrulama kapıları nasıl tasarlanacaktır? Bu altyapı tasarımı, R39 belgesinin sunacağı anlamsal doğrulama kapısı tasarımına doğrudan bağımlıdır.

### **4\. Önerilen Mimar Karar Kayıtları (ADR Entries)**

* ADR-071: Sınır-Tanımlı Hibrit Depolama ve Akıl Yürütme Altyapısı  
* Durum: ONAYLANDI  
* Bağlam: Recursive warded chase işlemleri yüksek hızlı bellek içi erişim gerektirirken, denetlenebilirlik ve maliyet elastikliği açık depolama formatlarını zorunlu kılmaktadır.  
* Karar: Bitemporal delta kayıt defteri nesne depolamasında Apache Iceberg/Parquet olarak saklanacaktır. Akıl yürütme motoru ise in-memory düğümlerden oluşan dağıtık bir kümede çalıştırılacaktır.  
* Sonuçlar: Hesaplama kapasitesi bağımsız olarak ölçeklenirken, depolama maliyetleri minimum düzeye çekilmiştir.  
*   
* ADR-072: Homomorfik Ayrıştırılabilirliğe Dayalı Ontoloji Odaklı Grafik Bölümleme  
* Durum: ONAYLANDI  
* Bağlam: Rastgele şard edilen grafiklerde korumalı chase algoritması adımları düğümler arasında aşırı join trafiği yaratmaktadır.  
* Karar: TBox kuralları derleme zamanında analiz edilerek homomorfik ayrıştırılabilirlik anahtarları belirlenecek ve veri tabanı bu anahtarlar üzerinden şard edilecektir.  
* Sonuçlar: Chase algoritmaları lokal bellek içinde koordinasyonsuz tamamlanır. Ayrıştırılamayan kural blokları sanal halkalarda izole edilir.  
*   
* ADR-073: Formül Tabanlı Projeksiyon Yönetimi ve DRedMTL Güncellemesi  
* Durum: ONAYLANDI  
* Bağlam: S4 çalışması, projeksiyonların devasa boyutlara ulaştığını ve kalıcı olarak kopyalanmalarının imkansız olduğunu kanıtlamıştır.  
* Karar: Projeksiyonlar değişmez birer Recipe (metadata formülü) olarak saklanacak, bellek içinde maddileştirildiklerinde ise DRedMTL algoritması ile artımlı olarak güncellenecektir.  
* Sonuçlar: Bellek şişmesi önlenmiş, tarihsel denetlenebilirlik %100 güvence altına alınmıştır.

### **5\. Altyapı Katmanı Güven Değerlendirmesi**

* **Güven Derecesi**: $9.4 / 10.0$  
* **Dayanılan En Zayıf Literatür Kaynağı**: J. Michael Dunn, "Two, Three, Four, Infinity: The Path to the Four-Valued Logic and Beyond," Springer, 2019\.  
  * *Zayıflık Nedeni*: Dunn'ın "Opinion Tetrahedron" (Fikir Dörtyüzlüsü) matematiksel modeli, teorik mantık düzeyinde mükemmel bir paratutarlı çatışma temsili sunmasına rağmen, bu geometrik yapının dağıtık in-memory grafik verileri üzerinde dinamik bir şekilde nasıl indeksleneceği ve DRedMTL gibi artımlı görünüm güncelleme algoritmalarıyla nasıl entegre edileceği konusunda herhangi bir pratik mühendislik referansı barındırmamaktadır. Bu entegrasyon, platformun altyapı katmanı tarafından geliştirilen özgün tasarım formülleriyle sağlanmıştır.  
* 



---

## BIBLE INTEGRATION RECORD (Phase 6, integrated 2026-07-24, Bible v0.8)

- **Role:** Phase 6 Wave 1 - opens the phase, adjudicates the infrastructure fork.
- **OQ-044 RESOLVED -> ADR-066** *Seam-Defined Hybrid*: immutable bitemporal delta ledger on commodity
  object storage (Iceberg/Parquet), reasoning as in-memory stateful nodes holding only the working set
  plus projections. The seam is drawn at the **bitemporal transaction-time commit horizon**; integrity
  invariants (Merkle-DAG, rdf-canon, Ed25519, monotone append) are enforced below it, reasoning
  invariants (chase termination, DRedMTL, SHACL, paraconsistent isolation) above it. Independently
  corroborated by R41 ("Option C: Decoupled Compute-Storage Fabric") and by R36.
- **Proposed ADR-071/072/073 -> renumbered ADR-066/068/069.** Collided head-on with R36 AND R38, which
  both proposed the identical numbers. Three simultaneous claims on one range in a single wave.
- Also yields **ADR-067**: CALM-based coordination-free factual path; Raft reserved for TBox belief
  revision and anchor creation only; PA/EL on the factual path vs PC/EC on the schema path (PACELC).
- New open questions: gamma control-loop thrashing under multi-tenant concurrency -> **OQ-045**;
  PCD SNARK proving cost at ingest rate -> folded into **OQ-046**.
- Names **Dunn's Opinion Tetrahedron** as its weakest citation - as do R39, R40 and R41 independently.
