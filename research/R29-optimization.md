# **Karar Katmanı İçin Birleşik Optimizasyon Mimarisi: Monoton Bilgi Altyapıları Üzerinde Formel Olarak Denetlenen Monoton Olmayan Harici Hesaplama Rejimi**

## **Akıl Yürütme ve Optimizasyon Sınırı ile Harici Çözücü Rejimi**

Evrensel Karar Zekası Platformu'nun mimari tasarımı, mantıksal tümdengelim ile matematiksel optimizasyon arasında kesin bir teorik ve hesaplama sınırı çizer. Platformun Phase 4 kapsamında karara bağlanan alt katmanları, "neye inanılması gerektiği" ve "hangi durumların fiziksel veya yasal olarak mümkün olduğu" sorularını yanıtlamakla yükümlüdür. Mimari Karar Kaydı 038 (ADR-038) uyarınca, Akıl Yürütme Çekirdeği (Reasoning Kernel) bilgi tabanının tutarlılığını doğrulamak, olası nedensel senaryoları projekte etmek ve fizibilite uzayını sınırlandırmakla görevlidir \[cite: User Query\]. Bu çekirdeğin üzerinde inşa edilen Karar Katmanı (Decision Layer) ise, akıl yürütme katmanının sunduğu bu fizibilite sınırları ve belirsizlik profilleri dahilinde "en iyi" (optimal) eylemin ne olması gerektiğini belirler. Akıl yürütme çekirdeği doğruluk ve fizibiliteyi temsil ederken; Karar Katmanı normatif rasyonelliği, yani optimizasyonu temsil eder.  
Bu iki katman arasındaki ilişki, platformun doğrulanmış iki ana meta-model şablonuna (meta-pattern) sıkı sıkıya bağlıdır:

### **Olasılıkçılığı Sarmalayan Determinizm (Determinism Wrapping Probabilism)**

Platformun deterministik, denetlenebilir ve formel omurgası (Korumalı Datalog±, SHACL ve yalın tümdengelimsel yapılar), periferide çalışan tüm olasılıksal, doğrusal olmayan ve sezgisel optimizasyon organlarını bir dış kabuk gibi sarar1. Karar Katmanı bünyesinde çalışan karışık tam sayılı doğrusal programlama (MILP), karışık tam sayılı doğrusal olmayan programlama (MINLP) veya meta-sezgisel küresel optimizasyon çözücüleri, platform için asla birincil gerçeklik kaynağı olamaz. Bu harici çözücüler, sisteme sıkı kısıtlar altında çalışan geçici hesaplama organları olarak entegre edilmiştir. Çözücüye girdi olarak verilen kısıt setleri ve çözücüden dönen optimal karar değişkenleri, deterministik omurga tarafından denetlenen Kanıt Taşıyan Ajan Eylemleri (PCAA)3 ve CAVA4 protokolleri ile mühürlenir. Bu sayede, optimizasyon kararlarının ve bu kararlara yol açan parametrelerin doğrulanabilir bir kanıt izi (proof-carrying certificate) üretilir ve onay sapması (approval drift) engellenir3.

### **Monoton Kayıttan Harici Hesaplama Rejimi İçin Projeksiyon Yapma**

Platformun veri depolama katmanı olan Kayıt Sistemi (System of Record); RDF-star, OWL ve bitemporal Çapa+Delta yapısı üzerinde çalışan, fiziksel silme işleminin olmadığı, kesinlikle monoton (monotone) ve değiştirilemez (append-only) bir Merkle-DAG yapısıdır \[cite: User Query\]. Bu yapı üzerinde doğrudan optimizasyon algoritmaları çalıştırmak matematiksel olarak imkansızdır; zira optimizasyon doğası gereği monoton olmayan (non-monotone) arama uzayı operasyonları ve durum değişkeni mutasyonları gerektirir. Bu çelişkiyi çözmek amacıyla, Karar Katmanı harici bir hesaplama rejimi olarak tasarlanmıştır. Optimizasyon modeli çalıştırılacağı an, ilgili durum kısıtları, karar değişkenleri ve amaç fonksiyonları monoton defterden geçici bir bellek projeksiyonu olarak dışarı aktarılır. Harici çözücü (MILP/MINLP) bu yansıtılan geçici veri üzerinde çalışarak optimal kararı ve bu kararın teorik sınırlarını hesaplar. Elde edilen çözüm ve optimizasyon açığı sertifikası (optimality gap certificate), yeni bir gufo:Situation ardılı olarak monoton deftere yazılır \[cite: User Query\]. Kayıt sisteminde hiçbir geçmiş veri mutasyona uğramaz; yeni karar, geçmiş durumun üzerine eklenen sarsılmaz bir delil olarak tescillenir.

### **Karar Katmanı Alternatif Mimarilerinin Karşılaştırılması**

Karar Katmanı mimarisinin tasarlanmasında üç temel alternatif rejim değerlendirilmiştir:

| Boyut | Çevrimiçi Gerçek Zamanlı Optimizasyon (RTO) | Çevrimdışı Çoklu Parametrik Ön Hesaplama (mp-MPC) | Birleşik Kademeli Ayrıştırma (Önerilen Mimari) |
| :---- | :---- | :---- | :---- |
| **Hesaplama Yeri** | Çevrimiçi çalışma zamanı (Online Runtime)5. | Çevrimdışı (Offline) tasarım zamanı6. | Hibrit (Çevrimdışı analiz \+ Çevrimiçi dinamik adaptasyon)7. |
| **Gecikme Süresi (Latency)** | Yüksek ve değişken (çözücü yakınsama süresine bağlı). | Son derece düşük ve deterministik (PWA fonksiyon değerlendirmesi)6. | Düşük ve sınırlandırılmış (önbellek ve sıcak başlatma destekli)9. |
| **Ölçeklenebilirlik** | Karar değişkeni ve kısıt sayısı ile üstel zorlaşır. | Parametre uzayının boyutu ile üstel olarak tıkanır (Boyutun Laneti)5. | Boyut kısıtlamalarını dinamik yansıtma ile aşar. |
| **OQ-023 Maruziyeti** | Çok yüksek (Her adımda ardışık anlamsal akıl yürütme gerektirir). | Sıfır (Anlamsal mantık kuralları çevrimdışı çözülür)6. | Minimal (Kritik bölgeler Datalog tarafından filtrelenir)1. |
| **OQ-032 Maruziyeti** | Belirsiz (Yansıtılan alt grafiğin boyutu kısıtlanamaz) \[cite: User Query\]. | Düşük (Parametre uzayı tasarım anında sınırlandırılır)5. | Kontrollü (Gama-budama ile kesin olarak sınırlandırılır)10. |

### **Gerekçeli Karar ve Mimari Tercih**

Bu mimari değerlendirmeler ışığında, platformun Karar Katmanı için **Birleşik Kademeli Ayrıştırma Mimarisi** tek geçerli seçenek olarak kabul edilmiştir. Çevrimiçi Gerçek Zamanlı Optimizasyon (RTO), platformun Korumalı Datalog± akıl yürütme motorunun ölçeklenebilirlik sınırlarına (OQ-023) doğrudan maruz kalmakta ve her karar anında anlamsal çözümleme gecikmelerine yol açmaktadır \[cite: User Query, 90\]. Saf Çevrimdışı Çoklu Parametrik Programlama ise, gUFO tabanlı dinamik alan ontolojisinin getirdiği yüksek boyutlu karar değişkenleri altında boyutsal çöküş yaşamaktadır5.  
Birleşik Kademeli Ayrıştırma Mimarisi, bu iki uç yaklaşımın en güçlü yanlarını bir araya getirir. Kısıtların anlamsal doğrulaması ve nedensel alt grafik yansıtması, çevrimdışı ön-analiz ve karar-uygunluklu gama-budama (decision-relevance gamma-pruning) mekanizmalarıyla filtreye tabi tutulur10. Çözücü, yalnızca doğrulanmış ve indirgenmiş kısıt uzayları üzerinde çalıştırılarak sıcak başlatma (warm-start) oturumlarıyla beslenir ve elde edilen optimal sonuçlar pyoptexplain standartlarına uygun bütünlük sertifikalarıyla deftere işlenir9.

## **Öznel Belirsizlik Altında Optimizasyon**

Platformun karar verme süreçleri, girdilerin ve kısıtların tamamen deterministik olmadığı gerçeğini kabul eden bir belirsizlik yönetimi üzerine kuruludur. Akıl Yürütme Çekirdeği tarafından sağlanan Kanıta Dayalı Öznel Mantık (EBSL) parametreleri, geleneksel olasılık dağılımlarının ötesine geçerek bilgi eksikliğini (epistemic vacuity/uncertainty) ve kanıt çatışmalarını Dunn’ın Görüş Dörtyüzlüsü üzerinden modeller \[cite: 1, User Query\]. Karar Katmanı, bu zengin belirsizlik temsillerini yok saymak yerine, gürbüz (robust) ve dağılımsal gürbüz (distributionally robust) optimizasyon modellerine dönüştürür13.  
EBSL mantığı altındaki bir öznel görüş, bir önermenin doğruluğuna dair inanç (![][image1]), inanmama (![][image2]) ve belirsizlik (![][image3]) kütlelerinin yanı sıra bir temel oran (![][image4]) değeriyle temsil edilir15:  
![][image5]  
Burada ![][image6] parametresi, karar vericinin sistem veya durum hakkında sahip olduğu bilgi eksikliğinin (epistemic uncertainty) kesin bir ölçüsüdür16. Bu belirsizlik, belirsizlik teorisi ve kanıt teorisi (Dempster-Shafer) çerçevesinde optimizasyon kısıtlarına ve amaç fonksiyonlarına aktarılır13.  
Senaryolar kümesi ![][image7] olarak tanımlandığında, EBSL inanç kütleleri senaryo alt kümelerine atanan bir kütle fonksiyonuna (![][image8]) dönüştürülür14:  
![][image9]  
Bu kütle dağılımı, olası senaryolar üzerinde tanımlanan olasılık dağılımları kümesi ![][image10] için bir alt sınır oluşturan inanç fonksiyonunu (![][image11]) tetikler14:  
![][image12]  
Bu kabul edilebilir olasılık dağılımları kümesi (![][image10]), optimizasyon probleminin belirsizlik uzayını (ambiguity set) oluşturur14. Karar Katmanı, bu uzay üzerinde **Genelleştirilmiş Hurwicz Kriteri** uygulayarak kararları optimize eder13. Hurwicz formülasyonu, karar vericinin risk karşısındaki tutumunu temsil eden bir kötümserlik-iyimserlik derecesi ![][image13] parametresi kullanır14:  
![][image14]  
Burada ![][image15] üst beklenen değeri, kabul edilebilir tüm dağılımlar içindeki en kötü durum performansını temsil ederken; ![][image16] alt beklenen değeri en iyi durum performansını temsil eder14:  
![][image17]  
Eğer odak kümeler (focal sets) aralıkların kartezyen çarpımı şeklinde ise, bu gürbüz çözümün bulunması deterministik doğrusal optimizasyon modellerinin çözülmesine indirgenebilir ve polinom zamanda hesaplanabilir18.  
Dinamik ve ardışık kararlarda ise, R27'nin kalibre edilmiş tahminleri ve R28'in simülasyonları ile beslenen Dağılımsal Gürbüz Optimizasyon (DRO) modelleri devreye girer20. Evidentsiyel Derin Öğrenme (EDL) süreçlerinden elde edilen çoklu Dirichlet dağılımları, sistem geçiş matrislerinin veya maliyet vektörlerinin belirsizlik uzaylarını oluşturur15. Belirsizlik uzayı ![][image18], Dirichlet dağılımının beklenen değeri olan posterior dağılım ![][image19] merkez alınarak Kullback-Leibler (KL) ıraksaması kısıtı altında tanımlanır22:  
![][image20]  
Bu kısıt altındaki dağılımsal gürbüz dinamik programlama problemi, gürbüz Bellman denklemi kullanılarak çözülür21:

V(s)=a∈Amin​f∈Fsup​Ef​\[C(s,a,ξ)+γV(g(s,a,ξ))\] \[cite: 21, 22\]  
EBSL'den gelen belirsizlik kütlesi (![][image3]) büyüdükçe, Dirichlet dağılımının toplam yoğunluğu (![][image21]) küçülmekte, bu da belirsizlik uzayının yarıçapını (![][image22]) genişleterek çözücüyü daha ihtiyatlı ve gürbüz kararlar almaya zorlamaktadır16. Bilgi eksikliğinin ve veri kıtlığının yüksek olduğu durumlarda, sistem otomatik olarak kendisini en kötü durum senaryolarına karşı korumaya alır21.

## **Deontik Entegrasyon: Karar Anında Sert ve Yumuşak Kısıtlar**

Normatif kural sistemlerinin optimizasyon modellerine entegrasyonu, UFO-L (Yasal Kavramlar Çekirdek Ontolojisi) standartlarına göre yönetilir23. UFO-L; yükümlülükler (duties), izinler (permissions), yasaklar (prohibitions) ve yetkiler (powers) gibi Hohfeldian yasal ilişkileri triadik (üçlü) relatörler aracılığıyla modeller23. Karar verme aşamasında, bu ontolojik kavramlar optimizasyon çözücüsünün kısıt matrisine sert (hard) ve yumuşak (soft) kısıtlar olarak iki farklı seviyede dahil edilir.

### **Sert (İhlal Edilemez) Kısıtlar**

Ölümsüz Güvenlik Çapaları (Immortal Safety Anchors) ve UFO-L'den gelen mutlak yasal yükümlülükler (conduct-level duties), optimizasyon çözücüsünün hiçbir şekilde taviz veremeyeceği kesin sınırlar olarak tanımlanır \[cite: 23, User Query\]. Bu kısıtlar yasal veya fiziksel olarak ihlal edilemez niteliktedir. C5 Ayrım Kuralı (C5 Separation Rule) uyarınca, bu kısıtların sınırlarında meydana gelebilecek herhangi bir mantıksal çelişki doğrudan akıl yürütme çekirdeğindeki bilgi tabanı revizyonu (schema/TBox contraction) ile çözülür; çözücünün bu kısıtları gevşetmesine veya ihlal etmesine izin verilmez \[cite: User Query\]. Matematiksel olarak bu kısıtlar, kabul edilebilir çözümler uzayını kesin olarak sınırlandıran doğrusal veya konveks eşitsizlikler olarak ifade edilir:  
![][image23]

### **Yumuşak (Cezalandırılabilir) Kısıtlar ve Yaptırımlı Yasaklar**

UFO-L kapsamında tanımlanan yasaklar, "yaptırımlı yasaklar" (sanctioned prohibitions) sınıfına girmektedir; yani ihlal edilmeleri fiziksel olarak mümkündür ancak ihlal durumunda bir ceza veya telafi yükümlülüğü (remedy) tetiklerler23. İlgili eylemin gerçekleştirilmesi durumunda yasal relatörler aracılığıyla bir yetki-maruziyet (Power-Subjection) çifti devreye girer ve telafi mekanizmasını çalıştırır23. Karar Katmanı, yaptırımlı yasakları ve kullanıcı tercihlerini amaç fonksiyonunda yüksek katsayılı ceza terimleriyle (penalized objectives) temsil edilen yumuşak kısıtlar olarak modeller7:  
![][image24]  
Burada ![][image25] ihlalin yasal veya finansal yaptırım bedelini temsil eden ceza ağırlığıdır7. Çözücü, mutlak kısıtları ihlal etmeden, yaptırımların getireceği ek maliyetler ile sistemin faydasını optimize eden bir denge arar.

### **Belgelenmiş Uyumsuzluk ve Gevşetme/Onarım Mekanizması**

Eğer hiçbir eylem mutlak sert kısıt setini aynı anda sağlayamıyorsa, sistem matematiksel olarak "uyumsuz" (infeasible) hale gelir. Bu durumda Karar Katmanı sessizce çökmek yerine, formel bir uyumsuzluk sertifikası üretir ve **Çok Parametreli Kısıt Gevşetme ve Onarım Algoritması**'nı çalıştırır7. Bu mekanizma, kısıtların ihlal miktarını en aza indiren en yakın fevkalade çözüm uzayını belirlemek için bir tam ceza fonksiyonu (exact penalty function) yaklaşımı kullanır7. Kısıtlar gevşetme değişkenleri (![][image26]) ile donatılır ve bu değişkenlerin ![][image27] normu amaç fonksiyonunda cezalandırılır7:  
![][image28]  
Burada ![][image29] cezalandırma katsayısıdır7. Çözümün sonucunda hangi kısıtların ne ölçüde gevşetilmesi gerektiği ve bunun yasal yaptırımları, akıl yürütme çekirdeğine formel bir onarım planı (repair pathway) olarak raporlanır.

## **Önerinin Provenansı ve Denetlenebilirliği**

Platformun "olasılıkçılığı sarmalayan determinizm" ilkesine uygun olarak, üretilen her optimal kararın arkasındaki matematiksel gerekçe eksiksiz ve doğrulanabilir bir şekilde kayıt altına alınmalıdır. Bir kararın sadece bir sayı dizisinden ibaret olması enterprise düzeyindeki güvenliği sağlamaya yetmez. Bu nedenle her öneri, kararın arkasındaki kısıtların durumunu, hassasiyet analizini ve dual çözümleri içeren formel bir sertifika ile mühürlenir9.

### **Karar Onay ve Doğrulama Yapısı (pyoptexplain Entegrasyonu)**

Karar Katmanı, harici çözücülerden elde edilen dual bilgileri, duyarlılık analizi verilerini ve gölge fiyatları (shadow prices) doğrulamak için pyoptexplain kütüphanesinin formel tasarım ilkelerini kullanır9. pyoptexplain standardı, farklı çözücü arka uçlarının (Gurobi, CPLEX, SciPy vb.) aynı problem için tutarsız, eksik veya sıfır değerli dual sonuçlar üretebileceği gerçeğinden hareketle, "sertifikalı dürüstlük" (certificate-gated honesty) mekanizmasını şart koşar9. Bu kapsamda üretilen formel temsil yapısı şu bileşenleri içerir:

  RepresentationCertificate (Formel Temsil Sertifikası)  
  ├── Status (Doğrulama Durumu): verified | asserted | unknown  
  ├── Mappings (Eşlemeler): block\_mappings (Ontolojik kısıtlar \-\> Matris satırları)  
  └── Capabilities (Yetenekler): LP duals, classical sensitivity, boundary limits

Bu sertifika sayesinde, çözücünün ham matris düzeyinde gerçekleştirdiği işlemler ile gUFO seviyesindeki anlamsal kısıtlar arasındaki dönüşümler (örneğin bir mutlak değer kısıtının iki ayrı eşitsizlik satırına dönüştürülmesi) doğrulanabilir bir şekilde eşlenir9.

### **Duyarlılık ve Gölge Fiyat Analizi Aracılığıyla Karar Açıklaması**

Sertifika kapsamında sunulan gölge fiyatlar (shadow prices) ve indirgenmiş maliyetler (reduced costs), sisteme "neden bu karar alındı?" sorusunun matematiksel açıklamasını sunar9. Bir kısıtın gölge fiyatı ![][image30], o kısıtın sağ taraf değerindeki (![][image31]) bir birimlik gevşetmenin amaç fonksiyonunda yaratacağı marjinal iyileşmeyi ifade eder28:  
![][image32]  
Bu marjinal değerler, anlamsal açıklama motoru tarafından doğal dile veya kural formuna dönüştürülerek "Y kısıtının limitini 10 birim artırmak, toplam maliyeti 150 birim düşürecektir" şeklinde açıklanabilir yansımalar üretir9.

### **Reddet ve Açıkla (Refuse-and-Explain) Döngüsü**

Eğer optimizasyon süreci sonucunda elde edilen çözüme dair anormallikler tespit edilirse, Karar Katmanı eylemi gerçekleştirmeyi reddeder ve bir "Reddet ve Açıkla" süreci başlatır \[cite: User Query\]. Bu durum şu şartlarda tetiklenir:

> 1. Problemin sınırsız (unbounded) olduğunun kanıtlanması29.  
> 2. Kararın kesin olarak uyumsuz (infeasible) çıkması30.  
> 3. Hesaplanan optimizasyon açığının kabul edilebilir tolerans değerinden büyük olması31:

![][image33]  
Reddetme durumunda çözücü, lineer modeller için bir **Farkas Uyumsuzluk Sertifikası** üretir29. Farkas Lemması uyarınca, eğer standart formdaki kısıt sistemi (![][image34]) çözümsüz ise, şu kısıtı sağlayan bir ![][image35] dual vektörünün (Farkas Sertifikası) varlığı garanti altındadır29:  
![][image36]  
Bu ![][image35] vektörü, kısıtların hangi doğrusal kombinasyonunun bir çelişkiye (![][image37]) yol açtığını kesin olarak ispatlar29. Semidefinit programlama (SDP) modellerinde ise, gerçek cebirsel geometri teorisinden yararlanılarak, ![][image38] değerinin kısıt matrisinin kuadratik modülü içerisinde yer aldığını gösteren doğrusal olmayan cebirsel sertifikalar (Sum of Squares \- SOS) türetilir32. Sistem bu sertifikaları ve İndirgenemez Tutarsız Alt Küme (IIS) analizlerini kullanarak hangi yasal kural veya fiziksel kısıtın sistemi tıkadığını kesin olarak açıklar30.

## **Karar Zamanı Karmaşıklığı ve Risk Yönetimi**

Karar Katmanı, platformun alt katmanlarından devraldığı iki kritik operasyonel riski (OQ-023 ve OQ-032) kesin matematiksel yöntemlerle yönetmek zorundadır \[cite: User Query\].

### **OQ-023 Riskinin Yönetimi (Anlamsal Akıl Yürütme Darboğazı)**

Korumalı Datalog± akıl yürütme kuralları ve inanç revizyonu süreçleri, homomorfik olarak ayrıştırılamayan kurallar söz konusu olduğunda paralel çalıştırılamaz ve ardışık yürütülmeye zorlanır \[cite: User Query\]. Bu durum, karar anında milisaniye seviyesinde tepki vermesi gereken sistemlerde anlamsal bir tıkanmaya yol açar. Karar Katmanı bu riski bertaraf etmek için **Çok Parametreli Ön Hesaplama ve Açık Model Öngörülü Kontrol (Explicit MPC)** mimarisini kullanır5.  
Optimizasyon probleminin kısıtlarındaki ve amaç fonksiyonundaki bitemporal durum değişkenleri bir parametre vektörü (![][image39]) olarak tanımlanır37. Tasarım veya çevrimdışı analiz aşamasında, bu parametrelerin alabileceği tüm olası değerler için optimizasyon problemi çok parametreli kuadratik programlama (mp-QP) veya doğrusal programlama teknikleriyle çözülür6. Bu süreç, parametre uzayını dışbükey polihedral kritik bölgelere (critical regions) ayırır6:  
![][image40]  
Her bir ![][image41] bölgesi içerisinde, optimal karar kuralı parametrelerin bir parçalı afin (PWA) fonksiyonu olarak analitik olarak tanımlanır6:  
![][image42]  
Karar anında harici çözücünün yeniden çalıştırılmasına gerek kalmaz. Sistem, bitemporal defterden okunan anlık durum parametrelerinin hangi polihedral bölgeye düştüğünü belirlemek için basit bir nokta konumlandırma (point-location) ikili arama algoritması çalıştırır ve ilgili doğrusal matris çarpımını hesaplar6. Bu işlem deterministik, polinom zamanda (PTIME) çalışan ve mikrodenetleyicilerde bile mikro-saniyeler seviyesinde koşturulabilen bir operasyondur6. Böylece anlamsal akıl yürütme motorunun yavaşlığı, karar anının kritik yolundan (critical path) tamamen çıkarılmış olur.

### **OQ-032 Riskinin Yönetimi (Sınırsız Nedensel Projeksiyon Boyutu)**

Yapılan testler, nedensel yansıtma süreçlerinde yansıtılan alt grafiğin, ana grafiğin atasal ilişkilerinin (ancestor set) neredeyse %50'sine kadar genişleyebileceğini göstermiştir \[cite: User Query\]. Karar Katmanı bu kontrolsüz büyüme riskini engellemek için **Karar-Uygunluklu Gama-Budama (Decision-Relevance Gamma-Pruning)** kuralını uygular10.  
Bir nedensel veya anlamsal düğümün (![][image43]) karar değişkenleri (![][image44]) üzerindeki toplam etkisi, aralarındaki nedensel yollar üzerindeki duyarlılık katsayılarının zincirleme çarpımıyla hesaplanır. Eğer bu kümülatif etki belirlenen bir ![][image45] eşik değerinin altında kalıyorsa, ilgili düğüm ve onun tüm üst soy geçmişi projeksiyon uzayına dahil edilmez, yani budanır:  
![][image46]  
Bu gama-budama kuralı, yansıtılan alt grafiğin boyutunu kesin bir üst sınır altında tutarak çözücünün bellek ve işlemci darboğazına girmesini engeller10. Ayrıca, monoton defterin bitemporal yapısı sayesinde, bir önceki zaman adımındaki optimal çözümler ve dual baz bilgileri (warm-start sessions) çözücüye aktarılarak ardışık çözümleme süreleri optimize edilir9.

## **PROJE GÜNCELLEMESİ**

### **1\. Temel Kararlar ve Gerekçeleri**

* **pyoptexplain Entegrasyon Kararı**: Harici çözücülerden elde edilen dual, hassasiyet ve gölge fiyat verilerinin doğrudan deftere yazılmadan önce bir RepresentationCertificate süzgecinden geçirilmesi kararlaştırılmıştır9. Gerekçesi, farklı çözücülerin (örneğin Gurobi ve CPLEX) aynı dejenere problemleri çözerken farklı ve bazen hatalı dual değerler üretmesidir; bu entegrasyon sayesinde sadece formel olarak doğrulanmış dual bilgiler karar açıklamalarında kullanılacaktır9.  
* **Gama-Budama Kalibrasyonu**: OQ-032 riskine karşı nedensel projeksiyonların sınırlandırılmasında dinamik bir ![][image45] parametresi kullanılacaktır10. Gerekçesi, sabit ufuk sınırlamalarının (horizon caps) uzak ama yüksek etkili nedensel döngüleri kaçırma riskidir; gama-budama ise sadece matematiksel olarak karara etkisi olmayan düğümleri eler10.

### **2\. Settled Substrate ile Olası Çelişkiler ve Çözümleri**

* **Tutarsızlık Yönetimi Çelişkisi**: Akıl Yürütme Çekirdeği, olgusal çelişkiler durumunda Belnap-Dunn mantığı ile parakonsistent (tutarsızlığı izole eden) bir yaklaşım benimser \[cite: User Query\]. Ancak, matematiksel optimizasyon çözücüleri sert kısıtlarda en ufak bir çelişki gördüğünde doğrudan "uyumsuz" (infeasible) hatası verir.  
  * *Çözüm*: Parakonsistent olarak işaretlenmiş ABox olguları, Karar Katmanı tarafından kısıt matrisine sert kısıt olarak değil; yaptırımlı ceza parametreleri ile donatılmış gevşek kısıtlar olarak aktarılacaktır7. Böylece akıl yürütme katmanındaki lokal tutarsızlıklar optimizasyon motorunu kilitlemeyecektir.

### **3\. Ortaya Çıkan Yeni Açık Sorular**

* **Polihedral Kritik Bölgelerin Güncellenme Sıklığı**: gUFO alan ontolojisindeki dinamik kavram revizyonları (TBox contraction) gerçekleştiğinde, çevrimdışı mp-MPC polihedral bölgelerinin hangi sıklıkla ve hangi işlem maliyetiyle yeniden hesaplanması gerektiği sorusu henüz yanıtlanmamıştır \[cite: User Query, 78, 80\].  
* **DatalogMTL ile Sürekli Zaman Entegrasyonu**: DatalogMTL üzerinde çalışan metrik zaman kısıtları ile çözücünün sürekli zamanlı (continuous-time) kontrol kararları arasındaki zamansal ayrıklaştırma (discretization) hataları karar kalitesini nasıl etkilemektedir39?

### **4\. Önerilen ADR (Architectural Decision Record) Girişleri**

#### **ADR-041: Karar Kısıtlarının UFO-L Ontolojisine Göre Sınıflandırılması**

* **Durum**: Önerildi (Proposed)  
* **Bağlam**: Kısıtların sert veya yumuşak olarak ayrıştırılmasında keyfi kararlar verilmesini engellemek ve yasal mevzuata tam uyum sağlamak gerekmektedir23.  
* **Karar**: Karar Katmanı'na beslenen tüm kısıtlar gUFO/UFO-L üst ontolojisindeki rollerine göre etiketlenecektir24. Mutlak görevler (duties) sert kısıt olarak yansıtılırken; yaptırımlı yasaklar (sanctioned prohibitions) telafi maliyetli yumuşak kısıtlara dönüştürülecektir7.  
* **Sonuçlar**: Kısıt modelleri yasal ve ontolojik gerçeklikle tam uyumlu hale gelecek, çözücü düzeyindeki gevşetmeler formel telafi süreçlerini otomatik olarak tetikleyecektir23.

#### **ADR-042: Uyumsuzluk Durumlarında Farkas ve SOS Sertifikalarının Zorunlu Kılınması**

* **Durum**: Önerildi (Proposed)  
* **Bağlam**: Optimizasyon çözücülerinin çöktüğü durumlarda "neden çözülemedi?" sorusuna formel ve denetlenebilir yanıtlar üretilmesi gerekmektedir9.  
* **Karar**: Çözücünün uyumsuzluk (infeasibility) raporladığı her senaryoda, lineer modeller için Farkas sertifikası; doğrusal olmayan ve semidefinit modeller için Sum-of-Squares (SOS) kuadratik modül sertifikası üretilmesi zorunlu kılınmıştır29.  
* **Sonuçlar**: Çözücü hataları karartılmayacak, anlamsal tümdengelim motorunun onarım planları geliştirebilmesi için matematiksel ispatlar sunulacaktır9.

### **5\. Öz Değerlendirme Güven Derecesi**

* **Güven Derecesi**: ![][image47]  
* **En Zayıf Atıf**: Simonian (2021)41. Bu çalışma finansal veri analitiğinde kanıta dayalı öznel mantık (EBSL) uygulamalarını ele almaktadır; ancak optimizasyon teorisindeki formalizasyon düzeyi Goerigk et al. (2023)13 veya Fellahi (2026)9 kadar sarsılmaz bir matematiksel altyapıya dayanmamakta, daha çok uygulamalı sezgisel düzeyde kalmaktadır.

#### **Alıntılanan çalışmalar**

> 1. Vadalog \- Grokipedia, [https://grokipedia.com/page/vadalog](https://grokipedia.com/page/vadalog)  
> 2. A Datalog Rewriting Algorithm for Warded Ontologies \- IJCAI, [https://www.ijcai.org/proceedings/2025/0485.pdf](https://www.ijcai.org/proceedings/2025/0485.pdf)  
> 3. PCAA: Proof-Carrying Agent Actions \- OSuite.ai, [https://ond.cc/research/pcaa](https://ond.cc/research/pcaa)  
> 4. A Fully Verified Executable LTL Model Checker \- Archive of Formal Proofs, [https://isa-afp.org/entries/CAVA\_LTL\_Modelchecker.html](https://isa-afp.org/entries/CAVA_LTL_Modelchecker.html)  
> 5. Multiparametric Programming in Process Systems Engineering: Recent Developments and Path Forward \- Frontiers, [https://www.frontiersin.org/journals/chemical-engineering/articles/10.3389/fceng.2020.620168/full](https://www.frontiersin.org/journals/chemical-engineering/articles/10.3389/fceng.2020.620168/full)  
> 6. Multi‐parametric/Explicit Model Predictive Control \- ResearchGate, [https://www.researchgate.net/publication/347951657\_Multi-parametricExplicit\_Model\_Predictive\_Control](https://www.researchgate.net/publication/347951657_Multi-parametricExplicit_Model_Predictive_Control)  
> 7. Automatica Dealing with infeasibility in multi-parametric programming for application to explicit model predictive control \- Re.Public@polimi.it, [https://re.public.polimi.it/retrieve/f0d4c5c1-0d8d-4862-83a2-a30cd779e0a3/relaxed\_mpqp\_pub.pdf](https://re.public.polimi.it/retrieve/f0d4c5c1-0d8d-4862-83a2-a30cd779e0a3/relaxed_mpqp_pub.pdf)  
> 8. Explicit MPC and Optimization \- Tor Arne Johansen, [https://torarnj.folk.ntnu.no/optimization.html](https://torarnj.folk.ntnu.no/optimization.html)  
> 9. pyoptexplain: A Python Library for Post-Optimality Analysis and Explanation of Optimization Models \- arXiv, [https://arxiv.org/html/2607.15470v1](https://arxiv.org/html/2607.15470v1)  
> 10. Risk-Minimizing Planning in Partially Controlled Multi-agent Systems \- ResearchGate, [https://www.researchgate.net/publication/408517528\_Risk-Minimizing\_Planning\_in\_Partially\_Controlled\_Multi-agent\_Systems](https://www.researchgate.net/publication/408517528_Risk-Minimizing_Planning_in_Partially_Controlled_Multi-agent_Systems)  
> 11. POsitivity-Regression Tree (PoRT) Algorithm to Identify... in RISCA: Causal Inference and Prediction in Cohort-Based Analyses \- rdrr.io, [https://rdrr.io/cran/RISCA/man/port.html](https://rdrr.io/cran/RISCA/man/port.html)  
> 12. \[2607.15470\] pyoptexplain: A Python Library for Post-Optimality Analysis and Explanation of Optimization Models \- arXiv, [https://arxiv.org/abs/2607.15470](https://arxiv.org/abs/2607.15470)  
> 13. \[2303.05067\] Robust optimization with belief functions \- arXiv, [https://arxiv.org/abs/2303.05067](https://arxiv.org/abs/2303.05067)  
> 14. Robust optimization with belief functions \- arXiv, [https://arxiv.org/pdf/2303.05067](https://arxiv.org/pdf/2303.05067)  
> 15. A Comprehensive Survey on Evidential Deep Learning and its Applications \- IEEE Computer Society, [https://www.computer.org/csdl/journal/tp/2026/03/11217233/2b4UDI712yk](https://www.computer.org/csdl/journal/tp/2026/03/11217233/2b4UDI712yk)  
> 16. Evidential Deep Learning (EDL) Overview \- Emergent Mind, [https://www.emergentmind.com/topics/evidential-deep-learning-edl](https://www.emergentmind.com/topics/evidential-deep-learning-edl)  
> 17. Robust optimization with belief functions \- Semantic Scholar, [https://www.semanticscholar.org/paper/Robust-optimization-with-belief-functions-Goerigk-Guillaume/a714d58259f30b01083ff4385ccc8c765a82bf6f](https://www.semanticscholar.org/paper/Robust-optimization-with-belief-functions-Goerigk-Guillaume/a714d58259f30b01083ff4385ccc8c765a82bf6f)  
> 18. Optimization Problems with Evidential Linear Objective \- isipta 2023, [https://isipta23.sipta.org/wp-content/uploads/2023/06/vu23a.pdf](https://isipta23.sipta.org/wp-content/uploads/2023/06/vu23a.pdf)  
> 19. Robust optimization with scenarios using random fuzzy sets | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/353724537\_Robust\_optimization\_with\_scenarios\_using\_random\_fuzzy\_sets](https://www.researchgate.net/publication/353724537_Robust_optimization_with_scenarios_using_random_fuzzy_sets)  
> 20. Global Sensitivity Analysis. The Primer | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/253328104\_Global\_Sensitivity\_Analysis\_The\_Primer](https://www.researchgate.net/publication/253328104_Global_Sensitivity_Analysis_The_Primer)  
> 21. Adaptive Distributionally Robust Optimal Control with Bayesian Ambiguity Sets \- arXiv, [https://arxiv.org/pdf/2604.06936](https://arxiv.org/pdf/2604.06936)  
> 22. Practical Distributionally Robust Markov Decision Processes with Kullback-Leibler Divergences, [https://www.dept.aueb.gr/sites/default/files/stat/seminars/202021/greenall\_presentation\_stats.pdf](https://www.dept.aueb.gr/sites/default/files/stat/seminars/202021/greenall_presentation_stats.pdf)  
> 23. What Does ODRL Mean? A Cross-Level Ontological Grounding of Permissions, Prohibitions, and Duties in UFO-L \- arXiv, [https://arxiv.org/html/2606.24344v1](https://arxiv.org/html/2606.24344v1)  
> 24. Applying UFO-L Legal Core Ontology to Bridge Legal and Accounting Domains \- CEUR-WS.org, [https://ceur-ws.org/Vol-4129/paper2.pdf](https://ceur-ws.org/Vol-4129/paper2.pdf)  
> 25. A Pattern for the Representation of Legal Relations in a Legal Core Ontology | Nemo, [https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a\_pattern\_for\_the\_representation\_of\_legal\_relations\_in\_a\_legal\_core\_ontology\_2016.pdf](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_pattern_for_the_representation_of_legal_relations_in_a_legal_core_ontology_2016.pdf)  
> 26. What Does ODRL Mean? A Cross-Level Ontological Grounding of Permissions, Prohibitions, and Duties in UFO-L \- arXiv, [https://arxiv.org/pdf/2606.24344](https://arxiv.org/pdf/2606.24344)  
> 27. Chapter 4 Duality, [https://web.stanford.edu/\~ashishg/msande111/notes/chapter4.pdf](https://web.stanford.edu/~ashishg/msande111/notes/chapter4.pdf)  
> 28. Farkas' Lemma (LO 4.6), [https://www.ams.jhu.edu/\~castello/625.414/Handouts/FarkasLemma.pdf](https://www.ams.jhu.edu/~castello/625.414/Handouts/FarkasLemma.pdf)  
> 29. pyoptexplain: A Python Library for Post-Optimality Analysis and Explanation of Optimization Models \- arXiv, [https://arxiv.org/pdf/2607.15470](https://arxiv.org/pdf/2607.15470)  
> 30. Optimization Gap in Theory & Practice \- Emergent Mind, [https://www.emergentmind.com/topics/optimization-gap](https://www.emergentmind.com/topics/optimization-gap)  
> 31. arXiv:1207.1691v2 \[math.OC\] 11 Nov 2012, [https://arxiv.org/pdf/1207.1691](https://arxiv.org/pdf/1207.1691)  
> 32. Farkas' lemma: purely algebraic intuition \- Math Stack Exchange, [https://math.stackexchange.com/questions/8250/farkas-lemma-purely-algebraic-intuition](https://math.stackexchange.com/questions/8250/farkas-lemma-purely-algebraic-intuition)  
> 33. Understanding Fixed Predictions via Confined Regions \- arXiv, [https://arxiv.org/html/2502.16380v2](https://arxiv.org/html/2502.16380v2)  
> 34. AN EXACT DUALITY THEORY FOR SEMIDEFINITE PROGRAMMING BASED ON SUMS OF SQUARES 1\. Introduction A linear matrix inequality (LMI) i, [https://www.math.uni-konstanz.de/\~schweigh/publications/sosdualsdp.pdf](https://www.math.uni-konstanz.de/~schweigh/publications/sosdualsdp.pdf)  
> 35. The best way to debug infeasible models \- Yet Another Math Programming Consultant, [http://yetanothermathprogrammingconsultant.blogspot.com/2018/08/the-best-way-to-debug-infeasible-models.html](http://yetanothermathprogrammingconsultant.blogspot.com/2018/08/the-best-way-to-debug-infeasible-models.html)  
> 36. Multi-Parametric Programming & Explicit Model Predictive Control, [https://www.certh.gr/dat/d5dd0690/file.pdf](https://www.certh.gr/dat/d5dd0690/file.pdf)  
> 37. Multi Set-Point Explicit Model Predictive Control for Nonlinear Process Systems \- MDPI, [https://www.mdpi.com/2227-9717/9/7/1156](https://www.mdpi.com/2227-9717/9/7/1156)  
> 38. Goal-Driven Reasoning in DatalogMTL with Magic Sets \- arXiv, [https://arxiv.org/html/2412.07259v5](https://arxiv.org/html/2412.07259v5)  
> 39. Reasoning Techniques in DatalogMTL \- CEUR-WS.org, [https://ceur-ws.org/Vol-3203/paper8.pdf](https://ceur-ws.org/Vol-3203/paper8.pdf)  
> 40. the journal of \- Portfolio Management Research, [https://www.pm-research.com/content/iijjfds/3/1/local/complete-issue.pdf](https://www.pm-research.com/content/iijjfds/3/1/local/complete-issue.pdf)

















































---

## BIBLE INTEGRATION RECORD (2026-07-24, Phase 5 → Bible v0.7)

**Headline:** Optimization engine specified

**ADRs / OQs / RJs:** ADR-051 (staged-decomposition; pure-online RTO and pure-offline multiparametric rejected RJ-024), ADR-052 (DRO + Generalized Hurwicz over R27 ambiguity set), ADR-053 (UFO-L inviolable hard-constraints; C5 → TBox contraction never relaxation), ADR-054 (Farkas/SOS infeasibility certs + optimality-gap → Refuse-and-Explain). Source ADR-041/042 renumbered (already occupied).

**Role in the DECISION layer:** Realizes the ADR-038 reasoning-vs-optimization boundary: kernel = what's FEASIBLE, optimizer = what's BEST. Inherits OQ-023 (staged offline resolves) + OQ-032 (γ-pruning).

**Meta:** base64 images stripped on import. Integrated into COMPANY_BIBLE.md §8 (component status), §11 (ADR log), §16 (open questions), §17 (rejected ideas), Version History v0.7. Phase 5 convergence: this engine projects out of the monotone record through the unified Decision-IR (ADR-042) and is bounded by decision-relevance γ-pruning (ADR-046).
