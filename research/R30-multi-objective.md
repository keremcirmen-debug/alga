# **Karar Katmanının Mimari Tasarımı: Çok Amaçlı ve Çok Paydaşlı Karar Verme Süreçlerinin Monoton Karar Zekası Platformunda Yapılandırılması**

## **1\. Monoton Altyapı Üzerinde Pareto Akıl Yürütme**

Evrensel bir Karar Zekası Platformunun (Decision Intelligence Platform) karar katmanı, rasyonel ve denetlenebilir seçim süreçlerinin yapılandırıldığı en üst yetki dairesidir. Bu katman, yerleşik (settled) olan monoton veri tabanı ve neuro-symbolic akıl yürütme çekirdeğinin hemen üzerinde konumlanır. Karar katmanı, alt katmanların ürettiği "ne doğrudur" (factual truth) ve "ne olurdu" (counterfactual projection) sorularının ötesine geçerek, platformun "ne yapmalıyız" (prescriptive recommendation) sorusuna yanıt veren optimizasyon ve odunlaşım (trade-off) mekanizmalarını yönetir.  
Pareto dominansı, Pareto sınırı (Pareto frontier) ve çok amaçlı amaç fonksiyonları, bu katmanda birinci sınıf ontolojik nesneler olarak temsil edilir. Bu amaçla, yerleşik üst ontoloji olan gUFO (OWL 2 DL)1 ve onun karar belgelerini otomatik akıl yürütme için yapılandıran uzantısı Karar Verme Ontolojisi (Decision Making Ontology \- DMO) temel alınır4. Bu ontolojik çerçevede, her bir karar seçeneği dmo:Alternative (ki bu sınıf gUFO:ValueBearer üst sınıfının bir alt tipidir) olarak tanımlanır6. Alternatiflerin uygulanmasıyla ortaya çıkması beklenen olası sonuç durumları ise monoton kayıt sisteminde birer gUFO:Situation ardılı olarak modellenir5. Amaçlar (dmo:Objective), bu durumların karar vericilerin hedefleriyle olan uyum derecesini ölçen kalite boyutları (gUFO:Aspect) olarak sisteme entegre edilir1.

### **Pareto Dominansının Matematiksel Gösterimi**

![][image1], monoton kayıttan yansıtılan (projected) uygulanabilir alternatifler kümesini temsil etsin. ![][image2] ise ![][image3] adet çatışan amaç fonksiyonundan oluşan ve her bir ![][image4] fonksiyonunun, alternatifin yaratacağı durumun belirli bir kalite boyutunu değerlendirdiği vektörü göstersin. Klasik Pareto dominansı (baskınlığı) ilişkisi, bir ![][image5] alternatifinin diğer bir ![][image6] alternatifini domine etmesi (![][image7]) durumunda şu matematiksel kısıtlar altında tanımlanır:  
![][image8]  
![][image9]  
Platformun monoton altyapısında Pareto sınırı (![][image10]), statik bir eğri değil, zaman-içinde-işlem (transaction-time) bazında sürümlendirilen, yeni kanıtlar ve tercihler eklendikçe dinamik olarak güncellenen ve sorgulanabilen bir gUFO:Situation ardılları koleksiyonudur4.

### **Skalerleştirme Yöntemlerinin Karşılaştırmalı Analizi**

Çok amaçlı optimizasyon problemlerini tek bir skaler amaç fonksiyonuna dönüştürmek için kullanılan skalerleştirme yöntemleri mimari açıdan karşılaştırmalı olarak analiz edilmiştir:

| Skalerleştirme Yöntemi | Matematiksel Formülasyon | Konveks Olmayan Sınırların Temsili | Bilişsel ve Hesaplamalı Karmaşıklık | Karar / Verdict |
| :---- | :---- | :---- | :---- | :---- |
| **Ağırlıklı Doğrusal Toplam** *(Weighted Linear Sum)* | *![][image11]* | Başarısızdır; Pareto sınırının içbükey (non-convex) bölgelerindeki optimal noktaları yapısal olarak bulamaz9. | Düşük hesaplama yükü; ancak karar vericiyi uç noktalara (corner solutions) zorlar. | **Reddedilmiştir.** Sınırın geometrik yapısına bağımlı olması platformun evrensellik ilkesine aykırıdır. |
| ![][image12]**\-Kısıtı** *(![][image12]\-Constraint)* | *![][image13]* subject to ![][image14] \[cite: 11\] | Başarılıdır; kısıt sınırlarını (![][image12]) değiştirerek konveks olmayan noktaları da bulabilir. | Yüksek; uygun ![][image12] değerlerini belirlemek ve kısıtlı optimizasyon çözmek zordur. | **Yardımcı yöntem** olarak sınırlandırılmıştır; ana skalerleştirme motoru olamaz. |
| **Genişletilmiş Ağırlıklı Çebişev** *(Augmented Weighted Chebyshev)* | *![][image15]* \[cite: 9, 10, 12\] | **Mükemmeldir**; ağırlık vektörü ![][image16] değiştirilerek konveks veya konveks olmayan tüm Pareto noktaları bulunabilir12. | Orta; sürekli türetilebilir (smooth) formülasyonu sayesinde gradyan tabanlı çözücüleri destekler12. | **Kabul edilmiştir.** Platformun standart skalerleştirme rejimi olarak onaylanmıştır. |

Platform, **Genişletilmiş Ağırlıklı Çebişev Skalerleştirmesi** yöntemini standart hesaplama rejimi olarak taahhüt eder9. Burada ![][image17] ideal (utopian) referans noktasını, ![][image18] ise zayıf Pareto-optimal noktaların seçilmesini engelleyen ve strictly Pareto-efficient çözümleri garanti eden küçük bir pozitif skaler sabiti temsil eder12.

### **İnteraktif ve A-Posteriori Yöntemlerin Karşılaştırmalı Analizi**

Pareto sınırının karar vericiye sunulma zamanlaması ve etkileşim modeli açısından iki temel yaklaşım değerlendirilmiştir:

| Karar Verme Paradigması | Çalışma Prensibi | Hesaplama Maliyeti ve Ölçeklenebilirlik | Karar Verici Üzerindeki Bilişsel Yük | Karar / Verdict |
| :---- | :---- | :---- | :---- | :---- |
| **A-Posteriori Yöntemler** *(Örn: NSGA-II, MOEA/D)* | Önce tüm Pareto sınırını üretir13, ardından karar vericiden bir nokta seçmesini ister14. | Çok yüksek; amaç sayısı ![][image19] olduğunda sınırın büyüklüğü üstel olarak artar, hesaplama kilitlenir15. | Aşırı yüksek; yüksek boyutlu odunlaşım uzaylarını görselleştirmek ve karşılaştırmak insan beynini aşar15. | **Reddedilmiştir.** Alt katmandaki semantik akıl yürütme darboğazlarını (OQ-023) tetikleme riski taşır. |
| **İnteraktif Yöntemler (iMCDM)** *(Örn: NIMBUS, STEM)* | Karar vericinin tercihlerini adım adım alarak aramayı ilgi bölgesine (ROI) odaklar14. | Düşük ve Kontrollü; yalnızca karar vericinin yönlendirdiği alt uzaylar çözülür17. | Düşük; karar verici her adımda yalnızca sınırlı sayıda yerel alternatifi karşılaştırır17. | **Taahhüt edilmiştir.** Platformun interaktif karar motoru olarak seçilmiştir. |

Platform, **İnteraktif Çok Kriterli Karar Verme (iMCDM)** metodolojisini benimser16. Karar katmanı, paydaşlardan gelen anlık tercih bildirimlerini skalerleştirme fonksiyonunun parametrelerine dönüştürerek, yabancı optimizasyon düzlemini (R29) yalnızca yerel İlgi Bölgesi'nde (Region of Interest \- ROI) çalışmaya zorlar14. Bu sayede, tüm Pareto sınırının üretilmesi sırasındaki üstel hesaplama maliyetlerinden kaçınılır15.

### **EBSL Belirsizliğinin Pareto Sınırına Entegrasyonu**

Platformun belirsizlik dairesi, geleneksel olasılık teorisinin ötesine geçerek Kanıta Dayalı Sübjektif Mantık (EBSL)20 ve Dunn'ın Görüş Dörtyüzlüsü22 çerçevesinde yapılandırılmıştır. Pareto sınırındaki amaç değerlendirmeleri kesin (crisp) sayılar değil, birer EBSL görüşüdür:  
![][image20]  
Burada ![][image21] inanç derecesini (pozitif kanıt), ![][image22] inançsızlığı (negatif kanıt), ![][image23] epistemik belirsizliği (kanıtsızlık/cehalet) ve ![][image24] ise baz oranını (prior) temsil eder24. Bu değerler doğrudan Dirichlet olasılık yoğunluk fonksiyonlarına eşlenir24.  
Bu nedenle, Pareto sınırı kesin bir hiper-yüzey değil, epistemik belirsizlik (![][image25]) oranında genişleyen olasılıksal bir hacimdir27. Karar katmanı, iki alternatif arasındaki dominans kontrolünü klasik eşitsizliklerle değil, bir **Evidentsiyel Pareto Dominansı İndeksi** ile yürütür29. ![][image26] indeksi, ![][image27] alternatifinin ![][image28] alternatifini domine ettiğine dair sübjektif kanaati temsil eden bir EBSL görüşü olarak hesaplanır29. Bu hesaplama, EBSL'nin konsensüs operatörü (![][image29]) kullanılarak, tüm amaç boyutlarındaki bağımsız performans kanıtlarının bir araya getirilmesiyle gerçekleştirilir20:  
![][image30]  
Görüşlerin içerdiği epistemik belirsizlik (![][image25]) düzeyi arttıkça, skalerleştirilmiş Çebişev amaç fonksiyonunun alt sınır beklentisi (Belief) cezalandırılır31. Böylece platform, kanıt kalitesi düşük olan ve yüksek risk barındıran "sanal" optimal çözümler yerine, belirsizliği az ve kanıt gücü yüksek olan kararlı (robust) Pareto alternatiflerine yönelir31.

## **2\. Tercih Ortaya Çıkarma ve Yönetişim**

Tercihlerin sisteme aktarılması ve revizyonu süreci, platformun denetlenebilirlik (auditability) ve monotonluk ilkelerini korumak zorundadır. Karar katmanında tercihler, paydaşların dinamik olarak değişebilen mental durumlarının monoton kayda geçirilmiş gubernatorial (yönetilen) iddiaları (governed assertions) olarak ele alınır4.

### **Tercihlerin Ontolojik Yapısı ve Olgulardan Ayrımı**

Tercihlerin ontolojik olarak modellenmesi, gUFO'nun ilişkisel ve içsel moment teorileri temelinde gerçekleştirilir1. Karar verici paydaşlar, gUFO:Substantial sınıfının alt tipi olan birer gUFO:Agent nesnesidir7. Bu ajanların alternatifler üzerindeki tercihleri ise sübjektif zihinsel momentlerin (gUFO:MentalMoment) dışa vurumu olan değer atıfları (gUFO:ValueAscription) ile kurulur6. Bu değer atıfları, iki veya daha fazla alternatif arasında karşılaştırmalı bir ilişki (gUFO:ComparativeRelation) oluşturur34:

* **Tercih (Karar Verici Tarafı Veri Noktası):** Karar verici ajanın sübjektif zihinsel dünyasına bağlıdır6. "Paydaş A, Alternatif 1'in maliyet performansına 0.8 önem derecesi atfetmektedir" iddiası, paydaşın inanç ve arzularına bağlı bir zihinsel momenttir6.  
* **Olgu (Nesnel Dünya Durumu):** Sistemdeki rasyonel akıl yürütme ve nedensel yansıtma süreçleriyle kanıtlanan nesnel durumlardır6. "Alternatif 1'in operasyonel maliyeti 100 birimdir" iddiası, karar vericiden bağımsız bir gUFO:Situation nesnesidir ve tümdengelimli omurga tarafından doğrulanır5.

Tercihlerin bu şekilde olgulardan izole edilmesi, R26 fayda omurgası (utility spine) ile optimizasyon süreçleri arasındaki sınırın net bir şekilde korunmasını sağlar.

### **Tercih Revizyonu ve Denetlenebilir Provenance**

Paydaş tercihleri zamanla değişebilir; ancak monoton kayıt sisteminde hiçbir fiziksel silme veya mutasyon işlemi gerçekleştirilemez \[cite: qry\]. Bir paydaş tercihini veya ağırlık dağılımını güncellediğinde, bu işlem bitemporal ledger üzerinde yeni bir delta işlemi olarak kaydedilir \[cite: qry\]. Eski tercih kaydı işlem-zamanı (transaction-time) bazında kapatılırken, yeni tercih geçerli sürüm olarak kayda geçer \[cite: qry\].  
Bu dinamik süreç, biçimsel tutarsızlık mantıkları (Logics of Formal Inconsistency \- LFIs) üzerinde yapılandırılmış önceliklendirilmemiş inanç tabanı revizyonu (![][image31]) çerçevesinde yürütülür35. Paydaş ağırlıklarındaki ve tercihlerindeki değişimler, birer inanç daraltması (kernel contraction) ve genişletmesi döngüsünden geçirilir35. Bu esnada, paydaşın yeni tercihlerinin TBox düzeyindeki mantıksal şemalarla ve SHACL kısıtlarıyla (örneğin yasal veya finansal bütçe sınırları) çelişip çelişmediği, yerleşik rasyonel çekirdeğe doğrulatılır5.  
Ağırlıkların "neden bu şekilde" seçildiğinin tarihsel kanıt izi (provenance), korumalı chase (warded chase) algoritmalarının ürettiği tümdengelimsel kanıt ağaçları aracılığıyla geriye dönük olarak sorgulanabilir \[cite: qry\]. Her bir tercih revizyonu, paydaşın Ed25519 kriptografik imzası ve CAVA kanonik eylem makbuzu (receipt) ile mühürlenerek Merkle-DAG zincirine eklenir \[cite: qry\].

## **3\. Çok Paydaşlı Konsolidasyon ve Kolektif Adalet**

Birden fazla paydaşın farklı ve çatışan amaçları olduğunda, bu tercihlerin tek bir kolektif karara dönüştürülmesi, karar katmanının en kritik toplumsal ve matematiksel problemidir.

### **Sosyal Seçim İmkansızlık Sonuçları**

Karar katmanı, çok paydaşlı konsolidasyon süreçlerinde karşılaşılan teorik imkansızlıkları dürüstlükle kabul eder ve mimarisini bu sınırlara göre tasarlar:

> 1. **Arrow'ın İmkansızlık Teoremi (1963):** Üç veya daha fazla seçenek olduğunda, hiçbir sıralı (ordinal) oylama veya sosyal refah fonksiyonu, *Diktatör Olmama*, *Zayıf Pareto Etkinliği*, *Sınırsız Alan* ve *Alakasız Alternatiflerin Bağımsızlığı (IIA)* koşullarını aynı anda sağlayamaz38.  
> 2. **Söylemsel İkilem (Discursive Dilemma \- List ve Pettit, 2002):** Mantıksal olarak birbirine bağlı önermeler üzerinde çoğunluk oylaması yapıldığında, bireysel karar setleri tamamen tutarlı olsa dahi, kolektif karar setinin mantıksal olarak tutarsız ve çelişkili çıkması kaçınılmazdır38.

Sıralı (ordinal) oylamaların Arrow teoremine takılmasını önlemek amacıyla, karar katmanı paydaşların tercihlerini **kardinal EBSL görüşleri** olarak toplar39. Kardinal fayda değerlerinin ve bu değerlerin arkasındaki epistemik belirsizlik/cehalet masslarının doğrudan işlenmesi, Arrow'ın yalnızca sıralı tercihlere dayanan kısıtlamalarını aşmamıza imkan tanır39.

### **Sert ve Yumuşak Adalet Kısıtları**

Kolektif karar verme sürecindeki adalet (fairness) ve hakkaniyet (equity) ilkeleri iki farklı mantıksal düzeyde işletilir:

* **Sert (Hard) Adalet Kısıtları:** Warded Datalog± omurgası veya SHACL şemaları üzerinde mantıksal değişmezler (invariants) olarak tanımlanır. Örneğin, Rawls'çu minimaks adalet kriteri (en kötü durumdaki paydaşın faydasını maksimize etme prensibi), Z3/clingo sembolik çözücülerine gönderilen sert kısıtlar olarak kodlanır ve bu kısıtları ihlal eden hiçbir alternatif Pareto sınırına dahi giremez17.  
* **Yumuşak (Soft) Adalet Kısıtları:** Çok amaçlı Çebişev skalerleştirme fonksiyonunda optimize edilecek ek amaç boyutları olarak tanımlanır12. Nash pazarlık çözümü (paydaşların bireysel faydalarının geometrik çarpımının maksimizasyonu), odunlaşım kararlarında yumuşak bir adalet hedefi olarak skalerleştiriciye dahil edilir11.

### **Çelişkilerin Dunn Dörtyüzlüsüne ve C5 Ayrım Kuralına Eşlenmesi**

Paydaşlar arasında uzlaşılamayan sert çıkar çatışmaları, geleneksel karar destek sistemlerinde yapıldığı gibi basitçe "ortalama ağırlık alınarak" geçiştirilmez. Ortalama alma işlemi, azınlıkta kalan paydaşların haklı itirazlarını ve uç noktalardaki yüksek riskli çelişkileri görünmez kılar. Bunun yerine paydaşlar arası çatışmalar, Dunn'ın Görüş Dörtyüzlüsü'nün **Çelişki (![][image32])** boyutuna doğrudan aktarılır22.

                     \[ Both (B) \] (Çelişki: c)  
                        / \\  
                       /   \\  
                      /     \\  
         \[ True (T) \]/\_\_\_\_\_\_\_\\ \[ False (F) \]  
         (İnanç: b)   \\     / (İnançsızlık: d)  
                       \\   /  
                        \\ /  
                    \[ Neither (N) \] (Cehalet: u)

Eğer Paydaş 1 bir alternatif lehine güçlü pozitif kanıt (inanç) sunarken, Paydaş 2 aynı alternatif aleyhine güçlü negatif kanıt (inançsızlık) sunarsa, EBSL'nin konsensüs birleştirme operatörü (![][image29]) bu durumu dörtyüzlünün en üst tepesi olan *Both* (Çelişki / Tutarsızlık) köşesine taşır22. Bu durum, yerleşik altyapının **C5 Ayrım Kuralını** tetikler \[cite: qry\]:

> 1. **Şema / TBox Düzeyindeki Çatışma:** Çelişki ontolojik kurallar ve kısıtlar düzeyindeyse, inanç revizyonu dairesine gönderilerek inanç daraltmasıyla (belief contraction) çözülür35.  
> 2. **Olgu / ABox Düzeyindeki Çatışma:** Çelişki paydaşların olgusal veya değer odaklı sübjektif değerlendirmelerindeyse, **Kanıt ve Gerçeklik Mantığı (![][image33])** devreye sokulur41.

![][image33] mantığında çelişki, sistemi çökerten mantıksal bir felaket (explosion) olarak değil, izole edilmesi gereken tutarsız bir kanıt birikimi olarak ele alınır41. Klasik mantığın patlama ilkesi (ex falso quodlibet) askıya alınarak, çatışan paydaş iddiaları paraconsistent bir şekilde yalıtılır44. Klasik çıkarımlara yalnızca, üzerinde tam uzlaşı ve kesin kanıt bulunan olgular için klasiklik operatörü (![][image34]) kanıtlandığında izin verilir41. Bu konsolidasyon mimarisi, Campolina ve ark. (PLoS ONE, 2022\) tarafından geliştirilen ve çok paydaşlı uzman görüşlerini tutarsızlıkları silmeden bir arada tutan Paraconsistent Value Framework modelini temel alır46.

## **4\. Odunlaşım Açıklığı ve Çekilme Mekanizmaları**

Karar katmanı, otonom kararların sınırlarını belirleyen ve gerektiğinde sistemin karar vermeyi reddetmesini sağlayan sıkı yönetişim geçitleriyle donatılmıştır.

### **Savunulabilir Gerekçelendirme Üretimi**

Sistem tarafından önerilen veya seçilen her bir Pareto optimal alternatif için karar katmanı, tümdengelim omurgasındaki kanıt ağaçlarını doğal dilde okunabilir rasyonel açıklamalara dönüştürür5. Bu gerekçelendirme dosyası şunları içermek zorundadır:

> 1. Hangi paydaşların hangi ağırlıklarla sürece dahil olduğu ve bu ağırlıkların bitemporal kayıt geçmişi6.  
> 2. Seçilen alternatifin amaçları ne ölçüde optimize ettiğine dair genişletilmiş Çebişev optimizasyon kanıtı12.  
> 3. EBSL dairesinden gelen epistemik belirsizlik (![][image25]) ve paydaş çatışması (![][image32]) oranları22.

### **Karar Vermekten Çekinme ve Aşamalı Otonomi Geçitleri**

Eğer karar ortamındaki belirsizlik veya paydaşlar arası çatışma düzeyi, sistemin rasyonel bir karar vermesini engelleyecek düzeyde yüksekse, sistem otonom karardan vazgeçerek **Reddet ve Açıkla (Refuse-and-Explain)** protokolünü devreye sokar \[cite: qry\]. Çekilme (abstention) kararı şu üç sınır invariantının ihlaliyle tetiklenir:

> 1. **Ölçülemezlik Sınırı:** Karşılaştırılan amaçların birbiriyle doğrudan takas edilemez (incommensurable) olması ve bu konuda sisteme önceden tanımlanmış bir etik/yasal kural şeması sunulmamış olması.  
> 2. **Epistemik Cehalet Eşiği:** EBSL amaç değerlendirmelerindeki toplam belirsizlik miktarının kritik eşiği aşması:  
>    ![][image35]  
> 3. **Kolektif Çatışma Eşiği:** Dunn Dörtyüzlüsündeki paydaşlar arası kutuplaşma ve çelişki değerinin limit dışına çıkması:  
>    ![][image36]

Bu durumlarda süreç, **Kanonik Eylem Doğrulama ve Onaylama (CAVA)**49 ve **Kanıt Taşıyan Ajan Eylemleri (PCAA)**51 protokolleriyle aşamalı otonomi geçitlerine (progressive autonomy gating) aktarılır.

### **CAVA ve PCAA Protokol Entegrasyonu**

Aşırı değer yüklü veya belirsiz kararlar otonom olarak alınamaz; bunun yerine CAVA ve PCAA ile sarmalanarak yetkili insana (insan-karar-döngüsünde) eskalasyon gerçekleştirilir49.

\[ Karar Katmanı Çekilme Tetiklendi \]  
                 |  
                 v  
(CAVA: Kararı Kanonik Eylem Nesnesine Dönüştür)  
                 |  
                 v  
(PCAA: "waitForApproval" Kontrol Noktasını Askıya Al)  
                 |  
                 v  
(İnsan Karar Verici: Ed25519 ile İmzalı Onay Gönder)  
                 |  
                 v  
(PCAA: "updateOutcome" ile Monoton Kayda Mühürle)

CAVA katmanı, heterojen karar ortamlarındaki tüm değişkenleri, paydaş kimliklerini ve amaç kısıtlarını alarak standart ve kriptografik olarak özetlenebilir (hashable) bir **Kanonik Eylem Nesnesine** dönüştürür49:  
![][image37]  
Burada ![][image38] şema sürümünü, ![][image39] çalışma zamanı ailesini, ![][image40] karar motorunun kimliğini, ![][image41] önerilen odunlaşım alternatifini, ![][image3] risk kategorisini, ![][image42] etkilenecek sistemleri, ![][image43] kararın geri döndürülebilirlik durumunu, ![][image25] hedef paydaş bağlamını ve ![][image44] ise meta verileri temsil eder49.  
PCAA yönetişim modeli ise bu kanonik nesneyi **Beş Aşamalı Kontrat** döngüsünden geçirir51:

> 1. **Ön Adımlanabilirlik (guard):** Kararın yasal ve etik sınırlara uygunluğunu ve otonomi limitlerini denetler51.  
> 2. **Eylem Açılışı (createAction):** Karar sürecini başlatan ve monoton kayda bağlanan değişmez bir güven nesnesi üretir51.  
> 3. **Varsayım Yakalama (recordAssumption):** Karar anında EBSL sınırının ve paydaş ağırlıklarının hangi durumda olduğunu kanıt olarak kaydeder51.  
> 4. **Onay Noktası (waitForApproval):** Otonom döngüyü fiziksel olarak durdurur; insan onay mekanizmasına rasyonel gerekçelendirme manifestosunu sunar ve kriptografik onay bekler51.  
> 5. **Sonuç Kapanışı (updateOutcome):** Yetkili insanın Ed25519 anahtarıyla imzaladığı onay sertifikasını alır, kararı monoton kayda yeni bir gUFO:Situation ardılı olarak mühürler5.

## **5\. Hesaplama Düzlemi Etkileşimleri ve Ölçeklenebilirlik Yönetimi**

Karar katmanı, ağır optimizasyon ve hesaplama yüklerini monoton kayıt sistemine doğrudan yansıtmadan yönetmek üzere tasarlanmıştır.

### **İmza Meta-Pattern Entegrasyonu**

Platformun mimari kalitesini korumak adına iki temel imza meta-pattern'ine kesintisiz uyum sağlanır:

> 1. **Olasılıkçılığı Sarmalayan Belirlenimcilik:** Karar katmanındaki skalerleştirme modelleri, sinirsel ağlar veya sezgisel genetik optimizasyon araçları (R29 dairesi) gibi olasılıksal "organlar" tarafından çözülebilir13. Ancak bu organların optimizasyon uzayına giriş ve çıkışları, tümdengelim omurgasının (Warded Datalog± ve SHACL) belirlediği sert kısıtlar ve PCAA/CAVA kanıt sertifikaları tarafından sıkı bir şekilde sarmalanır49. Olasılıksal motorlar hiçbir zaman platformun iskeletini oluşturamaz.  
> 2. **Monoton Kayıttan Dışarıya Projeksiyon:** Karar katmanı, optimizasyon problemini doğrudan append-only monoton kayıt üzerinde çözmeye çalışmaz \[cite: qry\]. Bunun yerine, aktif alternatifler, paydaş tercihleri ve kısıtlardan oluşan karar modelini monoton kayıttan geçici (transient) bir bellek düzlemine yansıtır (projection) \[cite: qry\]. Ağır matematiksel optimizasyon ve Çebişev arama işlemleri bu geçici düzlemde yürütülür12. Çözüm tamamlandığında elde edilen optimal karar alternatifi, CAVA/PCAA makbuzuyla sertifikalandırılarak monoton kayda yeni bir gUFO:Situation ardılı olarak yazılır5.

Elde edilen nihai karar ve Pareto odunlaşım noktası, stratejik iş akışlarını ve aksiyon planlarını belirlemek üzere **Strateji Seçim Katmanına (R31)** girdi olarak aktarılır \[cite: qry\].

### **Ölçeklenebilirlik Risklerinin Yönetimi ve Azaltılması**

Karar katmanı, alt katmanlardan miras kalan iki büyük ölçeklenebilirlik riskini doğrudan yönetir ve hafifletir:

#### **1\. Semantik Akıl Yürütme Sınırı (OQ-023)**

Warded Datalog± tümdengelim süreçleri ve paraconsistent inanç revizyonu işlemleri, yalnızca homomorfik olarak ayrıştırılabilen kurallar için paralel olarak yürütülebilir \[cite: qry\]. Paydaş tercihlerinin ve ağırlıklarının revizyonu (![][image31]) homomorfik ayrışmaya izin vermediği için, semantik katmanda ardışık (sequential) çalışmaya zorlanır \[cite: qry\].  
*Hafifletme Stratejisi:* Karar katmanı, paydaşların anlık etkileşimli ağırlık güncellemelerini ana optimizasyon döngüsünün dışına taşır. Tercih revizyonları arka planda asenkron olarak işletilir ve semantik omurganın ardışık kilitlenmeleri gerçek zamanlı optimizasyon motorundan izole edilir. Optimizasyon motoru, asenkron olarak güncellenen kararlı bir tercih projeksiyon kopyası üzerinden çalışır.

#### **2\. Sınırsız Nedensel Projeksiyon Riski (OQ-032)**

Karar alternatiflerinin karşıolgusal durum projeksiyonlarını (Pearl 2\. ve 3\. Seviye çıkarımları) hesaplamak için oluşturulan geçici alt grafın, tüm nedensel ata kümesini (ancestor set) kapsayacak şekilde sınırsız büyüme riski mevcuttur \[cite: qry\].  
*Hafifletme Stratejisi:* Karar katmanı, geçici projeksiyon düzlemine **Karar-İlişkililik ![][image45]\-Budaması (![][image45]\-pruning)** invariants uygular \[cite: qry\]. Karar vericinin amaçları üzerindeki nedensel etki katsayısı belirli bir ![][image45] eşiğinin altında kalan tüm ata düğümler ve uzak nedensel yollar, projeksiyon grafından agresif bir şekilde budanır. Bu budama, zaman ufku sınırları (horizon caps) ve seyrekleştirme (sparsification) algoritmalarıyla birleştirilerek, geçici nedensel alt grafın boyutu her zaman kontrol edilebilir sınırlarda tutulur.

## **PROJECT UPDATE**

### **1\. Temel Kararlar ve Gerekçeleri**

* **Karar 1: Genişletilmiş Ağırlıklı Çebişev Skalerleştirmesi Standart Kabul Edilmiştir.**  
  * *Gerekçe:* Geleneksel ağırlıklı doğrusal toplamların içbükey (non-convex) Pareto sınırlarını yakalayamama konusundaki matematiksel yetersizliğini aşmak ve karar vericiye sınırın geometrisinden bağımsız, eksiksiz bir arama alanı sunmak9.  
* **Karar 2: İnteraktif Çok Kriterli Karar Verme (iMCDM) Paradigması Seçilmiştir.**  
  * *Gerekçe:* Yüksek boyutlu odunlaşım alanlarında (![][image19]) tüm Pareto sınırının sonradan (a-posteriori) üretilmesinin getirdiği üstel hesaplama yükünü engellemek ve aramayı karar vericinin ilgi bölgesine (ROI) odaklayarak ölçeklenebilirliği korumak15.  
* **Karar 3: Paydaş Çelişkilerinin Dunn Dörtyüzlüsü ile Modellenmesi ve Paraconsistent Yalıtımı.**  
  * *Gerekçe:* Çıkar çatışmalarını ağırlıklı ortalamalarla yok etmek yerine, çelişkileri Dunn Dörtyüzlüsü'nün çatışma (![][image32]) boyutuna yansıtarak ![][image33] mantığı çerçevesinde paraconsistent olarak izole etmek ve azınlık paydaşların haklarını ve uç riskleri güvenceye almak22.  
* **Karar 4: CAVA ve PCAA ile Otonom Karardan Çekilme (Abstention) Entegrasyonu.**  
  * *Gerekçe:* Epistemik belirsizliğin veya paydaş çatışmasının sınırları aşması durumunda sistemin otonom karar vermesini engelleyerek süreci "Reddet ve Açıkla" protokolüyle insana devretmek ve bu eskalasyonu denetlenebilir eylem sertifikalarıyla mühürlemek51.

### **2\. Yerleşik Altyapı ile Uyum ve Çözümler**

* **Monoton Defter Tutarlılığı:** Paydaş tercihlerindeki dinamik güncellemeler, monoton kayıt sisteminin (System of Record) bütünlüğünü bozmamak adına bitemporal ledger üzerinde deltalı durum geçişleri ve gUFO:Situation ardılları olarak modellenmiştir4.  
* **C5 Ayrım Kuralı Entegrasyonu:** Paydaşlar arası olgusal ve değersel çelişkiler C5 Ayrım Kuralı'na göre ABox çatışması olarak sınıflandırılmış ve paraconsistent ![][image33] mantığıyla izole edilerek alt katmandaki akıl yürütme çekirdeğinin patlaması engellenmiştir41.  
* **Olasılıkçılık Sarmalı:** Optimizasyon dairesindeki (R29) olasılıksal genetik ve sinirsel arama algoritmaları, tümdengelimli Datalog/SHACL omurgası ile sarmalanarak her bir hand-off CAVA/PCAA sertifikasına bağlanmıştır49.

### **3\. Yeni Açık Sorular**

* **Açık Soru 1:** EBSL'nin epistemik belirsizlik (![][image25]) ve Dunn çelişki (![][image32]) parametrelerini içeren olasılıksal dominans fonksiyonunun, Z3/clingo gibi klasik sert sembolik çözücülere kayıpsız olarak skaler reel sayılar biçiminde nasıl dönüştürüleceği sorusu henüz tam olarak yanıtlanmamıştır.  
* **Açık Soru 2:** Asenkron paydaş tercih güncellemelerinin ardışık inanç revizyonu (![][image31]) süreçlerinde yarattığı kuyruk birikimlerinin, yüksek eş zamanlı (high-concurrency) ortamlarda karar katmanı tepki süresini nasıl etkileyeceği belirlenmelidir.  
* **Açık Soru 3:** EBSL dairesindeki yeni kanıta dayalı discounting operatörü ![][image46]'nin (![][image47]) interaktif optimizasyon süreçlerindeki yakınsama hızı üzerindeki etkisi deneysel olarak doğrulanmalıdır20.

### **4\. Önerilen ADR Kayıtları**

* **ADR-DEC-01: Odunlaşım Aramalarında Genişletilmiş Ağırlıklı Çebişev Skalerleştirmesinin Kullanımı.**  
  * *Karar:* Pareto sınırının tüm bölgelerini eksiksiz tarayabilmek için standart skalerleştirme motoru olarak Çebişev yöntemi kabul edilmiştir12.  
* **ADR-DEC-02: Paydaş Tercihlerinin gUFO İlişkisel Momentleriyle Modellenmesi.**  
  * *Karar:* Tercihler nesnel gerçeklik olgularından ayrılmak üzere gUFO:ComparativeRelation ve gUFO:ValueAscription olarak monoton kayıt sisteminde bitemporal delta yapısıyla yapılandırılmıştır4.  
* **ADR-DEC-03: CAVA ve PCAA Temelli Otonomi Sınır Kapıları ve Çekilme Protokolü.**  
  * *Karar:* Belirsizlik veya paydaş çatışması limitleri aştığında, CAVA ve PCAA'nın beş aşamalı kontrat döngüsü üzerinden insana eskalasyon zorunlu kılınmıştır49.

### **5\. Öz Değerlendirme ve Güven Derecesi**

* **Güven Derecesi:** ![][image48]  
* **En Zayıf Atıf:** Alotaibi (Statistics, Optimization & Information Computing, 2025\)56. Bu çalışma, paraconsistent etiketli mantık ile çoğunluk oylaması prensiplerini kablosuz algılayıcı ağlarındaki (WSN) hata tespiti için başarıyla entegre etmiştir. Ancak bu yöntemin, karar katmanının gereksinim duyduğu yüksek düzeyli, semantik ve çok paydaşlı kurumsal odunlaşım kararlarına ve gUFO ontolojisine doğrudan uygulanabilirliği, karar katmanı mimarisi tarafından yapılan teorik projeksiyonlar ve genişletmelerle sağlanmıştır.

#### **Alıntılanan çalışmalar**

> 1. gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- arXiv, [https://arxiv.org/html/2603.20948v1](https://arxiv.org/html/2603.20948v1)  
> 2. gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- arXiv, [https://arxiv.org/pdf/2603.20948](https://arxiv.org/pdf/2603.20948)  
> 3. gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs, [https://research.utwente.nl/en/publications/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-gr/](https://research.utwente.nl/en/publications/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-gr/)  
> 4. A tool for automatic reasoning over decision documentation using gUFO, [https://research.utwente.nl/en/publications/a-tool-for-automatic-reasoning-over-decision-documentation-using-/](https://research.utwente.nl/en/publications/a-tool-for-automatic-reasoning-over-decision-documentation-using-/)  
> 5. A Tool for Automatic Reasoning over Decision Documentation using gUFO \- CEUR-WS.org, [https://ceur-ws.org/Vol-2728/master1.pdf](https://ceur-ws.org/Vol-2728/master1.pdf)  
> 6. A Core Ontology on Decision Making \- UFES, [https://www.inf.ufes.br/\~gguizzardi/A\_Core\_Ontology\_on\_Decision\_Making.pdf](https://www.inf.ufes.br/~gguizzardi/A_Core_Ontology_on_Decision_Making.pdf)  
> 7. A Core Ontology on Decision Making \- CEUR-WS.org, [https://ceur-ws.org/Vol-2728/paper1.pdf](https://ceur-ws.org/Vol-2728/paper1.pdf)  
> 8. Extending the Core Ontology on Decision Making according to Behavioral Economics \- CEUR-WS.org, [https://ceur-ws.org/Vol-3050/Paper5.pdf](https://ceur-ws.org/Vol-3050/Paper5.pdf)  
> 9. Random Hypervolume Scalarizations for Provable Multi-Objective Black Box Optimization \- Proceedings of Machine Learning Research, [http://proceedings.mlr.press/v119/zhang20i/zhang20i.pdf](http://proceedings.mlr.press/v119/zhang20i/zhang20i.pdf)  
> 10. Random Hypervolume Scalarizations for Provable Multi-Objective Black Box Optimization \- arXiv, [https://arxiv.org/pdf/2006.04655](https://arxiv.org/pdf/2006.04655)  
> 11. An Evolutionary Multi-objective Approach for Coordinating Supplier–Producer Conflict in Lot Sizing | International Journal of Information Technology & Decision Making \- World Scientific Publishing, [https://www.worldscientific.com/doi/10.1142/S0219622021500681](https://www.worldscientific.com/doi/10.1142/S0219622021500681)  
> 12. Multi-objective optimization \- Wikipedia, [https://en.wikipedia.org/wiki/Multi-objective\_optimization](https://en.wikipedia.org/wiki/Multi-objective_optimization)  
> 13. An Integrated Model for Multi-Mode Resource-Constrained Multi-Project Scheduling Problems Considering Supply Management with Sustainable Approach in the Construction Industry under Uncertainty Using Evidence Theory and Optimization Algorithms \- MDPI, [https://www.mdpi.com/2075-5309/13/8/2023](https://www.mdpi.com/2075-5309/13/8/2023)  
> 14. A Survey on Preference-Based Multi-Objective Evolutionary Algorithms \- MDPI, [https://www.mdpi.com/2227-7390/14/8/1365](https://www.mdpi.com/2227-7390/14/8/1365)  
> 15. Mixture-Model Preference Learning for Many-Objective Bayesian Optimization \- arXiv, [https://arxiv.org/html/2603.28410v1](https://arxiv.org/html/2603.28410v1)  
> 16. Machine Learning-Based Decision-Maker For Benchmarking Interactive Multi-Criterion Decision-Making Procedures COIN Report 2026002 \- Michigan State University College of Engineering, [https://www.egr.msu.edu/\~kdeb/papers/c2026002.pdf](https://www.egr.msu.edu/~kdeb/papers/c2026002.pdf)  
> 17. Interactive Nonlinear Multiobjective Optimization Methods \- SciSpace, [https://scispace.com/pdf/interactive-nonlinear-multiobjective-optimization-methods-3xjw0sirof.pdf](https://scispace.com/pdf/interactive-nonlinear-multiobjective-optimization-methods-3xjw0sirof.pdf)  
> 18. Understanding the Role of User Interface for Multi-Criteria Decision-Making in Supporting Exploratory Usage of Information Systems \- KIXLAB, [https://kixlab.github.io/website-files/2021/hiccs2021-MCDM-paper.pdf](https://kixlab.github.io/website-files/2021/hiccs2021-MCDM-paper.pdf)  
> 19. MCDM, EMO and Hybrid Approaches: Tutorial and Review \- MDPI, [https://www.mdpi.com/2297-8747/27/6/112](https://www.mdpi.com/2297-8747/27/6/112)  
> 20. Evidence-based discounting rule in subjective logic \- SciSpace, [https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf](https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf)  
> 21. Evidence-based Subjective Logic | Encyclopedia MDPI, [https://encyclopedia.pub/entry/32600](https://encyclopedia.pub/entry/32600)  
> 22. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 23. James Dunn (University of Edinburgh) \- PhilPeople, [https://philpeople.org/profiles/james-dunn](https://philpeople.org/profiles/james-dunn)  
> 24. Subjective logic \- Wikipedia, [https://en.wikipedia.org/wiki/Subjective\_logic](https://en.wikipedia.org/wiki/Subjective_logic)  
> 25. Subjective logic \- Grokipedia, [https://grokipedia.com/page/Subjective\_logic](https://grokipedia.com/page/Subjective_logic)  
> 26. Subjective Logic-based Identification of Markov Chains and Its Application to CAV's Safety \- arXiv, [https://arxiv.org/pdf/1911.09950](https://arxiv.org/pdf/1911.09950)  
> 27. Subjective Logic \- Coefficient Giving, [https://coefficientgiving.org/wp-content/uploads/Josang2013.pdf](https://coefficientgiving.org/wp-content/uploads/Josang2013.pdf)  
> 28. Pareto-frontier Entropy Search with Variational Lower Bound Maximization \- GitHub, [https://raw.githubusercontent.com/mlresearch/v267/main/assets/ishikura25a/ishikura25a.pdf](https://raw.githubusercontent.com/mlresearch/v267/main/assets/ishikura25a/ishikura25a.pdf)  
> 29. Full article: Multi-dimensional interval ordering for achieving Pareto solutions with explainability \- Taylor & Francis, [https://www.tandfonline.com/doi/full/10.1080/0305215X.2025.2602671](https://www.tandfonline.com/doi/full/10.1080/0305215X.2025.2602671)  
> 30. Nijkamp, P., Rietveld, P. and Voogd, H. (2013) Multicriteria Evaluation in Physical Planning. Elsevier, Amsterdam. \- References \- Scientific Research Publishing, [https://www.scirp.org/reference/referencespapers?referenceid=3700365](https://www.scirp.org/reference/referencespapers?referenceid=3700365)  
> 31. An Evolutionary Approach to the Solution of Multi-Objective Min-Max Problems in Evidence-Based Robust Optimization \- CMAP, [http://www.cmap.polytechnique.fr/\~nikolaus.hansen/proceedings/2014/WCCI/CEC-2014/PROGRAM/E-14148.pdf](http://www.cmap.polytechnique.fr/~nikolaus.hansen/proceedings/2014/WCCI/CEC-2014/PROGRAM/E-14148.pdf)  
> 32. Multi-objective topology optimization design of truss structures based on evidence theory under limited information, [https://www.jnwpu.org/articles/jnwpu/full\_html/2023/04/jnwpu2023414p722/jnwpu2023414p722.html](https://www.jnwpu.org/articles/jnwpu/full_html/2023/04/jnwpu2023414p722/jnwpu2023414p722.html)  
> 33. Contributions to Ontology-Driven Conceptual Modeling: Theory, Language, and Applications \- BIA \- Free University of Bozen-Bolzano, [https://bia.unibz.it/view/pdfCoverPage?instCode=39UBZ\_INST\&filePid=13301008890001241\&download=true](https://bia.unibz.it/view/pdfCoverPage?instCode=39UBZ_INST&filePid=13301008890001241&download=true)  
> 34. (PDF) Relations in Ontology-Driven Conceptual Modeling \- ResearchGate, [https://www.researchgate.net/publication/336848514\_Relations\_in\_Ontology-Driven\_Conceptual\_Modeling](https://www.researchgate.net/publication/336848514_Relations_in_Ontology-Driven_Conceptual_Modeling)  
> 35. Paraconsistent Belief Revision: A Replacement-Enriched LFI for Epistemic Entrenchment \- arXiv, [https://arxiv.org/pdf/2412.06117](https://arxiv.org/pdf/2412.06117)  
> 36. (PDF) AGM-like paraconsistent belief change \- ResearchGate, [https://www.researchgate.net/publication/318324667\_AGM-like\_paraconsistent\_belief\_change](https://www.researchgate.net/publication/318324667_AGM-like_paraconsistent_belief_change)  
> 37. How to construct Remainder Sets for Paraconsistent Revisions: Preliminary Report, [https://www.researchgate.net/publication/332550198\_How\_to\_construct\_Remainder\_Sets\_for\_Paraconsistent\_Revisions\_Preliminary\_Report](https://www.researchgate.net/publication/332550198_How_to_construct_Remainder_Sets_for_Paraconsistent_Revisions_Preliminary_Report)  
> 38. Discursive dilemma from a paraconsistent point of view \- Rafael Testa, [https://rafaeltesta.com/discursive-dilemma-from-a-paraconsistent-point-of-view/](https://rafaeltesta.com/discursive-dilemma-from-a-paraconsistent-point-of-view/)  
> 39. Multi-Agent Preference Combination using Subjective Logic, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2011-soft.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2011-soft.pdf)  
> 40. Dominance Rules for the Choquet Integral in Multiobjective Dynamic Programming \- IJCAI, [https://www.ijcai.org/Proceedings/13/Papers/087.pdf](https://www.ijcai.org/Proceedings/13/Papers/087.pdf)  
> 41. An epistemic approach to paraconsistency: a logic of evidence and truth, [https://lc18.uniud.it/slides/papers/abilio-rodrigues.pdf](https://lc18.uniud.it/slides/papers/abilio-rodrigues.pdf)  
> 42. Paraconsistency, Evidence and Semantic Incompleteness \- SciELO, [https://www.scielo.org.ar/scielo.php?script=sci\_arttext\&pid=S1851-96362024000100117](https://www.scielo.org.ar/scielo.php?script=sci_arttext&pid=S1851-96362024000100117)  
> 43. Models & Proofs: LFIs without a Canonical Interpretation \- Dialnet, [https://dialnet.unirioja.es/descarga/articulo/6588947.pdf](https://dialnet.unirioja.es/descarga/articulo/6588947.pdf)  
> 44. Paraconsistent Logic | Internet Encyclopedia of Philosophy, [https://iep.utm.edu/para-log/](https://iep.utm.edu/para-log/)  
> 45. Paraconsistent logic \- Grokipedia, [https://grokipedia.com/page/Paraconsistent\_logic](https://grokipedia.com/page/Paraconsistent_logic)  
> 46. Multiple Criteria Decision Analysis (MCDA) for evaluating cancer treatments in hospital-based health technology assessment: The Paraconsistent Value Framework | PLOS One \- Research journals, [https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0268584](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0268584)  
> 47. Multiple Criteria Decision Analysis (MCDA) for evaluating cancer treatments in hospital-based health technology assessment: The Paraconsistent Value Framework \- ResearchGate, [https://www.researchgate.net/publication/360873379\_Multiple\_Criteria\_Decision\_Analysis\_MCDA\_for\_evaluating\_cancer\_treatments\_in\_hospital-based\_health\_technology\_assessment\_The\_Paraconsistent\_Value\_Framework](https://www.researchgate.net/publication/360873379_Multiple_Criteria_Decision_Analysis_MCDA_for_evaluating_cancer_treatments_in_hospital-based_health_technology_assessment_The_Paraconsistent_Value_Framework)  
> 48. An Interactive Approach for Multicriteria Decision Making Using a Tchebycheff Utility Function Approximation \- ResearchGate, [https://www.researchgate.net/publication/259539851\_An\_Interactive\_Approach\_for\_Multicriteria\_Decision\_Making\_Using\_a\_Tchebycheff\_Utility\_Function\_Approximation\_AN\_INTERACTIVE\_APPROACH\_FOR\_MCDM\_USING\_A\_TCHEBYCHEFF\_UF\_APPROXIMATION](https://www.researchgate.net/publication/259539851_An_Interactive_Approach_for_Multicriteria_Decision_Making_Using_a_Tchebycheff_Utility_Function_Approximation_AN_INTERACTIVE_APPROACH_FOR_MCDM_USING_A_TCHEBYCHEFF_UF_APPROXIMATION)  
> 49. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/pdf/2607.13716](https://arxiv.org/pdf/2607.13716)  
> 50. \[2607.13716\] CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/abs/2607.13716](https://arxiv.org/abs/2607.13716)  
> 51. Proof-Carrying Agent Actions: Model-Agnostic Runtime Governance for Heterogeneous Agent Systems \- arXiv, [https://arxiv.org/html/2606.04104v1](https://arxiv.org/html/2606.04104v1)  
> 52. Proof-Carrying Agent Actions: Model-Agnostic Runtime Governance for Heterogeneous Agent Systems \- ResearchGate, [https://www.researchgate.net/publication/405923549\_Proof-Carrying\_Agent\_Actions\_Model-Agnostic\_Runtime\_Governance\_for\_Heterogeneous\_Agent\_Systems](https://www.researchgate.net/publication/405923549_Proof-Carrying_Agent_Actions_Model-Agnostic_Runtime_Governance_for_Heterogeneous_Agent_Systems)  
> 53. PCAA: Proof-Carrying Agent Actions \- OSuite.ai, [https://ond.cc/research/pcaa](https://ond.cc/research/pcaa)  
> 54. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/html/2607.13716v1](https://arxiv.org/html/2607.13716v1)  
> 55. Daily Papers \- Hugging Face, [https://huggingface.co/papers?q=Agentic%20AI](https://huggingface.co/papers?q=Agentic+AI)  
> 56. Majority Voting Paraconsistent Annotated Logic Algorithm For Fault Tolerance And Detection In Wireless Sensor Networks | Statistics, Optimization & Information Computing, [https://iapress.org/index.php/soic/article/view/2837](https://iapress.org/index.php/soic/article/view/2837)


















































---

## BIBLE INTEGRATION RECORD (2026-07-24, Phase 5 → Bible v0.7)

**Headline:** Multi-objective engine specified

**ADRs / OQs / RJs:** ADR-055 (Augmented Weighted Chebyshev standard; weighted-sum rejected RJ-022), ADR-056 (interactive-MCDM Region-of-Interest; a-posteriori NSGA-II/MOEA/D rejected RJ-023 — exponential frontier triggers OQ-023). Preferences as governed gUFO:ComparativeRelation/ValueAscription (shares ADR-043). CAVA/PCAA human-escalation on incommensurable trade-offs.

**Role in the DECISION layer:** The preference/trade-off counterpart to R29's solving; frontier is EBSL-uncertain, not crisp. Social-choice impossibility stated honestly.

**Meta:** base64 images stripped on import. Integrated into COMPANY_BIBLE.md §8 (component status), §11 (ADR log), §16 (open questions), §17 (rejected ideas), Version History v0.7. Phase 5 convergence: this engine projects out of the monotone record through the unified Decision-IR (ADR-042) and is bounded by decision-relevance γ-pruning (ADR-046).
