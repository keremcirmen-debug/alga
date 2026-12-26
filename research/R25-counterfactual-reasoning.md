# **Causal İzdüşüm Katmanı Üzerinde Karşıt Olgusal Akıl Yürütme ve Üç Aşamalı Sembolik Çözücü Spesifikasyonu**

Bu teknik spesifikasyon raporu, platformun Pearl'ün 3\. Basamak (Rung 3\) karşıt olgusal akıl yürütme (counterfactual reasoning) yeteneklerini gerçekleştiren sembolik çözücü mimarisini ve bunun matematiksel garantilerini tanımlamaktadır1. R23, ADR-031 ve ADR-032 kararları uyarınca, platformun kalıcı veri depolama katmanını oluşturan çift zamanlı (bitemporal) ve eklemeli (append-only) Korumalı Datalog± (Warded Datalog±) kaydı kesin monoton (strictly monotone) olup hiçbir koşulda mutasyona uğratılamaz4. Karşıt olgusal hesaplamalar, bitemporal kanıt ormanından (proof forest) süzülen birkaç yüz düğümlük geçici, bellek içi ve "mutilasyona uğratılmış" (mutilated) bir nedensel alt grafik üzerinde yürütülür4. Elde edilen sonuçlar, kalıcı monoton kaydı kirletmeden Kanonik Eylem Doğrulanabilir Onaylaması (CAVA) ve Kanıt Taşıyan Ajan Eylemleri (PCAA) sertifikaları aracılığıyla dış dünyaya sunulur8. Bu raporda, R25 referanslı üç aşamalı sembolik çözücünün tüm işletim mantığı, bitemporal veri modeli etkileşimi, parakonsistens entegrasyonu ve tanımlanamazlık (unidentifiability) durumlarındaki feragat (abstention) protokolleri detaylandırılmaktadır2.

## **Üç Aşamalı Sembolik Çözücü ve Recursive Worlds Ontolojisi**

Geleneksel nedensel analizlerde kullanılan ikiz şebeke (twin-network) formülasyonu, gözlemlenen gerçek dünya ile karşıt olgusal dünyayı aynı grafik üzerinde temsil etmek için tüm içsel (endogenous) değişkenlerin (![][image1]) ve bunların karşıt olgusal eşlerinin (![][image2]) kopyalanmasını gerektirir1. Bu durum, özellikle büyük ölçekli ve derin bilgi grafiklerinde grafik boyutunun iki katına çıkmasına ve düğümler arasındaki ilişkilerin karmaşıklaşarak hesaplama maliyetinin ![][image3] ölçeğinde büyümesine yol açar13. Platformun tercih ettiği geçici izdüşüm katmanı yaklaşımı ise, yalnızca sorgu bağlamıyla ilişkili olan kanıt ormanını süzerek bellek üzerinde anlık bir alt grafik oluşturur4. Bu yaklaşım sayesinde ikiz şebekenin getirdiği düğüm replikasyonu ve karmaşık eşleştirme süreçleri elimine edilir2.  
Platformun R25 sembolik çözücüsü, veri tabanı üzerinde sıfır yazma yükü (zero database write load) ile çalışan üç aşamalı bir algoritma yürütür2. Bu üç aşamanın teorik ve matematiksel işleyişi aşağıda detaylandırılmıştır.

\+-------------------------------------------------------------------------+  
|                  1\. GERİYE ÇIKARIM (ABDUCTION)                          |  
|  Gözlemler (e) bitemporal kayıttan sorgulanır. Kanıt ağaçları süzülür.  |  
|  U\_i gürültü değişkenlerinin EBSL kanaatleri Subjective Bayes ile       |  
|  güncellenir: \\omega\_{U\_i | e}                                          |  
\+-------------------------------------------------------------------------+  
                                   │  
                                   ▼  
\+-------------------------------------------------------------------------+  
|                      2\. EYLEM (ACTION)                                  |  
|  Geçici izdüşüm katmanındaki mutilasyon: X'i besleyen tüm yapısal       |  
|  denklemler askıya alınır. X değişkeni x' değerine zorlanır: X := x'     |  
\+-------------------------------------------------------------------------+  
                                   │  
                                   ▼  
\+-------------------------------------------------------------------------+  
|                    3\. TÜMDENGELİM (DEDUCTION)                           |  
|  Güncellenmiş \\omega\_{U | e} ve yeni X := x' değerleri yönlü grafik     |  
|  boyunca ileriye doğru yayılır. Hedef Y için EBSL dağılımı hesaplanır.  |  
\+-------------------------------------------------------------------------+

### **Çözücü Aşamalarının Matematiksel Formülasyonu**

#### **1\. Geriye Çıkarım (Abduction)**

Bu aşamada, bitemporal Warded Datalog± kaydı üzerinde yapılan sorgulamalarla elde edilen fiili gözlemler (![][image4]), arka plan gürültü değişkenlerinin (![][image5]) taşıdığı belirsizliği güncellemek için kullanılır2. Her bir ![][image6] dışsal (exogenous) değişkenine ait önsel (prior) Kanıta Dayalı Subjektif Mantık (EBSL) kanaati, gözlem kanıtları ışığında parakonsistens uyumlu Subjective Bayes' Teoremi kullanılarak sonsal (posterior) kanaate dönüştürülür11:  
![][image7]  
Burada ![][image8] sembolü, önsel bilgi ve marjinal taban oranlarını (base rates) dikkate alarak kanaatleri tersine çeviren subjektif Bayes operatörünü temsil eder16.

#### **2\. Eylem (Action)**

Oluşturulan geçici izdüşüm katmanındaki alt grafikte, müdahale edilen ![][image9] değişkenini besleyen tüm yapısal denklemler işlevsiz kılınır2. Grafikte ![][image9]'e yönelen tüm gelen nedensel kenarlar (edges) kesilir2. Bu mutilasyon işlemi sonucunda ![][image9], doğrudan hedef karşıt olgusal değere eşitlenir18:  
![][image10]

#### **3\. Tümdengelim (Deduction)**

Mutilasyona uğratılmış geçici grafik üzerinde, geriye çıkarım aşamasında güncellenmiş olan gürültü kanaatleri (![][image11]) ve müdahale değeri (![][image12]) ileriye doğru yönlü olarak akıtılır2. Bu deterministik veya olasılıksal ileriye yayılım, hedef ![][image13] değişkeni üzerindeki nihai karşıt olgusal kanaat dağılımını üretir2:  
![][image14]  
Burada ![][image15] ve ![][image16] sırasıyla EBSL'in çoklu yol birleştirme (consensus) ve nedensel geçişlilik (discounting) operatörleridir14.

### **gUFO ve Recursive Worlds Ontolojik Entegrasyonu**

Platform, bu anlık karşıt olgusal durumları temsil etmek için Birleşik Temel Ontoloji (gUFO) standartlarına dayanan *Recursive Worlds* modelini kullanır6. Yapısal Nedensel Model (SCM) bünyesindeki değişkenler ontolojide gufo:Quality (nicel değişkenler için) veya gufo:IntrinsicMode (nitel durumlar için) olarak somutlaştırılır23.  
Yapılan müdahaleler ve bunların sonucunda türetilen karşıt olgusal dünyalar, sistemde yeni birer gufo:Situation ardılı olarak kaydedilir22. Karşıt olgusal durumu temsil eden durum (![][image17]), gözlemlenen gerçek durumu temsil eden duruma (![][image18]) şu ilişkiyle bağlanır21:  
![][image19]  
gufo:historicallyDependsOn ilişkisi geçişken (transitive) ve asimetrik olup, nedensel zincirin zaman içindeki ontolojik yönünü ve kökenini eksiksiz olarak korur21. Karşıt olgusal dünyada değişen değerler ise gufo:QualityValueAttributionSituation sınıfları aracılığıyla OWL 2 DL üzerinde modellenerek bitemporal kayıttaki geçmiş verilerin bütünlüğüne zarar vermeksizin sorgulanabilir kılınır25.

### **İçiçe (Nested) ve Yola Özgü (Path-Specific) Karşıt Olgusallıklar**

Recursive Worlds modelinin hiyerarşik yapısı, iç içe geçmiş (nested) karşıt olgusal sorguların (örneğin; "Eğer ![][image20], ![][image9]'in ![][image21] değerini alması durumundaki değerini alsaydı, ![][image13] ne olurdu?") çözülmesini doğal bir şekilde destekler6. Bu senaryoda platform, iç içe geçmiş her bir müdahale katmanı için yeni bir gufo:Situation successor düğümü oluşturur ve her alt dünya kendi ebeveynine gufo:historicallyDependsOn ile bağlanır6.  
Yola özgü (path-specific) sorgularda ise, müdahalenin etkisi grafikteki tüm yollar yerine yalnızca belirli bir nedensel yol ![][image22] üzerinden aktarılmak istenir18. Çözücü, eylem aşamasında grafiği keserken yalnızca ![][image22] yolu üzerinde yer alan denklemleri askıya alır2. Yol dışında kalan düğümler için fiili gözlemden elde edilen orijinal yapısal denklemler ve değerler korunur; böylece müdahalenin dolaylı ve doğrudan etkileri hassas bir şekilde ayrıştırılır2.

### **İzdüşüm Yeniden Kullanımı ve Geçersiz Kılma Mekanizmaları**

Bellek içi geçici izdüşüm katmanının verimli çalışması, gereksiz grafik oluşturma maliyetlerinin önlenmesine bağlıdır6. Platform, izdüşümlerin yaşam döngüsünü yönetmek için katı bir yeniden kullanım (reuse) ve geçersiz kılma (invalidation) protokolü uygular:

* **Yeniden Kullanım:** Aynı gözlem seti (![][image4]), aynı yapısal denklemler ve aynı geçerlilik zamanı (![][image23]) penceresini hedefleyen ardışık karşıt olgusal sorgular, aynı bellek içi ![][image18] alt grafiğini ve abduksiyon sonucu elde edilen ![][image11] dağılımlarını doğrudan yeniden kullanır2.  
* **Geçersiz Kılma:** Aşağıdaki durumlardan herhangi biri gerçekleştiğinde ilgili nedensel izdüşüm bellekten derhal silinir:  
  1. Bitemporal veri tabanına, süzülen nedensel yolları veya gözlem değişkenlerini etkileyen yeni bir "delta" kaydının eklenmesi6.  
  2. Sorgunun işlem zamanı (![][image24]) sınırının değişmesi6.  
  3. Yapısal denklemleri tanımlayan RDF-star üçlülerinin monoton kayıtta güncellenmesi6.

## **Bitemporal Anchor-Delta Defterinin Nedensel Gücü**

Platformun temelinde yer alan Anchor-Delta depolama mimarisi, her bir bilgiyi çift zamanlı (bitemporal) koordinatlarla damgalar6. Bu iki zaman boyutu, karşıt olgusal akıl yürütmeye benzersiz bir analitik güç kazandırır6:

> 1. **Geçerlilik Zamanı (Valid-Time \- ![][image23]):** Bir olgunun gerçek dünyada meydana geldiği veya geçerli olduğu zaman dilimi6.  
> 2. **İşlem Zamanı (Transaction-Time \- ![][image24]):** Bir olgunun sisteme yazıldığı, veri tabanı tarafından fiziksel olarak kaydedildiği an6.

### **Bitemporal Karşıt Olgusal Sorgu Tipleri**

Bu iki boyutun ayrıştırılması, klasik veri tabanlarında simüle edilemeyen iki tip geriye dönük (retrospective) karşıt olgusal sorgunun çalıştırılmasına olanak tanır6.

Geçerlilik Zamanı (Tv) ─────────────────► \[Gerçeklik Aksı: Olayların Oluş Zamanı\]  
İşlem Zamanı (Tx)     ─────────────────► \[Bilgi Aksı: Sistemin Olayları Öğrenme Zamanı\]

Sorgu Tipi A (Bilgi Karşıt Olgusallığı):  
"Eğer delta veri girişi Tx \= T anında yapılmamış olsaydı, sistem o an hangi kararı verirdi?"

Sorgu Tipi B (Gerçeklik Karşıt Olgusallığı):  
"Eğer Tv \= T1 anındaki fiziksel parametre Tv \= T2 olarak gerçekleşseydi, sonuç ne olurdu?"

#### **Sorgu Tipi A (Sistem Bilgi Durumuna Yönelik): "Had delta ![][image9] been closed at transaction-time ![][image25]..."**

Bu sorgu tipi, sistemin geçmişteki karar anındaki "epistemik durumunu" yeniden inşa eder6. Örneğin; "Eğer ![][image26] anında sisteme giren düzeltici delta verisi girilmemiş olsaydı, o anki bilgi durumumuzla yaptığımız risk değerlendirmesi ne olurdu?" sorusu, sistemin karar geçmişini denetlemek (audit) ve hindsight bias (geriye dönük bakış sapması) etkilerini ölçmek için kritiktir6. Çözücü, işlem zamanını ![][image27] anına kilitleyerek, o andan sonra sisteme giren hiçbir veriyi geçici izdüşüm katmanına dahil etmez6.

#### **Sorgu Tipi B (Fiziksel Zaman Kaymalarına Yönelik): "Had the valid-time interval differed..."**

Bu sorgu tipi, olayların fiziksel oluş zamanlarındaki kaymaları simüle eder6. Örneğin; "Eğer hastanın tedaviye başlama geçerlilik zamanı (![][image23]), semptomların ortaya çıkmasından 5 gün sonra değil de sadece 12 saat sonra olsaydı, hayatta kalma olasılığı ne olurdu?" sorusu doğrudan fiziksel dünyaya yönelik bir müdahaledir6. Çözücü, ilgili gufo:Situation ardıllarının geçerlilik zaman sınırlarını kaydırarak denklemleri bu zaman dilimi boyunca yeniden entegre eder6.

| Sorgu Boyutu | Odak Noktası | Teknik Çözüm Mekanizması | Analitik Amacı |
| :---- | :---- | :---- | :---- |
| **İşlem Zamanı (![][image24]) Karşıt Olgusallığı** | Sistem Bilgi Sınırı (Epistemik)6 | ![][image28] filtresiyle kanıt ağacının geriye dönük dondurulması6 | Karar anındaki haklılığı ve algoritmik sorumluluğu denetleme6 |
| **Geçerlilik Zamanı (![][image23]) Karşıt Olgusallığı** | Fiziksel Dünya Zamanı (Ontolojik)6 | gufo:Situation zaman sınırlarının kaydırılması22 | Süreç optimizasyonu ve zamansal nedensel etkilerin tespiti2 |

### **Monotonluk Garantisi ve Geriye Dönük Mutasyon Yasağı**

Anchor-Delta defterinin kesin monoton (strictly monotone) yapısı, geçmişe yönelik hiçbir verinin silinmemesini veya mutasyona uğratılmamasını garanti eder6. Geriye dönük karşıt olgusal sorgular çalıştırılırken geçmişe dönük veritabanı satırları üzerinde hiçbir güncelleme (UPDATE) veya silme (DELETE) işlemi tetiklenmez6.  
Eğer bir geçmiş bilgi geçersiz hale gelmişse, bu durum sisteme yeni bir "iptal" veya "düzeltme" deltasının güncel işlem zamanıyla (![][image29]) eklenmesiyle kaydedilir; eski bilginin geçerlilik süresi (![][image23]) ise sistem tarafından kapatılır ancak fiziksel satır veri tabanında aynen korunur6. Bu sayede karşıt olgusal akıl yürütme, her zaman matematiksel olarak doğrulanabilir ve manipüle edilemez bir tarihsel zemin üzerinde yürütülür6.

## **Karşıt Olgusal Köken (Provenance) ve Güvenlik Sınırları**

Nedensel kararların doğrulanabilirliği, olgusal (factual) gerçekler ile varsayımsal (counterfactual) çıkarımların birbirine karıştırılmamasını gerektirir7. Platform, nedensel kanıt zincirlerini korumak için köken (provenance) takibini iki izole katmanda gerçekleştirir7.

### **Olgusal ve Karşıt Olgusal Türetimlerin İzolasyonu**

> 1. **Olgusal Kanıt Ağaçları:** Warded Datalog± motorunun kalıcı veri tabanı üzerinde yürüttüğü akıllı veri entegrasyonu ve ontolojik çıkarsamalar sonucunda üretilen kanıt ağaçlarıdır4. Bu ağaçlar tamamen monoton defterdeki fiziksel kayıtlara dayanır ve doğruluğu kesindir4.  
> 2. **Karşıt Olgusal Türetim Zincirleri:** Sadece geçici izdüşüm katmanında var olan, geriye çıkarım, eylem ve tümdengelim aşamalarında oluşturulan sanal türetim adımlarıdır2. Karşıt olgusal alt grafikteki her sanal düğüm, köken bilgisi olarak türetildiği gerçek düğümün BLAKE3 içerik özetine (content-hash) referans verir ancak kendi meta-verisinde isCounterfactual \= true bayrağını taşır6.

Bu iki katman arasındaki keskin ayrım, geçici izdüşümün bellekten silinmesiyle karşıt olgusal verilerin monoton veri tabanına sızarak "halüsinasyonlu" veya doğrulanmamış bilgilerin gerçekmiş gibi işlem görmesini kesin olarak engeller6.

### **CAVA/PCAA Protokolü ile Sonuçların Mühürlenmesi**

Geçici izdüşüm katmanında hesaplanan karşıt olgusal kanaat dağılımı (![][image30]), dış dünyaya aktarılmadan önce CAVA ve PCAA protokolleri kullanılarak mühürlenir8:

\[Geçici Nedensel İzdüşüm Katmanı\]  
              │  
              ▼  
\[Kanonik Eylem Özeti (Deterministic Hash)\]  
              │  
              ▼  
\[CAVA Protokolü: Semantik Şablonlama ve Risk Skorlaması\]  
              │  
              ▼  
\[PCAA Protokolü: Dijital İmza ve Doğrulanabilir Kanıt Sertifikası\] ──► Dış Dünyaya İletim

#### **Kanonik Eylem Kimliği**

Karşıt olgusal sorgu, girdileri, müdahale parametreleri (![][image31]) ve kullanılan SCM denklemleriyle birlikte kanonik bir eylem nesnesine dönüştürülür ve deterministik olarak özetlenir (BLAKE3)6.

#### **CAVA Protokolü**

Bu özet, sistemin güvenlik ve uygunluk politikalarını tanımlayan semantik şablon katmanından geçirilerek risk skoru hesaplanır9. Karşıt olgusal çıkarımın güvenilirliği, verilerin eksikliği ve çelişki oranına göre skorlanır9.

#### **PCAA Protokolü**

Yetkili imzalayıcı ajan, CAVA aşamasından geçen kanonik eylemi, altındaki tüm olgusal kanıt ağacı referanslarıyla birlikte kriptografik olarak imzalar9. Oluşan PCAA sertifikası, alıcı tarafın monoton veri tabanına erişmesine gerek kalmaksızın, karşıt olgusal sonucun hangi olgusal verilere ve hangi nedensel kurallara dayanılarak üretildiğini matematiksel olarak doğrulayabilmesini sağlar9.

## **Çelişkili ve Eksik Veri Koşullarında EBSL ve Parakonsis Mantık Etkileşimi**

Açık veri ortamlarında ve dinamik platform süreçlerinde, aynı olguya dair farklı kaynaklardan çelişkili bilgiler (örneğin; hem ![][image32] hem de ![][image33] kanıtları) gelebilir veya bazı değişkenlere dair hiçbir kanıt bulunmayabilir (bilgi eksikliği)29. Platform, bu tip bilgi kusurlarını yönetmek amacıyla Belnap-Dunn'ın dört değerli mantığı (![][image34]) ile Kanıta Dayalı Subjektif Mantık (EBSL) teorisini birleştiren *Dunn-Kiefer Kanaat Dörtyüzlüsü (Opinion Tetrahedron)* modelini kullanır30.

### **Dunn-Kiefer Kanaat Dörtyüzlüsü Matematiksel Yapısı**

Klasik subjektif mantıktaki kanaat üçgeni yalnızca İnanç (b), İnanmama (d) ve Belirsizlik (u) boyutlarını içerirken, Dunn-Kiefer dörtyüzlüsü bu uzayı genişleterek çelişki/çatışma (c) boyutunu da bağımsız bir koordinat olarak ekler30. Dörtyüzlünün dört köşesi Belnap-Dunn mantığının dört değerine karşılık gelir30:

* **Doğru (T \- True):** Tam İnanç (![][image35])30  
* **Yanlış (F \- False):** Tam İnanmama (![][image36])30  
* **Hiçbiri (N \- Neither):** Tam Bilgisizlik/Cehalet (![][image37], bilgi eksikliği)30  
* **Her İkisi (B \- Both):** Tam Çelişki/Çatışma (![][image38], aşırı/çelişkili bilgi)30

Her bir değişken için tanımlanan kanaat vektörü şu normalizasyon kuralına tabidir31:  
![][image39]

### **LET (Logic of Evidence and Truth) Mantığı ve Klasiklik Operatörü**

Çelişkilerin mantıksal patlamaya (explosive trivialization) yol açmasını engellemek için parakonsistens katmanında Kanıt ve Gerçeklik Mantığı (LET) ilkeleri uygulanır15. LET mantığı, sistemde yer alan bilgilerin klasik mantık kurallarına uyup uymadığını denetleyen bir klasiklik operatörü (![][image40]) barındırır15.  
Eğer bir ![][image32] önermesi için sisteme gelen kanıtlarda hiçbir çelişki yoksa, yani dörtyüzlü üzerindeki çelişki kütlesi sıfır ise (![][image41]), önerme klasik davranıyor kabul edilir ve ![][image42] geçerli kılınarak bu düğüm etrafında klasik çıkarım kuralları işletilir15. Ancak çelişki kütlesi sıfırdan büyük olduğunda (![][image43]), klasiklik operatörü düşer (![][image44] devreye girer) ve çözücü, patlama kuralını askıya alarak FDE (First Degree Entailment) parakonsistens kuralları çerçevesinde akıl yürütmeye devam eder15.

### **Çözücü Aşamalarında EBSL Operatörlerinin Yayılımı**

Üç aşamalı sembolik çözücü, kanaat dörtyüzlüsü üzerindeki olasılıkları geriye çıkarım ve tümdengelim adımlarında şu operatörlerle dönüştürür11:

#### **1\. Geriye Çıkarım (Abduction) Aşamasında Subjective Bayes**

Çelişkili veya eksik gözlem verileri sisteme girildiğinde, dışsal gürültü değişkenlerinin güncellenmesi için parakonsistens uyumlu Bayes denklemleri koşturulur11. Eğer gözlem verisi yüksek çelişki içeriyorsa (![][image45]), bu çelişki doğrudan gürültü değişkeni ![][image5]'nun dörtyüzlü üzerindeki çatışma koordinatına (![][image46]) yansıtılır11. Geriye doğru çıkarım esnasında bilgi kaybını önlemek için marjinal taban oranları (![][image47]) koruyucu çıpa olarak işlev görür11.

#### **2\. Tümdengelim (Deduction) Aşamasında Konsensüs ve İskonto**

Müdahale sonrasında yönlü nedensel grafik boyunca ileriye doğru yapılan hesaplamalarda iki temel EBSL operatörü kullanılır14:

* **Nedensel İskonto (Discounting \- ![][image48]):** Alice'in Bob'un güvenilirliğine olan kanaati ![][image21] ve Bob'un ![][image49] önermesine dair kanaati ![][image50] olsun14. İskonto operatörü (![][image51]), Bob'un getirdiği kanıtları Alice'in güven seviyesiyle çarparak belirsizlik (![][image52]) ve çelişki (![][image53]) payını yeniden hesaplar ve kanıtların çifte sayılmasını önler14.  
* **Konsensüs/Füzyon (Consensus \- ![][image16]):** Aynı nedensel düğümü besleyen bağımsız yollardan gelen kanaatlerin birleştirilmesidir14. İki bağımsız kaynaktan gelen ![][image21] ve ![][image50] kanaatleri için birleştirme işlemi, kanıt kütlelerinin toplanması esasına dayanır14:

![][image54]  
Eğer gelen iki bilgi birbirini doğrudan nakzediyorsa (biri inanç, diğeri inanmama yönündeyse), konsensüs operatörü bu durumu dörtyüzlü üzerinde inanç kaybına yol açarak doğrudan çelişki kütlesine (![][image53]) transfer eder30.

### **Eksiklik Grafikleri (m-graphs) ile Kurtarılabilirlik Garantisi**

Eksik veri durumlarında (![][image55]), çözücü R23'ün eksiklik grafiği (![][image56]\-graph) kurallarını tetikler16. Eğer hedef değişken ![][image13]'nin karşıt olgusal değeri, eksik olan değişkenlerin seçilim yanlılığı (selection bias) oluşturmadığı bir ![][image56]\-grafı topolojisine sahipse, çözücü eksik verileri yoksayarak mevcut gözlemler üzerinden güvenli bir şekilde nedensel etkiyi kurtarır (recoverability)16. Grafik topolojisi bu kurtarmaya izin vermiyorsa, çözücü süreci durdurarak feragat mekanizmasını devreye sokar9.

## **Tanımlanabilirlik (Identifiability) Sınırları ve Feragat (Abstention) Protokolü**

Karşıt olgusal akıl yürütmenin en kritik sınırı, sorulan sorunun eldeki gözlemsel veri ve grafik yapısı ile tekil ve tutarlı bir şekilde cevaplanıp cevaplanamayacağı, yani *tanımlanabilir (identifiable)* olup olmadığıdır3. Tanımlanamayan bir karşıt olgusal sorguya zorlama cevaplar üretmek nedensel halüsinasyonlara yol açar3.

### **Tanımlanamazlık Koşulları**

Çözücü, geçici izdüşüm grafiğini oluştururken Pearl'ün ID-algoritması kuralları çerçevesinde üç temel tanımlanamazlık durumu için yapısal tarama yapar3:

> 1. **Gözlemlenemeyen Karıştırıcılar (Unobserved Confounding):** Müdahale edilen ![][image9] ile hedef ![][image13] arasında, arka planda yer alan ve gözlemlenemeyen bir ![][image57] değişkeninden kaynaklanan arka kapı (back-door) yollarının hiçbir şekilde bloke edilememesi durumu3.  
> 2. **Kurtarılamayan Eksiklikler (Non-recoverable Missingness):** Eksik verilerin sisteme girdiği düğümlerin, ![][image56]\-grafı üzerinde nedensel etkiyi tamamen maskelemesi ve gözlem dışı bırakması durumu16.  
> 3. **Tanımlanamayan Fonksiyonel Form (Unidentified Functional Form):** EBSL dörtyüzlüsündeki belirsizlik miktarının (![][image52]), nedensel yoldaki geçiş denklemlerini tamamen işlevsiz kılacak düzeyde (örneğin; geçiş olasılıklarında ![][image58]) yüksek olması ve marjinal taban oranlarının dahi bu belirsizliği absorbe edememesi durumu20.

### **Feragat Etme ve Kademeli Otonomi Geçitlemesi (Progressive-Autonomy Gating)**

ID-algoritması yukarıdaki durumlardan birini tespit ettiğinde bir FAIL veya HEDGE sinyali üretir3. Bu sinyal alındığında, çözücü süreci sonlandırır ve *Feragat (Abstention) Protokolünü* devreye sokar9:

\[ID-Algoritması Taraması\] ──► \[FAIL / HEDGE Sinyali\]  
                                      │  
                                      ▼  
                    \[Feragat (Abstention) Protokolü\]  
                                      │  
                                      ▼  
                 \[Kademeli Otonomi Geçitlemesi (Postür Değişimi)\]  
                     "Reddet-ve-Açıkla" (Refuse-and-Explain)  
                                      │  
                                      ▼  
                  \[Kriptografik CAVA Açıklama Sertifikası\]

Bu otonomi geçitlemesi, sistemin karar verme postürünü "Otonom İcra" durumundan "Reddet-ve-Açıkla" (Refuse-and-Explain) durumuna kaydırır9. Bu süreçte aşağıdaki adımlar sırasıyla işletilir:

* **Sorgu Reddi:** Karşıt olgusal hesaplama durdurulur ve tahmini/uydurma bir olasılık değeri üretilmesi kesin olarak engellenir9.  
* **Açıklama Üretimi:** Çözücü, tanımlanamazlığa yol açan yapısal nedeni saptayarak bir açıklama nesnesi üretir9. Örneğin; "Tanımlanamazlık Nedeni: ![][image9] ve ![][image13] arasındaki ![][image59] yolu gözlemlenemeyen karıştırıcı nedeniyle kapatılamamıştır. Lütfen ![][image57] için gözlem verisi sağlayın veya fonksiyonel form varsayımı tanımlayın."3  
* **CAVA Mührü ile Bildirim:** Bu reddetme ve yapısal hata raporu, kriptografik bir CAVA sertifikası ile mühürlenerek sorguyu atan üst ajana veya kullanıcıya geri gönderilir; böylece sistemin dürüstlük sınırları (honesty limits) korunmuş olur9.

## **Faz 4 Mimari Gözden Geçirme Protokolü ve Döngü Kapanışı**

R25 kodlu sembolik karşıt olgusal çözücünün platform mimarisine entegrasyonu, önceki geliştirme fazları olan R21–R24 ile tam bir döngü kapanışı (loop closure) sağlamalıdır. Faz 4 Mimari Gözden Geçirme komitesi, sistemin bütünlüğünü doğrulamak için aşağıdaki teknik kontrol listesini eksiksiz olarak denetlemelidir:

### **Mimari Kontrol Listesi**

* **Kalıcı/Geçici Katman Ayrımı:** Bellek içi geçici nedensel izdüşüm katmanının (R25), kalıcı bitemporal Korumalı Datalog± veri tabanı (R23) üzerinde hiçbir yazma, güncelleme veya silme işlemi tetiklemediği doğrulanmalı, veri tabanı işlem logları incelenerek "sıfır yazma yükü" (zero write load) güvencesi test edilmelidir2.  
* **gUFO Ontolojik Uyumluluğu:** Türetilen tüm karşıt olgusal durumların RDF-star grafiğinde gufo:Situation successor düğümleri olarak ve gufo:historicallyDependsOn ilişkisiyle doğru hiyerarşide oluşturulup oluşturulmadığı doğrulanmalıdır21.  
* **Dunn-Kiefer Dörtyüzlüsü Korunumu:** EBSL tümdengelim hesaplamaları sırasında dörtyüzlü koordinatlarının (![][image60]) korunduğu ve çelişkili bilgilerin klasiklik operatörünü (![][image40]) devre dışı bırakarak parakonsistens FDE kurallarını başarıyla tetiklediği kontrol edilmelidir15.  
* **Bitemporal Tutarlılık:** İşlem zamanı (![][image24]) kilitli geriye dönük sorguların, ilgili kilit anından sonra sisteme giren delta kayıtlarından tamamen izole edildiği ve geçmiş bilgi durumunu doğru yansıttığı test edilmelidir6.  
* **CAVA/PCAA Mühür Bütünlüğü:** Karşıt olgusal türetim sonuçlarının, CAVA onaylama aşamalarından geçerek değiştirilemez bir kanonik eylem kimliği oluşturduğu ve PCAA kriptografik imzasıyla mühürlendiği doğrulanmalıdır9.  
* **Feragat Mekanizması Çalışması:** Yapısal olarak tanımlanamayan (unidentifiable) senaryolar veri tabanına enjekte edilerek, çözücünün otonom cevabı reddettiği ve "Reddet-ve-Açıkla" protokolü çerçevesinde CAVA açıklama sertifikası üreterek süreci güvenli bir şekilde sonlandırdığı doğrulanmalıdır3.

#### **Alıntılanan çalışmalar**

> 1. Reasoning with Cause and Effect \- FTP Directory Listing, [https://ftp.cs.ucla.edu/pub/stat\_ser/r265-ai-mag.pdf](https://ftp.cs.ucla.edu/pub/stat_ser/r265-ai-mag.pdf)  
> 2. Counterfactuals \- UBC Computer Science, [https://www.cs.ubc.ca/labs/lci/mlrg/slides/counterfactuals\_presentation.pdf](https://www.cs.ubc.ca/labs/lci/mlrg/slides/counterfactuals_presentation.pdf)  
> 3. Causality : models, reasoning, and inference \- Archived events, projects and other ILLC-hosted sites, [https://archive.illc.uva.nl/cil/uploaded\_files/inlineitem/Pearl\_2009\_Causality.pdf](https://archive.illc.uva.nl/cil/uploaded_files/inlineitem/Pearl_2009_Causality.pdf)  
> 4. Vadalog \- Grokipedia, [https://grokipedia.com/page/vadalog](https://grokipedia.com/page/vadalog)  
> 5. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- VLDB Endowment, [https://www.vldb.org/pvldb/vol11/p975-bellomarini.pdf](https://www.vldb.org/pvldb/vol11/p975-bellomarini.pdf)  
> 6. WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation \- arXiv, [https://arxiv.org/html/2604.18478v1](https://arxiv.org/html/2604.18478v1)  
> 7. Impact \- Knowledge Graph Lab \- TU Wien, [https://kg.dbai.tuwien.ac.at/impact/index.html](https://kg.dbai.tuwien.ac.at/impact/index.html)  
> 8. Computer Science \- arXiv, [http://www.arxiv.org/list/cs/new?skip=175\&show=500](http://www.arxiv.org/list/cs/new?skip=175&show=500)  
> 9. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/html/2607.13716v1](https://arxiv.org/html/2607.13716v1)  
> 10. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/pdf/2607.13716](https://arxiv.org/pdf/2607.13716)  
> 11. Generalising Bayes' Theorem in Subjective Logic \- UiO, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/josang2016-mfi.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/josang2016-mfi.pdf)  
> 12. NON-CLASSICAL PROBABILITIES FOR DECISION MAKING IN SITUATIONS OF UNCERTAINTY \- ojs tnkul, [https://ojs.tnkul.pl/index.php/rf/article/download/14909/14359/](https://ojs.tnkul.pl/index.php/rf/article/download/14909/14359/)  
> 13. Counterfactual diagnosis, [https://arxiv.org/pdf/1910.06772](https://arxiv.org/pdf/1910.06772)  
> 14. Evidence-based discounting rule in subjective logic \- SciSpace, [https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf](https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf)  
> 15. Where the Truth Lies: A Paraconsistent Approach to Bayesian Epistemology \- ResearchGate, [https://www.researchgate.net/publication/384611327\_Where\_the\_Truth\_Lies\_A\_Paraconsistent\_Approach\_to\_Bayesian\_Epistemology](https://www.researchgate.net/publication/384611327_Where_the_Truth_Lies_A_Paraconsistent_Approach_to_Bayesian_Epistemology)  
> 16. Subjective logic \- Grokipedia, [https://grokipedia.com/page/Subjective\_logic](https://grokipedia.com/page/Subjective_logic)  
> 17. Principles of Subjective Networks \* \- UiO, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jk2016-fusion.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jk2016-fusion.pdf)  
> 18. The Logic of Structure-Based Counterfactuals \- Computer Science, [http://web.cs.ucla.edu/\~kaoru/ch7-final](http://web.cs.ucla.edu/~kaoru/ch7-final)  
> 19. (PDF) Pearl's Causality In a Logical Setting \- ResearchGate, [https://www.researchgate.net/publication/274895263\_Pearl's\_Causality\_In\_a\_Logical\_Setting](https://www.researchgate.net/publication/274895263_Pearl's_Causality_In_a_Logical_Setting)  
> 20. Joint Subjective Opinions, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/ijzc2017-mdai.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/ijzc2017-mdai.pdf)  
> 21. gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- arXiv, [https://arxiv.org/pdf/2603.20948](https://arxiv.org/pdf/2603.20948)  
> 22. gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- arXiv, [https://arxiv.org/html/2603.20948v1](https://arxiv.org/html/2603.20948v1)  
> 23. gUFO: A Lightweight Implementation of the Unified Foundational Ontology \- ResearchGate, [https://www.researchgate.net/profile/Giancarlo-Guizzardi-2/publication/339747587\_gUFO\_A\_Lightweight\_Implementation\_of\_the\_Unified\_Foundational\_Ontology\_UFO/links/5e6cd84a299bf12e23c4026e/gUFO-A-Lightweight-Implementation-of-the-Unified-Foundational-Ontology-UFO.pdf](https://www.researchgate.net/profile/Giancarlo-Guizzardi-2/publication/339747587_gUFO_A_Lightweight_Implementation_of_the_Unified_Foundational_Ontology_UFO/links/5e6cd84a299bf12e23c4026e/gUFO-A-Lightweight-Implementation-of-the-Unified-Foundational-Ontology-UFO.pdf)  
> 24. gUFO: A Lightweight Implementation of the Unified Foundational Ontology (UFO), [https://nemo-ufes.github.io/gufo/](https://nemo-ufes.github.io/gufo/)  
> 25. \[Literature Review\] gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- Moonlight, [https://www.themoonlight.io/en/review/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-graphs](https://www.themoonlight.io/en/review/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-graphs)  
> 26. (PDF) WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation \- ResearchGate, [https://www.researchgate.net/publication/404020915\_WorldDB\_A\_Vector\_Graph-of-Worlds\_Memory\_Engine\_with\_Ontology-Aware\_Write-Time\_Reconciliation](https://www.researchgate.net/publication/404020915_WorldDB_A_Vector_Graph-of-Worlds_Memory_Engine_with_Ontology-Aware_Write-Time_Reconciliation)  
> 27. Multiplication of Multinomial Subjective Opinions, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jo2010-ipmu.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jo2010-ipmu.pdf)  
> 28. Deductive Database Arithmetic Reasoning \- Emergent Mind, [https://www.emergentmind.com/topics/deductive-database-arithmetic-reasoning-ddar](https://www.emergentmind.com/topics/deductive-database-arithmetic-reasoning-ddar)  
> 29. Subjective logic \- Wikipedia, [https://en.wikipedia.org/wiki/Subjective\_logic](https://en.wikipedia.org/wiki/Subjective_logic)  
> 30. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 31. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 32. An expansion of first-order Belnap-Dunn logic | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/270528823\_An\_expansion\_of\_first-order\_Belnap-Dunn\_logic](https://www.researchgate.net/publication/270528823_An_expansion_of_first-order_Belnap-Dunn_logic)  
> 33. (PDF) Valuation semantics for first-order logics of evidence and truth \- ResearchGate, [https://www.researchgate.net/publication/352465496\_Valuation\_semantics\_for\_first-order\_logics\_of\_evidence\_and\_truth](https://www.researchgate.net/publication/352465496_Valuation_semantics_for_first-order_logics_of_evidence_and_truth)  
> 34. Abductive reasoning \- Wikipedia, [https://en.wikipedia.org/wiki/Abductive\_reasoning](https://en.wikipedia.org/wiki/Abductive_reasoning)  
> 35. Evidence-based Subjective Logic | Encyclopedia MDPI, [https://encyclopedia.pub/entry/32600](https://encyclopedia.pub/entry/32600)




---

## BIBLE INTEGRATION RECORD (2026-07-22, v0.6)

Integrated into COMPANY_BIBLE.md v0.6 — **CLOSES PHASE 4.** The doc had no self-authored PROJECT UPDATE (it supplied the Phase 4 review checklist instead), so ADRs were authored on integration: **ADR-040** (3-step symbolic counterfactual solver over the Causal Projection Layer, zero DB write; bitemporal Type-A epistemic + Type-B physical queries; twin-network rejected for O(2^n) node doubling) and **ADR-041** (factual/counterfactual provenance isolation via isCounterfactual + BLAKE3 refs; ID-algorithm FAIL/HEDGE abstention → Refuse-and-Explain with CAVA explanation certificate). Fully consistent with R23 Option B (builds on ADR-031/032). Load-bearing bitemporal claims lean on WorldDB (arXiv 2604.18478) → logged to risk R-4. The doc's own Phase-4 review checklist folded into `ARCHITECTURE_REVIEW_PHASE4.md`.
