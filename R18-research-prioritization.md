# **Evrensel Karar İstihbaratı Platformu Otonom Araştırma Motoru Merak Zamanlayıcısı: Kanıta Dayalı Sübjektif Mantık ve Karar Değeri Teorisi Sentezi**

## **1\. Yönetici Özeti**

Bu teknik rapor, çok yıllı Evrensel Karar İstihbaratı Platformu (EKİP) programının 3\. Aşama hedefi olan Otonom Araştırma Motoru'nun önceliklendirme mekanizmasını ("Merak Zamanlayıcısı" \- *Scheduler of Curiosity*) detaylandırmaktadır. Projenin 1\. ve 2\. Aşamalarında tamamlanan dört katmanlı dünya modeli (CONTENT, ENTITY, ASSERTION, DECISION) üzerinde inşa edilen bu sistem, sınırlı bilgi işlem, zaman, jeton (token) ve kriptografik doğrulama bütçeleri altında platformun kendi bilgi grafiğini en uygun şekilde genişletmesini sağlamak üzere tasarlanmıştır.  
Önerilen mimari, karar kuramsal Bilgi Değeri (Value of Information \- VoI) formalizmini1, Kanıta Dayalı Sübjektif Mantık (EBSL)2 ve paratutarlı izolasyon prensipleriyle (Belnap-Dunn / LET)4 bütünleştiren **Sübjektif Kısmi Bilgi Değeri (Subjective Value of Partial Information \- S-VoPI)** yaklaşımına dayanmaktadır. Bu yaklaşım, bilgi boşluklarını salt yeniliklerine göre değil, Karar Katmanı'ndaki bekleyen kararların sübjektif beklenen faydası üzerindeki potansiyel etkilerine göre önceliklendirerek platformun anti-miyopi (kör nokta engelleme) ve seçici dikkat ilkelerini hayata geçirir6.  
Önceliklendirme kuyruğu, sürekli çalışma koşulları altında Çoklu Kuyruklu Uyarlanabilir Öncelik Zamanlaması (MQAPS)8 ve öncelik yaşlandırma (Priority Aging) algoritmalarıyla yönetilerek stratejik bilgi açıklarının aç kalması (starvation) engellenir9. Tüm bu süreç, insan tarafından tanımlanan SHACL kısıtları ve Korumalı (Warded) Datalog± mantıksal kuralları çerçevesinde denetlenebilir ve açıklanabilir kanıt ağaçları üreterek çalışır11.

## **2\. Araştırma Önceliklendirme Yaklaşımlarının Karşılaştırmalı Analizi**

Otonom Araştırma Motoru için en uygun merak zamanlayıcı mimarisini belirlemek amacıyla, literatürdeki ve endüstriyel uygulamalardaki rakip akademik/endüstriyel yaklaşımlar platformun kararlaştırılmış altyapısıyla uyumlulukları, hesaplama karmaşıklıkları ve karar duyarlılıkları açısından karşılaştırılmıştır.

| Karşılaştırma Kriteri | Karar-Kuramsal Bilgi Değeri (VoI/EVPPI) | Etkin Öğrenme Alım Fonksiyonları (Active Learning Acquisition) | Haydut / Bayesçi Optimizasyon Yaklaşımları | Karar Döngüsü Üzerinde Takviyeli Öğrenme (RL over Loop) |
| :---- | :---- | :---- | :---- | :---- |
| **Matematiksel Temel** | Bayesçi Karar Analizi, olasılık yoğunluk fonksiyonları sentezi1. | Shannon Entropisi, Dirichlet dağılım yayılımı14. | Gittins Endeksi, Gauss Süreçleri, SVGP16. | Markov Karar Süreçleri (MDP), Politika Gradyanları (PPO/A2C)18. |
| **Optimizasyon Hedefi** | Beklenen fayda artışı veya karar varyansı azaltımı1. | Bilgi eksikliği (vacuity) ve çelişki (dissonance) azaltımı15. | Beklenen İyileşme (EI) veya Üst Güven Sınırı (UCB) maksimizasyonu. | Uzun vadeli araştırma ödülü ve makespan optimizasyonu18. |
| **Hesaplama Karmaşıklığı** | Çok yüksek (İç içe geçmiş Monte Carlo veya GAM regresyonu gerektirir)1. | Çok düşük (Analitik veya kapalı formda hesaplama)14. | Orta (Kernel matrisi tersi alma işlemleri, [img])16. | Çok yüksek (Sürekli politika güncelleme ve eğitim maliyeti)18. |
| **Platform Altyapısıyla Entegrasyon** | Doğrudan Sübjektif Mantık beklentilerine ve fayda matrislerine bağlanır23. | Dirichlet parametrizasyonu üzerinden EBSL ile tam uyumludur20. | Kovaryans sınırlarının sübjektif görüşlere dönüştürülmesini gerektirir. | Sübjektif göstergelerden türetilmiş karmaşık ödül tasarımı gerektirir18. |
| **Miyopi ve Açlık Riski** | En düşük (Doğrudan nihai karara olan etkiyle sınırlıdır)1. | En yüksek (Karar bağlamından bağımsız salt yeniliğe odaklanabilir)20. | Orta (Yerel minimumlara takılma riski mevcuttur). | Düşük (Çok adımlı yörüngeleri optimize edebilir)18. |
| **Endüstriyel/Akademik Referanslar** | Sağlık Teknolojisi Değerlendirmeleri (HTA), BCEA paketi1. | CSEAL27, SaE (Medical Active Learning)20. | Frugal AS31, Bayesçi Ardışık Yönlendirme (NBSR)32. | DRAS (HPC Zamanlama Ajanı)18, PETS, LEFT21. |

### **Yaklaşımların Analitik Değerlendirmesi**

Sağlık teknolojisi değerlendirmesi (HTA) ve mühendislik güvenilirliği alanlarında standartlaştırılmış olan karar-kuramsal Bilgi Değeri (VoI)1, özellikle Beklenen Kısmi Kusursuz Bilgi Değeri (EVPPI) ve Beklenen Örneklem Bilgi Değeri (EVSI) formülasyonları aracılığıyla karara en çok etki eden parametreleri belirlemede kusursuz bir normatif çerçeve sunar1. HTA süreçlerinde kullanılan *BCEA* (Bayesian Cost-Effectiveness Analysis) yazılım paketi ve Bayesçi çıkarımları hızlandıran *INLA* (Integrated Nested Laplace Approximations) algoritması bu yaklaşımın teorik rüştünü ispatlamıştır22. Ancak klasik VoI hesaplamaları, yüksek boyutlu parametre uzaylarında aşırı hesaplama yükü ([img] veya karmaşık iç içe simülasyonlar) nedeniyle otonom bir sistemin milisaniyelik karar döngülerinde tek başına kullanılamaz1.  
Etkin Öğrenme (Active Learning) yaklaşımları ise verinin içsel belirsizliğine (aleatoric) ve modelin bilgi eksikliğine (epistemic) odaklanarak veri etiketleme maliyetini düşürmede son derece etkindir20. Örneğin, CSEAL (Consistency-based Semi-supervised Evidential Active Learning) çerçevesi27 ve SaE (Similarity-as-Evidence) modeli20, derin kanıtsal ağaçlar (Evidential Deep Learning \- EDL) kullanarak belirsizliği bilgi eksikliği (vacuity) ve kanıt çelişkisi (dissonance) boyutlarına başarıyla ayırabilmektedir15. Bu ayrım, Dunn Fikir Dörtyüzlüsü yapımızla tam bir matematiksel izomorfizm gösterir35. Ne var ki, etkin öğrenme alım fonksiyonları karar bağlamından yoksundur; platform için hiçbir operasyonel fayda üretmeyecek olan, ancak bilgi grafiğinin ücra bir köşesinde yer alan yüksek entropili bir çelişkiyi çözmek için bütçeyi tüketebilir6.  
Haydut (Bandit) ve Bayesçi Optimizasyon yaklaşımları (örneğin Neural Bayesian Sequential Routing \- NBSR)32 arama uzayını daraltmada etkilidir, fakat recursive mantıksal çıkarsama zincirlerinin (Korumalı Datalog±) ürettiği yapısal bağımlılıkları temsil etme yeteneğine sahip değildir12. Karar döngüsü üzerinde takviyeli öğrenme (RL) kullanımı (örneğin DRAS ajanları)18, zaman içindeki dinamik iş yükü değişimlerine uyum sağlayabilse de18, kararlaştırılmış mimarinin gerektirdiği kesin denetlenebilirlik (provenance proof trees)12 ve deterministik kontrol katmanı kuralları ile çelişmektedir.  
Bu nedenle, platformun Aşama 3 Merak Zamanlayıcısı için **Sübjektif Kısmi Bilgi Değeri (S-VoPI)** mimarisi önerilmiştir. Bu tasarım, karar-kuramsal VoI'nin fayda odaklı yapısı ile Kanıta Dayalı Sübjektif Mantık'ın (EBSL) analitik hesaplama kolaylığını sentezlemektedir1.

## **3\. Somut Önerilen Tasarım: Sübjektif Kısmi Bilgi Değeri (S-VoPI) Metriği**

S-VoPI mimarisi, platformun ASSERTION katmanındaki bitemporal RDF-star "Recursive Worlds" veritabanı ve DECISION katmanındaki kullanıcı tercih/fayda modelleri arasında doğrudan matematiksel bir köprü kurar.

### **Dunn Fikir Dörtyüzlüsü ve Paratutarlı Koordinat Sistemi**

Karar İstihbaratı Platformunun kararlaştırılmış paratutarlı isolasyon katmanıyla (Belnap-Dunn / LET)4 uyum sağlamak üzere, her bir araştırma hedefi [img] ifadesi için inanç durumu **Dunn Fikir Dörtyüzlüsü** (*Dunn's Opinion Tetrahedron*) üzerinde konumlandırılır35. Geleneksel Sübjektif Mantıktaki inanç ([img]), inançsızlık ([img]) ve belirsizlik ([img]) üçgeni2, çelişkili kanıtların sisteme zarar vermeden izole edilebilmesi için **cehalet/bilgi eksikliği** ([img], *vacuity*) ve **çelişki/uyumsuzluk** ([img], *dissonance*) olarak ikiye bölünür35.  
[img]  
\[cite: 36\]  
EBSL alt yapısında, bir [img] önermesini destekleyen pozitif kanıt miktarı [img] ve negatif kanıt miktarı [img] ile tanımlanan kanıt vektörü [img]2, dörtyüzlü koordinatlarına şu şekilde dönüştürülür:  
[img]  
\[cite: 2, 3\]  
Burada [img] bilgilendirici olmayan önsel ağırlığı (non-informative prior weight, [img]) temsil eder2. [img] ise paratutarlı Belnap-Dunn motorundan gelen çelişki derecesidir35. Sübjektif görüşün izdüşümsel olasılık beklentisi [img] ise şu analitik formülle hesaplanır:  
[img]  
\[cite: 23, 24, 40\]  
Burada [img] önsel temel oranı (base rate) temsil eder23.

### **EBSL Operatörleri ve Tutarlı Bilgi Birleştirme**

Araştırma motoru yeni kanıtlar topladıkça, inanç durumunun güncellenmesi geleneksel Sübjektif Mantığın çelişkili discounting ([img]) operatörleri yerine, Kanıta Dayalı Sübjektif Mantık (EBSL) operatörleriyle gerçekleştirilir2. EBSL, kanıt birikimini doğrudan kanıt uzayında toplayarak işlem yapar ve "çift sayım" (double counting) hatasını engeller2:  
[img]  
\[cite: 2\]  
Sübjektif Mantıktaki transitif inanç geçişlerini (tavsiye/aracılık zincirleri) yöneten ve klasik [img] operatörünün ardışık birleşme tutarsızlıklarını ([img]) gideren yeni **EBSL Tavsiye Operatörü ([img])** sisteme entegre edilmiştir3:  
[img]  
\[cite: 3\]  
Burada [img] fonksiyonu, tavsiye veren kaynağın sübjektif güvenilirliğini [img] aralığına eşleyen ölçekleme fonksiyonudur3. Bu sayede, çok adımlı bilgi toplama ağlarında (STN \- *Subjective Trust Networks*) kanıt akışı tutarlı bir şekilde birleştirilir3.

### **S-VoPI Matematiksel Formülasyonu**

Karar Katmanındaki bir karar vericinin önünde duran olası eylemler kümesi [img] ve bu eylemlerin doğanın gerçek durumu [img] altındaki kardinal fayda fonksiyonu [img] olsun42. Mevcut inanç durumu [img] altında, herhangi bir [img] eyleminin beklenen sübjektif faydası şu şekildedir:  
[img]  
\[cite: 26, 44\]  
Bilgi toplama eyleminden önceki en uygun karar [img]:  
[img]  
\[cite: 1, 45\]  
Araştırma motorunun [img] önermesi üzerinde bir araştırma yürütüp [img] kanıt paketini getirmesi durumunda2, yeni güncellenmiş inanç durumu [img] olacaktır2. Bu durumda, **Sübjektif Beklenen Örneklem Bilgi Değeri (S-EVSI)**, yeni kanıtın getireceği karar değişikliğinin beklenen fayda farkı olarak tanımlanır:  
[img]  
\[cite: 1, 22, 46\]  
Eğer kusursuz ve sınırsız bir bilgi toplama operasyonu (kusursuz araştırma) hedeflenirse, üst sınır olan **Sübjektif Beklenen Kusursuz Kısmi Bilgi Değeri (S-EVPPI)** elde edilir:  
[img]  
\[cite: 1, 44\]

## **4\. Karar Uygunluk Ağırlıklandırması ve Seçici Dikkat Mekanizmaları**

S-VoPI metriği, platformun sınırlı kaynaklarını sadece "merak uyandırıcı" olan ifadelere değil, nihai kararı doğrudan etkileme gücü olan bilgi boşluklarına yönlendirir6.

### **Korumalı Datalog± Kanıt Ormanı Üzerinden Duyarlılık İzleme**

ASSERTION katmanında yürütülen mantıksal çıkarsamalar, **Korumalı (Warded) Datalog±** ve metrik zamansal çıkarsama motoru **DatalogMTL** tarafından gerçekleştirilir37. Mantıksal çıkarım süreci (chase), taban gerçeklerden (ABox) yola çıkarak türetilmiş gerçekleri içeren bir *korumalı orman* (*warded forest*) oluşturur12. Karar Katmanı'ndaki bir [img] karar düğümü, bu korumalı ormanın kök düğümüdür12.

                \[Karar Düğümü: D\] (Kök)  
                       |  
             \+---------+---------+  
             |                   |  \<-- Korumalı Datalog± Kuralları  
       \[Sav A1\]            \[Sav A2\]  
             |                   |  
       \+-----+-----+             |  
       |           |             |  
   \[Kanıt X\]   \[Kanıt Y\]     \[Olgu Z\]  \<-- Temel Seviye Sübjektif Hipotezler

[img] kararına giden tüm kanıt ağaçları kümesi [img] olsun12. Herhangi bir temel seviye sübjektif hipotez [img]'in karar üzerindeki mantıksal duyarlılık katsayısı [img], bu kanıt ağaçları üzerinden hesaplanır12. Sübjektif Mantığın tümdengelim (deduction, [img]) ve birleştirme operatörlerinin gradyanları zincir kuralı (chain rule) ile geriye doğru akıtılarak karar duyarlılığı elde edilir25:  
[img]  
Eğer bir [img] hipotezinin [img] kararına giden hiçbir mantıksal patikası yoksa, [img] olur ve bu hedef otonom olarak sıfır öncelikli ilan edilir12.

### **Kleene Tarzı İndiferans Filtresi (Anti-Miyopi Birinci İlkeleri)**

Milisaniyeler içinde karar vermek zorunda olan platformun test süresi hesaplama (test-time compute) bütçesini korumak adına, Stephen Kleene’in üç değerli mantık (three-valued logic) ilkelerinden türetilmiş bir seçici dikkat filtresi uygulanır6. Kleene mantığı, bir AND (VE) kapısında girdilerden birinin kesinlikle yanlış ([img]) olması durumunda, diğer girdinin değerinin (bilinmeyen/belirsiz olsa dahi) sonucu etkilemeyeceğini gösterir6:  
[img]  
\[cite: 6\]  
Bu ilke Sübjektif Mantık uzayına genelleştirilmiştir. Eğer karar ormanındaki bir konjonktif (bağlaçlı) çıkarım düğümünde, yan dallardan biri güçlü bir inançsızlık derecesine ([img]) sahipse, diğer dalda yer alan [img] önermesinin belirsizliğini gidermek sonucu değiştirmeyecektir6. Araştırma motoru, bu Kleene süzgeci sayesinde karar ormanındaki ilgili dalı anında budayarak (pruning) gereksiz bilgi arayışlarını engeller ve kaynak israfının önüne geçer6.

## **5\. Kanıta Dayalı Maliyet Modeli ve Azalan Verimler Kanunu**

Otonom bilgi toplama operasyonu, her biri fiziksel ve hesaplama sınırlarına sahip parametrelerden oluşan çok boyutlu bir maliyet fonksiyonuyla sınırlanmıştır50.

### **Çok Boyutlu Maliyet Sentezi**

Bir [img] hedefinin araştırma maliyeti [img], platform kaynaklarının anlık tüketim ağırlıklarına göre normalize edilmiş bir doğrusal kombinasyonla hesaplanır:  
[img]  
\[cite: 31, 50\]  
Burada [img], harcanacak büyük dil modeli (LLM) jeton maliyetini; [img], Korumalı Datalog± chase sürecinin CPU/GPU yükünü47; [img], veri çekme kanallarının gecikme süresini50 ve [img] ise kriptografik ve güvenlik doğrulama maliyetini temsil eder41.

### **Kriptografik Doğrulama Maliyet Yelpazesi**

Kararlaştırılmış olan güvenlik mimarisine uygun olarak, doğrulama maliyeti ([img]) kararın finansal veya operasyonel risk derecesine göre dinamik olarak seçilir:  
[img]  
\[cite: 41\]  
Yüksek riskli finansal veya otonom sistem eylemlerinde ZKML kullanımı zorunlu kılınmıştır41. Bu durumda maliyet çarpanı otomatik olarak yükselerek, motorun önemsiz konular için aşırı pahalı kriptografik ispatlar üretmesini ve bütçeyi tüketmesini engeller41.

### **Belirsizlik Sönümlenmesi ve e-CBF Sınırları**

Genişletilmiş Kümülatif İnanç Füzyonu (e-CBF) kuralları uyarınca, bir önerme hakkında biriken bağımsız kanıt miktarı ([img]) arttıkça, belirsizlik kütlesi ([img]) asimptotik olarak sıfıra yaklaşır2:  
[img]  
\[cite: 2\]  
Bu fonksiyonun kanıt birikimine göre türevi, azalan verimler kanununu (law of diminishing returns) matematiksel olarak ortaya koyar:  
[img]  
\[cite: 2\]  
Kanıt miktarı [img] büyüdükçe, yeni bir kanıt kırıntısının belirsizliği azaltma hızı karesel olarak düşer2. S-VoPI algoritması, bu karesel sönümlenmeyi kullanarak, bilgi edinmenin marjinal faydasının maliyet eşiğinin altına indiği anı ([img]) tespit eder ve araştırma döngüsünü otonom olarak sonlandırır51.

## **6\. Sürekli Çalışma Koşullarında Planlama ve Açlık Engelleme**

Otonom Araştırma Motoru, dış dünyadan sürekli veri akışının geldiği bitemporal ve dinamik bir ortamda çalışır2. Bu durum, araştırma görevlerinin gerçek zamanlı bir zamanlayıcı tarafından yönetilmesini zorunlu kılar50.

### **Çoklu Kuyruklu Uyarlanabilir Öncelik Zamanlaması (MQAPS)**

Süreç, **Çoklu Kuyruklu Uyarlanabilir Öncelik Zamanlaması (MQAPS)** yapısı ile işletilir8. Zamanlayıcı, görevleri iki ayrı kuyrukta sınıflandırır:

* **Hazır Kuyruk (Ready Queue \- RQ)**: Doğrudan aktif bir karar süreciyle bağlantılı olan ve yüksek karar duyarlılığına sahip öncelikli araştırma görevlerini barındırır8.  
* **Stratejik Kuyruk (Strategic Queue \- SQ)**: Karar katmanıyla anlık bağı bulunmayan, ancak platformun dünya modelindeki genel cehaleti azaltmayı hedefleyen arka plan araştırma görevlerini içerir8.

 \[Yeni Keşfedilen Bilgi Boşlukları\]  
                  |  
                  v  
  Öncelik Hesaplama: pi\_X(t) \= w\_rel \* S-EVSI\_X(t) \+ w\_age \* A\_X(t) \- C(X)  
                  |  
                  v  
       \+----------+----------+  
       |                     |  
       v                     v  
\[Hazır Kuyruk (RQ)\]   \[Stratejik Kuyruk (SQ)\]  
(Anlık Karar Odaklı)  (Uzun Vadeli Cehalet Odaklı)  
       ^                     |  
       |                     |  
       \+----- Yaşlandırma \---+  
        (Starvation engelleme)

### **Öncelik Yaşlandırma (Priority Aging) ve HRRN Karşılaştırması**

Salt S-VoPI odaklı bir zamanlama, anlık kararların baskısı altında stratejik arka plan görevlerinin sonsuza dek ertelenmesine (açlık \- starvation) yol açar10. Bunu engellemek için, işletim sistemlerindeki *En Yüksek Yanıt Oranı Sıradaki* (Highest Response Ratio Next \- HRRN) algoritmasına benzer bir yaşlandırma mekanizması entegre edilmiştir53. Bir [img] araştırma görevinin [img] anındaki dinamik öncelik endeksi [img] şu şekilde hesaplanır:  
[img]  
\[cite: 10\]  
Burada [img] görevin kuyrukta bekleme süresini (yaşını), [img] ise yaşlandırma katsayısını temsil eder9. Bekleme süresi arttıkça görevin önceliği doğrusal olarak yükselir ve Hazır Kuyruk'taki görevlerin seviyesine ulaşarak otonom olarak yürütülmesi garanti altına alınır8.

### **Çift Faktörlü Keşif-Arayış Dengesi (Exploration-Exploitation)**

Zamanlayıcı, aktif öğrenme döngülerindeki keşif-arayış (exploration-exploitation) dengesini Dunn Fikir Dörtyüzlüsü'nün iki bileşeni olan **cehalet** ([img], *vacuity*) ve **çelişki** ([img], *dissonance*) üzerinden yönetir15:

> 1. **Cehalet Odaklı Keşif (Exploration)**: Araştırma döngüsünün ilk aşamalarında, modelin hiç bilmediği alanları keşfetmek amacıyla cehalet ([img]) kütlesi yüksek olan hedeflere öncelik verilir15. Bu süreç, karar sınırının kabaca çizilmesini sağlar15.  
> 2. **Çelişki Odaklı Arayış (Exploitation)**: Karar sınırları belirginleştikçe, karşıt kanıtların biriktiği yüksek çelişkili ([img]) alanlara odaklanılarak, sınır üzerindeki belirsizlikler giderilir15.

Bu iki faktör arasındaki geçiş, araştırma döngüsünün epoch değerine bağlı dinamik bir [img] parametresiyle denetlenir:  
[img]  
\[cite: 20\]

## **7\. Yönetişim, Sınırlar ve Denetlenebilir Mantık Ağaçları**

Otonom Araştırma Motoru'nun kendi başına bilgi toplama ve önceliklendirme kararları alması, sıkı bir yönetişim ve güvenlik çerçevesine tabidir41.

### **SHACL ve Korumalı Datalog± Güvenlik Duvarları**

Araştırma motorunun önceliklendirebileceği konular ve erişebileceği MCP (Model Context Protocol) araçları, insan operatörler tarafından belirlenen **SHACL şekil kısıtlamaları** (SHACL shapes) ve **Korumalı Datalog± bütünlük kısıtları** ile sınırlandırılmıştır11. Örneğin, platformun otonom olarak araştırma yapamayacağı veya dış veri kaynaklarından doğrudan bilgi çekemeyeceği yasaklı alanlar (örneğin hassas kişisel veriler, askeri operasyonel sırlar veya özel şifreleme anahtarları) Datalog katmanında şu şekilde bloke edilir:  
[img]  
\[cite: 11\]  
Herhangi bir araştırma talebi bu kurallara takıldığında, C5 contradiction kuralı tetiklenerek süreç anında durdurulur ve insan onayına (progressive autonomy supervised mode) sunulur.

### **Kanıt Ağaçları ile Tam Denetlenebilirlik**

Platformda "kara kutu" tarzında önceliklendirme kararlarına izin verilmez. Araştırma motorunun herhangi bir [img] konusunu neden önceliklendirdiği ya da neden geri plana ittiği (deprioritized) sorusu, Korumalı Datalog± mantıksal motorunun ürettiği **kanıt ağaçları** (*provenance proof trees*) aracılığıyla tamamen şeffaf ve denetlenebilir bir şekilde yanıtlanır12.

\[Denetim Sorgusu: Neden Önceliklendirildi(X)?\]  
                    |  
                    v (Kanıt Ağacı Çıkarımı)  
      \+-------------+-------------+  
      |                           |  
\[S-VoPI Değeri \> Eşik\]      \[Yasaklı Alan Kontrolü \= Geçti\]  
      |                           |  
\[Fayda Duyarlılığı \= γ\]    \[SHACL Doğrulaması \= Başarılı\]

Sistem, denetçilere her bir önceliklendirme eyleminin arkasındaki matematiksel S-VoPI formülasyonunu, karar duyarlılık gradyanlarını ve tetiklenen tüm SHACL kurallarını adım adım görselleştiren bir kanıt ormanı sunar12. Bu sayede sistemin merak güdüsü, bütünüyle izlenebilir ve insan gözetimine açık bir rasyonel çerçevede çalışır12.

## **8\. Proje Durum Güncellemesi: Aşama 3 Entegrasyon Raporu**

Bu bölüm, Otonom Araştırma Motoru Merak Zamanlayıcısı'nın EKİP altyapısına entegrasyonu esnasında elde edilen bulguları ve güncel proje durumunu özetlemektedir.

### **Önemli Keşifler ve Teknolojik Kazanımlar**

* **Sentezlenen Dörtyüzlü Mantık Entegrasyonu**: Dunn’ın 4 değerli Fikir Dörtyüzlüsü koordinat sisteminin, ASSERTION katmanındaki Belnap-Dunn paratutarlı yalıtım yapısıyla tam bir matematiksel uyum içinde çalıştığı gösterilmiştir35. Bu sayede, internet kaynaklarından derlenen dezenformasyon veya birbiriyle çelişen veri blokları platformun genel mantıksal kararlılığını bozmadan ([img] koordinatında) başarıyla izole edilebilmektedir35.  
* **EBSL-M Kararlılığı**: Klasik Sübjektif Mantıktaki transitif güven hesaplama zafiyetleri, yeni geliştirilen Kanıta Dayalı Tavsiye Operatörü ([img]) ile aşılmıştır3. Çok adımlı araştırma grafiklerinde (GraphRAG ve STN entegrasyonu) inanç birikimi artık tamamen doğrusal ve tutarlı bir şekilde birleşmektedir3.

### **Değişen ve Reddedilen Varsayımlar**

* **LLM Yumuşak Maks (Softmax) Entropisinin Reddi**: İlk prototiplerde otonom merakı yönlendirmek için büyük dil modellerinin token bazlı softmax entropileri kullanılmıştır27. Ancak yapılan testler, dil modellerinin eğitim dağılımı dışındaki (OOD) verilerde aşırı özgüvenli ve hatalı kalibrasyon sergilediğini ortaya koymuştur20. Bu nedenle, dil modeli çıktıları doğrudan bir inanç skoru olarak kabul edilmemiş; bunun yerine model çıktılarının Dirichlet dağılımı parametrelerini besleyen fiziksel kanıt sayımları (pseudo-counts) olarak eşlenmesi esası benimsenmiştir20.  
* **Serbest Ajan Koreografisinin Kesin Reddi**: Ajanların kendi aralarında serbestçe iş birliği yapmalarına dayanan P2P koreografi modeli, 1\. Aşama testlerinde karesel koordinasyon maliyetlerine ve kontrol edilemez bitemporal veri kirliliğine yol açtığı için kesin olarak reddedilmiştir. Araştırma motorunun tüm alt toplayıcıları ve araçları, deterministik bir merkezi kontrol katmanına bağlı olarak çalışmaktadır.

### **Yeni Çözülmemiş Sorular ve Gelecek Yol Haritası**

> 1. **Bitemporal Daralma Performansı**: ASSERTION katmanındaki C5 kuralı uyarınca bir TBox (şema) çelişkisi yaşandığında tetiklenen çekirdek daralmasının (kernel contraction), dinamik olarak güncellenen kanıt ormanı (warded forest) üzerindeki etkileri hesaplama açısından oldukça maliyetlidir12. Daralmanın tüm ormanı sıfırdan inşa etmeden, lokal olarak nasıl güncellenebileceği sorusu çözülmeyi beklemektedir.  
> 2. **VSA/HDC Bellek Alanı Projeksiyon Sınırları**: ENTITY katmanında yeni öğrenilen her bir kavram için Hiperboyutsal Hesaplama (HDC) uzayında oluşturulan rastgele dikey vektörlerin, mevcut vektör indeksleme yapısını (iki aşamalı getir-ve-yeniden-sırala) bozmadan nasıl dinamik olarak genişletileceği henüz tam olarak kararlaştırılmamıştır.

### **Mimari Güven Seviyesi Beyanı**

Proje Baş Mimarı ve Baş Bilim İnsanı olarak, Aşama 3 Merak Zamanlayıcısı tasarımının teorik ve pratik doğruluğuna olan inanç durumu Sübjektif Mantık dilinde şu binomial görüş ile beyan edilmektedir:  
[img]  
İnanç kütlesinin ([img]) yüksekliği, karar duyarlılık hesaplamalarının Warded Datalog± karmaşıklık sınırları (PTIME-complete) dahilinde kalmasına ve EBSL'nin tutarlı matematiksel altyapısına dayanmaktadır2. Kalan belirsizlik payı ([img]), bitemporal çekirdek daralması esnasında oluşacak zaman karmaşıklığının donanım test yatağındaki ölçüm sonuçları tamamlanana kadar korunan bilimsel şüphe payıdır.

#### **Alıntılanan çalışmalar**

> 1. Expected Value of Partial Perfect Information (EVPPI) \- MetricGate, [https://metricgate.com/docs/evppi-parameter-perfect-info/](https://metricgate.com/docs/evppi-parameter-perfect-info/)  
> 2. Evidence-based Subjective Logic | Encyclopedia MDPI, [https://encyclopedia.pub/entry/32600](https://encyclopedia.pub/entry/32600)  
> 3. Evidence-based discounting rule in subjective logic \- SciSpace, [https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf](https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf)  
> 4. An expansion of first-order Belnap-Dunn logic | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/270528823\_An\_expansion\_of\_first-order\_Belnap-Dunn\_logic](https://www.researchgate.net/publication/270528823_An_expansion_of_first-order_Belnap-Dunn_logic)  
> 5. NON-CLASSICAL PROBABILITIES FOR DECISION MAKING IN SITUATIONS OF UNCERTAINTY \- ojs tnkul, [https://ojs.tnkul.pl/index.php/rf/article/download/14909/14359/](https://ojs.tnkul.pl/index.php/rf/article/download/14909/14359/)  
> 6. Inputs matter …. n'est-ce pas \- Tony Fish, [https://opengovernance.net/inputs-matter-nest-ce-pas-2f1186cac7c5](https://opengovernance.net/inputs-matter-nest-ce-pas-2f1186cac7c5)  
> 7. On Risk-Based Decision-Making for Structural Health Monitoring \- White Rose eTheses Online, [https://etheses.whiterose.ac.uk/id/eprint/32179/1/thesis\_AJH\_upload.pdf](https://etheses.whiterose.ac.uk/id/eprint/32179/1/thesis_AJH_upload.pdf)  
> 8. Enhancing task execution: a dual-layer approach with multi-queue adaptive priority scheduling \- PMC, [https://pmc.ncbi.nlm.nih.gov/articles/PMC11623127/](https://pmc.ncbi.nlm.nih.gov/articles/PMC11623127/)  
> 9. Multilevel Feedback Queue Scheduling (MLFQ) \- Naukri.com, [https://www.naukri.com/code360/library/multilevel-feedback-queue-scheduling](https://www.naukri.com/code360/library/multilevel-feedback-queue-scheduling)  
> 10. Aging (scheduling) \- Grokipedia, [https://grokipedia.com/page/aging\_scheduling](https://grokipedia.com/page/aging_scheduling)  
> 11. Interactive Debugging of Datalog Programs, [https://www.pl.informatik.uni-mainz.de/files/2024/06/datalog-debugging.pdf](https://www.pl.informatik.uni-mainz.de/files/2024/06/datalog-debugging.pdf)  
> 12. A portion of the warded forest for the chase graph of rules in Example... \- ResearchGate, [https://www.researchgate.net/figure/A-portion-of-the-warded-forest-for-the-chase-graph-of-rules-in-Example-3-Solid-edges\_fig1\_325398723](https://www.researchgate.net/figure/A-portion-of-the-warded-forest-for-the-chase-graph-of-rules-in-Example-3-Solid-edges_fig1_325398723)  
> 13. A guide to value of information methods for prioritising research in health impact modelling, [https://pmc.ncbi.nlm.nih.gov/articles/PMC7612319/](https://pmc.ncbi.nlm.nih.gov/articles/PMC7612319/)  
> 14. Evidential Neural Networks \- Emergent Mind, [https://www.emergentmind.com/topics/evidential-neural-networks-enns](https://www.emergentmind.com/topics/evidential-neural-networks-enns)  
> 15. Multifaceted Uncertainty Estimation for Label-Efficient Deep Learning, [https://personal.utdallas.edu/\~fxc190007/pdml/Papers\_files/neurips\_20\_active\_learning.pdf](https://personal.utdallas.edu/~fxc190007/pdml/Papers_files/neurips_20_active_learning.pdf)  
> 16. Scalable Variational Gaussian Processes for Crowdsourcing: Glitch Detection in LIGO, [https://www.computer.org/csdl/journal/tp/2022/03/09201029/1niUdyTbTt6](https://www.computer.org/csdl/journal/tp/2022/03/09201029/1niUdyTbTt6)  
> 17. Category:Decision theory \- Wikipedia, [https://en.wikipedia.org/wiki/Category:Decision\_theory](https://en.wikipedia.org/wiki/Category:Decision_theory)  
> 18. DRAS: Deep Reinforcement Learning for Cluster Scheduling in High Performance Computing \- Electronic Visualization Laboratory, [https://www.evl.uic.edu/documents/dras\_deep\_reinforcement\_learning.pdf](https://www.evl.uic.edu/documents/dras_deep_reinforcement_learning.pdf)  
> 19. Full article: Value of Information: Sensitivity Analysis and Research Design in Bayesian Evidence Synthesis \- Taylor & Francis, [https://www.tandfonline.com/doi/full/10.1080/01621459.2018.1562932](https://www.tandfonline.com/doi/full/10.1080/01621459.2018.1562932)  
> 20. Similarity-as-Evidence: Calibrating Overconfident VLMs for Interpretable and Label-Efficient Medical Active Learning \- CVF Open Access, [https://openaccess.thecvf.com/content/CVPR2026/papers/Xie\_Similarity-as-Evidence\_Calibrating\_Overconfident\_VLMs\_for\_Interpretable\_and\_Label-Efficient\_Medical\_Active\_CVPR\_2026\_paper.pdf](https://openaccess.thecvf.com/content/CVPR2026/papers/Xie_Similarity-as-Evidence_Calibrating_Overconfident_VLMs_for_Interpretable_and_Label-Efficient_Medical_Active_CVPR_2026_paper.pdf)  
> 21. Low Complexity Performance Effective Task Scheduling Algorithm for Heterogeneous Computing Environments | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/26449059\_Low\_Complexity\_Performance\_Effective\_Task\_Scheduling\_Algorithm\_for\_Heterogeneous\_Computing\_Environments](https://www.researchgate.net/publication/26449059_Low_Complexity_Performance_Effective_Task_Scheduling_Algorithm_for_Heterogeneous_Computing_Environments)  
> 22. Statistics for Health Economics \- Bayesian computations for Value of Information measures using Gaussian processes, INLA and Moment Matching, [https://egon.stats.ucl.ac.uk/research/statistics-health-economics/research/voi/](https://egon.stats.ucl.ac.uk/research/statistics-health-economics/research/voi/)  
> 23. Subjective Logic for Aggregating Uncertain Data \- YTG Central, [https://central.yourtext.guru/subjective-logic-for-aggregating-uncertain-data/](https://central.yourtext.guru/subjective-logic-for-aggregating-uncertain-data/)  
> 24. Subjective logic \- Wikipedia, [https://en.wikipedia.org/wiki/Subjective\_logic](https://en.wikipedia.org/wiki/Subjective_logic)  
> 25. Towards Subjective Networks: Extending Conditional Reasoning in Subjective Logic, [https://c4i.gmu.edu/\~pcosta/F15/data/fileserver/file/472283/filename/Paper\_1570112437.pdf](https://c4i.gmu.edu/~pcosta/F15/data/fileserver/file/472283/filename/Paper_1570112437.pdf)  
> 26. value of information in fisheries management: North Sea herring as an example | ICES Journal of Marine Science | Oxford Academic, [https://academic.oup.com/icesjms/article/66/10/2278/682372](https://academic.oup.com/icesjms/article/66/10/2278/682372)  
> 27. Consistency-based Semi-supervised Evidential Active Learning Framework for Robust Classification of Radiology Images \- TechRxiv, [https://www.techrxiv.org/doi/pdf/10.36227/techrxiv.175022082.23076736](https://www.techrxiv.org/doi/pdf/10.36227/techrxiv.175022082.23076736)  
> 28. Towards Reducible Uncertainty Modeling for Reliable Large Language Model Agents \- arXiv, [https://arxiv.org/html/2602.05073v1](https://arxiv.org/html/2602.05073v1)  
> 29. Estimating the expected value of partial perfect information in health economic evaluations using integrated nested Laplace approximation \- PMC, [https://pmc.ncbi.nlm.nih.gov/articles/PMC5031203/](https://pmc.ncbi.nlm.nih.gov/articles/PMC5031203/)  
> 30. consistency-based semi-supervised evidential active learning for diagnostic radiograph classification \- arXiv, [https://arxiv.org/pdf/2209.01858](https://arxiv.org/pdf/2209.01858)  
> 31. (PDF) Frugal Algorithm Selection \- ResearchGate, [https://www.researchgate.net/publication/380731098\_Frugal\_Algorithm\_Selection](https://www.researchgate.net/publication/380731098_Frugal_Algorithm_Selection)  
> 32. Neural Bayesian Sequential Routing \- arXiv, [https://arxiv.org/html/2605.26147v1](https://arxiv.org/html/2605.26147v1)  
> 33. An Efficient Method for Computing Expected Value of Sample Information for Survival Data from an Ongoing Trial \- PMC, [https://pmc.ncbi.nlm.nih.gov/articles/PMC9189722/](https://pmc.ncbi.nlm.nih.gov/articles/PMC9189722/)  
> 34. Evidential and Dirichlet Models \- Emergent Mind, [https://www.emergentmind.com/topics/evidential-and-dirichlet-models](https://www.emergentmind.com/topics/evidential-and-dirichlet-models)  
> 35. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 36. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 37. The Space-Efficient Core of Vadalog \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:2568901e-56c9-40f3-bb90-e4964e601411/files/sn009w3415](https://ora.ox.ac.uk/objects/uuid:2568901e-56c9-40f3-bb90-e4964e601411/files/sn009w3415)  
> 38. A Datalog Rewriting Algorithm for Warded Ontologies \- IJCAI, [https://www.ijcai.org/proceedings/2025/0485.pdf](https://www.ijcai.org/proceedings/2025/0485.pdf)  
> 39. Uncertainty Characteristics of Subjective Opinions \- UiO, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jcc2018-fusion.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jcc2018-fusion.pdf)  
> 40. Subjective logic \- Grokipedia, [https://grokipedia.com/page/Subjective\_logic](https://grokipedia.com/page/Subjective_logic)  
> 41. Evidence-Based Subjective Logic and Sybil-resistance \- Applications \- Ethereum Research, [https://ethresear.ch/t/evidence-based-subjective-logic-and-sybil-resistance/5075](https://ethresear.ch/t/evidence-based-subjective-logic-and-sybil-resistance/5075)  
> 42. Decision Making Under Vagueness and Uncertainty \- UiO, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2016-fusion.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2016-fusion.pdf)  
> 43. Subjective Logic \- ResearchGate, [https://www.researchgate.net/publication/310494191\_Subjective\_Logic](https://www.researchgate.net/publication/310494191_Subjective_Logic)  
> 44. The value of information in fisheries management: North Sea herring as an example, [https://academic.oup.com/icesjms/article-pdf/66/10/2278/29135768/fsp206.pdf](https://academic.oup.com/icesjms/article-pdf/66/10/2278/29135768/fsp206.pdf)  
> 45. The Vadalog System Datalog-based Reasoning for Knowledge Graphs \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613](https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613)  
> 46. Reasoning in Warded Datalog+/- with Harmful Joins \- CEUR-WS.org, [https://ceur-ws.org/Vol-3194/paper35.pdf](https://ceur-ws.org/Vol-3194/paper35.pdf)  
> 47. Audun Jøsang A Formalism for Reasoning Under Uncertainty \- eBooks, [https://content.e-bookshelf.de/media/reading/L-7822872-8782e9d792.pdf](https://content.e-bookshelf.de/media/reading/L-7822872-8782e9d792.pdf)  
> 48. Integrating Agentic Control Planes into, and Beyond, Traditional Operating Systems \- arXiv, [https://arxiv.org/pdf/2606.01508](https://arxiv.org/pdf/2606.01508)  
> 49. Optimal sensor configuration for ultrasonic guided-wave inspection based on value of information | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/336369979\_Optimal\_sensor\_configuration\_for\_ultrasonic\_guided-wave\_inspection\_based\_on\_value\_of\_information](https://www.researchgate.net/publication/336369979_Optimal_sensor_configuration_for_ultrasonic_guided-wave_inspection_based_on_value_of_information)  
> 50. SLearn: A Case for Task Sampling Based Learning for Cluster Job Scheduling | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/365630012\_SLearn\_A\_Case\_for\_Task\_Sampling\_Based\_Learning\_for\_Cluster\_Job\_Scheduling](https://www.researchgate.net/publication/365630012_SLearn_A_Case_for_Task_Sampling_Based_Learning_for_Cluster_Job_Scheduling)  
> 51. CPU Scheduling and Deadlock \- Luke.Du's blog, [https://blog.duyidong.com/2020/11/23/cpu-scheduling-and-deadlock/](https://blog.duyidong.com/2020/11/23/cpu-scheduling-and-deadlock/)  
> 52. State-of-the-art report on reactive processing in databases and artificial intelligence \- Maximum Academic Press, [https://maxapress.com/data/article/ker/preview/pdf/S0269888900000138.pdf](https://maxapress.com/data/article/ker/preview/pdf/S0269888900000138.pdf)  
> 53. fsad \- paraconsistency, [https://www.paraconsistency.org/18f-mike-dunn.html?](https://www.paraconsistency.org/18f-mike-dunn.html)  
> 54. Uncertainty Quantification in LLM Agents: Foundations, Emerging Challenges, and Opportunities \- arXiv, [https://arxiv.org/html/2602.05073v3](https://arxiv.org/html/2602.05073v3)





































































====================================================================
INTEGRATION RECORD (added 2026-07-22, Bible v0.5)
====================================================================
Source: "Autonomous Research Prioritization Engine.md" (TR; "Scheduler of Curiosity"). Bible → ADR-027: **S-VoPI** (Subjective Value of Partial Information) synthesizing decision-theoretic VoI (EVSI/EVPPI) + EBSL + Belnap-Dunn — prioritizes gaps by their effect on the subjective expected utility of pending DECISION-layer decisions, not raw novelty (anti-myopia / selective-attention First Principles). Decision-relevance weight γ computed by back-propagating Subjective-Logic deduction/fusion gradients through the Warded-Datalog± proof forest rooted at a decision node; a gap with no logical path to any decision gets priority zero. Kleene-style indifference filter prunes branches whose sibling is already strongly disbelieved. Multi-dimensional cost (token/CPU/latency/crypto) + e-CBF diminishing-returns stopping. Continuous operation via MQAPS (Ready vs Strategic queues) + HRRN-style priority aging (starvation prevention); exploration (vacuity) vs exploitation (dissonance) balance. Governance via SHACL/Datalog firewalls + auditable proof trees; forbidden domains blocked, C5-escalated to human. Rejects LLM softmax-entropy as a belief score (maps to Dirichlet pseudo-counts instead). Open: bitemporal kernel-contraction cost, VSA dynamic expansion.
