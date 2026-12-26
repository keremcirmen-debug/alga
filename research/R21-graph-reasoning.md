# **RDF-star Bilgi Grafikleri Üzerinde Grafik Çıkarımı: Evrensel Karar İstihbaratı Platformunun Dedüktif Çekirdek Mimari Şartnamesi**

## **Multi-Hop Yol Çıkarımı, Ontoloji Aracılı Sorgu Yanıtlama (OMQA) ve Yinelemeli Dünyalar**

Evrensel Karar İstihbaratı Platformunun dedüktif çekirdeği, çok adımlı (multi-hop) yol çıkarımları ve ontoloji aracılı sorgu yanıtlama (OMQA) süreçlerini yüksek ölçekli grafik veri kümeleri üzerinde yürütmek üzere tasarlanmıştır1. Bu çıkarım sisteminin kuramsal temelini, veri karmaşıklığında polinom zamanda (PTIME) çalışmayı garanti eden ve Datalog ailesinin en yetkin türevlerinden biri olan Korumalı (Warded) Datalog± mantığı oluşturmaktadır2. Geleneksel varoluşsal kuralların (existential rules) ve demet üreten bağımlılıkların (tuple-generating dependencies \- TGD) kontrolsüz kullanımı çıkarım sürecinde sonsuz döngülere yol açarken, Korumalı Datalog± bu riski sentaktik kısıtlamalar aracılığıyla tamamen bertaraf etmektedir3.  
Platformun temel kayıt sistemi olan RDF-star veri modeli, "Yinelemeli Dünyalar" (Recursive Worlds) yaklaşımıyla çıkarım alanı olarak yapılandırılmıştır7. Bu çerçevede, bir ifadenin başka bir ifade hakkında iddiada bulunmasını sağlayan iç içe geçmiş RDF üçlüleri (nested triples), çok katmanlı ve adım dizinli (step-indexed) Kripke modelleri olarak dedüktif alana dahil edilmektedir7. RDF-star yapısındaki \<\<:özne :yüklem :nesne\>\> :nitelik :değer biçimindeki meta-ifadeler, Korumalı Datalog± bünyesindeki varoluşsal kuralların çıkarım alanını genişletmekte ve bu iç içe geçmiş grafik katmanları arasında mantıksal geçişkenlik sağlamaktadır3.  
Korumalı Datalog± algoritmasının RDF-star üzerindeki matematiksel işleyişi, evrensel ve varoluşsal değişkenlerin etki alanlarının hassas bir şekilde analiz edilmesine dayanmaktadır3. Bir ![][image1] kurallar kümesinde, bir ![][image2] yükleminin ![][image3]. terimi olan ![][image4] konumu, eğer bir varoluşsal değişken tarafından istila edilme riski taşıyorsa "etkilenmiş konum" (affected position) olarak tanımlanır3. Bir kuralın gövdesinde yalnızca etkilenmiş konumlarda görünen evrensel değişkenler ise "zararlı" (harmful) olarak sınıflandırılır3. Eğer bir zararlı değişken kuralın baş (head) kısmına aktarılıyorsa, bu değişken "tehlikeli" (dangerous) adını alır4. Korumalı Datalog± kurallarının geçerliliği iki temel koşula bağlıdır4:

> 1. Bir kuraldaki tüm tehlikeli değişkenler, kural gövdesinde tek bir atomda yer almalıdır; bu atoma "koruyucu" (ward) adı verilir4.  
> 2. Koruyucu atom, kural gövdesindeki diğer atomlarla yalnızca "zararsız" (harmless) değişkenleri paylaşabilir4.

Bu kısıtlamalar, RDF-star bilgi grafiği üzerinde yürütülen çok adımlı sorguların, sonsuz etiketli boş değer (labeled null) üretimine girmeden çözümlenmesini sağlar3. Geliştirilen *WardedRewrite* gibi yeniden yazım (rewriting) algoritmaları, ontoloji aracılı sorguları doğrudan standart Datalog programlarına dönüştürerek somutlaştırma (materialization) yükünü hafifletmektedir1. Böylece, yinelemeli RDF-star dünyalarındaki meta-ilişkiler, veritabanı motoru seviyesinde yüksek performanslı ve belirlenimci (deterministic) bir şekilde sorgulanabilmektedir1.

## **Sembolik, Vektörel ve Nöral Katmanların Sorumluluk Dağılımı ile Yeniden Doğrulama Sözleşmesi**

Evrensel Karar İstihbaratı Platformunun hesaplama düzleminde, sembolik akıl yürütmenin mutlak kesinliği ile vektör tabanlı yaklaşımların yüksek arama hızı entegre edilmiştir. Bu hibrit yapı, olasılıksal (nöral/LLM) organların çevrede yer aldığı ve belirlenimci sembolik bir omurganın merkezde bulunduğu "olasılıkçılığı sarmalayan belirlenimcilik" (determinism wrapping probabilism) imza desenine dayanmaktadır.

### **Vektör Sembolik Mimarilerinin Tekil Vektör Temsil Tavanı**

Vektör Sembolik Mimarisi (VSA) veya diğer adıyla Hiperboyutlu Hesaplama (HDC) katmanı, RDF-star bilgi grafiğindeki alt grafikleri ve yol adaylarını ![][image5] boyutlu yarı-ortogonal hipervektörler olarak kodlar10. VSA'nın MAP (Multiply-Add-Permute) modeli kapsamında, grafikteki düğümler ve ilişkiler element-wise çarpım (binding ![][image6]), toplama (bundling ![][image7]) ve kaydırma (permutation ![][image8]) işlemleriyle tek bir vektörde birleştirilir10. Örneğin, bir veri yolu veya ilişki şu şekilde ifade edilmektedir13:  
![][image9]  
Bu yöntem, karmaşık ilişkisel yapıların tek bir vektörde sıkıştırılmasına olanak tanısa da, kaçınılmaz bir matematiksel kısıtlamayla karşı karşıyadır: *tekil vektör temsil tavanı* (single-vector representational ceiling)14. Bir hipervektörün bilgi taşıma kapasitesi sınırlıdır15. Vektör alanına eklenen ilişki ve düğüm sayısı (![][image10]) arttıkça, yarı-ortogonal vektörlerin birbirleri üzerindeki girişim gürültüsü (cross-talk noise) logaritmik olarak yükselir15. Bu durum, vektörün içindeki bileşenlerin geri çağrılmasında (decoding) doğruluk kaybına yol açar15. Bu matematiksel tavan nedeniyle VSA ve ilişkisel Grafik Sinir Ağları (GNN), platformda asla nihai gerçeklik kaynağı (source of truth) olarak kullanılamaz; yalnızca birer geri getirme ve yeniden sıralama (retrieve-and-rerank) hızlandırıcısı olarak konumlandırılır.

### **Yeniden Doğrulama Sözleşmesi ve Mimari Karşılaştırma**

Nöral arama katmanından gelen tüm aday alt grafikler ve yollar, sembolik motor tarafından sıkı bir "Yeniden Doğrulama Sözleşmesi" (Re-verification Contract) kapsamında denetlenir. Bu sözleşmeye göre, vektörel veya nöral katmanın önerdiği çıkarım adayları Merkle-DAG defterinden çekilir, Korumalı Datalog± motorunda "chase" işlemine tabi tutulur ve SHACL kısıtlamaları altında doğrulanarak sertifikalandırılır.  
Aşağıdaki tablo, platformun çıkarım çekirdeği için değerlendirilen alternatif mimari yaklaşımları kuramsal ve operasyonel metrikler üzerinden karşılaştırmaktadır:

| Mimari Yaklaşım | Temsil Yeteneği ve Sınırları | Hesaplama Karmaşıklığı ve Ölçeklenebilirlik | Açıklanabilirlik ve Provenans Değeri | Karar İstihbaratı Platformu İçin Mimari Hüküm |
| :---- | :---- | :---- | :---- | :---- |
| **Saf Nöral Çıkarım** (GNN / Grafik Transformatörleri) | Sürekli vektör uzayı; karmaşık örüntüleri yakalar ancak tekil temsil tavanı ve halüsinasyon riski taşır. | Yüksek eğitim maliyeti; çıkarım aşamasında hızlıdır ancak kesin mantıksal kuralları uygulayamaz. | Provenans sunamaz; kararların mantıksal adımları izlenemez (Kara Kutu). | **Reddedildi**. Karar destek mekanizmalarında hata payı kabul edilemez olduğundan gerçeklik kaynağı olamaz. |
| **Saf Sembolik Çıkarım** (Klasik Datalog± / OWL Engine) | Kesin ve belirlenimcidir; gUFO ontolojisini tam olarak uygular ancak ham veri tarama maliyeti yüksektir. | Polinom zamanda veri karmaşıklığı sunar3; ancak karmaşık kurallarda ardışık yürütmeye zorlanır2. | Mükemmel; çıkarım adımları doğrudan kanıt ağaçlarına dönüştürülebilir20. | **Kısmen Kabul Edildi**. Gerçeklik kaynağı ve denetim katmanı olarak omurgayı oluşturur, ancak tek başına ölçeklenemez. |
| **Hızlandırılmış Hibrit Çıkarım** (VSA-Destekli Korumalı Datalog±) | VSA ile hızlı aday tespiti10; sembolik motor ile mutlak doğruluk ve gUFO uyumluluğu sağlanır. | O(1) yakınlığında vektörel arama; ardışık akıl yürütme yükü yalnızca doğrulanmış alt grafiklerle sınırlıdır17. | En üst düzeyde; olasılıksal yönlendirmeler bile sembolik kanıt sertifikalarıyla belgelenir21. | **Seçilen Mimari**. Performans ve güvenliği optimize eden en uygun tasarımdır. |

## **Paratutarlı Akıl Yürütme, Çelişki Yönetimi ve Dunn Kanaat Dörtyüzlüsü**

Gerçek dünya verileri entegre edilirken kaçınılmaz olarak çelişkili veya eksik bilgilerle karşılaşılmaktadır. Klasik mantık sistemlerinde tek bir çelişki tüm sistemi sabote edebilirken (patlama ilkesi \- *principle of explosion*), platform bu sorunu aşmak için paratutarlı (paraconsistent) çıkarım mekanizmaları kullanmaktadır22.

### **Biçimsel Tutarsızlık Mantıkları ve Patlamanın Sınırlandırılması**

Sistem, RDF-star üçlülerinin doğruluk değerlerini Belnap-Dunn 4-değerli mantığı (![][image11] \- doğru, ![][image12] \- yanlış, ![][image13] \- belirsiz/bilgi yok, ![][image14] \- çelişkili/hem doğru hem yanlış) üzerinde değerlendirir22. Bu yapı, Biçimsel Tutarsızlık Mantıkları (Logics of Formal Inconsistency \- LFI) ve Kanıt ve Gerçeklik Mantıkları (LET) kurallarıyla güçlendirilmiştir23. LFI mbC sisteminde tutarlılık kavramı nesne-dil düzeyinde ![][image15] operatörü ile ifade edilir23. Patlama ilkesi, yalnızca tutarlılığı kesin olarak onaylanmış (![][image16]) alanlarla sınırlandırılır23:  
![][image17]  
Eğer bir veri öğesinde hem ![][image18] hem de ![][image19] mevcutsa ve bu öğenin tutarlı olduğu önceden beyan edilmemişse, sistem küresel bir patlamaya (explosion) girmek yerine bu veriyi çelişkili (![][image14]) olarak işaretler ve çıkarım sürecini bölgesel olarak izole ederek sürdürür23.

### **Dunn Kanaat Dörtyüzlüsü ile Nicel Çelişki Modellemesi**

Çelişkili bilgilerin karar süreçlerine etkisini ölçmek amacıyla, Jøsang'ın klasik Kanaat Üçgeni (Inanç, İnançsızlık, Belirsizlik), Dunn'ın geliştirdiği Kanaat Dörtyüzlüsü (Opinion Tetrahedron) modeline genişletilmiştir22. Bu model, belirsizliği iki ayrı boyuta ayırır: yetersiz bilgiden kaynaklanan "cehalet/belirsizlik" (![][image20]) ve aşırı çelişkili bilgiden kaynaklanan "çelişki/çatışma" (![][image21])22. Bir çıkarım sonucunun kanaat değeri şu şekilde formüle edilir31:  
![][image22]  
Bu değerler dörtyüzlü içerisindeki koordinatları belirlerken, her zaman şu toplam eşitliğini korur31:  
![][image23]  
Burada ![][image24] inanç derecesini (Belief), ![][image25] inançsızlık derecesini (Disbelief), ![][image20] cehaleti (Uncertainty) ve ![][image21] çelişki miktarını (Conflict) temsil eder27. Bu nicel model sayesinde paratutarlı çıkarım motoru, çelişkinin yoğunlaştığı graf bölgelerini sayısal olarak analiz edebilmektedir.

### **C5 Ayrım Kuralı**

Tutarsızlıkların yönetimi, platformun kuramsal omurgasını koruyan **C5 Ayrım Kuralı** (C5 Separation Rule) ile iki ana düzleme ayrılmıştır:

> 1. **Şema ve TBox Çelişkileri**: Eğer bir tutarsızlık üst ontoloji düzeyinde (gUFO / TBox) veya mantıksal kuralların kendi arasında meydana gelirse, paratutarlı kabule izin verilmez. Sistem derhal inanç revizyonu (belief revision) sürecini başlatır32. Bu süreç, kuramsal çelişkiye yol açan en zayıf kuralları belirleyip sistemden çıkaran kesi fonksiyonlarına (incision functions ![][image26]) dayalı bir *çekirdek büzülmesi* (kernel contraction) algoritmasıyla yürütülür33:  
>    ![][image27]  
> 2. **Olgu ve ABox Çelişkileri**: RDF-star grafına eklenen olgusal veriler arasındaki çelişkiler (ABox seviyesi) inanç revizyonunu tetiklemez33. Bunun yerine, çelişkili olgular paratutarlı izolasyon protokolüyle (![][image14] değeri verilerek) dörtyüzlü üzerindeki yüksek ![][image21] değeriyle etiketlenir ve sistemin diğer bölgelerindeki çıkarımları engellemeden saklanır23.

## **Chase Sürecinden Çıkan Kanıt Ormanları ve Sürdürülebilir Kimlik Doğrulama**

Sistem tarafından üretilen her çıkarımsal RDF-star kenarı, doğrulanabilir bir kanıt izi taşımak zorundadır. Bu izler, Korumalı Datalog± çıkarım sürecinin (chase) doğal bir çıktısı olan *korumalı orman* (warded forest) yapısından türetilir35.

### **Korumalı Ormanın Yapısı ve Dönemsellik (Periodicity)**

Korumalı orman, chase grafının doğrusal (linear) kuralları ile korumalı tehlikeli değişkenleri içeren kurallarının kesişiminden oluşan özel bir alt graftır35. Bu yapısal düzenleme sayesinde, türetilen her yeni olgu (ve beraberindeki etiketli boş değerler), soy ağacında tam olarak tek bir kök düğüme (root) bağlanabilmektedir35. Korumalı ormanın topolojisi incelendiğinde, çıkarım sürecinde ortaya çıkan alt ağaçların kök düğümlerine göre izomorfik (eşyapılı) olduğu görülür35.  
Bu dönemsel (periodic) yapı, çıkarım motorunun sonsuz döngülere girmesini engelleyen temel unsurdur35. Sistem, korumalı ormanın aynı bileşenindeki izomorfik kopyaları tespit ettiğinde kural tetiklemelerini durdurur (isomorphism termination)35. Bu yaklaşım hem çıkarımın polinom zamanda sonlanmasını sağlar hem de türetilen kanıt ağaçlarının bellekte sıkıştırılarak önbelleğe alınmasına (caching) imkan tanır3.

### **PCAA/CAVA Sertifikasyon Modeli**

Çıkarım sonuçlarının platform içindeki dış eylemlere ve mikroservislere aktarılması, "Kanıt Taşıyan Ajan Eylemleri" (Proof-Carrying Agent Actions \- PCAA) ve "Kanonik Eylem Doğrulama Mimarisi" (CAVA) üzerinden sertifikalandırılır18. PCAA, bir kararın arkasındaki mantıksal ve operasyonel kanıtları kriptografik bir zarf içinde mühürler18.  
Bir ![][image28] eylemine ait PCAA Sertifikası ![][image29], beş temel bileşenden oluşan bir beşli (![][image30]\-tuple) olarak tanımlanır21:  
![][image31]

* ![][image32] **(Taşınabilir Eylem Zarfı)**: Eylemin kimlik, kiracı, çalışma zamanı modu ve sınır niteliklerini içerir21.  
* ![][image33] **(Çalışma Zamanı Makbuzları)**: Çalışma zamanındaki yürütme kararlarını belgeler21.  
* ![][image34] **(Onay Makbuzları)**: İlgili karar için insan veya politika düzeyinde verilen onayları saklar21.  
* ![][image35] **(Kanıt Paketi)**: Çıkarım motorundan elde edilen kanıt ağacını taşır ve şu yapıda kurulur21:  
  ![][image36]  
  Burada ![][image37] insan tarafından okunabilir özet, ![][image32] korumalı ormandan çıkarılan kanıt gövdesi, ![][image38] doğrulama durumu ve ![][image39] ise tüm bu alanların kanonik hash değerlerinden üretilen manifesto özetidir21.  
* ![][image40] **(Bütünlük Projeksiyonları)**: Ed25519 imzaları ve Merkle-DAG kök referansları gibi kriptografik commitments alanlarını içerir21.

CAVA doğrulama katmanı, eylem yürütülmeden önce bu mühürlü sertifikayı kontrol eder19. Eğer manifesto özeti (![][image39]) ile güncel kurallar veya veri tabanı durumu arasında bir sapma (drift) tespit edilirse, eylemin yürütülmesi engellenir19.

## **OQ-023 Riski Kapsamında Ölçeklenebilirlik Analizi**

Platformun ölçeklenebilirlik sınırlarını belirleyen en kritik risk unsuru **OQ-023** kodlu teknik darboğazdır2. Bu risk, Korumalı Datalog± akıl yürütme motorunun yalnızca "homomorfik olarak ayrışabilir" (homomorphically decomposable) kurallar varlığında paralel çalışabilmesi, çelişki yönetimindeki inanç revizyonu süreçlerinin ise sistemi ardışık (sequential) çalışmaya zorlaması gerçeğine dayanmaktadır2. Depolama katmanındaki ham grafik taramalarının ![][image41] kenarda milisaniye seviyesinde olması, asıl performans kısıtının depolamada değil, anlamsal çıkarım katmanında yaşandığını kanıtlamaktadır.

### **Homomorfik Ayrışabilirlik ve Eligible Propagation Algoritması**

Bir ![][image1] kurallar kümesinin dağıtık işlemciler üzerinde veri kopyalama veya işlemciler arası yoğun iletişime gerek duymadan paralel çalışabilmesi için homomorfik olarak ayrışabilir olması gerekir17. Platform, kuralların bu özelliğe sahip olup olmadığını belirlemek için **Eligible Propagation** (Uygun Yayılım) algoritmasını kullanır17.

Girdi: Kurallar Kümesi Σ  
Çıktı: Boole Değeri (Homomorfik Ayrışabilirlik Durumu)

EligiblePropagation(Σ):  
  Pos \= Boş Sözlük (TGD'ler ve atomların konumları)  
  Her bir σ ∈ Σ için:  
    φ \= σ kuralının baş atomu  
    Gövdedeki her bir α atomu için:  
      vars(α) içindeki her bir x değişkeni için:  
        Eğer x ∈ vars(φ) ve x ∈ harmful(σ, Σ) değilse:  
          Pos\[(σ, α)\] \= α atomundaki x konumları  
          Pos\[(σ, φ)\] \= φ atomundaki x konumları

  Θ \= Boş Sözlük (Yüklemler ve paylaşılan konumlar)  
  Her bir σ ∈ Σ için:  
    Σ içindeki her bir ρ yüklemi için:  
      σ içindeki her bir α atomu için (eğer atomun yüklemi ρ ise):  
        Eğer ρ ∈ Θ.keys değilse:  
          Θ\[ρ\] \= Pos\[(σ, α)\]  
        Else:  
          Θ\[ρ\] \= Θ\[ρ\] ∩ Pos\[(σ, α)\]

  Eğer Θ\[ρ\] değeri boş küme olan bir ρ yüklemi varsa:  
    Dönüş: False (Homomorfik olarak ayrışılamaz)  
  Dönüş: True (Homomorfik olarak ayrışabilir)

Eğer kurallar kümesi bu testten başarıyla geçerse, veritabanı ![][image42] eşleme sözlüğündeki anahtarlara göre bölümlenerek (DistributeByKey) dağıtık işlemcilere dağıtılır17. İşlemciler, kendi yerel veri parçaları üzerinde chaseW algoritmasını bağımsız ve paralel olarak çalıştırır17. Bu süreç, veri kaybı veya mükerrer çıkarım olmadan küresel çıkarım sonucuna ulaşılmasını sağlar (Replicated Streaming Pipeline \- RSP)17.

### **Ayrışamayan Kurallar ve Somutlaştırma Dengeleri**

Homomorfik olarak ayrışamayan kuralların varlığında, sistemin sonsuz döngülerden kaçınarak ölçeklenebilmesi için iki alternatif çıkarım stratejisi devreye alınmaktadır:

> 1. **Sorgu Zamanı Yeniden Yazımı (Query-Time Rewriting)**: Veriyi önceden somutlaştırmak (materialization) yerine, WardedRewrite algoritması kullanılarak sorgu anında ontolojik kurallar standart Datalog sorgularına dönüştürülür1. Bu yaklaşım, ardışık chase adımlarını bypass ederek çıkarımı paralel SQL veya Datalog birleştirmelerine (joins) indirger1.  
> 2. **Dağıtık Korumalı Yarı-Naif Değerlendirme (DW-SNE)**: Eğer somutlaştırma kaçınılmaz ise sistem ardışık fall-back moduna geçer ve Map-Reduce tabanlı DW-SNE boru hattını çalıştırır17. Bu süreçte mükerrer üretimleri engellemek için her bir olguya, etiketli boş değerlerin izomorfik kopyalarını eşleyen "Çıkarım Anahtarları" (Reasoning Keys) ve türetim soy ağacını sıkıştıran "Provenans Kodlamaları" (Provenance Encodings) eklenir17.

### **Çıpa-Delta Defterinde Sürekli Zamanlı (DatalogMTL) Artımlı Bakım**

Yoğun ve metrik zamanlı (dense time) çıkarımlarda kullanılan DatalogMTL kuralları, rasyonel zaman çizgisi üzerinde çalışır ve geçmiş/gelecek zaman aralıklarını hesaplar40. Defterin ekleme-öncelikli (append-only) yapısı nedeniyle, zaman içindeki veri değişimleri sistemde birikimli bir yük oluşturur43.  
Platform, her veri eklemesinde tüm zaman çizgisini yeniden hesaplamak (rematerialization) yerine **DRedMTL** (Delete/Rederive for Metric Temporal Logic) algoritmasını uygular43. DRedMTL, zaman çizgisi üzerindeki sonsuz periyodik aralıkları "dönemsel somutlaştırmalar" (periodic materializations) adını verdiği sonlu yapılarla temsil eder43. Yeni bir delta eklendiğinde veya bitemporal zaman kapandığında, DRedMTL yalnızca etkilenen zaman pencerelerindeki dönemsel aralıkları günceller ve her zaman dilimini tek bir kez değerlendirerek OQ-023 performans kaybını engeller39.

## **PROJECT UPDATE**

### **1\. Key Decisions and Rationale**

* **WardedRewrite Sorgu Zamanı Dönüştürücüsünün Standartlaştırılması**: Çıkarım çekirdeğinde, ad-hoc conjunctive sorgular için varsayılan yöntem olarak WardedRewrite algoritması benimsenmiştir1. Bu karar, Korumalı Datalog± mantığındaki varoluşsal kuralların somutlaştırılması sırasında ortaya çıkan ardışık chase darboğazını sorgu zamanında paralel join işlemlerine kaydırarak OQ-023 riskini hafifletmektedir1.  
* **VSA İçin İki Tabanlı Spatter Kodlarının (BSC) Seçilmesi**: Hiperboyutlu hesaplama katmanında Holographic Reduced Representations (HRR) yerine Binary Spatter Codes (BSC) kullanılması kararlaştırılmıştır10. BSC, Fourier dönüşümleri gerektiren HRR mimarilerine kıyasla bit seviyesinde XOR işlemleriyle çalıştığı için bellek tüketimini ve işlemci gecikmesini minimize ederek tekil vektör temsil tavanına yaklaşan gürültü yönetimini daha verimli kılmaktadır10.  
* **DRedMTL Artımlı Zaman Çıkarım Motoru Entegrasyonu**: Zaman serisi içeren RDF-star verilerinde ve bitemporal defter güncellemelerinde yeniden hesaplama maliyetini düşürmek amacıyla sürekli zaman çıkarımları DRedMTL mimarisi üzerine yapılandırılmıştır43. Bu sayede, ekleme-öncelikli çıpa-delta defterindeki her yeni delta, sadece etkilenen dönemsel zaman aralıklarını artımlı olarak güncelleyecektir43.

### **2\. Substrate Conflicts and Resolutions**

* **gUFO İnanç Revizyonu ve TBox Çekirdek Büzülmesi Çelişkisi**: Sabitlenmiş altlıkta ML destekli alan katmanı için "önceliksiz inanç tabanı revizyonu" (non-prioritized belief-base revision) tanımlanmışken, C5 Ayrım Kuralı şema (TBox) düzeyindeki çelişkiler için kesin inanç revizyonu (kernel contraction) ve kural silme önermektedir33.  
  * *Çözüm*: Bu çelişki, iki aşamalı bir hiyerarşi ile çözülmüştür. Üst ontoloji düzeyindeki (\~100 sabit gUFO sınıfı) mantıksal kuralların tutarlılığı mutlak olduğundan, bu katmanda meydana gelecek kural çelişkileri kesi fonksiyonları (![][image26]) ile doğrudan çekirdek büzülmesine tabi tutulacaktır33. Makine öğrenmesiyle türetilen dinamik alan katmanındaki (ML domain layer) kavramsal çelişkiler ise paratutarlı izolasyona tabi tutulacak, yani inanç tabanından silinmeyecek ancak Dunn Dörtyüzlüsü'nde yüksek çelişki (![][image21]) puanıyla etiketlenecektir22.

### **3\. Open Questions**

* **Adım Dizinli Yinelemeli Dünyalarda DatalogMTL Karar Verilebilirliği**: RDF-star meta-ifadelerinin adım dizinli Kripke modelleri7 ile DatalogMTL'in rasyonel zaman çizgisi üzerindeki metrik operatörlerinin40 eş zamanlı kullanımı sırasında, çıkarım sürecinin decidability (karar verilebilirlik) sınırları henüz literatürde tam olarak formüle edilmemiştir.  
* **Dinamik Kural Ayrıştırıcıların Sentezi**: Çalışma zamanında homomorfik olarak ayrışamayan (non-decomposable) karmaşık kuralların, Eligible Propagation testini geçebilecek homomorfik alt kurallara dinamik olarak bölünüp bölünemeyeceği araştırılmaktadır17.

### **4\. Proposed ADR Entries**

#### **ADR-009: VSA Geri Getirmelerinde Zorunlu Sembolik Doğrulama**

* **Durum**: Önerildi  
* **Gerekçe**: Hiperboyutlu vektörlerin tekil vektör temsil tavanı nedeniyle yaşadığı bilgi kaybı ve gürültü artışı15.  
* **Karar**: VSA/HDC katmanından dönen tüm aday alt grafikler ve çıkarım yolları, belirlenimci Korumalı Datalog± motoru ve SHACL şemaları tarafından sembolik olarak yeniden doğrulandıktan sonra PCAA sertifikasına bağlanacaktır21.  
* **Sonuç**: Olasılıksal vektör hızlandırmasının performansı korunurken, hatalı veya eksik çıkarımların sisteme sızması engellenecektir.

#### **ADR-010: Ayrışamayan Kurallar İçin DW-SNE Fallback Aktivasyonu**

* **Durum**: Önerildi  
* **Gerekçe**: OQ-023 darboğazı kapsamında, homomorfik olarak ayrışamayan TGD'lerin dağıtık sistemlerde paralel olarak yürütülememesi2.  
* **Karar**: Mantıksal eniyileyici (logic optimizer) bir kural kümesinin homomorfik ayrışabilirliğini onaylayamazsa, çıkarım motoru otomatik olarak ardışık DW-SNE boru hattına geçiş yapacaktır17.  
* **Sonuç**: Sistem ölçeğindeki belirsiz yürütmeler engellenecek ve çıkarım doğruluğu güvence altına alınacaktır.

### **5\. Confidence Assessment**

* **Güven Derecesi**: 4.8 / 5.0  
* **En Zayıf Referans**: Clifford A. Pickover, 1991 (*Recursive Worlds*)8. Bu çalışma, yinelemeli yapılar için sezgisel bir tasarım sunsa da, modern anlamsal web standartları (RDF-star) ve biçimsel mantık teorileri düzeyinde matematiksel olarak temellendirilmemiştir. Platform, bu açığı kapatmak amacıyla yinelemeli dünyaları adım dizinli Kripke modelleri7 üzerinden matematiksel olarak güvence altına almaktadır.

#### **Alıntılanan çalışmalar**

> 1. A Datalog Rewriting Algorithm for Warded Ontologies \- IJCAI, [https://www.ijcai.org/proceedings/2025/0485.pdf](https://www.ijcai.org/proceedings/2025/0485.pdf)  
> 2. The Space-Efficient Core of Vadalog \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:2568901e-56c9-40f3-bb90-e4964e601411/files/sn009w3415](https://ora.ox.ac.uk/objects/uuid:2568901e-56c9-40f3-bb90-e4964e601411/files/sn009w3415)  
> 3. Reasoning in Warded Datalog+/- with Harmful Joins \- CEUR-WS.org, [https://ceur-ws.org/Vol-3194/paper35.pdf](https://ceur-ws.org/Vol-3194/paper35.pdf)  
> 4. On the Relationship between Shy and Warded Datalog+/- \- KR Proceedings, [https://proceedings.kr.org/2022/39/kr2022-0039-baldazzi-et-al.pdf](https://proceedings.kr.org/2022/39/kr2022-0039-baldazzi-et-al.pdf)  
> 5. The Space-Efficient Core of Vadalog \- arXiv, [https://arxiv.org/pdf/1809.05951](https://arxiv.org/pdf/1809.05951)  
> 6. The Vadalog System Datalog-based Reasoning for Knowledge Graphs \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613](https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613)  
> 7. Lars Birkedal \- DBLP, [https://dblp.org/pid/31/910](https://dblp.org/pid/31/910)  
> 8. Search Dr. Dobbs Journal Articles \- Jacob Filipp, [https://jacobfilipp.com/thedoctor-search/](https://jacobfilipp.com/thedoctor-search/)  
> 9. Beyond SPARQL under OWL 2 QL Entailment Regime: Rules to the Rescue \- IJCAI, [https://www.ijcai.org/Proceedings/15/Papers/424.pdf](https://www.ijcai.org/Proceedings/15/Papers/424.pdf)  
> 10. Vector Symbolic Open Source Information Discovery \- arXiv, [https://arxiv.org/html/2408.10734v1](https://arxiv.org/html/2408.10734v1)  
> 11. Symbolic Representation and Learning With Hyperdimensional Computing \- PMC, [https://pmc.ncbi.nlm.nih.gov/articles/PMC7805681/](https://pmc.ncbi.nlm.nih.gov/articles/PMC7805681/)  
> 12. Designing Vector-Symbolic Architectures for Biomedical Applications: Ten Tips and Common Pitfalls \- Preprints.org, [https://www.preprints.org/manuscript/202510.0117/v1/download](https://www.preprints.org/manuscript/202510.0117/v1/download)  
> 13. A novel Vector-Symbolic Architecture for graph encoding and its application to viral pangenome-based species classification | bioRxiv, [https://www.biorxiv.org/content/10.1101/2025.09.08.674958v1.full-text](https://www.biorxiv.org/content/10.1101/2025.09.08.674958v1.full-text)  
> 14. An Introduction to Vector Symbolic Architectures and Hyperdimensional Computing \- TU Chemnitz, [https://www.tu-chemnitz.de/etit/proaut/workshops\_tutorials/vsa\_ecai20/rsrc/vsa\_slides.pdf](https://www.tu-chemnitz.de/etit/proaut/workshops_tutorials/vsa_ecai20/rsrc/vsa_slides.pdf)  
> 15. CAPACITY ANALYSIS OF VECTOR SYMBOLIC ARCHITECTURES \- OpenReview, [https://openreview.net/pdf?id=6tazBqPem3](https://openreview.net/pdf?id=6tazBqPem3)  
> 16. A Survey on Hyperdimensional Computing aka Vector Symbolic Architectures, Part I: Models and Data Transformations \- Redwood Center for Theoretical Neuroscience, [https://redwood.berkeley.edu/wp-content/uploads/2022/11/2022\_CSUR\_survey\_HDCVSA\_part\_1.pdf](https://redwood.berkeley.edu/wp-content/uploads/2022/11/2022_CSUR_survey_HDCVSA_part_1.pdf)  
> 17. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- \- VLDB Endowment, [https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf](https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf)  
> 18. Research \- OSuite.ai, [https://ond.cc/research](https://ond.cc/research)  
> 19. PCAA: Proof-Carrying Agent Actions \- OSuite.ai, [https://ond.cc/research/pcaa](https://ond.cc/research/pcaa)  
> 20. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- ResearchGate, [https://www.researchgate.net/publication/325398723\_The\_Vadalog\_System\_Datalog-based\_Reasoning\_for\_Knowledge\_Graphs](https://www.researchgate.net/publication/325398723_The_Vadalog_System_Datalog-based_Reasoning_for_Knowledge_Graphs)  
> 21. Proof-Carrying Agent Actions: Model-Agnostic Runtime Governance for Heterogeneous Agent Systems \- arXiv, [https://arxiv.org/pdf/2606.04104](https://arxiv.org/pdf/2606.04104)  
> 22. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 23. Completeness Theorems for First-Order Logics of Formal Inconsistency \- cle.unicamp.br, [https://www.cle.unicamp.br/eprints/index.php/CLE\_e-Prints/article/download/936/784/1700](https://www.cle.unicamp.br/eprints/index.php/CLE_e-Prints/article/download/936/784/1700)  
> 24. (PDF) Logics of Formal Inconsistency \- ResearchGate, [https://www.researchgate.net/publication/227047567\_Logics\_of\_Formal\_Inconsistency](https://www.researchgate.net/publication/227047567_Logics_of_Formal_Inconsistency)  
> 25. CARNIELLI, W., CONIGLIO, M. Paraconsistent Logic: Consistency, Contradiction and Negation. Logic, Epistemology, and the Unity of Science Series. (New York: Springer, 2016\. ISSN: 2214-9775.) \- SciELO, [https://www.scielo.br/j/man/a/mSypfPB6HTsjs4NwCrxcV4N/?lang=en](https://www.scielo.br/j/man/a/mSypfPB6HTsjs4NwCrxcV4N/?lang=en)  
> 26. Jøsang's Opinion Triangle | Download Scientific Diagram \- ResearchGate, [https://www.researchgate.net/figure/Josangs-Opinion-Triangle\_fig3\_225758463](https://www.researchgate.net/figure/Josangs-Opinion-Triangle_fig3_225758463)  
> 27. fsad \- paraconsistency, [https://www.paraconsistency.org/18f-mike-dunn.html?](https://www.paraconsistency.org/18f-mike-dunn.html)  
> 28. Walter CARNIELLI | Senior Researcher | Logic \- ResearchGate, [https://www.researchgate.net/profile/Walter-Carnielli-2](https://www.researchgate.net/profile/Walter-Carnielli-2)  
> 29. Logics of Formal Inconsistency \- cle.unicamp.br, [https://www.cle.unicamp.br/eprints/index.php/CLE\_e-Prints/article/download/861/720/1573](https://www.cle.unicamp.br/eprints/index.php/CLE_e-Prints/article/download/861/720/1573)  
> 30. Subjective Logic: Audun Jøsang | PDF | Statistical Theory | Probability \- Scribd, [https://www.scribd.com/document/742398756/Artificial-Intelligence-Foundations-Theory-and-Algorithms-Audun-J%C3%B8sang-auth-Subjective-Logic-A-Formalism-for-Reasoning-Under-Uncertainty-Sp](https://www.scribd.com/document/742398756/Artificial-Intelligence-Foundations-Theory-and-Algorithms-Audun-J%C3%B8sang-auth-Subjective-Logic-A-Formalism-for-Reasoning-Under-Uncertainty-Sp)  
> 31. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 32. Chapter 8 Belief Revision \- ResearchGate, [https://www.researchgate.net/publication/251470845\_Chapter\_8\_Belief\_Revision](https://www.researchgate.net/publication/251470845_Chapter_8_Belief_Revision)  
> 33. View of Datalog+- Ontology Consolidation, [https://jair.org/index.php/jair/article/view/11019/26181](https://jair.org/index.php/jair/article/view/11019/26181)  
> 34. Department of Computer Science RR-14-04 A GENERAL FRAMEWORK FOR INCONSISTENCY-TOLERANT QUERY ANSWERING IN DATALOG+/Г, [https://www.cs.ox.ac.uk/files/6573/CS-RR-14-04.pdf](https://www.cs.ox.ac.uk/files/6573/CS-RR-14-04.pdf)  
> 35. A portion of the warded forest for the chase graph of rules in Example... \- ResearchGate, [https://www.researchgate.net/figure/A-portion-of-the-warded-forest-for-the-chase-graph-of-rules-in-Example-3-Solid-edges\_fig1\_325398723](https://www.researchgate.net/figure/A-portion-of-the-warded-forest-for-the-chase-graph-of-rules-in-Example-3-Solid-edges_fig1_325398723)  
> 36. Towards Hybrid Logic-based and Embedding-based Reasoning on Financial Knowledge Graphs \- CEUR-WS.org, [https://ceur-ws.org/Vol-3135/EcoFinKG\_2022\_paper8.pdf](https://ceur-ws.org/Vol-3135/EcoFinKG_2022_paper8.pdf)  
> 37. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/html/2607.13716v1](https://arxiv.org/html/2607.13716v1)  
> 38. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- (extended abstract) \- CEUR-WS.org, [https://ceur-ws.org/Vol-4182/paper62.pdf](https://ceur-ws.org/Vol-4182/paper62.pdf)  
> 39. Practical Reasoning in DatalogMTL | Theory and Practice of Logic Programming, [https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/practical-reasoning-in-datalogmtl/3B76C4CD911796E9673A1D0DA6F44313](https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/practical-reasoning-in-datalogmtl/3B76C4CD911796E9673A1D0DA6F44313)  
> 40. Goal-Driven Reasoning in DatalogMTL with Magic Sets \- arXiv, [https://arxiv.org/html/2412.07259v5](https://arxiv.org/html/2412.07259v5)  
> 41. DatalogMTL: Computational Complexity and Expressive Power \- IJCAI, [https://www.ijcai.org/proceedings/2019/0261.pdf](https://www.ijcai.org/proceedings/2019/0261.pdf)  
> 42. Reasoning About Time in DatalogMTL: Course Notes \- DROPS, [https://drops.dagstuhl.de/storage/01oasics/oasics-vol138-rw2024+rw2025/OASIcs.RW.2024-2025.9/OASIcs.RW.2024-2025.9.pdf](https://drops.dagstuhl.de/storage/01oasics/oasics-vol138-rw2024+rw2025/OASIcs.RW.2024-2025.9/OASIcs.RW.2024-2025.9.pdf)  
> 43. Incremental Maintenance of DatalogMTL Materialisations \- AAAI Publications, [https://ojs.aaai.org/index.php/AAAI/article/view/39025/42987](https://ojs.aaai.org/index.php/AAAI/article/view/39025/42987)  
> 44. Practical Reasoning in DatalogMTL \- arXiv, [https://arxiv.org/pdf/2401.02869](https://arxiv.org/pdf/2401.02869)




---

## BIBLE INTEGRATION RECORD (2026-07-22, v0.5.4)

Integrated into COMPANY_BIBLE.md v0.5.4 → **ADR-033** (VSA-accelerated Warded Datalog± + WardedRewrite + Binary Spatter Codes + mandatory symbolic re-verification) and contributes to **ADR-034** (Eligible-Propagation/DW-SNE) + **ADR-035** (DRedMTL). Doc's self-proposed ADR-009/010 renumbered (both already taken in the Bible). Weakest cite (Pickover 1991 Recursive Worlds) logged to R-4; re-grounded on step-indexed Kripke models. Opened OQ-028.
