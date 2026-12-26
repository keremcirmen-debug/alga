# **Karar Katmanı Mimarisi: Özyinelemeli Dünyalar, Kademeli Otonomi ve Gürbüz Stratejik Planlama Kompozisyonu**

## **Giriş ve Karar Katmanı Mimari Karşılaştırması**

Evrensel Karar Zekası Platformu’nun (Universal Decision Intelligence Platform) KARAR (DECISION) katmanı, alt katmanlarda kararlı (settled) hale getirilmiş olan monoton bitemporal Kayıt Sistemi (System of Record) ile Çift-Süreçli Akıl Yürütme Çekirdeği (Reasoning Kernel) üzerinde konumlanmaktadır. Bu araştırma belgesi, karar katmanının tasarımı için kurumsal ve teorik bir çerçeve sunmakta olup, bir uygulama kılavuzu değildir. Sistem tasarımında "olasılıksallığı sarmalayan belirlenimcilik" (determinism wrapping probabilism) ve "yabancı bir hesaplama rejimi için monoton kayıttan projeksiyon çıkarma" (project out of the monotone record for a foreign compute regime) ilkeleri sıkı bir şekilde korunmaktadır1.  
Senaryo planlama ve gelecek projeksiyonlarının yönetiminde, geleneksel düz zaman serili bilgi grafikleri yerine Özyinelemeli Dünyalar (Recursive Worlds) mimarisi tercih edilmiştir2. Tablo 1'de, düz zaman serili grafik yaklaşımları ile önerilen özyinelemeli dünya modeli arasındaki yapısal farklar ve bunların platformun bitemporal yapısıyla olan uyumu karşılaştırılmalı olarak sunulmaktadır.

### **Tablo 1: Senaryo Temsil Modellerinin Karşılaştırması**

| Karşılaştırma Kriteri | Düz Zaman Serili Bilgi Grafikleri (Örn. Graphiti, Memento, Hydra DB) | Özyinelemeli Dünyalar Modeli (WorldDB Mimari Yapısı) | Karar Katmanı Açısından Yapısal Çıkarımı |
| :---- | :---- | :---- | :---- |
| **Özyinelemeli Bileşim** | Desteklenmez; düğümler düz bir grafik düzleminde etiketli noktalardır. | Her düğüm, kendi iç alt-grafiğine ve ontolojik kapsamına sahip bağımsız bir "dünyadır". | Farklı derinliklerdeki senaryoların hiyerarşik olarak modellenmesini ve iç içe geçmiş kararların yalıtılmasını sağlar. |
| **İç Alt-Grafik Yalıtımı** | Yoktur; sorgular tüm grafik düzlemindeki gürültüden ve çelişkilerden etkilenir. | Sıkıdır; açık bir refers\_to ilişkisi kurulmadıkça dünyalar arası veri sızıntısı engellenir. | Çelişkili senaryo varsayımlarının birbirini kirletmesini önler ve hesaplama sınırlarını daraltır. |
| **Yazma Anı Semantiği** | Sadece etiketlerden ibarettir; yürütülebilir semantik mantık barındırmaz. | Her kenar tipi (örn. supersedes, contradicts) yazma anında çalışan özel programlar barındırır. | Geçerlilik sürelerinin kapatılmasını ve çelişkilerin dinamik olarak izole edilmesini otomatikleştirir. |
| **Kimlik Kayması Önleme** | Yetersizdir; farklı oturumlardaki aynı varlıklar çözümlenemez ve dağılır. | Katmanlı bir çözümlendirici (tiered resolver) ile varlıkları kesinleştirir. | Karar süreçlerinde aktörlerin ve nesnelerin zaman içindeki kimlik bütünlüğünü garanti altına alır. |

Geleneksel öznel beklenen fayda (subjective expected utility) teorisi, gelecekteki olasılık dağılımlarının tam olarak bilindiğini varsayar5. Ancak derin belirsizlik (deep uncertainty) koşulları altında bu varsayım çökmektedir5. Karar katmanında, tekil tahminlere dayalı planlama yerine Keşifçi Modelleme (Exploratory Modeling) ve Gürbüz Karar Verme (Robust Decision-Making \- RDM) yaklaşımları entegre edilmiştir5. Tablo 2, bu iki karar çerçevesi arasındaki temel paradigmatik farklılıkları ortaya koymaktadır.

### **Tablo 2: Karar Çerçevelerinin Karşılaştırması**

| Paradigmatik Boyut | Öznel Beklenen Fayda (Subjective Expected Utility) | Gürbüz Karar Verme ve Keşifçi Modelleme (RDM) | Karar Katmanı Seçim Gerekçesi |
| :---- | :---- | :---- | :---- |
| **Belirsizlik Karakterizasyonu** | İndirgenebilir belirsizlik; olasılık dağılımları kesin olarak bilinir veya kabul edilir5. | Derin belirsizlik; sistem modelleri ve olasılık önsel dağılımları üzerinde uzlaşı yoktur5. | Platformun karmaşık, değişken ve çelişkili gerçek dünya senaryolarında çalışabilmesi için RDM zorunludur6. |
| **Model Çalıştırma Rejimi** | İleri yönlü tahmin ve optimizasyon (Predict-then-Act)5. | Geriye doğru analiz; zayıflıkları ve kırılma noktalarını bulmaya yönelik keşif5. | Önce karar alternatifi seçilir, ardından model binlerce kez çalıştırılarak zayıflık alanları haritalanır6. |
| **Karar Kriteri** | Beklenen faydanın maksimizasyonu5. | Senaryolar genelinde tatminkar performans sergileyen "gürbüzlük" (robustness)5. | Aşırı iyimser veya aşırı muhafazakar olmayan, dengeli ve savunulabilir stratejiler üretilmesini sağlar9. |
| **Veri Analitiği Araçları** | Monte Carlo simülasyonları ve doğrudan olasılık entegrasyonu5. | Senaryo keşfi (scenario discovery), veri madenciliği ve kural türetme algoritmaları5. | Stratejilerin başarısız olduğu yüksek boyutlu parametre uzayındaki hassas bölgeleri belirler5. |

**Gerekçeli Karar Katmanı Hükmü:** Karar katmanının nihai mimarisi olarak, senaryoların yalıtımı ve bütünlüğü için **Özyinelemeli Dünyalar (Recursive Worlds \- WorldDB)** modeli, belirsizlik altındaki stratejik yönlendirme için ise **Keşifçi Modelleme ve Gürbüz Karar Verme (RDM)** prensipleri seçilmiştir2. Bu kombinasyon, tekil bir geleceğe bel bağlamak yerine, platformun kendi eylemlerinin sonuçlarını ve rakiplerinin olası hamlelerini bitemporal bir düzlemde simüle ederek, en az pişmanlık (minimax regret) üreten gürbüz stratejik taahhütleri belirlemesine olanak tanır6.

## **Özyinelemeli Dünyalar Modeli Üzerinde Senaryo İnşası**

Senaryo inşası, platformun alt motorlarından gelen verilerin dinamik bir kompozisyonudur. R27 tahmin motorunun ürettiği gelecek projeksiyonları, R28 simülasyon motorunun fiziksel ve süreç odaklı simülasyon çıktıları ve R32 rakip analiz motorunun oyun teorik hamle tahminleri, karar katmanı tarafından özyinelemeli bir dünya yapısı altında birleştirilir2. Bu yapı, sonsuz bir gelecek enumerasyonu (tüm olası dünyaların listelenmesi) yerine, karar açısından kritik olan ve bilginin değeri bazında elenmiş senaryoların üretilmesini hedefler7.  
Her senaryo, monoton kayıt düzleminde üst ontoloji ile uyumlu bir biçimde gufo:Situation ardılı olarak modellenir11. WorldDB'nin content-addressed yapısına uygun olarak, her bir senaryo dünyasının (![][image1]) benzersiz kriptografik kimliği aşağıdaki formülle belirlenir:  
![][image2]  
Bu formülasyonda ![][image3] senaryonun zamansal kapsamını, ![][image4] içerik düğümünü, ![][image5] ontolojik bağlamı, ![][image6] sıralı alt dünya kimliklerini, ![][image7] ise sıralı kenar kimliklerini temsil eder2. Bu kriptografik yapı sayesinde, en uçtaki bir senaryo yaprağında meydana gelen en ufak bir değişiklik, tüm ata dünyaların hash değerlerini güncelleyerek Merkle-DAG tabanlı, geriye dönük olarak manipüle edilemeyen bir denetim izi üretir2.

### **Nedensel Projeksiyon Grafiği Patlamasının (OQ-032) Engellenmesi**

Platformun test aşamalarında ortaya çıkan **OQ-032** riski, nedensel projeksiyonların birkaç yüz düğümle sınırlı kalmadığını, sparse bir grafikte atalar kümesinin (ancestor set) toplam grafiğin yaklaşık %50'sine kadar genişleyebileceğini göstermiştir6. Bu durum, karar motorunun monoton kayıttan çıkardığı geçici alt-grafiklerin kontrolsüz bir şekilde büyümesine ve bellek patlamalarına yol açmaktadır6.  
Bu ölçeklenebilirlik riskini engellemek amacıyla karar katmanı, R26’da tanımlanan Bilginin Değeri (Value of Information \- VoI) omurgasını bir ![][image8]\-budama (![][image8]\-pruning) invariantı olarak devreye sokar7. Özyinelemeli bir senaryo dünyasının detaylandırılması (elaboration) ve simüle edilmesi, o senaryonun karar üzerindeki beklenen etkisiyle sınırlandırılır7.  
Matematiksel olarak, bir ![][image1] senaryo dünyasının detaylandırılmasından elde edilecek Kusursuz Bilginin Beklenen Değeri (![][image9]), mevcut bilgi düzeyi altındaki minimum kayıp ile senaryo bilgisi elde edildikten sonraki beklenen minimum kayıp arasındaki fark olarak hesaplanır7:  
![][image10]  
Burada ![][image11] karar uzayını, ![][image12] ise senaryo dünyası içindeki parametre durumlarını ifade eder7. Bir senaryo dünyasının detaylandırılmasına ve simülasyon motoruna gönderilmesine yalnızca aşağıdaki koşul sağlandığında izin verilir:  
![][image13]  
Bu eşitsizlikte ![][image14] simülasyonun hesaplama maliyetini, ![][image8] ise dinamik karar-alaka katsayısını temsil eder7. Bu invariant sayesinde, karar üzerinde etkisi olmayan veya etkisi çok düşük olan senaryo dalları henüz inşat aşamasında budanır; böylece geçici alt-grafik projeksiyonunun boyutu matematiksel olarak sınırlandırılarak OQ-032 riski bertaraf edilir6.

## **Gürbüz ve Uyarlanabilir Strateji: Real-Options ve Kontenjan Taahhütleri**

Karar katmanında bir strateji, monoton bitemporal kayıt üzerinde asla mutasyona uğramayan, gufo:Situation ardılları serisi olarak versiyonlanan yönetilebilir bir nesnedir11. Stratejiler, deterministik omurga tarafından yönetilen ve dışarıdaki yabancı hesaplama rejimlerinde (R29 gürbüz optimizasyon motoru) çözülerek geri döndürülen sertifikalı iddialardır1.

### **Gürbüz Optimizasyon Entegrasyonu**

Derin belirsizlik altında stratejinin kararlılığı, minimax regret (en kötü durum pişmanlığının minimizasyonu) formülasyonu ile garanti edilir9. Projekte edilen karar modeli yabancı çözücüye (Z3 veya clingo sınıfları) aktarılır ve şu optimizasyon problemi çözülür9:  
![][image15]  
Elde edilen gürbüz karar ![][image16], doğrulanmış bir iddia sertifikası olarak bitemporal deftere mühürlenir1.

### **Real-Options ve Kontenjan Taahhütlerinin UFO-L Entegrasyonu**

Strateji planı, statik bir eylem dizisi yerine "EĞER şu durum gerçekleşirse ŞUNU yap" şeklindeki kontenjan taahhütlerini ve real-options (gerçek opsiyonlar) ağaçlarını ilk sınıf taahhütler olarak bitemporal defterde kodlar13. Bu kontenjan taahhütlerinin hukuki, operasyonel ve semantik denetlenebilirliği, üst ontolojideki **UFO-L (Core Legal Reference Ontology)** modülü kullanılarak Hohfeldian ilişkiler biçiminde reifiye edilir13.  
Kontenjan eylem noktaları ve opsiyonlar şu Hohfeldian yapılarla modellenir13:

* **Power-Subjection (Güç-Tabiyet) İlişkileri**: Bir stratejik kontenjan veya yön değiştirme opsiyonu, platformun monoton kayıtta yeni bir gufo:Situation ardılı oluşturma yetkisini tanımlayan bir ufol:Power olarak modellenir14. Bu gücün muhatabı olan dış dünya veya rakipler ise bir ufol:Subjection (tabiyet) ilişkisiyle bağlanır14.  
* **Right-Duty (Hak-Yükümlülük) İlişkileri**: Belirli tetikleyici koşullar gerçekleştiğinde platformun icra etmek zorunda olduğu operasyonel kararlar, ufol:Right ve ufol:Duty çifti olarak bitemporal deftere kaydedilir13. Gözlem katmanından gelen veriler bu kontenjanı tetiklediğinde, ilgili yükümlülük (ufol:Duty) aktif hale gelir ve denetlenebilir otonom akışı başlatır13.

Tüm bu Hohfeldian ilişkiler birer gufo:Relator (ilişkilendirici) alt sınıfı olarak monoton bitemporal defterde Delta kayıtları halinde tutulur11. İlişkinin durum değişiklikleri (aktifleşme, sönümlenme, ihlal edilme) fiziksel bir silme veya güncelleme ile değil, bitemporal işlem zamanı (transaction time) kapatılarak yeni Delta kayıtlarının ardışık olarak eklenmesiyle gerçekleştirilir2.

## **Otonomi Döngüsü ile Strateji Arasındaki Kapalı Döngü**

Strateji planı, platformun otonomi döngüsüyle dinamik ve kapalı bir etkileşim içerisindedir:  
![][image17]  
Bu döngü, monoton yapının bütünlüğünü bozmadan sürekli bir geri besleme sağlar17.

### **Kapalı Döngü Yürütme Akışı**

> 1. **Planla**: Gürbüz optimizasyon motoru, kontenjan taahhütlerini ve real-options yapılarını bitemporal çapa üzerinde inşa eder9.  
> 2. **Uygula (Act)**: Karar katmanı tarafından onaylanan stratejik adımlar, harici araç çağrıları veya operasyonel komutlar olarak dış dünyaya projekte edilir. Bu süreçte, probabilistik yapıların belirlenimci omurga tarafından denetlenmesi prensibine uygun olarak, her bir eylem **CAVA (Canonical Action Verification and Attestation)** katmanından geçer19. CAVA, dış dünyaya gönderilen ham eylemi yakalayarak onu şu boyutlara sahip kanonik bir nesneye (![][image18]) dönüştürür20:  
   * **Aktör**: Eylemi talep eden ajan veya çalışma alanı1.  
   * **Niyet (Intent)**: Operasyonel eylemin sınıfı (örn. deploy, write, delete)1.  
   * **Hedef (Target)**: Etkilenen sistem kaynağı veya bitemporal veri koordinatı1.  
   * **Yetkiler (Privileges)**: Eylemin ihtiyaç duyduğu kurumsal yetki seviyesi1.  
   * **Veri Hareketi (Data Movement)**: Hassas verilerin dışarı aktarım oranları1.  
   * **Geri Döndürülebilirlik (Reversibility)**: Eylemin fiziksel veya mantıksal olarak geri alınabilme derecesi1.  
   * **Kanıt (Evidence)**: Kararın arkasındaki akıl yürütme çekirdeği sertifikaları1.  
> 3. **Gözlemle**: Eylem gerçekleştikten sonra, dış dünyadan gelen sonuçlar ve telemetri verileri toplanır. Bu veriler, bitemporal deftere Ed25519 ile imzalanmış yeni, monoton gerçekler olarak eklenir2.  
> 4. **Revize Et**: Eğer gözlemlenen durum beklenen senaryo dallarından sapmışsa, platform inanç tabanı revizyonunu (belief revision) başlatır. Çelişkiler C5 Ayrım Kuralı'na göre yönlendirilir; olgusal çelişkiler Belnap-Dunn mantığıyla izole edilirken, stratejik kontenjan opsiyonları yeniden değerlendirilir ve gerekirse Hohfeldian yön değiştirme gücü (ufol:Power) kullanılarak yeni bir strateji ardılı mühürlenir16.

### **Kademeli Otonomi Geçitleri ve Tercih Öğrenimi**

Eylemlerin ne ölçüde otonom olarak yürütüleceği veya ne zaman insan onayına (escalation) sunulacağı sorusu, kurumsal risk toleransının dinamik yapısı nedeniyle statik kurallarla çözülemez21. Platform, bu geçişi yönetmek için Changkun Ou (arXiv, 2026\) tarafından önerilen **Kademeli Otonomi Tercih Öğrenimi (Progressive Autonomy as Preference Learning)** modelini kullanır24.  
Sistem, her bir ![][image18] kanonik eylem ve bağlam çifti için insan yöneticisinden gelen ikili onay/red (![][image19]) geri bildirimlerini toplar21. Politika geçidi, yöneticinin örtük risk kabul fonksiyonunu öğrenmek amacıyla bir Gauss Süreci (Gaussian Process \- GP) posterioru sürdürür21:  
![][image20]  
Bu önsel olasılık, ikili geri bildirimler üzerinden bir probit olabilirlik (probit likelihood) fonksiyonu ile bağlanır21:  
![][image21]  
Burada ![][image22] standart normal dağılımın kümülatif dağılım fonksiyonudur21. İnsan yöneticinin zaman içindeki risk toleransı kaymalarını (trust calibration) yakalamak amacıyla, GP kovaryans çekirdeğine zamanla sönen (time-decaying) bir bileşen eklenir21:  
![][image23]  
Bu formülde ![][image24] geçmiş onayların unutulma hızını kontrol eden zamansal ölçek parametresidir25. Politika geçidi, yeni bir ![][image25] kanonik eylemi geldiğinde şu üç aşamalı karar kuralını işletir25:  
![][image26]  
Burada ![][image27] geçmiş kararları temsil ederken, otonomi geçidi insan sorgu bütçesini korumak için onay sınırının en belirsiz olduğu ("Ask" bölgesi) alanlarda insan müdahalesini tetikler. Onaylanan kararlar, **PCAA (Proof-Carrying Agent Actions)** standardına göre imzalanarak mühürlenir. PCAA, onayı doğrudan eylemin CAVA parmak izine bağladığı için, arayüzde gösterilen eylem ile çalışma zamanında yürütülen eylem arasındaki "onay kaymasını" (approval drift) kriptografik olarak engeller.

### **Reddet ve Açıkla (Refuse-and-Explain) Geçidi**

Eğer önerilen bir stratejik eylem, inanç tabanındaki TBox şemalarıyla, SHACL kurallarıyla veya PSL bütünlük kısıtlarıyla doğrudan çelişirse ya da politika geçidindeki ![][image28] sınırının altında kalırsa, yürütme derhal durdurularak bir *reddet ve açıkla* süreci başlatılır. Korumalı Datalog± omurgası sayesinde, üretilen red açıklaması muğlak bir doğal dil çıktısı değildir26. Sistem, korumalı chase (warded chase) algoritmasının adımlarını geriye doğru izleyerek, çelişkiye yol açan mantıksal kuralların ve extensional gerçeklerin oluşturduğu türetim kanıt ağacını (proof tree) çıkarır ve bunu doğrulanabilir bir mantıksal rapor halinde sunar26.

## **Karar Motorları Arasında Tutarlılık ve Ortak Kanıt Sözleşmesi**

Stratejik planlama; tahmin (R27), simülasyon (R28), optimizasyon (R29), çok amaçlı ödünleşim (R30) ve oyun teorik rakip analizi (R32) motorlarının çıktılarının bir araya gelmesiyle oluşur28. Bu heterojen motorların birbirleriyle tutarlı çalışabilmesi için karar katmanı, her motoru monoton kayıt sisteminden veri projekte eden ve sonuçları doğrulanmış kanıt sertifikalarıyla mühürleyen birer yabancı rejim olarak konumlandırır1.

### **Ortak Kanıt Sözleşmesi ve Kanıt Ağaçları**

Karar katmanı, her bir motora gönderilen girdilerin ve alınan çıktıların kriptografik bütünlüğünü doğrulamakla yükümlüdür. Motorlardan dönen her karar sertifikası, o motorun kullandığı model parametrelerini, girdi verilerinin bitemporal hash değerlerini ve hesaplama sınırlarını içerir1. Korumalı Datalog± tabanlı tümdengelimsel omurga, bu sertifikaları alarak sistemin genel ontolojik kısıtlarıyla olan tutarlılığını test eder26. Uyumlu bulunan kararlar, gufo:Situation ardılları halinde monoton deftere yazılarak stratejinin kanıt ağacına (proof tree) bağlanır11.

### **Karar Motorları Arasındaki Çelişkilerin Yönetimi**

Motorlar birbirleriyle çelişen iddialar ürettiğinde (örneğin, R27 tahmin motorunun yüksek karlılık öngördüğü bir eylemin, R28 simülasyon motoru tarafından yüksek riskli bulunması), karar katmanı bu çelişkileri basit aritmetik ortalamalarla geçiştirmeyi reddeder. Çelişki, **Dunn'ın Görüş Dörtyüzlüsü (Opinion Tetrahedron)**30 ve **Kanıt Tabanlı Öznel Mantık (Evidence-Based Subjective Logic \- EBSL)**32 kullanılarak birinci sınıf bir koordinat olarak temsil edilir.  
Bir ![][image29] iddiasına ilişkin birleşik karar görüşü dörtyüzlü uzayda şu şekilde ifade edilir:  
![][image30]  
Bu formülde ![][image31] inanma derecesini (belief), ![][image32] inanmama derecesini (disbelief), ![][image33] bilgi eksikliğinden kaynaklanan belirsizliği (uncertainty/ignorance) ve ![][image5] ise çelişki derecesini (conflict/contradiction) temsil eder30. Bu parametreler şu kısıtlara tabidir30:  
![][image34]  
Motorlardan gelen bağımsız kanıtların (![][image35] ve ![][image36]) birleştirilmesinde, klasik Öznel Mantık’taki transdisipliner iskonto hatalarını aşan EBSL konsensüs (![][image37]) ve iskonto (![][image38]) operatörleri işletilir32. EBSL iskonto işlemi şu şekilde tanımlanır32:  
![][image39]  
Burada ![][image40] güven fonksiyonu olup, kaynağın güvenilirliğine göre kanıtların dörtyüzlü üzerindeki ağırlığını dinamik olarak ölçeklendirir32.  
Eğer birleşik görüş yüksek bir çelişki seviyesine sahipse (![][image41]), sistem çelişki yönlendirme protokolünü (C5 Separation Rule) çalıştırır. Şema düzeyindeki çelişkiler inanç tabanı daraltmasına (kernel contraction) tabi tutulurken, olgu düzeyindeki çelişkiler paraconsistent (tutarlı-ötesi) mantık çerçevesinde izole edilir22. Bu izolasyon, ![][image42] (Logic of Evidence and Truth over First-Degree Entailment) mantığı kullanılarak gerçekleştirilir; çelişkili ifadelere tutarsızlık operatörü (![][image43]) atanarak, bu ifadelerin klasik mantıktaki patlama (explosion/trivialization) kuralını tetiklemesi engellenir ve akıl yürütme çekirdeğinin kararlılığı korunur22.

## **Uzun Vadeli Dürüstlük ve Hesaplama Zarfları (OQ-023 ve OQ-032 Risk Değerlendirmesi)**

Derin belirsizlik altındaki uzun vadeli planlamalarda, olasılıkların öznel olarak bile kestirilemediği durumlar için platform, Keşifçi Modelleme (Exploratory Modeling) ve Varsayıma Dayalı Planlama (Assumption-Based Planning) yöntemlerini kullanır5. Sistem, uzun vadeli stratejilerde sahte bir kesinlik algısı yaratmaktan kaçınmak için dinamik bir dürüstlük sınırı çizer5.

### **Mark-to-Horizon Dürüstlük Sınırı**

Karar katmanı, planlama ufku uzadıkça biriken epistemik belirsizliği (![][image44]) sürekli olarak hesaplar. Platform, bu belirsizliğin önceden tanımlanmış dürüstlük eşiğini (![][image45]) aştığı en yakın zaman noktasını belirleyerek stratejik taahhüt ufkunu sınırlandırır:  
![][image46]  
Bu ![][image47] ufkunun ötesindeki zaman dilimleri için platform asla kesin bir stratejik taahhüt veya otonom eylem kararı üretmez. Bu sınırın ötesi, sistem tarafından *Derin Belirsizlik Alanı* olarak işaretlenir ve otonom karar döngüsü devre dışı bırakılarak yalnızca kullanıcıyı bilgilendirici keşifçi senaryolar sunulur5.

### **OQ-023 Paralelleştirme Darboğazı ve Ölçeklenebilirlik Analizi**

Karar katmanı, alt katmandaki akıl yürütme şemasının karşı karşıya olduğu **OQ-023** ölçeklenebilirlik darboğazını doğrudan devralmaktadır29. Korumalı Datalog± kuralları ve inanç revizyonu işlemleri, yalnızca kuralların homomorfik olarak ayrışabilir (homomorphically decomposable) olduğu durumlarda dağıtık işlemciler üzerinde paralel olarak çalıştırılabilir29. Eğer kurallarda homomorfik ayrışabilirlik yoksa, çıkarım işlemleri tek bir işlemci üzerinde sıralı (sequential) olarak yürütülmek zorundadır; bu durum grafik boyutu büyüdükçe karar katmanında ciddi bir hesaplama darboğazı yaratır29.  
Bu riski yönetmek amacıyla, derleme zamanında (compile-time) kural kümesi üzerinde Bellomarini ve arkadaşları (VLDB, 2024\) tarafından önerilen **Eligible Propagation** analizi çalıştırılır37:

Delphi  
function EligiblePropagation(Σ)  
    Pos \= ∅  // TGD'ler ve atomların pozisyon sözlüğü  
    for all σ ∈ Σ do  
        ϕ is the head atom of σ  
        for all atoms α in the body of σ do  
            for all x ∈ vars(α) do  
                if x ∉ harmful(σ, Σ) and x ∈ vars(ϕ) then  
                    Pos\[(σ, α)\] \= positions(x, α)  
                    Pos\[(σ, ϕ)\] \= positions(x, ϕ)  
      
    Θ \= ∅  // Predikatlar ve pozisyonlar sözlüğü  
    for all σ ∈ Σ do  
        for all ρ ∈ pred(Σ) in σ do  
            for all atoms α in σ s.t. the predicate of α is ρ do  
                if ρ ∉ Θ.keys then  
                    Θ\[ρ\] \= Pos\[(σ, α)\]  
                else  
                    Θ\[ρ\] \= Θ\[ρ\] ∩ Pos\[(σ, α)\]  
                      
    if ∃ρ s.t. ρ ∈ pred(Σ)/S and Θ\[ρ\] is empty then  
        return false  // Program homomorfik olarak AYRIŞAMAZ (paralelleştirilemez)  
    return true  // Program homomorfik olarak AYRIŞABİLİR (paralelleştirilebilir)  
end function

37  
Eğer bu algoritma false sonucunu üretirse, kural kümesi paralel olarak işletilemez ve OQ-023 riski aktif hale gelir29. Karar katmanı bu durumda şu iki hafifletme (mitigation) mekanizmasını devreye sokar:

> 1. **Dünya Tabanlı Grafik Sınırlandırması**: Ayrışabilir olmayan mantıksal kuralların işletimi, yalnızca WorldDB içindeki ilgili alt-grafik ve lokal senaryo dünyası ![][image1] ile sınırlandırılır2. Böylece, sıralı çalışmak zorunda olan korumalı chase (warded chase) algoritmasının üzerinde çalıştığı düğüm sayısı küçük bir havuzda tutularak, sıralı hesaplama süresi sub-second (saniye altı) sınırlarında korunur2.  
> 2. **Dinamik Ufuk Daraltılması**: Eğer lokal dünya grafiğinin boyutu kritik eşikleri aşarsa, karar katmanı ![][image47] değerini dinamik olarak geriye çekerek özyinelemeli dünyaların derinliğini azaltır ve hesaplama bütünlüğünü korur2.

## **PROJECT UPDATE**

### **Temel Kararlar ve Gerekçeleri**

> 1. **Senaryo Altyapısı Olarak WorldDB Seçimi**: Geleneksel düz zaman serili veri yapıları yerine özyinelemeli dünyalar modelinin seçilmesi, senaryolar arası veri sızıntılarını ve kimlik kaymalarını önlemektedir2. Kriptografik Blake3 bütünlük izleri, karar süreçlerinin geriye dönük denetlenebilirliğini sağlar2.  
> 2. **VoI ve ![][image8]\-Budama Entegrasyonu**: Nedensel projeksiyonların kontrolsüz büyüme riskine (OQ-032) karşı, karar-alaka düzeyine göre senaryo dallarının elenmesi kararlaştırılmıştır6. Bu budama, gereksiz simülasyon maliyetlerini engelleyerek platformun ölçeklenebilirliğini korur10.  
> 3. **UFO-L ile Kontenjan Yönetimi**: Opsiyonların ve taahhütlerin basit kod blokları yerine UFO-L tabanlı Hohfeldian ilişkiler olarak defterde reifiye edilmesi kararlaştırılmıştır14. Bu sayede, platformun otonom olarak yön değiştirebilme sınırları ve yükümlülükleri her an denetlenebilir hale gelir13.  
> 4. **Gauss Süreci Tercih Öğrenimli Kademeli Otonomi**: Sabit kurallara dayalı otonomi geçitleri yerine, insan onaylarından dinamik olarak öğrenen ve zamanla sönen kovaryans yapısına sahip otonomi geçidinin uygulanması kararlaştırılmıştır21. Bu karar, insan-makine güven kalibrasyonunu optimize eder21.  
> 5. **Dörtyüzlü Çelişki Gösterimi**: Karar motorları arasındaki veri uyuşmazlıklarının yok sayılması veya ortalamasının alınması yerine, çelişkinin Dunn’ın Görüş Dörtyüzlüsü üzerinden EBSL kurallarıyla izole edilmesi kararlaştırılmıştır30. Bu, sistemin çelişkili durumlarda karar vermesini veya süreci durdurmasını rasyonel hale getirir31.

### **Kararlı Alt Katmanlarla Olan Çelişkiler ve Çözümleri**

Belirlenen en büyük çelişki, alt katmandaki akıl yürütme çekirdeğinin (Korumalı Datalog±) her koşulda doğrusal ölçeklenebileceği varsayımı ile OQ-023 paralelleştirme engeli arasındadır26. Ayrışabilir olmayan kurallar sıralı yürütmeyi zorunlu kılar29.  
Bu çelişki, karar katmanında **WorldDB özyinelemeli dünya sınırlandırması** ile çözülmüştür. Küresel bilgi grafiği üzerinde doğrudan akıl yürütmek yerine, karar modelleri ve bunlara bağlı kurallar lokal senaryo dünyası sınırlarına hapsedilir; böylece her bir sıralı yürütme zarfının girdi boyutu matematiksel olarak kontrol altında tutulur.

### **Yeni Açık Sorular**

> 1. **Çoklu İnsan-Ajan Geri Bildirimi**: Kademeli otonomi geçidindeki Gauss Süreci, birden fazla yöneticinin çelişkili onay/red kararları verdiği durumlarda önsel olasılık dağılımını nasıl güncellemeli ve hiyerarşik tercihleri nasıl sentezlemelidir21?  
> 2. **Paraconsistent Optimizasyon Yakınsaması**: Belnap-Dunn mantığı altındaki paraconsistent izolasyon bölgelerinde (![][image42]) yer alan çelişkili olgular, robust optimizasyon motorunun minimax regret hesaplamalarında nasıl ağırlıklandırılmalıdır9?  
> 3. **Uzak Gelecek Simülasyonlarında Boyutsal Çöküş**: Keşifçi modelleme parametre uzayının ufuk süresi uzadıkça geometrik olarak büyümesi karşısında, ![][image8]\-budama eşiği doğrusal olmayan bir şekilde nasıl adapte edilmelidir5?

### **Önerilen Mimar Kararı Kayıtları (ADR Girişleri)**

#### **ADR-039: Özyinelemeli Senaryoların WorldDB Üzerinde Yapılandırılması**

* **Durum**: Önerildi  
* **Gerekçe**: Senaryolar arası veri yalıtımının ve bitemporal geçmişin korunması için düz grafik yapıları yetersizdir3.  
* **Karar**: Karar katmanındaki tüm gelecek senaryoları ve alternatif plan dalları, WorldDB üzerinde bağımsız, content-addressed ve özyinelemeli dünya düğümleri olarak inşa edilecektir2.

#### **ADR-040: Hohfeldian Kontenjanların UFO-L ile Modellenmesi**

* **Durum**: Önerildi  
* **Gerekçe**: Uyarlanabilir stratejilerin ve gerçek opsiyonların denetlenebilir ve yasal uyumluluğa sahip olması zorunludur13.  
* **Karar**: Kontenjan eylem planları ve yön değiştirme yetkileri, defter üzerinde UFO-L ontolojisindeki ufol:Power, ufol:Subjection, ufol:Right ve ufol:Duty sınıfları kullanılarak modellenecektir14.

#### **ADR-041: Gauss Süreci ve Probit Olabilirlik Tabanlı Otonomi Geçidi**

* **Durum**: Önerildi  
* **Gerekçe**: Sabit otonomi eşikleri, değişen kullanıcı güven düzeylerine ve kurumsal risk dinamiklerine uyum sağlayamamaktadır21.  
* **Karar**: Ajan eylemlerinin yürütülmesinde, CAVA kanonik eylemlerini girdi kabul eden ve insan onaylarından beslenen Gauss Süreci tercih öğrenimi ve zamanla sönen kovaryans çekirdeği kullanılacaktır20.

### **Güven Derecelendirmesi ve En Zayıf Atıf**

* **Öz-Değerlendirme Güven Derecesi**: 4.7 / 5.0  
* **En Zayıf Atıf**: Cristine L. P. G. Becalli (2018), *UFO-L: Uma Ontologia Núcleo de Aspectos Jurídicos Construída sob a Perspectiva das Relações Jurídicas*, Doktora Tezi, Universidade Federal do Espírito Santo15. Tezin kendisi Portekizce yazılmış olup, UFO-L'nin temel ilişkilerini çok yetkin bir şekilde tanımlasa da, uluslararası literatürde doğrudan İngilizce hakemli dergi indekslerinde taranan makalelerine kıyasla dijital olarak izlenebilirliği ve küresel erişilebilirliği daha sınırlıdır14.

## **Sonuç ve Faz 5 Mimari Gözden Geçirme Kriterleri**

Karar katmanı mimarisinin tamamlanmasıyla birlikte, sistem Faz 6 (Altyapı) aşamasına geçmeye hazır hale gelmiştir. Faz 5 Mimari Gözden Geçirme Kurulu'nun (Phase 5 Architecture Review) kapalı döngü doğrulaması kapsamında şu kritik kontrolleri gerçekleştirmesi gerekmektedir:

> 1. **R26-R33 Döngü Kapanışı**: R26’da yer alan bilginin değeri (VoI) formülasyonunun, karar katmanındaki ![][image8]\-budama ve OQ-032 nedensel grafik patlamasını engelleme mekanizmalarıyla kod düzeyinde tam olarak entegre edildiğinin doğrulanması6.  
> 2. **Kanonik CAVA-PCAA Entegrasyonu**: Yürütülen her otonom eylemin CAVA tarafından kanonik eyleme dönüştürüldüğünün ve politika geçidindeki onay durumuna göre PCAA kriptografik kanıt paketleriyle mühürlendiğinin test edilmesi1.  
> 3. **Bitemporal Şema Uyum Testi**: Özyinelemeli dünyalar oluşturulurken (WorldDB), yazma anında çalışan kenar programlarının (Supersedes, Contradicts) monoton bitemporal defterdeki delta sürelerini tutarlı bir şekilde kapattığının doğrulanması2.  
> 4. **Eligible Propagation Denetimi**: Karar katmanına yüklenen kuralların derleme zamanında EligiblePropagation algoritmasından geçirilerek homomorfik ayrışabilirlik durumlarının raporlandığının ve OQ-023 riskine karşı lokal dünya kısıtlamalarının uygulandığının kontrol edilmesi29.

Bu denetimlerin başarıyla tamamlanması, platformun otonom karar verme yeteneklerinin teorik ve matematiksel sınırlarını garanti altına alacak ve kurumsal güvenliği en üst seviyeye çıkaracaktır.

#### **Alıntılanan çalışmalar**

> 1. PCAA: Proof-Carrying Agent Actions \- OSuite.ai, [https://ond.cc/research/pcaa](https://ond.cc/research/pcaa)  
> 2. WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation \- arXiv, [https://arxiv.org/html/2604.18478v1](https://arxiv.org/html/2604.18478v1)  
> 3. (PDF) WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation \- ResearchGate, [https://www.researchgate.net/publication/404020915\_WorldDB\_A\_Vector\_Graph-of-Worlds\_Memory\_Engine\_with\_Ontology-Aware\_Write-Time\_Reconciliation](https://www.researchgate.net/publication/404020915_WorldDB_A_Vector_Graph-of-Worlds_Memory_Engine_with_Ontology-Aware_Write-Time_Reconciliation)  
> 4. WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation \- arXiv, [https://arxiv.org/pdf/2604.18478](https://arxiv.org/pdf/2604.18478)  
> 5. Robust decision-making \- Wikipedia, [https://en.wikipedia.org/wiki/Robust\_decision-making](https://en.wikipedia.org/wiki/Robust_decision-making)  
> 6. Making Good Decisions Without Predictions: Robust Decision Making for Planning Under Deep Uncertainty | RAND, [https://www.rand.org/pubs/research\_briefs/RB9701.html](https://www.rand.org/pubs/research_briefs/RB9701.html)  
> 7. Value of Information Analysis in Models to Inform Health Policy \- PMC, [https://pmc.ncbi.nlm.nih.gov/articles/PMC7612603/](https://pmc.ncbi.nlm.nih.gov/articles/PMC7612603/)  
> 8. Coping with the Wickedness of Public Policy Problems: Approaches for Decision Making under Deep Uncertainty | Journal of Water Resources Planning and Management | Vol 142, No 3 \- ASCE Library, [https://ascelibrary.org/doi/10.1061/%28ASCE%29WR.1943-5452.0000626](https://ascelibrary.org/doi/10.1061/%28ASCE%29WR.1943-5452.0000626)  
> 9. Robust Decision-Making for Long-Term Energy Transitions \- Repositorio.comillas.edu., [https://repositorio.comillas.edu/jspui/bitstream/11531/107309/1/TD00714.pdf](https://repositorio.comillas.edu/jspui/bitstream/11531/107309/1/TD00714.pdf)  
> 10. VOILA: Value-of-Information Guided Fidelity Selection for Cost-Aware Multimodal Question Answering \- arXiv, [https://arxiv.org/html/2602.03007v1](https://arxiv.org/html/2602.03007v1)  
> 11. gUFO: A Lightweight Implementation of the Unified Foundational Ontology (UFO), [https://nemo-ufes.github.io/gufo/](https://nemo-ufes.github.io/gufo/)  
> 12. gufo/gufo.ttl at master · nemo-ufes/gufo \- GitHub, [https://github.com/nemo-ufes/gufo/blob/master/gufo.ttl](https://github.com/nemo-ufes/gufo/blob/master/gufo.ttl)  
> 13. Applying UFO-L Legal Core Ontology to Bridge Legal and Accounting Domains \- CEUR-WS.org, [https://ceur-ws.org/Vol-4129/paper2.pdf](https://ceur-ws.org/Vol-4129/paper2.pdf)  
> 14. er2018-Conceptual Modeling of Legal Relations-camera-ready\_hardcoded \- UFES, [https://www.inf.ufes.br/\~gguizzardi/ER2018-LegalRelations.pdf](https://www.inf.ufes.br/~gguizzardi/ER2018-LegalRelations.pdf)  
> 15. A Core Legal Reference Ontology \- Nemo \- UFES, [https://nemo.inf.ufes.br/en/projetos/ufo-l/](https://nemo.inf.ufes.br/en/projetos/ufo-l/)  
> 16. Legal Power-Subjection Relations: Ontological Analysis and Modeling Pattern \- https ://ris.utwen te.nl, [https://ris.utwente.nl/ws/files/300281715/978\_3\_031\_17995\_2\_5.pdf](https://ris.utwente.nl/ws/files/300281715/978_3_031_17995_2_5.pdf)  
> 17. Energy Autonomy – Self-optimizing control for energy systems \- etalytics, [https://etalytics.com/solutions-categories/energy-autonomy](https://etalytics.com/solutions-categories/energy-autonomy)  
> 18. OSuite.ai \- Govern AI agents before they act, [https://ond.cc/](https://ond.cc/)  
> 19. Research \- OSuite.ai, [https://ond.cc/research](https://ond.cc/research)  
> 20. CAVA: Canonical Action Verification and Attestation \- OSuite.ai, [https://ond.cc/research/cava](https://ond.cc/research/cava)  
> 21. Progressive Autonomy as Preference Learning A Formalization of Trust Calibration for Agentic Tool Use \- arXiv, [https://arxiv.org/html/2605.19151v1](https://arxiv.org/html/2605.19151v1)  
> 22. Analytic Proofs for Logics of Evidence and Truth 1 Introduction, [http://www.sa-logic.org/sajl-v6-i2/12-Carnielli.pdf](http://www.sa-logic.org/sajl-v6-i2/12-Carnielli.pdf)  
> 23. Agentic Autonomy Is A Trust Score \- Monte Carlo Data, [https://montecarlo.ai/blog-agentic-autonomy-is-a-trust-score/](https://montecarlo.ai/blog-agentic-autonomy-is-a-trust-score/)  
> 24. \[2605.19151\] Progressive Autonomy as Preference Learning: A Formalization of Trust Calibration for Agentic Tool Use \- arXiv, [https://arxiv.org/abs/2605.19151](https://arxiv.org/abs/2605.19151)  
> 25. Progressive Autonomy as Preference Learning: A Formalization of Trust Calibration for Agentic Tool Use \- arXiv, [https://arxiv.org/pdf/2605.19151](https://arxiv.org/pdf/2605.19151)  
> 26. A Datalog Rewriting Algorithm for Warded Ontologies \- IJCAI, [https://www.ijcai.org/proceedings/2025/0485.pdf](https://www.ijcai.org/proceedings/2025/0485.pdf)  
> 27. Vadalog \- Wikipedia, [https://en.wikipedia.org/wiki/Vadalog](https://en.wikipedia.org/wiki/Vadalog)  
> 28. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- Semantic Scholar, [https://www.semanticscholar.org/paper/The-Vadalog-System%3A-Datalog-based-Reasoning-for-Bellomarini-Sallinger/0d4c57978d74e1783b9131ad2884dcaefc97b3e4](https://www.semanticscholar.org/paper/The-Vadalog-System%3A-Datalog-based-Reasoning-for-Bellomarini-Sallinger/0d4c57978d74e1783b9131ad2884dcaefc97b3e4)  
> 29. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- (extended abstract) \- CEUR-WS.org, [https://ceur-ws.org/Vol-4182/paper62.pdf](https://ceur-ws.org/Vol-4182/paper62.pdf)  
> 30. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 31. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 32. Evidence-based discounting rule in subjective logic \- SciSpace, [https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf](https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf)  
> 33. Evidence-based Subjective Logic | Encyclopedia MDPI, [https://encyclopedia.pub/entry/32600](https://encyclopedia.pub/entry/32600)  
> 34. Kripke-Style Models for Logics of Evidence and Truth \- MDPI, [https://www.mdpi.com/2075-1680/9/3/100](https://www.mdpi.com/2075-1680/9/3/100)  
> 35. View of A Logic for evidence and truth \- cle.unicamp.br, [https://www.cle.unicamp.br/eprints/index.php/CLE\_e-Prints/article/view/988/829](https://www.cle.unicamp.br/eprints/index.php/CLE_e-Prints/article/view/988/829)  
> 36. The Space-Efficient Core of Vadalog \- arXiv, [https://arxiv.org/pdf/1809.05951](https://arxiv.org/pdf/1809.05951)  
> 37. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- \- VLDB Endowment, [https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf](https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf)  
> 38. Research \- Knowledge Graph Lab \- TU Wien, [https://kg.dbai.tuwien.ac.at/research/index.html](https://kg.dbai.tuwien.ac.at/research/index.html)

















































---

## BIBLE INTEGRATION RECORD (2026-07-24, Phase 5 → Bible v0.7)

**Headline:** Scenario+Strategic capstone specified — closes the DECISION layer

**ADRs / OQs / RJs:** ADR-057 (WorldDB recursive scenarios composed under VoI/γ), ADR-058 (Robust Decision Making under deep uncertainty), ADR-059 (GP+probit progressive-autonomy gate, time-decaying trust kernel; strategy = governed gufo:Situation series; CAVA canonicalization on act). Source ADR-039/040/041 renumbered (occupied). Its own closing review checklist folded into ARCHITECTURE_REVIEW_PHASE5.md.

**Role in the DECISION layer:** Capstone: composes R27/R28/R29/R30/R32 into one adaptive plan→act→observe→revise loop. Applies γ-pruning at the strategy layer as a direct OQ-032 bound. Explicitly marks the horizon beyond which no strategy is asserted.

**Meta:** base64 images stripped on import. Integrated into COMPANY_BIBLE.md §8 (component status), §11 (ADR log), §16 (open questions), §17 (rejected ideas), Version History v0.7. Phase 5 convergence: this engine projects out of the monotone record through the unified Decision-IR (ADR-042) and is bounded by decision-relevance γ-pruning (ADR-046).
