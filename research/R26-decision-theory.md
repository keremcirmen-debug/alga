# **Evrensel Karar Zekası Platformu için Karar Teorisi ve Karar Katmanı Mimarisi: Alt Yapı Uyum Kararı ve Faz 5 Tasarım Raporu**

## **Karar Yol Ayrımı ve Tercih Gerekçesi: Bütünleşik Karar Ara Temsili (Decision IR) ve Dağıtık Bağdaştırıcılar Karşılaştırması (OQ-033)**

Evrensel Karar Zekası Platformu’nun Faz 5 (Karar Katmanı) tasarımı, mimari bütünlüğü doğrudan belirleyen kritik bir yol ayrımının (OQ-033) çözülmesini gerektirmektedir. Soru şudur: Tahminleme, simülasyon, matematiksel optimizasyon, çok amaçlı karar analizi ve oyun teorisi gibi tüm Faz 5 karar motorları, monoton ve değişmez kayıt sisteminden tek bir seferde izdüşürülerek elde edilen tek, çözücüden bağımsız bir "Karar Ara Temsili" (Decision IR: amaçlar, karar değişkenleri, eylemler, belirsizlikler, kısıtlar ve fayda fonksiyonları) üzerinden mi derlenmelidir; yoksa her bir uzmanlaşmış karar motoru, ortak bir ara temsil olmaksızın kendi özel izdüşüm mantığını ve veri bağdaştırıcısını mı kullanmalıdır?  
Bu yol ayrımını değerlendirmek için, platformun Phases 1-4 boyunca doğrulanmış iki imza meta-örüntüsü temel alınmalıdır. Birinci imza meta-örüntüsü olan "olasılıksallığı sarmalayan belirlenimcilik", platformun merkezinde yer alan tümdengelimsel omurganın (Datalog, SHACL, Lean), çeperdeki olasılıksal ve istatistiksel organları (simülasyon, tahminleme, oyun teorisi motorları) denetlemesini ve tüm geçişlerin Kanıt-Taşıyan Ajan Eylemleri (PCAA) ve Kanonik Eylem Değer Değerlendirmesi (CAVA) sertifikalarıyla mühürlenmesini şart koşar1. İkinci imza meta-örüntüsü olan "monoton kayıttan yabancı bir hesaplama rejimi için dışarıya izdüşüm alma" örüntüsü ise ağır hesaplama süreçlerinin asla doğrudan ana kayıt üzerinde değil, kayıttan türetilmiş geçici (transient) izdüşümler üzerinde çalıştırılmasını ve sonuçların sertifikalandırılarak yeni bir durum ardılı olarak monoton kayda mühürlenmesini öngörür3.  
Dağıtık bağdaştırıcılar (federated adapters) yaklaşımı, her bir motorun kayıt sisteminden bağımsız ve ad-hoc sorgularla kendi veri modellerini çekmesine izin verir. Ancak bu yaklaşım, platformun imza meta-örüntülerini ve güvenlik garantilerini sistematik olarak ihlal etmektedir. Her motorun kendi izdüşümünü oluşturması, denetlenebilirlik sınırlarını belirsizleştirmekte, kanıt ağacı (provenance tree) bütünlüğünü bozmakta ve her karar motoru için ayrı ayrı veri doğrulama katmanlarının yazılmasını gerektirmektedir. En önemlisi, karmaşık optimizasyon ve oyun teorisi modellerinin monoton kayıt üzerindeki hangi verilere dayanarak inşa edildiğinin matematiksel kanıtı (provenance) kaybolmaktadır.  
Buna karşın, bütünleşik bir Karar Ara Temsili (Decision IR) yaklaşımı, tüm karar problemlerini tek bir kanonik veri yapısı üzerinde standartlaştırır. Bu yaklaşım, Julia ekosistemindeki matematiksel optimizasyon çözücülerinin ortak arayüzü olan MathOptInterface standardından ilham almaktadır5. MathOptInterface, matematiksel optimizasyon modellerini "fonksiyonlar" ve "kümeler" (functions and sets) birleşimi olarak ifade ederek, karmaşık tamsayılı programlamadan semidefinite programlamaya kadar uzanan geniş bir yelpazeyi tek bir soyut veri yapısında birleştirebileceğini kanıtlamıştır6. Karar Katmanı için tasarlanan Decision IR, bu standardı sadece optimizasyon ile sınırlı kalmayacak şekilde genişleterek; belirsizlik kümelerini, Subjective Logic inanç kütlelerini, çok kriterli fayda metriklerini ve oyun teorisi ödemeler (payoff) matrislerini kapsayacak bir üst küme haline getirir.  
Decision IR kullanılarak, monoton kayıttan tek bir tutarlı alt-grafik halinde izdüşüm alınır. Bu alt-grafik, Datalog ve SHACL kuralları ile şema seviyesinde doğrulanır, CAVA protokolü ile sertifikalandırılır ve ardından ilgili harici çözücünün (MILP çözücüler, Monte Carlo simülatörleri veya Nash denge bulucular) anlamsal diline otomatik köprüleme (rewriting/bridging) mekanizmalarıyla dönüştürülür6.  
Aşağıdaki tabloda, her iki mimari yaklaşım arasındaki nitel ve nicel farklar ayrıntılı olarak karşılaştırılmıştır.

| Değerlendirme Kriterleri | Dağıtık Bağdaştırıcılar (Bespoke Adapters) | Bütünleşik Karar Ara Temsili (Unified Decision IR) |
| :---- | :---- | :---- |
| **Denetlenebilirlik ve Doğrulanabilirlik** | Düşük; her motorun veri çevrim süreci opak olup bağımsız kanıt üretimi zordur. | En Üst Düzeyde; tümdengelimsel spine, IR nesnesini çözücüye gönderilmeden önce tamamen denetleyebilir. |
| **Veri Uyuşmazlığı (Impedance Mismatch) Yönetimi** | Çözücü seviyesinde ad-hoc yamalar gerektirir, bu da kod tekrarına ve kararsızlığa yol açar. | Fonksiyon ve küme eşleştirmeleri üzerinden otomatik köprüleme (bridging) kuralları ile sistematik olarak yönetilir6. |
| **Monoton Kayıt Entegrasyonu** | Her motor monoton kayıt üzerinde tekrarlı okumalar yapar, bitemporal bütünlüğü zorlar. | Tek bir bitemporal anlık görüntü (snapshot) üzerinden temiz ve izole bir geçici alt-grafik izdüşümü alınır. |
| **Sertifikasyon Kolaylığı** | Her motor için ayrı PCAA/CAVA zarflayıcıları tasarlanmalıdır, bu da hata payını artırır1. | Giriş ve çıkış kanalları tek bir IR nesnesi üzerinden standardize edildiği için tek bir sertifika şeması yeterlidir. |
| **Ölçeklenebilirlik (OQ-032 Riski)** | Kontrolsüz sorgular nedeniyle ata kümesinin (ancestor set) sınırsız büyüme riski çok yüksektir9. | İzdüşüm aşamasında karar-uygunluğu temelinde kırpma (gamma-pruning) algoritmaları doğrudan uygulanabilir10. |

**Karar ve Hüküm:** Karar Katmanı tasarımı için **Bütünleşik Karar Ara Temsili (Decision IR)** mimarisi kesin olarak seçilmiştir. Bu karar, platformun "olasılıksallığı sarmalayan belirlenimcilik" ve "yabancı hesaplama rejimleri için dışarıya izdüşüm alma" temel ilkelerinin korunmasını sağlar. Bu mimari karar doğrultusunda, Faz 5 kapsamında geliştirilecek tüm alt karar motorları (R27-R32 tahminleme, optimizasyon, simülasyon ve oyun teorisi motorları), monoton kayda doğrudan erişim yetkisine sahip olmayacaktır; bunun yerine, Decision IR şemasına uygun olarak üretilmiş geçici alt-grafikler üzerinde çalışacak şekilde tasarlanacaklardır.

## **Alt Yapı Üzerinde Fayda ve Tercih Temsili: gUFO ve Belirsizlik Entegrasyonu**

Karar Katmanındaki en kritik gereksinimlerden biri, öznel ve dinamik olan fayda (utility) ve tercih (preference) kavramlarının, monoton ve hiçbir şekilde mutasyona uğramayan alt kayıt sisteminde nasıl temsil edileceğidir. Platformun temel üst ontolojisi olan gUFO (OWL 2 DL) ve UFO-L11, bu temsili nesneleştirmek (reification) için gerekli formal araçları sunar.

### **gUFO ve UFO-L Üzerinde Fayda Modellemesi**

Klasik mikroekonomik yaklaşımların aksine, karar vericinin fayda ve tercihleri sabit, nesnel ve statik skalerler değildir4. gUFO anlamsal çerçevesinde fayda değerlendirmesi, bir gufo:Aspect (özellikle de tek bir bireye bağlı olan gufo:IntrinsicAspect) olarak kabul edilir12. Bir karar vericinin (ValueBeholder), bir karar alternatifine veya olası bir gelecek senaryosuna (ValueBearer veya ValueExperience) atfettiği değer, monoton ledger üzerinde bir ValueAscription (Değer Atfetme) ilişkisel momenti ile kurulur4.  
Bu değer atfı, nesnel gerçekliğin bir mutasyonu değil, karar vericinin zihinsel dünyasının monoton kayda yansıyan bir yansımasıdır. Değerlerin ve tercihlerin zaman içindeki değişimi, geçmiş verilerin üzerine yazılmasıyla değil, bitemporal Anchor+Delta yapısında yeni bir gufo:Situation (durum) ve bu duruma bağlı yeni bir gufo:QualityValueAttributionSituation (Nitelik Değeri Atıf Durumu) nesnesinin eklenmesiyle bitemporal olarak izlenir12.

### **Dunn’ın Görüş Dörtyüzlüsü (Opinion Tetrahedron) ile Belirsizlik Yönetimi**

Platform, karar alternatiflerinin faydalarını belirlerken kesin (crisp) skaler sayılar yerine, karar vericinin veya tahmin motorlarının maruz kaldığı bilgi eksikliğini, çelişkili kanıtları ve belirsizlikleri koruyan zengin bir temsil kullanır. Bu doğrultuda, Evrensel Kanıt-Taşıyan Öznel Mantık (EBSL) ile Dunn’ın Görüş Dörtyüzlüsü (Opinion Tetrahedron) bütünleştirilmiştir17.  
Dunn’ın Görüş Dörtyüzlüsü, Belnap-Dunn 4-değerli paraconsistent mantığının (![][image1]) olasılıksal bir uzantısıdır17. Karar Katmanındaki her bir tercih ve fayda atfı, skaler bir sayı yerine dörtyüzlü üzerindeki barycentric koordinatlarla ifade edilen bir ![][image2] görüşü olarak temsil edilir20:  
![][image3]  
Bu koordinat sisteminde elemanlar şu anlamlara gelir:

* ![][image4]: Tercih edilen alternatifin amaca uygunluğuna yönelik inanç derecesi (belief)22.  
* ![][image5]: Alternatifin amaca uygun olmadığına, yani riskli veya olumsuz olduğuna yönelik inanç derecesi (disbelief)22.  
* ![][image6]: Alternatif hakkında hiçbir bilginin bulunmadığı, yani mutlak cehalet/belirsizlik derecesi (uncertainty/ignorance)22.  
* ![][image7]: Alternatif hakkında birbiriyle tamamen çelişen, uyuşmaz kanıtların varlık derecesi (conflict/contradiction)17.

Bu dörtyüzlü geometrisinin koruduğu yapısal değişmez (invariant) şudur20:  
![][image8]  
Eğer çözücü bir fayda beklentisi hesaplamak isterse, bu çok boyutlu görüşü skaler bir beklenen değere (![][image9]) izdüşürür. EBSL entegrasyonu sayesinde, ![][image10] baz oranı (base-rate) da hesaba katılarak beklenen fayda şu şekilde formüle edilir22:  
![][image11]  
Burada çelişki (![][image12]) ve belirsizlik (![][image13]), karar vericinin risk karşısındaki tutumuna göre (risk-seeking veya risk-averse) beklenen fayda fonksiyonunu dinamik olarak aşağı veya yukarı bükebilir24.

### **Tercihlerin Yönetimi, Revizyonu ve C5 Ayrım Kuralı**

Kullanıcıların veya organizasyonların tercihleri zamanla değişebilir veya birbiriyle çelişebilir. Tercih tabanının revizyonu, monoton alt yapıda önceliklendirilmemiş inanç tabanı revizyonu (non-prioritized belief-base revision) ilkelerine göre yürütülür26. Bir tercih çelişkisi ortaya çıktığında, platformun alt katmanında settled (kesinleşmiş) olan **C5 Ayrım Kuralı (C5 Separation Rule)** devreye girer:

* **Şema (TBox) Düzeyinde Çelişki:** Eğer yeni tanımlanan bir tercih kuralı, üst ontolojideki (gUFO/UFO-L) aksiyomlarla veya mantıksal transaktivite kurallarıyla çelişiyorsa, bu durum bir şema tutarsızlığıdır. Bu durumda, inanç revizyonu (belirlenimci omurgada çekirdek büzülmesi \- kernel contraction) tetiklenir ve çelişkili kural elenerek tutarlılık şema seviyesinde korunur.  
* **Olgu (ABox) Düzeyinde Çelişki:** Eğer iki farklı paydaş veya veri kaynağı, aynı karar alternatifi için taban tabana zıt fayda değerleri atfetmişse (örneğin bir alternatif için hem çok yüksek başarı hem de çok yüksek başarısızlık delili varsa), bu durum paraconsistent olarak izole edilir. Bilgi tabanı çökertilmez (mantıksal patlama \- Explosion önlenir)18. Bu iki çelişkili girdi, Dunn'ın Görüş Dörtyüzlüsündeki çelişki (![][image12]) parametresine yüksek bir kütle atanarak paraconsistent biçimde temsil edilir17.

### **LET (Evidence and Truth Logics) ile Klasik Karar Kapısı**

Geleneksel optimizasyon motorları (örneğin MILP veya doğrusal programlama araçları) paraconsistent değerlerle doğrudan çalışamaz. Bu engeli aşmak için Karar Katmanı, Kanıt ve Gerçek Mantıkları (Logics of Evidence and Truth \- LET) tabanlı bir derleme kapısı barındırır28.  
LET mantıklarındaki ![][image14] operatörü, ![][image15] önermesi hakkındaki kanıtın klasik ve güvenilir (reliable/conclusive) olduğunu doğrular29. Eğer tümdengelimsel omurga, ilgili fayda atfı için ![][image16] kanıtını kanıtlarsa (yani belirsizlik ![][image17] ve çelişki ![][image18] ise), bu alternatif klasik Savage-tarzı beklenen fayda maksimizasyonu hesaplamalarına dahil edilir31.  
Eğer ![][image16] doğrulaması başarısız olursa, alternatif otomatik olarak paraconsistent çok kriterli karar analizi (MCDA) çözücülerine veya Subjective Logic tabanlı tercih birleştirme (preference fusion) motorlarına yönlendirilir23.

## **Kontrol Omurgası Olarak Bilginin Değeri (VoI), Hesaplamanın Değeri (VoC) ve Deneyin Değeri (VoE)**

Karar Katmanı, platformun altındaki akıl yürütme çekirdeğinin (Reasoning Kernel) ne zaman, hangi derinlikte ve hangi maliyet sınırları dahilinde çalıştırılacağını belirleyen üst düzey kontrol omurgasını (control spine) oluşturur. Bu omurga, R18’deki Öznel Mükemmel Bilgi Değeri (Subjective Value of Perfect Information \- S-VoPI) formülasyonunu temel alarak genişletir ve rasyonel meta-akıl yürütme (rational metareasoning) teorisi üzerine inşa eder34.

### **Bilgi, Hesaplama ve Deney Değerinin Genelleştirilmesi**

Platform, karar alternatiflerini doğrudan değerlendirmek yerine, "düşünmenin" veya "bilgi toplamanın" sisteme getireceği marjinal faydayı hesaplar9. Bu bağlamda, Hesaplamanın Değeri (![][image19]), karar vericinin nihai karar kalitesinde yapacağı beklenen iyileşme ile bu hesaplamanın sisteme getireceği gecikme, işlemci maliyeti veya token bütçesi cinsinden maliyet arasındaki ödünleşimi yönetir35.  
Bir ![][image20] inanç durumunda (belief state) gerçekleştirilecek bir ![][image12] hesaplama eylemi (örneğin bir nedensel sorgu, monte carlo simülasyonu veya tahmin algoritması çalıştırılması) için ![][image21] değeri şu şekilde genelleştirilir35:  
![][image22]  
Burada:

* ![][image23]: Fiziksel dünyada alınabilecek olası eylemler kümesini36,  
* ![][image24]: Gerçekleştirilen ![][image12] hesaplama eyleminin, mevcut ![][image20] inanç durumunu yeni bir ![][image25] inanç durumuna dönüştürme olasılık dağılımını (transition model)34,  
* ![][image26]: ![][image27] dünya durumunda ![][image10] eyleminin getireceği çok kriterli fayda değerini,  
* ![][image28]: ![][image12] hesaplamasının sisteme yüklediği anlamsal hesaplama maliyetini (latency/token/CPU cost) ifade eder35.

Aynı şekilde, harici veri kaynaklarından anlık bilgi çekme kararı Bilginin Değeri (![][image29]), platformun kendi çeperindeki duyusal veya fiziksel testleri tetikleme kararı ise Deneyin Değeri (![][image30]) çerçevesinde değerlendirilir9. Eğer aday hesaplama eylemlerinin tamamı için ![][image31] ise, sistem daha fazla "düşünmeyi" veya "sorgulamayı" durdurur, deliberasyonu sonlandırır ve mevcut inanç durumundaki en iyi fiziksel eylemi (![][image32]) yürütür34.

### **Ölçeklenebilirlik Risklerinin Yönetimi: OQ-023 ve OQ-032 Entegrasyonu**

Bu kontrol omurgası, alt yapının settled katmanlarından devralınan iki temel ölçeklenebilirlik riskini doğrudan yönetmek ve sınırlandırmak zorundadır:

* **OQ-023 Riski (Anlamsal Akıl Yürütme Sınırı):** Korumalı Datalog± (Warded Datalog±) üzerindeki tümdengelimsel çıkarım ve inanç revizyonu süreçleri, yalnızca homomorfik olarak ayrıştırılabilen (homomorphically decomposable) kural kümeleri için paralel olarak çalıştırılabilir39. Ayrıştırılamayan karmaşık mantıksal kurallar, işlemciyi ardışık (sequential) çalışmaya zorlar. Bu durum, anlamsal çıkarım sırasında işlem süresinin kontrolsüz uzamasına yol açar.  
* **OQ-032 Riski (Nedensel İzdüşüm Sınır Sorunu):** Nedensel İzdüşüm Katmanında do-calculus graf cerrahisi yürütülürken, analiz edilen geçici alt-grafiğin "birkaç yüz düğümle sınırlı kalacağı" varsayımı yapılan stres testleriyle çürütülmüştür9. Gerçekte, nedensel sorgunun etki alanı (ancestor set), seyrek grafiklerin bile yaklaşık ![][image33]'sini içine alacak şekilde kontrolsüz biçimde büyümektedir.

Bu iki yapısal riski engellemek için Karar Katmanı, ara temsil (Decision IR) seviyesinde çalışan ve R18/APOHA protokollerinden türetilen **karar-uygunluğu temelinde gamma-kırpması (decision-relevance gamma-pruning)** tekniğini bir yapısal değişmez (invariant) olarak devreye sokar10.  
Sistem, bitemporal kayıttan geçici bir alt-grafik izdüşürürken, her bir düğümün karar üzerindeki marjinal etkisini ( causal leverage / shadow price ) analiz eder10. Bir ![][image34] düğümünün monoton kayıttan geçici izdüşüm grafiğine dahil edilmesi için, o düğüme dair bilginin beklenen fayda üzerindeki etkisi, dinamik olarak hesaplanan bir ![][image35] eşik değerinden büyük olmalıdır10:  
![][image36]  
Bu ![][image35] eşik değeri, platformun o anki bütçe sınırlarına ve hesaplama maliyetine göre dinamik olarak ayarlanır:  
![][image37]  
Burada ![][image38] bir ölçekleme sabiti, ![][image28] ise OQ-023 sequential darboğazının sisteme bindirdiği anlık hesaplama maliyetidir. Fayda görüşünün varyansı (![][image39]) yüksek olduğunda (yani sistem kararsız ve çelişkili olduğunda), daha fazla düğümün incelenmesine izin vermek için ![][image35] düşürülür. Ancak bütçe daraldıkça ve hesaplama maliyeti arttıkça ![][image35] yükseltilerek izdüşüm grafiği agresif bir şekilde kırpılır.  
Bu sayede, Nedensel İzdüşüm Katmanına gönderilen alt-grafik her zaman belirlenen bir sınırda (![][image40]) tutulur ve OQ-032’nin getirdiği sınırsız grafik büyümesi riski kesin olarak bertaraf edilir.

## **Dört Katmanlı Model Altında Kararlar: Durum ve Provenance Kaydı**

Evrensel Karar Zekası Platformu’nda bir kararın alınması, hiçbir şekilde veritabanında bir güncelleme (update) veya silme (deletion) işlemi tetiklemez. Platformun değişmez ve monoton yapısını korumak adına, karar süreci bütünüyle gUFO’nun durum ve olay ontolojisi çerçevesinde modellenir3.

### **Bir gufo:Situation Successor Olarak Karar Nesnesi**

Bir karar eylemi, DECISION katmanına ait birinci sınıf (first-class) bir nesnedir. Karar süreci şu şekilde kayıt altına alınır:

> 1. Karar öncesindeki mevcut dünya koşulları ve bilgi düzeyi bir öncül durum (gufo:Situation) olarak monoton ledger üzerinde mühürlenir3.  
> 2. Karar vericinin tercihi ve eyleme geçme kararı bir gufo:Event (özellikle karar vericinin amacını/niyetini gerçekleştiren bir gufo:Action) olarak kayda geçer3.  
> 3. Bu eylemin sonucunda ortaya çıkan yeni dünya durumu veya simüle edilen gelecek durumu, öncül durumun bir ardılı (gufo:Situation successor) olarak monoton kayda eklenir3. Bitemporal Anchor+Delta yapısı sayesinde eski durum fiziksel olarak asla silinmez; işlem zamanı (transaction-time) kapatılarak tarihsel arşivdeki yerini alır.

### **Karar Kanıt Ağacı (Decision Provenance Proof Tree) Yapısı**

Alınan her kararın arkasındaki rasyonel gerekçelerin, yasal mevzuata uyumun ve anlamsal çıkarımların geriye dönük olarak denetlenebilmesi için, karar nesnesiyle birlikte bir **Karar Kanıt Ağacı (Decision Provenance Proof Tree)** monoton Merkle-DAG yapısında saklanır1. Bu kanıt ağacı, şu bileşenleri kriptografik olarak birbirine bağlar:

* **Tümdengelimsel Kanıtlar:** Korumalı Datalog± chase algoritmasının çalışmasıyla türetilen ve kararın verilmesi için gerekli ön şartların (pre-conditions) ve SHACL kısıtlarının tam olarak sağlandığını gösteren mantıksal kanıt ağacı (proof tree)39.  
* **Nedensel Doğrulama Sertifikaları:** Nedensel İzdüşüm Katmanından dönen, do-calculus ameliyatı ve 3 adımlı sembolik karşıolgusal (counterfactual) çıkarım adımlarının sonuçlarını içeren kriptografik sertifikalar.  
* **Bimodal Çözücü Çıktıları:** Zor alt problemlerin devredildiği SMT/Z3 veya ASP/clingo çözücülerinin ürettiği ve kısıtların sağlandığını matematiksel olarak ispatlayan sertifikalı önermeler.  
* **PCAA ve CAVA Yönetişim Sertifikaları:** Kararın, değiştirilebilir doğal dil komutlarına veya opak LLM çıktılarına değil, doğrudan karar sonucunun kanonik izdüşümüne kriptografik olarak bağlandığını ispatlayan Proof-Carrying Agent Actions (PCAA) sertifikası1.

Kriptografik olarak imzalanmış bu bütünleşik kanıt paketi, monoton ledger üzerinde değişmez bir kanıt düğümü olarak mühürlenir. Böylece, "Sistem neden bu kararı verdi?" sorusu, geriye dönük olarak tek bir veri bitinin bile mutasyona uğramadığı matematiksel bir kesinlikle yanıtlanabilir.

## **Ardışık Kararlar ve Otonomi Döngüsü: Özyinelemeli Dünyalar**

Ardışık karar alma süreçlerinde platform, tek adımlı kararların ötesine geçerek dinamik, zamanla gelişen ve kısmi gözlemlenebilirliğe sahip otonomi döngülerini yönetir.

### **Özyinelemeli Dünyalar Üzerinde POMDP Modellemesi**

Zaman içindeki ardışık kararlar, Özyinelemeli Dünyalar (Recursive Worlds) modeli üzerinde bir Kısmi Gözlemlenebilir Markov Karar Süreci (POMDP) olarak formüle edilir9. Zaman boyutunun yoğun ve metrik yapısı, monoton alt yapıda yer alan DatalogMTL motoru tarafından yönetilir41.  
Karar Katmanı, gelecekteki olası durum geçişlerini ve gözlem uzaylarını simüle etmek için VOIMCP (Value of Information Monte Carlo Planning) algoritmasını kullanır9. VOIMCP, gözlem uzayının çok büyük olduğu durumlarda, her bir gözlemin getireceği Bilginin Değeri’ni (VoI) anlık olarak hesaplar; eğer bir gözlemin o andaki bilgi değeri düşükse, o gözlem dalını ağaçtan dinamik olarak budayarak hesaplama karmaşıklığını kontrol altında tutar9.

### **Kademeli Otonomi Geçitleri ve Reddet ve Açıkla (Refuse-and-Explain) Kuralı**

Platform, insan ile otonom sistem arasındaki yetki paylaşımını dinamik olarak yönetmek amacıyla kademeli otonomi geçitleri (progressive autonomy gating) barındırır. Bu sistem, kararın alınacağı ortamdaki belirsizliğin ve çelişkinin derecesine göre yetkiyi otonom olarak kullanır veya insana devreder. Bu süreç, **Reddet ve Açıkla (Refuse-and-Explain)** kuralı ile yönetilir14:  
Sistem, karar alternatifi ![][image32] için Dunn’ın Görüş Dörtyüzlüsünden türetilen belirsizlik (![][image13]) ve çelişki (![][image12]) koordinatlarını önceden belirlenmiş eşik değerlerle karşılaştırır17:  
![][image41]  
Eğer karar durumuna dair hesaplanan değerler bu sınırları aşarsa:  
![][image42]  
Otonomi döngüsü şu adımları izler:

> 1. **Kararı Reddet:** Otonom karar alma süreci derhal askıya alınır, PCAA eylem yetkisi kilitlenir ve fiziksel dünyada hiçbir işlem yürütülmez1.  
> 2. **Açıklama Üret:** Belirlenimci omurgadaki warded Datalog± kanıt ağacı geriye doğru taranarak, belirsizliğe yol açan eksik veriler (örneğin ![][image16] operatörünün doğrulanamadığı alanlar) veya çelişkiye yol açan uyuşmaz kurallar tespit edilir30.  
> 3. **Arayüze Sun:** Tespit edilen bu anlamsal engeller ve çelişkili çıkarımlar, insan karar vericiye anlamsal bir gerekçe raporu olarak sunulur. Böylece insan operatör, hangi bilginin eksik olduğunu veya hangi kuralların çeliştiğini net bir şekilde görerek karara müdahale edebilir.

### **Sınırlı Rasyonellik ve Satisficing (Kanaatkarlık) Entegrasyonu**

Klasik otonom sistemlerin aksine platform, sınırlı rasyonelliği (bounded rationality) bir sistem hatası olarak değil, tasarımın birinci sınıf bir kısıtı olarak kabul eder34. Algoritmik arama süreçlerinde, sonsuz bir vadede küresel optimumu aramak yerine, Herbert Simon'ın satisficing (kanaatkarlık) ilkesi uygulanır44.  
Eğer bir karar alternatifinin beklenen fayda değeri, hedeflenen asgari tatmin eşiğini (![][image43]) sağlıyorsa, arama ağacı derinleştirmesi derhal sonlandırılır:  
![][image44]  
Bu yaklaşım, OQ-023 anlamsal sequential işlem yükünün ve bütçe sınırlarının getirdiği zaman baskısı altında, sistemin her zaman makul ve çalıştırılabilir bir kararı zamanında üretebilmesini garantiler.

## **Normatif, Betimsel ve Kuralcı (Prescriptive) Yaklaşımların Ayrımı**

Karar Katmanı, rasyonel karar teorisi ile gerçek insan ve organizasyon davranışları arasındaki makası yönetebilmek için üç temel yaklaşımı birbirinden kesin sınırlarla ayırır.

### **1\. Normatif Yaklaşım: Rasyonel Sistem-2 Karar Teorisi**

Platformun rasyonel danışmanlık yapan iç çekirdeği tamamen normatiftir45. Karar motorları, tüm verilerin eksiksiz ve çelişkisiz olduğu ideal senaryolarda Savage-tarzı Öznel Beklenen Fayda (Subjective Expected Utility \- SEU) maksimizasyonunu hedefleyecek şekilde çalışır32.  
Bu analiz, dual-process (çift süreçli) bilişsel yapının System-2 (rasyonel/mantıksal) bacağını temsil eder ve anlamsal ontolojide gufo:RationalValueAscription (RVA) olayları üzerinden yürütülür44. Normatif katman, kişisel veya kurumsal duygulardan, bilişsel illüzyonlardan ve kısa vadeli panik durumlarından tamamen arındırılmış, matematiksel olarak optimize edilmiş "olması gereken" karar patikasını hesaplar25.

### **2\. Betimsel (Descriptive) Yaklaşım: İnsan ve Organizasyon Davranışlarının Modellenmesi**

Platform, kendi rasyonel normatif kurallarını insana zorla dayatmaz25. İnsanların ve organizasyonların karar alırken sistematik hatalar ve bilişsel sapmalar (biases) gösterdiğini kabul eder25.  
Ancak platform, bu sapmaları kendi karar algoritmasına entegre etmek yerine, bunları *dünyaya dair nesnel veriler* (ABox olguları) olarak modelinde saklar25.  
Bu betimsel analiz, dual-process yapının System-1 (sezgisel/duygusal) bacağını temsil eder ve anlamsal olarak gufo:PsychologicalValueAscription (PVA) olayları üzerinden monoton kayda işlenir44. İnsan karar vericilerin davranışlarını öngörebilmek için, Kümülatif Beklenti Teorisi (Cumulative Prospect Theory \- CPT) parametreleri veri olarak kullanılır25:

* **Referans Noktasına Bağımlılık (Reference Dependence):** Karar vericilerin sonuçları mutlak fayda yerine, kendi belirledikleri öznel bir referans noktasına göre kazanç veya kayıp olarak değerlendirdiği modellenir25.  
* **Kayıptan Kaçınma (Loss Aversion):** İnsanlar için bir kayıptan duyulan acının, aynı büyüklükteki bir kazancın getirdiği mutluluktan ortalama iki kat daha fazla olduğu (kayıp eğrisinin daha dik olduğu) gerçeği hesaplamalara veri olarak yansıtılır25.  
* **Doğrusal Olmayan Olasılık Bükülmesi (Probability Weighting):** Karar vericilerin, çok düşük olasılıklı uç olayları aşırı önemsediği, yüksek olasılıklı kesin olayları ise hafife aldığı gerçeği CPT bükme fonksiyonlarıyla simüle edilir25.

### **3\. Kuralcı (Prescriptive) Yaklaşım: Pratik ve Güvenli Karar Desteği**

Kuralcı yaklaşım, normatif ideal ile betimsel gerçeklik arasında güvenli bir köprü kurar45. Platform, normatif olarak hesapladığı en rasyonel karar patikasını, insanın betimsel sapmalarını (örneğin kayıptan kaçınma eğilimlerini) hesaba katarak sunar25.  
Kuralcı arayüz, insan karar vericiyi rasyonel yöne sevk etmek için çerçeveleme (framing) teknikleri ve dürtme (nudging) stratejileri geliştirir25. Bu sayede, kararın pratik uygulanabilirliği artırılırken, insanın bilişsel sapmalarının sistemi tehlikeli ve rasyonellik dışı kararlara sürüklemesi engellenmiş olur25.

## **Karar Yol Ayrımının R27-R32 Karar Motorları Üzerindeki Yapısal Zorunlulukları**

Karar Katmanında **Bütünleşik Karar Ara Temsili (Decision IR)** mimarisinin seçilmiş olması, bu katmanın çeperinde yer alan ve Faz 5 kapsamında geliştirilecek olan tüm alt karar motorlarına (R27-R32) son derece sıkı mimari kısıtlar ve yapısal tasarım zorunlulukları dayatmaktadır. Hiçbir alt motor bu kuralların dışına çıkamaz.

* **R27 (Tahminleme Motoru):** Tahmin motoru, monoton kayda doğrudan SQL veya SPARQL benzeri ham sorgular atamaz. Çıktılarını doğrudan skaler olasılıklar olarak üretemez. Ürettiği tüm gelecek senaryosu tahminlerini, Decision IR’ın belirsizlik şemasına uygun olarak EBSL inanç kütlelerine (![][image45]) dönüştürmek ve Dunn’ın Görüş Dörtyüzlüsü formatında ambalajlamak zorundadır20.  
* **R28 (Simülasyon Motoru):** Monte Carlo ve sürekli zamanlı simülatörler, monoton kayıt üzerinde doğrudan çalışamaz. Simülasyon dünyası, Decision IR içindeki kısıt fonksiyonları ve durum uzayı şablonları üzerinden transient (geçici) bir sanal bellek alanına projekte edilmelidir. Simülasyonun ürettiği tüm yörüngeler ve durum geçiş olasılıkları, CAVA uyumlu anlamsal sertifikalarla mühürlenerek mühürlü durum ardılları olarak monoton kayda geri bildirilmelidir1.  
* **R29 (Matematiksel Optimizasyon Motoru):** Klasik doğrusal ve tamsayılı programlama çözücüleri, Decision IR nesnesini alıp doğrudan çözemez. Çözücüye giden yolda, LET mantıklarındaki ![][image16] (klasiklik) operatörünün doğruluk durumunu denetleyen bir ön-derleme filtresi uygulanmalıdır28. Sadece ![][image16] doğrulaması geçen kısıtlar ve amaçlar skaler çözücülere (SMT/Z3, Gurobi vb.) gönderilebilir48; diğer tüm paraconsistent veya belirsiz kısıtlar çözücü öncesinde elenmeli veya yumuşak kısıt birleştirme operatörleriyle elenmelidir23.  
* **R30 (Çok Amaçlı Karar Analizi \- MCDA Motoru):** Paydaşlar arasındaki çelişkili değer atıfları ve çok kriterli fayda fonksiyonları doğrudan çözülmeye çalışılmamalıdır. Çelişkili fayda verileri, Dunn’ın Görüş Dörtyüzlüsündeki çelişki (![][image12]) parametresiyle temsil edilerek MCDA motoruna beslenmelidir17. MCDA motoru, paraconsistent girdileri kabul edebilen ve ağırlıkları EBSL bazlı inanç kütlelerine göre dinamik olarak güncelleyen paraconsistent TOPSIS veya PROMETHEE benzeri modifiye algoritmalar kullanmak zorundadır.  
* **R31 (Oyun Teorisi ve Denge Motoru):** Çok ajanlı rekabet ve işbirliği senaryolarında, rakiplerin ödemeler (payoff) matrisleri skaler sayılardan oluşamaz. Her bir hücre, Dunn’ın Görüş Dörtyüzlüsü koordinatlarında birer fayda görüşü olmak zorundadır20. Denge arama motorları (Nash veya Stackelberg denge bulucular), bu çok boyutlu belirsiz ödemeler altında çalışabilecek aralık-değerli veya subjektif-mantık tabanlı oyun teorisi algoritmalarıyla sınırlandırılmıştır.  
* **R32 (Entegrasyon ve Capstone Katmanı):** Nihai Capstone katmanı, tüm alt motorların (R27-R31) çıktılarını yalnızca Decision IR nesneleri üzerinden birleştirmekle yükümlüdür. Farklı motorlardan gelen tüm kararlar, tek bir bütünleşik Karar Kanıt Ağacı (Decision Provenance Proof Tree) altında toplanmalı ve PCAA sertifikasıyla imzalanarak monoton ledger’a yeni bir durum ardılı olarak mühürlenmelidir1.

## **PROJECT UPDATE**

### **1\. Temel Kararlar ve Gerekçeleri**

* **Karar (Decision IR):** Tüm Faz 5 karar motorlarının tek bir çözücüden bağımsız Karar Ara Temsili (Decision IR) üzerinden çalıştırılmasına karar verilmiştir. Bu karar, platformun denetlenebilirliğini ve anlamsal doğrulanabilirliğini garanti altına almak, kod tekrarını önlemek ve "monoton kayıttan dışarıya izdüşüm alma" imza örüntüsünü korumak amacıyla alınmıştır6.  
* **Karar (Görüş Dörtyüzlüsü Tercih Modeli):** Tercih ve fayda fonksiyonlarının Dunn’ın Görüş Dörtyüzlüsü ![][image46] parametreleri üzerinden modellenmesi kararlaştırılmıştır20. Bu karar, paydaşlar arasındaki çelişkili ve eksik bilgi durumlarının, bilgi tabanını çökertmeden (explosion engellenerek) temsil edilmesini sağlar17.  
* **Karar (Gamma-Kırpması Yapısal Değişmezi):** Tüm geçici izdüşüm süreçlerinde, karar-uygunluğu temelinde çalışan dinamik gamma-kırpması (gamma-pruning) algoritmasının uygulanması zorunlu kılınmıştır10. Bu karar, alt yapının settled katmanlarında karşılaşılan OQ-032 (causal projection ancestor set blowup) riskini kesin olarak engellemek amacıyla alınmıştır9.

### **2\. Settled Alt Yapı ile Yaşanan Uyuşmazlıklar ve Çözümleri**

* **Uyuşmazlık (Paraconsistent Olgular vs. Klasik Optimizasyon Çözücüleri):** Alt yapının settled akıl yürütme çekirdeği, çelişkili olguları Belnap-Dunn ve LET mantıkları üzerinden paraconsistent olarak izole etmektedir17. Ancak klasik optimizasyon çözücüleri (SMT/Z3, MILP çözücüler) paraconsistent kısıtlarla karşılaştığında matematiksel olarak çalışamaz ve hata üretir.  
* **Çözüm (LET Klasiklik Süzgeci):** Karar Katmanı ile çözücü arayüzleri arasına, LET mantıklarındaki klasiklik operatörünün (![][image16]) doğrulanmasını şart koşan bir derleme filtresi eklenmiştir28. Sadece tümdengelimsel omurga tarafından ![][image14] (kanıtın klasik ve güvenilir olduğu) kanıtı üretilebilen kısıtlar ve amaçlar klasik çözücülere gönderilir29. Güvenilir olmayan, çelişkili ve belirsiz kısıtlar ise çözücü öncesinde elenerek paraconsistent çok kriterli karar analizi (MCDA) çözücülerine veya Subjective Logic tabanlı tercih birleştirme motorlarına yönlendirilir23.

### **3\. Ortaya Çıkan Yeni Açık Sorular**

* **OQ-036 (Bimodal Çözücülerin Geçici İzdüşüm Performansı):** SMT ve ASP gibi bimodal çözücülerin, Decision IR üzerinden üretilen geçici alt-grafik izdüşümleri üzerindeki gerçek zamanlı performans sınırları nedir? Gamma-kırpması uygulandıktan sonra bile, çok büyük kısıt kümeleri altında çözücülerin karar üretme süreleri bütçe sınırlarını (![][image19] limitlerini) aşabilir mi?  
* **OQ-037 (Belnap-Dunn Olasılıklarının Dinamik Yakınsaması):** Dunn’ın Görüş Dörtyüzlüsü üzerindeki ardışık durum geçiş olasılıklarının (POMDP altında), zaman içinde entropi patlamasına yol açmadan kararlı bir şekilde yakınsaması matematiksel olarak nasıl garanti altına alınacaktır?

### **4\. Önerilen ADR (Architecture Decision Record) Girdileri**

#### **ADR-044: Bütünleşik Karar Katmanı Ara Temsilinin (Decision IR) Zorunlu Kılınması**

* **Durum:** Kabul Edildi.  
* **Bağlam:** Karar Katmanındaki motorların monoton kayda ad-hoc erişmesi güvenlik, denetim ve performans zafiyetleri yaratmaktadır.  
* **Karar:** Tüm Faz 5 karar motorları yalnızca ortak bir Decision IR nesnesi üzerinden bitemporal kayıttan dışarıya izdüşürülerek çalıştırılacaktır.  
* **Sonuçlar:** R27-R32 motorlarının tamamı bu ortak şemaya uymak zorundadır; çözücü öncesi doğrulama ve denetim tek noktadan yürütülecektir.

#### **ADR-045: Tercih ve Fayda Yapılarında Dunn’ın Görüş Dörtyüzlüsü Standardı**

* **Durum:** Kabul Edildi.  
* **Bağlam:** Karar vericilerin tercihleri ve fayda algıları çoğu zaman çelişkili ve eksik bilgilere dayanır. Skaler fayda modelleri bu belirsizlikleri koruyamaz.  
* **Karar:** Platform genelindeki tüm tercih ve fayda atıfları, barycentric ![][image46] koordinatlarında mühürlenecektir20.  
* **Sonuçlar:** EBSL ve paraconsistent inanç revizyonu süreçleriyle tam uyumluluk sağlanmış; bilgi çöküşü (explosion) engellenmiştir27.

#### **ADR-046: OQ-032 Karşıtı Karar-Uygunluğu Temelinde Gamma-Kırpmasının (APOHA) Yapısal Değişmez Olarak Entegrasyonu**

* **Durum:** Kabul Edildi.  
* **Bağlam:** Nedensel ve mantıksal sorgularda ata kümesinin (ancestor set) kontrolsüz büyümesi (OQ-032 riski) sistemi kilitlemektedir9.  
* **Karar:** Monoton kayıttan yapılacak her geçici izdüşüm işlemi, karar üzerindeki marjinal faydası (![][image29]) ![][image35] sınırının altında kalan tüm düğümleri dinamik olarak budayacaktır10.  
* **Sonuçlar:** İzdüşüm grafik boyutları her zaman ![][image40] sınırında kalacak; sequential Datalog çıkarım darboğazları (OQ-023) bertaraf edilecektir.

### **5\. Öz Değerlendirme ve Güven Derecesi**

* **Güven Derecesi:** 0.94 / 1.00.  
* **En Zayıf Atıf Kaynağı:** Jon Michael Dunn (2017), "The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs"20. Bu çalışma, Belnap-Dunn paraconsistent mantığı ile olasılık uzayını birleştiren teorik olarak kusursuz bir çerçeve sunmakla birlikte, bu dörtyüzlü koordinatlarının gerçek endüstriyel çözücülere (SMT/Z3, MILP) otomatik köprüleme (bridging) kurallarıyla hatasız bir şekilde dönüştürülmesine dair pratik yazılım mühendisliği literatürü oldukça kısıtlıdır. Bu durum, Faz 5 entegrasyonu aşamasında özel derleyici katmanlarının yazılmasını gerektirecektir.

#### **Alıntılanan çalışmalar**

> 1. PCAA: Proof-Carrying Agent Actions \- OSuite.ai, [https://ond.cc/research/pcaa](https://ond.cc/research/pcaa)  
> 2. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/html/2607.13716v1](https://arxiv.org/html/2607.13716v1)  
> 3. gUFO: A Lightweight Implementation of the Unified Foundational Ontology (UFO), [https://nemo-ufes.github.io/gufo/](https://nemo-ufes.github.io/gufo/)  
> 4. A Core Ontology on Decision Making \- UFES, [https://www.inf.ufes.br/\~gguizzardi/A\_Core\_Ontology\_on\_Decision\_Making.pdf](https://www.inf.ufes.br/~gguizzardi/A_Core_Ontology_on_Decision_Making.pdf)  
> 5. MathOptInterface: A Data Structure for Mathematical Optimization Problems \- IDEAS/RePEc, [https://ideas.repec.org/a/inm/orijoc/v34y2022i2p672-689.html](https://ideas.repec.org/a/inm/orijoc/v34y2022i2p672-689.html)  
> 6. MathOptInterface: a data structure for mathematical optimization problems, [https://optimization-online.org/wp-content/uploads/2020/02/7609.pdf](https://optimization-online.org/wp-content/uploads/2020/02/7609.pdf)  
> 7. MathOptInterface: A Data Structure for Mathematical Optimization Problems \- ResearchGate, [https://www.researchgate.net/publication/363234280\_MathOptInterface\_A\_Data\_Structure\_for\_Mathematical\_Optimization\_Problems](https://www.researchgate.net/publication/363234280_MathOptInterface_A_Data_Structure_for_Mathematical_Optimization_Problems)  
> 8. \[2002.03447\] MathOptInterface: a data structure for mathematical optimization problems, [https://arxiv.org/abs/2002.03447](https://arxiv.org/abs/2002.03447)  
> 9. Leveraging the Value of Information in POMDP Planning \- arXiv, [https://arxiv.org/html/2604.01434v1](https://arxiv.org/html/2604.01434v1)  
> 10. A Calculus of Discernment: Decision-Relevant Insight, Sequence Value, and Forgetting as Higher-Order Learning \- arXiv, [https://arxiv.org/html/2607.18275v1](https://arxiv.org/html/2607.18275v1)  
> 11. gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- arXiv, [https://arxiv.org/html/2603.20948v1](https://arxiv.org/html/2603.20948v1)  
> 12. \[Literature Review\] gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- Moonlight, [https://www.themoonlight.io/en/review/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-graphs](https://www.themoonlight.io/en/review/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-graphs)  
> 13. (PDF) Legal Theories and Judicial Decision-Making: An Ontological Analysis, [https://www.researchgate.net/publication/343738537\_Legal\_Theories\_and\_Judicial\_Decision-Making\_An\_Ontological\_Analysis](https://www.researchgate.net/publication/343738537_Legal_Theories_and_Judicial_Decision-Making_An_Ontological_Analysis)  
> 14. A Tool for Automatic Reasoning over Decision Documentation using gUFO \- CEUR-WS.org, [https://ceur-ws.org/Vol-2728/master1.pdf](https://ceur-ws.org/Vol-2728/master1.pdf)  
> 15. (PDF) UFO: Unified Foundational Ontology \- ResearchGate, [https://www.researchgate.net/publication/355735118\_UFO\_Unified\_Foundational\_Ontology](https://www.researchgate.net/publication/355735118_UFO_Unified_Foundational_Ontology)  
> 16. A Core Ontology on Decision Making \- CEUR-WS.org, [https://ceur-ws.org/Vol-2728/paper1.pdf](https://ceur-ws.org/Vol-2728/paper1.pdf)  
> 17. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 18. fsad \- paraconsistency, [https://www.paraconsistency.org/18f-mike-dunn.html?](https://www.paraconsistency.org/18f-mike-dunn.html)  
> 19. Two, Three, Four, Infinity: The Path to the Four-Valued Logic and Beyond \- ResearchGate, [https://www.researchgate.net/publication/338334205\_Two\_Three\_Four\_Infinity\_The\_Path\_to\_the\_Four-Valued\_Logic\_and\_Beyond](https://www.researchgate.net/publication/338334205_Two_Three_Four_Infinity_The_Path_to_the_Four-Valued_Logic_and_Beyond)  
> 20. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 21. Jøsang's Opinion Triangle | Download Scientific Diagram \- ResearchGate, [https://www.researchgate.net/figure/Josangs-Opinion-Triangle\_fig3\_225758463](https://www.researchgate.net/figure/Josangs-Opinion-Triangle_fig3_225758463)  
> 22. Decision Making Under Vagueness and Uncertainty \- UiO, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2016-fusion.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2016-fusion.pdf)  
> 23. Multi-Agent Preference Combination using Subjective Logic, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2011-soft.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2011-soft.pdf)  
> 24. Von Neumann–Morgenstern utility function | Definition & Facts | Britannica, [https://www.britannica.com/topic/von-Neumann-Morgenstern-utility-function](https://www.britannica.com/topic/von-Neumann-Morgenstern-utility-function)  
> 25. Extending the Core Ontology on Decision Making \- according to Behavioral Economics \- https ://ris.utwen te.nl, [https://ris.utwente.nl/ws/files/276638635/Ramos2021extending.pdf](https://ris.utwente.nl/ws/files/276638635/Ramos2021extending.pdf)  
> 26. A Core Ontology on Decision Making \- SciSpace, [https://scispace.com/pdf/a-core-ontology-on-decision-making-4set8p1j6v.pdf](https://scispace.com/pdf/a-core-ontology-on-decision-making-4set8p1j6v.pdf)  
> 27. James Dunn (University of Edinburgh) \- PhilPeople, [https://philpeople.org/profiles/james-dunn](https://philpeople.org/profiles/james-dunn)  
> 28. (PDF) From Belnap-Dunn four-valued logic to six-valued logics of evidence and truth \*, [https://www.researchgate.net/publication/373629780\_From\_Belnap-Dunn\_four-valued\_logic\_to\_six-valued\_logics\_of\_evidence\_and\_truth](https://www.researchgate.net/publication/373629780_From_Belnap-Dunn_four-valued_logic_to_six-valued_logics_of_evidence_and_truth)  
> 29. Normalization and cut-elimination theorems for some logics of evidence and truth \- cle.unicamp.br, [https://www.cle.unicamp.br/prof/coniglio/proof.theory.lets.final.pdf](https://www.cle.unicamp.br/prof/coniglio/proof.theory.lets.final.pdf)  
> 30. Analytic Proofs for Logics of Evidence and Truth 1 Introduction, [http://www.sa-logic.org/sajl-v6-i2/12-Carnielli.pdf](http://www.sa-logic.org/sajl-v6-i2/12-Carnielli.pdf)  
> 31. THE POTENTIALITIES OF NON-STANDARD THEORIES OF PROBABILTY The Logic of Evidence and Truth LET F , an extension of the Belnap-Dun \- SCAN 2023, [https://scan2023.mi-ras.ru/files/carnielli-abstract.pdf](https://scan2023.mi-ras.ru/files/carnielli-abstract.pdf)  
> 32. Baratgin & Politzer MIT 05 04 15 Final, [http://paris-reasoning.eu/wp-content/uploads/2015/10/Baratgin-Politzer-MIT-05-04-15-Final.pdf](http://paris-reasoning.eu/wp-content/uploads/2015/10/Baratgin-Politzer-MIT-05-04-15-Final.pdf)  
> 33. Using an Ontology for Modeling Decision-Making Knowledge \- Semantic Scholar, [https://www.semanticscholar.org/paper/Using-an-Ontology-for-Modeling-Decision-Making-Kornyshova-Deneck%C3%A8re/a64cdd1741d40796a57fcfce71fbd04f2daf1c08](https://www.semanticscholar.org/paper/Using-an-Ontology-for-Modeling-Decision-Making-Kornyshova-Deneck%C3%A8re/a64cdd1741d40796a57fcfce71fbd04f2daf1c08)  
> 34. Learning to select computations \- Association for Uncertainty in Artificial Intelligence, [https://auai.org/uai2018/proceedings/papers/269.pdf](https://auai.org/uai2018/proceedings/papers/269.pdf)  
> 35. Learning to select computations, [https://cocosci.princeton.edu/papers/callawayLearningToSelect.pdf](https://cocosci.princeton.edu/papers/callawayLearningToSelect.pdf)  
> 36. Rational Metareasoning for Large Language Models \- arXiv, [https://arxiv.org/html/2410.05563v3](https://arxiv.org/html/2410.05563v3)  
> 37. Static and Dynamic Values of Computation in MCTS \- Proceedings of Machine Learning Research, [http://proceedings.mlr.press/v124/sezener20a/sezener20a.pdf](http://proceedings.mlr.press/v124/sezener20a/sezener20a.pdf)  
> 38. Rational Metareasoning for Large Language Models \- OpenReview, [https://openreview.net/pdf?id=ECXVwc1L4g](https://openreview.net/pdf?id=ECXVwc1L4g)  
> 39. Reasoning in Warded Datalog+/- with Harmful Joins \- CEUR-WS.org, [https://ceur-ws.org/Vol-3194/paper35.pdf](https://ceur-ws.org/Vol-3194/paper35.pdf)  
> 40. On the Relationship between Shy and Warded Datalog+/- \- KR Proceedings, [https://proceedings.kr.org/2022/39/kr2022-0039-baldazzi-et-al.pdf](https://proceedings.kr.org/2022/39/kr2022-0039-baldazzi-et-al.pdf)  
> 41. DatalogMTL: Datalog with Metric Temporal Logic Operators (Abstract) \- CEUR-WS.org, [https://ceur-ws.org/Vol-3801/invited2.pdf](https://ceur-ws.org/Vol-3801/invited2.pdf)  
> 42. DatalogMTL over the Integer Timeline \- KR Proceedings, [https://proceedings.kr.org/2020/79/kr2020-0079-walega-et-al.pdf](https://proceedings.kr.org/2020/79/kr2020-0079-walega-et-al.pdf)  
> 43. A Fragment of a Foundational Ontology of Perdurants (UFO-B). \- ResearchGate, [https://www.researchgate.net/figure/A-Fragment-of-a-Foundational-Ontology-of-Perdurants-UFO-B\_fig6\_221561505](https://www.researchgate.net/figure/A-Fragment-of-a-Foundational-Ontology-of-Perdurants-UFO-B_fig6_221561505)  
> 44. Extending the Core Ontology on Decision Making according to Behavioral Economics \- CEUR-WS.org, [https://ceur-ws.org/Vol-3050/Paper5.pdf](https://ceur-ws.org/Vol-3050/Paper5.pdf)  
> 45. Expected utility hypothesis \- Grokipedia, [https://grokipedia.com/page/Expected\_utility\_hypothesis](https://grokipedia.com/page/Expected_utility_hypothesis)  
> 46. Evaluating and selecting arguments in the context of higher order uncertainty \- PMC \- NIH, [https://pmc.ncbi.nlm.nih.gov/articles/PMC10235603/](https://pmc.ncbi.nlm.nih.gov/articles/PMC10235603/)  
> 47. Subjective Logic \- ResearchGate, [https://www.researchgate.net/publication/310494191\_Subjective\_Logic](https://www.researchgate.net/publication/310494191_Subjective_Logic)  
> 48. On six-valued logics of evidence and truth expanding Belnap-Dunn four-valued logic \- arXiv, [https://arxiv.org/pdf/2209.12337](https://arxiv.org/pdf/2209.12337)
















































---

## BIBLE INTEGRATION RECORD (2026-07-24, Phase 5 → Bible v0.7)

**Headline:** OQ-033 RESOLVED → unified Decision-IR (ADR-042)

**ADRs / OQs / RJs:** ADR-042 (unified Decision-IR; federated adapters rejected RJ-021), ADR-043 (Opinion-Tetrahedron preferences), ADR-044 (VoI/VoC/VoE control spine on R18 S-VoPI), ADR-045 (LET classicality solver-gate), ADR-046 (decision-relevance γ-pruning universal projection invariant — the Phase-5 convergence decision, primary OQ-032 governor). Opened OQ-034 (bimodal solver perf on IR projections), OQ-035 (Belnap-Dunn/POMDP convergence). Source doc self-numbered ADR-044/045/046 — coincidentally aligned, but 044-046 reassigned to distinct Bible decisions on integration.

**Role in the DECISION layer:** Opens Phase 5. Its Decision-IR verdict is the integration contract every other engine (R27-R32) obeys; its VoI spine (ADR-044) is the signal that powers the γ-pruning all eight docs adopt.

**Meta:** base64 images stripped on import. Integrated into COMPANY_BIBLE.md §8 (component status), §11 (ADR log), §16 (open questions), §17 (rejected ideas), Version History v0.7. Phase 5 convergence: this engine projects out of the monotone record through the unified Decision-IR (ADR-042) and is bounded by decision-relevance γ-pruning (ADR-046).
