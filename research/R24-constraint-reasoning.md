# **Evrensel Karar Zekası Platformunda Kısıt Çözümünün Akıl Yürütme Çekirdeği ile Mimari Entegrasyonu**

Evrensel bir Karar Zekası Platformu (Decision Intelligence Platform) tasarımı, tümdengelimsel ontolojik çıkarım mekanizmaları ile karmaşık birleşik kısıt çözme (constraint solving) süreçlerinin matematiksel olarak tutarlı ve ölçeklenebilir bir mimaride birleştirilmesini gerektirir. Bu araştırma belgesi, platformun belirlenmiş olan çift zamanlı (bitemporal), eklemeli (append-only) RDF-star ve Warded Datalog± tabanlı bilgi tabanı omurgası üzerinde, kısıt çözme paradigmasının akıl yürütme çekirdeğine (reasoning kernel) entegrasyon modelini kuramsal düzeyde incelemektedir.  
Bu entegrasyon kapsamında, kısıt akıl yürütmesinin sınırları, UFO-L deontik kurallarının ve güvenlik çapa noktalarının (safety anchors) sıkı kısıtlar olarak işletilmesi, SHACL şekil kısıtları altında abdüktif tutarlı onarım (abductive consistent repair) süreçleri, karar verilebilirlik ve ölçeklenebilirlik limitleri (OQ-023 riski dahilinde) ile Sübjektif Mantık (Subjective Logic) belirsizliklerinin kanıt ağaçları üzerinden taşınması yapılandırılmaktadır.

## **1\. Kısıt Akıl Yürütmesinin Warded Datalog± Çıkarım Omurgası ile Entegrasyonu**

Platformun tümdengelim motorunun merkezinde yer alan Warded Datalog± dili, ontolojik çıkarım süreçlerini polinom zamanda (![][image1] veri karmaşıklığı) yürütme yeteneğine sahiptir. Ancak bu dil, yapısı gereği monotonik olmayan birleşik arama problemlerini, yoğun aritmetik kısıtları veya doğrusal olmayan optimizasyon görevlerini doğrudan çözmek için tasarlanmamıştır. Bu nedenle, tümdengelim motoru ile harici kısıt çözücüler (SMT, CP, ASP) arasında iki modlu (bimodal) bir yürütme düzlemi kurulmuştur. Hangi alt problemlerin Datalog± omurgasında kalacağı, hangilerinin harici bir kısıt çözücüye aktarılacağı (hand-off) ve sonuçların sisteme nasıl "kanıtlanmış iddialar" (certified assertions) olarak döneceği kuramsal kurallarla belirlenmiştir.

### **Alt Problem Sınır Kuralları ve Çözücü Mimarilerinin Karşılaştırılması**

Tümdengelimsel kovalama (chase) sürecinde karşılaşılan kısıt alt problemleri, matematiksel yapılarına göre en uygun çözücü mimarisine yönlendirilir. Aşağıdaki tabloda, entegre kısıt çözme mimarileri kuramsal boyutlarıyla karşılaştırılmakta ve entegrasyon sınır kuralları tanımlanmaktadır:

| Çözücü Sınıfı | Kuramsal Mantık Altyapısı | Veri Karmaşıklığı Sınırı | Hedeflenen Alt Problem Tipi | Entegrasyon ve Sınır Kuralı (Verdict) |
| :---- | :---- | :---- | :---- | :---- |
| **Warded Datalog±** | Boynuzlu Tümceler (Horn Clauses) \+ Sınırlı Varoluşsal Kurallar3 | ![][image1] \[cite: 1, 2\] | Navigasyonel sorgular, ontolojik türetimler, geçişli kapanışlar2. | **Yerleşik Omurga**: Tüm tümdengelim akışını koordine eder. Çözücü çıktılarının ontolojik entegrasyonunu yönetir5. |
| **SMT (Z3-Sınıfı)** | Birinci Dereceden Mantık \+ Eşitlik Kuramı (Theory of Equality, LIA, Real Arithmetic)6 | Teoriye bağlı olarak değişir (örn. LIA için ![][image2]) | Yoğun doğrusal aritmetik, bit-vektör operasyonları, veri tipi doğrulama8. | **Formulog Tipi Entegrasyon**: Aritmetik ve eşitlik içeren terimler Cebirsel Veri Tipleri (ADT) olarak soyutlanarak SMT çözücüye yönlendirilir7. |
| **ASP (clingo-sınıfı)** | Kararlı Model Semantiği (Stable Model Semantics) \+ Ayrık Kurallar (Disjunctive Rules)10 | ![][image3] / ![][image4] | SHACL şekil kısıtı ihlallerinin kardinalite-minimal onarımı, tutarsızlık analizi12. | **Kararlı Model Derlemesi**: Monotonik olmayan arama ve çoklu kararlı model türetimleri için alt grafik ASP'ye aktarılır10. |
| **Constraint ASP (clingcon-sınıfı)** | Hibrit Mantık Programlama \+ Sınırlı Alan Kısıt Karşılaması (Constraint Programming)11 | Sınırlı alanlarda ![][image2] | Geniş tam sayı alanlarında zaman çizelgeleme, kaynak ataması ve yerel kısıt yayılımı11. | **Tembel Yayılım (Lazy Propagation)**: Tam sayı kısıtlarının gringo tarafından doğrudan topraklanmasını önlemek için tembel kısıt çözümü uygulanır11. |

### **Akıl Yürütme Çekirdeği Kısıt Çözümü ile Aşama-5 Küresel Optimizasyon Ayrımı**

Platformun mimari bütünlüğü açısından, akıl yürütme çekirdeğindeki kısıt çözme süreçleri ile Aşama-5'te (Phase-5) yer alan küresel optimizasyon motoru arasındaki sınırın net bir şekilde çizilmesi zorunludur.

* **Akıl Yürütme Çekirdeği Kısıt Çözümü**: Bu katman, tamamen semantik tutarlılık, yerel doğrulama, ontolojik bütünlük ve yerel bilgi onarımı (local repair) odaklıdır12. Amaç, verinin "doğru ve geçerli" bir bitemporal model oluşturmasını sağlamaktır17. Akıl yürütme seviyesindeki kısıt çözümü, mantıksal kararlı modeller ve tutarlılık sınırları içinde kalır; veri hacmi yerel alt grafiklerle sınırlıdır.  
* **Aşama-5 Küresel Optimizasyon Motoru**: Akıl yürütme çekirdeği tarafından doğrulanmış, tutarlı ve paraconsistent olarak izole edilmiş kararlı dünya modellerini girdi olarak alır. Bu aşamada, iş kuralları doğrultusunda küresel kaynak tahsisi, karmaşık tamsayılı doğrusal programlama (MILP) veya çok amaçlı matematiksel optimizasyon modelleri çalıştırılır. Bu motor, akıl yürütme çekirdeğinin dışında konumlandırılmış olup, "neyin doğru olduğunu" değil, "doğrulanmış gerçekler kümesi içinde en iyi kararın ne olduğunu" hesaplar.

### **Kanıt Taşıyan Sertifikalar ile Güvenli El Sıkışma: CAVA ve PCAA**

Tümdengelim omurgası ile harici kısıt çözücüler arasındaki her veri geçişi, "belirlenimcilik sarmalı" (determinism wrapping) çerçevesinde, Kanıt Taşıyan Etmen Eylemleri (PCAA) ve Kanonik Eylem Doğrulama ve Onaylama (CAVA) protokolleri ile mühürlenir19.  
Kısıt çözümü gerektiren bir alt amaç (sub-goal) tetiklendiğinde, PCAA beş adımlı kontrol sözleşmesini başlatır20:

> 1. **Ön Eylem Kabul Edilebilirliği (guard)**: İlgili kısıt çözme görevinin yürütme sınırlarını ve güvenlik politikalarını denetler20.  
> 2. **Eylem Açılışı (createAction)**: Çözücü çağrısı için kararlı ve izlenebilir bir güven nesnesi oluşturur20.  
> 3. **Varsayım Yakalama (recordAssumption)**: Çözücünün karar anında dayandığı ontolojik durumu ve temporal parametreleri mühürler20.  
> 4. **Onay Noktası (waitForApproval)**: Harici çözücünün (örn. Z3 veya clingo) yürütülmesini sağlar ve ham matematiksel kanıtı yakalar20.  
> 5. **Sonuç Kapanışı (updateOutcome)**: Çözücü çıktısını (örneğin bir SMT çözülebilirlik sertifikası veya ASP kararlı modeli) sisteme geri yükler20.

CAVA katmanı, bu süreci izleyerek ham çözücü olayını sürüm kontrollü, karmaşık grafik yapılı ve doğrulanabilir bir kanonik eylem nesnesine (![][image5]) dönüştürür19:  
![][image6]  
Burada ![][image7] şema sürümünü, ![][image8] çözücü çalışma zamanı ailesini, ![][image9] çözücü kimliğini, ![][image10] kanonik kısıt operasyonunu, ![][image11] risk kategorisini, ![][image12] etkilenen bilgi sistemi dizinlerini, ![][image13] tersine çevrilebilirlik durumunu, ![][image14] hedef bağlamını ve ![][image15] ise meta-verileri temsil eder23. Bu nesnenin kanonik parmak izi (![][image16]) hesaplanır, Ed25519 ile imzalanır ve append-only deftere geri dönmeyen bir kanıt olarak eklenir19.

## **2\. Akıl Yürütme Sürecinde Sıkı Kısıtların Zorunlu Kılınması**

Platform üst ontolojisinde, gUFO'nun taksonomik bütünlüğü ile UFO-L'nin yasal ve işlemsel ilişkileri (hak, yükümlülük, izin, güç ve tabi olma durumları) sıkı kısıtlar (hard constraints) olarak tanımlanmıştır25. Bu sıkı kısıtlar, sistemin geçerli zaman (valid-time) ve işlem zamanı (transaction-time) boyunca asla ihlal edilemeyecek güvenlik çapa noktalarıdır. Bir kısıt ihlali algılandığında, platformun **C5 Ayrım Kuralı** (C5 Separation Rule) devreye girerek çelişkinin seviyesine göre farklı mekanizmaları tetikler.

### **Şema (TBox) Seviyesindeki Çelişkiler: İnanç Revizyonu**

Şema seviyesindeki bir çelişki, ontolojik kuralların veya taksonomik hiyerarşilerin birbirini geçersiz kılması durumunda ortaya çıkar (örneğin, gUFO kapsamında bir nesnenin hem "endurant" hem de "perdurant" olarak sınıflandırılması veya UFO-L yetki sınırlarının mantıksal olarak çelişmesi). TBox seviyesindeki tutarsızlıklar tüm tümdengelim omurgasını çökertebileceği için, bu durum bir **inanç revizyonu** (belief revision) süreci başlatır.  
Bu süreç, Hansson tarafından geliştirilen Çoklu Çekirdek Daraltması (Multiple Kernel Contraction) teorisine dayanır30. Mevcut şema kuralları bir inanç tabanı ![][image17] olarak ele alınır. Yeni önerilen çelişkili kural ![][image18] sisteme girdiğinde, tutarsızlığa yol açan tüm minimal şema kümeleri (yani ![][image18]\-çekirdekleri, ![][image19]) tespit edilir30. Bir kesi fonksiyonu ![][image20] (incision function) kullanılarak, her bir tutarsız çekirdekten en az bir kuralın elenmesi sağlanır30:  
![][image21]  
Bu eleme işlemi, bilgi kaybını en aza indirgeyecek şekilde gerçekleştirilir ve güncellenen yeni şema sürümü, append-only deftere yeni bir bitemporal sürüm olarak eklenir30.

### **Gerçek (ABox) Seviyesindeki Çelişkiler: Paraconsistent İzolasyon**

Veri akışından veya etmen eylemlerinden gelen gerçeklik seviyesindeki çelişkiler (örneğin, bir cihazın bitemporal bir aralıkta hem "aktif" hem de "arıza nedeniyle kapalı" olarak bildirilmesi veya UFO-L yasal yükümlülüğünün ihlal edilmesi), TBox seviyesindeki gibi bir inanç revizyonuna veya verinin silinmesine yol açamaz25. Sistem eklemeli (append-only) bir defter yapısına sahip olduğundan, çelişkili gerçekler fiziksel olarak silinmez, bunun yerine **Belnap-Dunn (BD) paraconsistent mantığı** ve Kanıt ve Gerçeklik Mantığı (LET) çerçevesinde izole edilir35.  
BD/LET mantık düzleminde, çelişkili gerçeklere dört değerli matristen **b** (both/hem doğru hem yanlış) değeri atanır35. LET'in sunduğu tutarsızlık operatörü (![][image22]) ile bu veriler açıkça işaretlenir37:  
![][image23]  
Bu işaretleme sayesinde, çelişkinin tüm çıkarım omurgasını zehirlemesi (patlama etkisi \- explosion) engellenir38. Çelişkili bilgi, bilgi tabanının paraconsistent bir bölgesinde hapsedilirken, geri kalan tutarlı şema ve gerçekler üzerinde akıl yürütme kesintisiz olarak devam eder34. Bu durum, sistemin hem tutarsızlığı tolere etmesini hem de verinin bitemporal geçmişini eksiksiz korumasını sağlar38.

## **3\. Kısıt Tabanlı Abdüksiyon, Tutarlı Onarım ve İnanç Revizyonu**

Paraconsistent izolasyon altına alınan ABox tutarsızlıklarının çözümü ve sisteme sunulan yeni verilerin doğrulanması, SHACL şekil kısıtları altında **kısıt tabanlı abdüksiyon ve tutarlı onarım** (minimal repairs) mekanizmaları ile gerçekleştirilir13. SHACL, kapalı dünya varsayımı (CWA) altında RDF-star grafiklerinin prescriptive (kural koyucu) doğrulamasını yapar12.

### **SHACL Kısıtlarının ASP (clingo) ile Modellenmesi ve Onarımı**

Bir RDF-star veri grafiği ![][image24] ve SHACL şekil kısıtları ![][image25] üzerinde bir ihlal raporu oluştuğunda, sistem bu yapıyı otomatik olarak bir clingo-sınıfı Answer Set Programming (ASP) programına (![][image26]) dönüştürür12. İhlallerin giderilmesi için yapılabilecek ekleme (![][image27]) ve silme (![][image28]) eylemleri disjunctive kurallarla tanımlanır12:  
![][image29]  
clingo çözücüsü, bu kurallar altında kararlı modeller üreterek olası onarım senaryolarını hesaplar12. En uygun onarımın seçilmesi için zayıf kısıtlar (weak constraints) kullanılarak **kardinalite-minimal onarım** (cardinality-minimal repair) optimizasyonu yapılır12:  
![][image30]  
Eğer veri grafiğinde yapısal olarak onarılamayacak tutarsızlıklar varsa (örneğin iki sıkı kısıtın çelişmesi nedeniyle kararlı model bulunamaması), program **maksimal onarım** (maximal repairs) moduna geçer12. Bu modda, onarılamayan hedeflerin atlanmasına izin verilir ve her atlama işlemi ağırlıklı bir ceza puanı ile optimize edilir12:  
![][image31]  
![][image32]

### **Önceliklendirilmeyen İnanç Tabanı Revizyonu ile İlişki**

Bu kısıt tabanlı onarım süreci, kuramsal olarak önceliklendirilmeyen inanç tabanı revizyonu (non-prioritized belief-base revision) ile birebir örtüşmektedir30. Önceliklendirilmeyen revizyonda, dışarıdan gelen yeni tutarsız bilgiler doğrudan kabul edilmez; bilgi tabanının mevcut sıkı bütünlük kısıtları ile uyumluluğu denetlenir31.  
ASP çözücüsü tarafından hesaplanan minimal onarımlar, aslında inanç tabanındaki tutarsızlıkları gidermek için kesi fonksiyonu ![][image20]'nın gerçekleştirdiği mantıksal "budama" (incision) işlemleridir30. Burada da eklemeli bitemporal defter yapısının getirdiği zorunluluk gereği, clingo'nun ürettiği "silme" eylemleri fiziksel bir yok etme değil, bitemporal zaman aralığının işlem zamanı (transaction-time) açısından kapatılması ve yerine tutarlı yeni deltanın eklenmesi şeklinde işletilir.

## **4\. Birleşik Sistemin Karar Verilebilirliği, Sonlanması ve Karmaşıklığı**

Datalog± çıkarım omurgası ile harici çözücülerin entegrasyonu, sistemin karar verilebilirlik (decidability) sınırlarını korumalı ve **OQ-023** numaralı paralel leşme darboğazı riskini yönetmelidir.

### **Karar Verilebilirlik ve Kovalama (Chase) Sonlanması**

Warded Datalog±, bünyesindeki varoluşsal kuralların (existential rules) kovalama sürecinde sonsuz döngüler (etiketli boş değer \- labeled null üretimi) yaratmasını engellemek için özelleşmiş sonlandırma stratejilerine sahiptir4. Vadalog sisteminde uygulanan izomorfizm sonlandırma stratejisi, çıkarım ağacındaki dikey ve yatay simetrileri yakalamak için üç kılavuz yapı (guide structures) kullanır5:

> 1. **Korumalı Orman (Warded Forest)**: Kök izomorfizmine dayalı olarak dikey çıkarım dallarını budar.  
> 2. **Doğrusal Orman (Linear Forest)**: Yatay çıkarım yollarındaki periyodik tekrarları engeller.  
> 3. **Kaldırılmış Doğrusal Orman (Lifted Linear Forest)**: Desen izomorfizmini kullanarak tüm desen alt ağaçlarını tek bir temsilci faktör ile soyutlar.

Bu yapılar sayesinde, kovalama sürecinin veri karmaşıklığı kesin olarak polinom zamanda (![][image1]) sonlanır1.

### **OQ-023 Darboğazının Çözümü: Semantik Seviyede Ölçeklenebilirlik**

Platformun karşılaştığı temel risk olan OQ-023, ham grafik tarama işlemlerinin ![][image33] kenar boyutunda dahi milisaniye seviyesinde çalışmasına rağmen, kovalama sonlandırma kontrollerinin, homomorfik olmayan kuralların ve inanç revizyonu kaskadlarının paralel yürütülememesinden kaynaklanmaktadır. Bu darboğazı aşmak için semantik seviyede iki temel mimari teknik devreye alınmıştır:

#### **A. BFS Yerine Eager Concurrent Evaluation (DFS) Entegrasyonu**

Geleneksel Datalog motorları, kuralları katman katman genişleterek enine arama (BFS) yöntemi olan yarı-saf (semi-naive) değerlendirme ile çalıştırır9. Ancak bu yöntem, SMT veya ASP çözücülerin CDCL (Conflict-Driven Clause Learning) tabanlı yapısıyla birleştiğinde, çözücülerin çok geniş bir doğrulanmamış değişken cephesiyle karşılaşmasına ve bellek patlamasına yol açar11.  
Sistem, yarı-saf değerlendirme yerine **istekli eşzamanlı değerlendirme (eager concurrent evaluation)** algoritmasını kullanır47. Bu algoritma, çıkarım alanını derinlemesine arama (DFS) yöntemiyle tarar47. Bu yaklaşımın OQ-023 üzerindeki hafifletici etkileri şunlardır:

* **Erken Çelişki Tespiti**: DFS, çıkarım yollarında hızla derine inerek kısıt ihlallerini çok daha erken aşamada yakalar ve CDCL çözücünün çelişki analizini tetikler11.  
* **Hızlı Budama (Early Backtracking)**: Tespit edilen çelişkiler sayesinde, paralel kovalama dalları gereksiz yere hesaplanmadan erken aşamada budanır, böylece sequential (ardışık) kalmaya zorlanan inanç revizyonu kaskadlarının yükü azaltılır30.

#### **B. Yoğun Zaman Alanları İçin Temporal Sihirli Kümeler (Magic Sets)**

DatalogMTL motorundaki yoğun ve metrik zaman akışlarının (![][image34] rational aralıkları) yarattığı sonsuz çıkarım döngülerini engellemek için, sihirli kümeler (magic sets) tekniği temporal operatörlere uyarlanmıştır18. Bu yöntem, sideways bilgi geçişini (sideways information passing) yalnızca sorgulanan zaman pencereleri ile sınırlandırarak, tüm veri tabanının temporal düzlemde geleceğe veya geçmişe doğru gereksizce materialise edilmesini önler ve çıkarım yükünü dramatik şekilde düşürür48.

#### **C. Kısıtların Önceden Derlenmesi (Precompilation) ve Sorgu Anı Çözümü Ayrımı**

Sistem, yürütme maliyetlerini düşürmek için kısıtları iki sınıfa ayırır:

* **Önceden Derlenen Kısıtlar**: gUFO üst ontolojisinden gelen statik taksonomik kurallar ve sabit UFO-L şema ilişkileri, kovalama sürecinden önce doğrudan Warded Datalog± kurallarına veya topraklanmış ASP şablonlarına derlenir16. Böylece akıl yürütme esnasında harici çözücü çağrısı yapılmaz.  
* **Sorgu Anında Çözülen Kısıtlar**: Dış kaynaklardan gelen bitemporal veriler, dinamik SHACL şekil kısıtları ve değişken parametreli yasal yükümlülükler sorgu anında (query-time) ilgili çözücülere (Z3 veya clingo) dinamik olarak yönlendirilir ve çözülür12.

## **5\. Sübjektif Mantık Belirsizliği ve Kanıt Ağaçlarının Çözücü Çıktılarında Taşınması**

Platform, kısıt çözücülerden dönen sonuçların güvenilirliğini ve belirsizlik derecelerini izlemek için Sübjektif Mantık (Subjective Logic) ve Dunn'ın Fikir Dörtyüzlüsü (Dunn's Opinion Tetrahedron) kuramlarını kullanır51.

### **Dunn'ın Fikir Dörtyüzlüsü'nün Belnap-Dunn Mantığı ile Entegrasyonu**

Geleneksel Sübjektif Mantık, binomial fikirleri ![][image35] (belief, disbelief, uncertainty, base-rate) çerçevesinde modeller51. Bu yapı tutarsız ve çelişkili kanıtların mevcudiyetini temsil etmekte yetersiz kaldığından, paraconsistent Belnap-Dunn mantığına paralel olarak **Dunn'ın Fikir Dörtyüzlüsü** entegre edilmiştir52. Bu modelde, fikirler beşli bir türe dönüştürülür:  
![][image36]  
Bu bileşenler şu şekilde tanımlanır ve normalleştirilir (![][image37]):

* **İnanç (![][image38])**: Yalnızca olumlu kanıtların derecesi (BD mantığındaki ![][image39] köşesi)52.  
* **İnançsızlık (![][image40])**: Yalnızca olumsuz kanıtların derecesi (BD mantığındaki ![][image41] köşesi)52.  
* **Belirsizlik (![][image14])**: Bilgi eksikliği veya cehalet derecesi (BD mantığındaki ![][image42] köşesi)52.  
* **Çelişki (![][image43])**: Hem olumlu hem olumsuz çelişkili kanıtların yoğunluğu (BD mantığındaki ![][image44] köşesi)52.  
* **Temel Oran (![][image45])**: Kanıt yokluğundaki önsel olasılık dağılımı51.

### **EBSL Operatörlerinin Çözücü Çıktılarına Uygulanması**

Harici çözücülerden elde edilen sonuçlar, Kanıt Tabanlı Sübjektif Mantık (EBSL) operatörleri ile birleştirilir54. EBSL atıf çerçevesi tam olarak yayın mecrasına çıpalanmadığı için açıkça işaretlenmiştir54. EBSL, belirsizliği trust ağları üzerinden taşırken geleneksel çarpım operatörlerinin yarattığı tutarsızlıkları gidermek için kanıt ağırlıklandırma yöntemini kullanır54.  
Bağımsız iki kanıt kaynağından gelen fikirler, EBSL uzlaşma (consensus ![][image46]) operatörü ile birleştirilir. Kanıt uzayında ham destek değerleri (![][image47] ve ![][image48]) toplanır54:  
![][image49]  
Elde edilen toplam kanıt değeri, tetrahedron koordinatlarına geri dönüştürülür54:  
![][image50]  
Burada ![][image51] önsel ağırlık sabitidir (genellikle ![][image52] olarak alınır)54.  
SHACL onarım aşamasında birden fazla alternatif minimal onarım (stable models) üretildiğinde, her bir onarımın geçerlilik olasılığı paraconsistent olasılık dağılımı ile hesaplanır12. Bir ![][image53] olgusunun tutarlı onarımlar kümesindeki (![][image54]) dağılımı şu şekilde formüle edilir:  
![][image55]

### **Çıkarım Kanıt Ağaçlarının warded forest Üzerinden Taşınması**

Sistemde üretilen her bir kısıt çözüm sonucunun kaynağı ve doğruluğu, Warded Datalog± kovalama sürecinde oluşan **warded forest** çıkarım ağaçları üzerinden izlenir4.  
Harici çözücülerin (örn. Z3 veya clingo) ürettiği doğrulanabilirlik ve çözüm adımları, warded forest çıkarım ağacında yaprak düğümler (leaf nodes) olarak konumlandırılır. Bu yaprak düğümler, ilgili çözücü eyleminin PCAA sözleşmesinden elde edilen Ed25519 imzalı CAVA sertifikasını taşır19. Böylece, sorgu katmanına sunulan her nihai bilginin tam olarak hangi tümdengelim adımlarıyla türetildiği, hangi kısıt çözücü tarafından hangi parametrelerle onarıldığı ve bu süreçteki sübjektif belirsizlik derecesi, kökünden yaprağına kadar kesintisiz ve şeffaf bir şekilde kanıtlanabilir4.

## **PROJECT UPDATE**

### **1\. Ana Kararlar ve Gerekçeleri**

* **Karar 1**: Kısıt çözme süreçlerinde, yoğun aritmetik ve eşitlik tabanlı problemler için Formulog tarzı SMT (Z3) entegrasyonu; yapısal onarım ve SHACL doğrulaması için ise clingo tabanlı ASP entegrasyonu seçilmiştir7.  
  * *Gerekçe*: SMT çözücüler sürekli/kesikli sayısal eşitliklerde ve kuramsal birinci derece mantık kısıtlarında en yüksek performansı gösterirken6, ASP çözücüler monotonik olmayan arama alanlarında ve kardinalite-minimal veya ağırlıklı maksimal onarım problemlerinde benzersiz optimizasyon yeteneklerine sahiptir10.  
* **Karar 2**: OQ-023 semantik ölçeklenebilirlik riskini yönetmek amacıyla, çıkarım kovalama (chase) sürecinde geleneksel BFS yarı-saf (semi-naive) değerlendirme yerine Eager Concurrent Evaluation (DFS) stratejisine geçilmiştir47.  
  * *Gerekçe*: CDCL tabanlı kısıt çözücülerin çıkarım esnasında erken backtracking yapabilmesi için derinlemesine arama (DFS) ile çelişkileri hızla yakalaması, paralel çıkarım dallarının sequential (ardışık) inanç revizyonu kaskadlarını tetiklemeden önce budanmasını sağlar30.

### **2\. Yerleşik Altyapı ile Çelişkiler ve Çözümleri**

* **Çelişki**: Platformun yerleşik append-only defter kuralı (fiziksel silmenin olmaması), SHACL onarım aşamasında clingo tarafından üretilen "veri silme" (![][image28]) eylemleriyle çelişmektedir12.  
* **Çözüm**: "Silme" eylemleri depolama katmanında fiziksel bir silmeye dönüştürülmez. Çift zamanlı (bitemporal) mimari kullanılarak, silinmesi önerilen verinin geçerli sürümünün işlem zamanı (transaction-time) aralığı kapatılır. Böylece veri geçmişte kalır ancak eklemeli ve mühürlü Merkle-DAG yapısı bozulmadan korunur.

### **3\. Yeni Açık Sorular**

> 1. DatalogMTL'deki yoğun rasyonel zaman aralıkları (![][image34]) üzerinde çalışırken, clingo-sınıfı çözücülerin sonlu topraklama (finite grounding) gereksinimi ile sürekli zaman parametreleri arasındaki uyum, karmaşık onarımlar sırasında karar verilebilirliği nasıl etkiler11?  
> 2. VSA/HDC (Hyperdimensional Computing) hesaplama düzleminin ürettiği yüksek boyutlu vektör temsilleri, clingo'nun disjunctive arama alanını daraltacak önsel sezgisel (heuristics) sınır değerleri üretmek için doğrudan kullanılabilir mi?

### **4\. Önerilen ADR Kayıtları**

#### **ADR-015: İki Modlu (Bimodal) Çözücü Geçitleri için PCAA/CAVA Mühürlemesi**

* **Durum**: Önerildi  
* **Bağlam**: Tümdengelim omurgası ile harici çözücüler (Z3, clingo) arasındaki veri el sıkışmalarının güvenli ve izlenebilir olması gerekmektedir19.  
* **Karar**: Çözücülere gönderilen her kısıt görevi PCAA 5-adımlı sözleşmesi ile yönetilecek ve CAVA katmanı tarafından üretilen Ed25519 imzalı mühürlerle append-only deftere yazılacaktır19.  
* **Sonuçlar**: Harici çözücülerin hesaplama hataları veya manipülasyonları anında tespit edilebilir ve tüm kararların matematiksel kanıt zinciri bitemporal olarak saklanır20.

#### **ADR-016: SHACL Onarımlarındaclingo/clasp Kullanımı ve Bitemporal Eşleme**

* **Durum**: Önerildi  
* **Bağlam**: SHACL kısıt ihlallerinin kardinalite-minimal ve maksimal düzeyde onarılması gerekmektedir12.  
* **Karar**: İhlal durumunda RDF-star alt grafikleri clingo programına dönüştürülerek onarım modelleri üretilecek, silme çıktıları bitemporal sürüm kapatma olarak eklemeli deftere yansıtılacaktır12.  
* **Sonuçlar**: Bilgi bütünlüğü korunurken, sistemin kendi kendini onarma yeteneği matematiksel olarak en az değişiklik gerektiren kararlı modellere bağlanır13.

### **5\. Öz Değerlendirme ve En Zayıf Atıf**

* **Güven Derecelendirmesi**: ![][image56]  
* **En Zayıf Atıf**: Belge genelinde yer alan EBSL (Evidence-Based Subjective Logic) formülasyonları ve trust transitivity hesaplamaları, kuramsal olarak çok güçlü olmakla birlikte, atıf yapılan kaynaklardaki54 mecra ve yayın yılı tanımlarının tam olarak akademik bir dizinde (venue) çıpalanmamış olması nedeniyle en zayıf atıf olarak işaretlenmiştir. Bu durum, kuramsal hesaplamaların geçerliliğini etkilememekle birlikte kütüphane entegrasyonu sırasında yakından takip edilmelidir.

#### **Alıntılanan çalışmalar**

> 1. The Vadalog System Datalog-based Reasoning for Knowledge Graphs \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613](https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613)  
> 2. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- VLDB Endowment, [https://www.vldb.org/pvldb/vol11/p975-bellomarini.pdf](https://www.vldb.org/pvldb/vol11/p975-bellomarini.pdf)  
> 3. Vadalog \- Wikipedia, [https://en.wikipedia.org/wiki/Vadalog](https://en.wikipedia.org/wiki/Vadalog)  
> 4. Vadalog \- Grokipedia, [https://grokipedia.com/page/vadalog](https://grokipedia.com/page/vadalog)  
> 5. Reasoning in Warded Datalog+/- with Harmful Joins \- CEUR-WS.org, [https://ceur-ws.org/Vol-3194/paper35.pdf](https://ceur-ws.org/Vol-3194/paper35.pdf)  
> 6. Answer set programming (ASP) is the powerhouse technology you've never heard of, [https://blog.greenberg.science/posts/answer-set-programming-powerhouse-tech/](https://blog.greenberg.science/posts/answer-set-programming-powerhouse-tech/)  
> 7. Formulog: Datalog for SMT-Based Static Analysis \- Computer Science Department, [https://cs.pomona.edu/\~michael/papers/oopsla2020\_formulog.pdf](https://cs.pomona.edu/~michael/papers/oopsla2020_formulog.pdf)  
> 8. Datalog for SMT-Based Static Analysis \- Formulog \- arXiv, [https://arxiv.org/pdf/2009.08361](https://arxiv.org/pdf/2009.08361)  
> 9. Formulog: ML \+ Datalog \+ SMT \- mgreenblog \- Michael Greenberg, [https://blog.greenberg.science/posts/formulog-ml-datalog-smt/](https://blog.greenberg.science/posts/formulog-ml-datalog-smt/)  
> 10. From SMT to ASP: Solver-Based Approaches to Solving Datalog Synthesis-as-Rule-Selection Problems, [https://people.seas.harvard.edu/\~chong/pubs/popl2023-asp.pdf](https://people.seas.harvard.edu/~chong/pubs/popl2023-asp.pdf)  
> 11. Clingcon: The Next Generation, [https://www.cs.uni-potsdam.de/wv/publications/DBLP\_journals/tplp/BanbaraKOS17.pdf](https://www.cs.uni-potsdam.de/wv/publications/DBLP_journals/tplp/BanbaraKOS17.pdf)  
> 12. Repairing SHACL Constraint Violations using Answer Set Programming, [https://aic.ai.wu.ac.at/\~polleres/publications/ahme-etal-2022ISWC.pdf](https://aic.ai.wu.ac.at/~polleres/publications/ahme-etal-2022ISWC.pdf)  
> 13. A Logic Programming Approach to Repairing SHACL Constraint Violations \- reposiTUm, [https://repositum.tuwien.at/bitstream/20.500.12708/225025/1/Ahmetaj-2025-Transactions%20on%20Graph%20Data%20and%20Knowledge-vor.pdf](https://repositum.tuwien.at/bitstream/20.500.12708/225025/1/Ahmetaj-2025-Transactions%20on%20Graph%20Data%20and%20Knowledge-vor.pdf)  
> 14. Clingcon: The next generation\* | Theory and Practice of Logic Programming | Cambridge Core, [https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/clingcon-the-next-generation/68025C9BAAB8F62B8DE7CA32F457F227](https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/clingcon-the-next-generation/68025C9BAAB8F62B8DE7CA32F457F227)  
> 15. Constraint Logic Programming for Real-World Test Laboratory Scheduling \- Association for the Advancement of Artificial Intelligence (AAAI), [https://cdn.aaai.org/ojs/16789/16789-13-20283-1-2-20210518.pdf](https://cdn.aaai.org/ojs/16789/16789-13-20283-1-2-20210518.pdf)  
> 16. \[1705.04569\] Clingcon: The Next Generation \- arXiv, [https://arxiv.org/abs/1705.04569](https://arxiv.org/abs/1705.04569)  
> 17. A SHACL-based Data Consistency Solution for Contract Compliance Verification (Extended Paper) \- arXiv, [https://arxiv.org/pdf/2507.15420](https://arxiv.org/pdf/2507.15420)  
> 18. Inconsistency Handling in DatalogMTL \- IJCAI, [https://www.ijcai.org/proceedings/2025/0487.pdf](https://www.ijcai.org/proceedings/2025/0487.pdf)  
> 19. \[2607.13716\] CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/abs/2607.13716](https://arxiv.org/abs/2607.13716)  
> 20. Proof-Carrying Agent Actions: Model-Agnostic Runtime Governance for Heterogeneous Agent Systems \- arXiv, [https://arxiv.org/html/2606.04104v1](https://arxiv.org/html/2606.04104v1)  
> 21. \[논문 리뷰\] Proof-Carrying Agent Actions: Model-Agnostic Runtime, [https://www.themoonlight.io/ko/review/proof-carrying-agent-actions-model-agnostic-runtime-governance-for-heterogeneous-agent-systems](https://www.themoonlight.io/ko/review/proof-carrying-agent-actions-model-agnostic-runtime-governance-for-heterogeneous-agent-systems)  
> 22. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/html/2607.13716v1](https://arxiv.org/html/2607.13716v1)  
> 23. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/pdf/2607.13716](https://arxiv.org/pdf/2607.13716)  
> 24. \[Literature Review\] CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- Moonlight, [https://www.themoonlight.io/en/review/cava-canonical-action-verification-and-attestation-for-runtime-governance-of-agentic-ai-systems](https://www.themoonlight.io/en/review/cava-canonical-action-verification-and-attestation-for-runtime-governance-of-agentic-ai-systems)  
> 25. Conceptual Modeling of Legal Relations \- ResearchGate, [https://www.researchgate.net/profile/Giancarlo-Guizzardi-2/publication/327873759\_Conceptual\_Modeling\_of\_Legal\_Relations\_37th\_International\_Conference\_ER\_2018\_Xi'an\_China\_October\_22-25\_2018\_Proceedings/links/5d486181299bf1995b69379a/Conceptual-Modeling-of-Legal-Relations-37th-International-Conference-ER-2018-Xian-China-October-22-25-2018-Proceedings.pdf](https://www.researchgate.net/profile/Giancarlo-Guizzardi-2/publication/327873759_Conceptual_Modeling_of_Legal_Relations_37th_International_Conference_ER_2018_Xi'an_China_October_22-25_2018_Proceedings/links/5d486181299bf1995b69379a/Conceptual-Modeling-of-Legal-Relations-37th-International-Conference-ER-2018-Xian-China-October-22-25-2018-Proceedings.pdf)  
> 26. Applying UFO-L Legal Core Ontology to Bridge Legal and Accounting Domains \- CEUR-WS.org, [https://ceur-ws.org/Vol-4129/paper2.pdf](https://ceur-ws.org/Vol-4129/paper2.pdf)  
> 27. Ontological Analysis of Policy-based Decision Making, [https://www.utwente.nl/en/eemcs/vmbo2025/vmbo2024-previous-edition/papers/vmbo2024-paper-6.pdf](https://www.utwente.nl/en/eemcs/vmbo2025/vmbo2024-previous-edition/papers/vmbo2024-paper-6.pdf)  
> 28. Legal Power-Subjection Relations: Ontological Analysis and Modeling Pattern \- https ://ris.utwen te.nl, [https://ris.utwente.nl/ws/files/300281715/978\_3\_031\_17995\_2\_5.pdf](https://ris.utwente.nl/ws/files/300281715/978_3_031_17995_2_5.pdf)  
> 29. Ontological analysis of policy-based decision making \- CEUR-WS.org, [https://ceur-ws.org/Vol-3821/paper7.pdf](https://ceur-ws.org/Vol-3821/paper7.pdf)  
> 30. Multiple Kernel Contraction \- SciSpace, [https://scispace.com/pdf/multiple-kernel-contraction-4zkw35qxmq.pdf](https://scispace.com/pdf/multiple-kernel-contraction-4zkw35qxmq.pdf)  
> 31. An Comparative Analysis of Different Models of Belief Revision using Information from Multiple Sources \- SEDICI, [http://sedici.unlp.edu.ar/bitstream/handle/10915/21689/Documento\_completo.pdf?sequence=1\&isAllowed=y](http://sedici.unlp.edu.ar/bitstream/handle/10915/21689/Documento_completo.pdf?sequence=1&isAllowed=y)  
> 32. (PDF) Prioritized and Non-prioritized Multiple Change on Belief Bases \- ResearchGate, [https://www.researchgate.net/publication/227196551\_Prioritized\_and\_Non-prioritized\_Multiple\_Change\_on\_Belief\_Bases](https://www.researchgate.net/publication/227196551_Prioritized_and_Non-prioritized_Multiple_Change_on_Belief_Bases)  
> 33. Explanation-based Belief Revision: Moving Beyond Minimalism to Explanatory Understanding \- arXiv, [https://arxiv.org/html/2405.19238v1](https://arxiv.org/html/2405.19238v1)  
> 34. (PDF) Logics of deontic inconsistency \- ResearchGate, [https://www.researchgate.net/publication/228940525\_Logics\_of\_deontic\_inconsistency](https://www.researchgate.net/publication/228940525_Logics_of_deontic_inconsistency)  
> 35. The most natural paradefinite logic relative to classical logic \- arXiv, [https://arxiv.org/pdf/2601.04081](https://arxiv.org/pdf/2601.04081)  
> 36. (PDF) On a four-valued logic of formal inconsistency and formal undeterminedness \- ResearchGate, [https://www.researchgate.net/publication/366027187\_On\_a\_four-valued\_logic\_of\_formal\_inconsistency\_and\_formal\_undeterminedness](https://www.researchgate.net/publication/366027187_On_a_four-valued_logic_of_formal_inconsistency_and_formal_undeterminedness)  
> 37. THE POTENTIALITIES OF NON-STANDARD THEORIES OF PROBABILTY The Logic of Evidence and Truth LET F , an extension of the Belnap-Dun \- SCAN 2023, [https://scan2023.mi-ras.ru/files/carnielli-abstract.pdf](https://scan2023.mi-ras.ru/files/carnielli-abstract.pdf)  
> 38. Where the truth lies: a paraconsistent approach to Bayesian epistemology \- cle.unicamp.br, [https://www.cle.unicamp.br/eprints/index.php/CLE\_e-Prints/article/download/1634/1250/2758](https://www.cle.unicamp.br/eprints/index.php/CLE_e-Prints/article/download/1634/1250/2758)  
> 39. Paraconsistent Logic \- Stanford Encyclopedia of Philosophy, [https://plato.stanford.edu/entries/logic-paraconsistent/](https://plato.stanford.edu/entries/logic-paraconsistent/)  
> 40. Consistent Query Answering over SHACL Constraints \- KR Proceedings, [https://proceedings.kr.org/2024/1/kr2024-0001-ahmetaj-et-al.pdf](https://proceedings.kr.org/2024/1/kr2024-0001-ahmetaj-et-al.pdf)  
> 41. Consistent Query Answering over SHACL Constraints (Extended Abstract), [https://ceur-ws.org/Vol-3954/paper1182.pdf](https://ceur-ws.org/Vol-3954/paper1182.pdf)  
> 42. Repairing SHACL Constraint Violations Using Answer Set Programming \- ISWC 2022, [https://iswc2022.semanticweb.org/wp-content/uploads/2022/11/978-3-031-19433-7\_22.pdf](https://iswc2022.semanticweb.org/wp-content/uploads/2022/11/978-3-031-19433-7_22.pdf)  
> 43. Multiple Revision in Description Logics \- CEUR-WS.org, [https://ceur-ws.org/Vol-2438/paper3.pdf](https://ceur-ws.org/Vol-2438/paper3.pdf)  
> 44. Datalog-based Reasoning for Knowledge Graphs \- CEUR-WS.org, [https://ceur-ws.org/Vol-2369/short13.pdf](https://ceur-ws.org/Vol-2369/short13.pdf)  
> 45. An Overview of Vadalog: a System for Reasoning over Large Knowledge Graphs \- CEUR-WS.org, [https://ceur-ws.org/Vol-3194/paper36.pdf](https://ceur-ws.org/Vol-3194/paper36.pdf)  
> 46. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- arXiv, [https://arxiv.org/pdf/1807.08709](https://arxiv.org/pdf/1807.08709)  
> 47. Making Formulog Fast: An Argument for Unconventional Datalog Evaluation \- Harvard School of Engineering and Applied Sciences, [https://people.seas.harvard.edu/\~chong/pubs/oopsla2024-formulog-system.pdf](https://people.seas.harvard.edu/~chong/pubs/oopsla2024-formulog-system.pdf)  
> 48. Goal-Driven Reasoning in DatalogMTL with Magic Sets \- arXiv, [https://arxiv.org/html/2412.07259v5](https://arxiv.org/html/2412.07259v5)  
> 49. Practical Reasoning in DatalogMTL \- arXiv, [https://arxiv.org/pdf/2401.02869](https://arxiv.org/pdf/2401.02869)  
> 50. A Datalog Rewriting Algorithm for Warded Ontologies \- IJCAI, [https://www.ijcai.org/proceedings/2025/0485.pdf](https://www.ijcai.org/proceedings/2025/0485.pdf)  
> 51. Subjective logic \- Grokipedia, [https://grokipedia.com/page/Subjective\_logic](https://grokipedia.com/page/Subjective_logic)  
> 52. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 53. Describing and Quantifying Contradiction between Pieces of Evidence via Belnap Dunn Logic and Dempster-Shafer Theory \- isipta 2023, [https://isipta23.sipta.org/wp-content/uploads/2023/07/3Frittella.pdf](https://isipta23.sipta.org/wp-content/uploads/2023/07/3Frittella.pdf)  
> 54. Evidence-based discounting rule in subjective logic \- SciSpace, [https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf](https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf)  
> 55. Evidence-based Subjective Logic | Encyclopedia MDPI, [https://encyclopedia.pub/entry/32600](https://encyclopedia.pub/entry/32600)




---

## BIBLE INTEGRATION RECORD (2026-07-22, v0.5.4)

Integrated into COMPANY_BIBLE.md v0.5.4 → **ADR-038** (bimodal Datalog±↔SMT/ASP certified hand-off; reasoning-vs-Phase5-optimization boundary) and **ADR-039** (SHACL repair via clingo ASP; clingo delete→bitemporal transaction-time close). Doc's self-proposed ADR-015/016 renumbered (both taken — 015 is C5, 016 is extraction). Contributes to ADR-034 (Eager Concurrent DFS). Opened OQ-031.
