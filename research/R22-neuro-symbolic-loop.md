# **Evrensel Karar Zekası Platformu İçin Sayısal-Sembolik Çıkarım Döngüsü Denetim Mimarisi: Belirlenimci Omurga ve Olasılıksal Çeper Organlarının Entegrasyonu**

Karar zekası sistemlerinde, yapay sinir ağlarının örüntü tanıma ve sezgisel genelleme yetenekleri ile biçimsel mantığın belirlenimci ve doğrulanabilir doğasını bir araya getiren melez mimariler, yeni nesil kurumsal karar platformlarının temelini oluşturmaktadır. Bu araştırma belgesi, olasılıksal çeper organlarının (büyük dil modelleri ve derin öğrenme bileşenleri) ürettiği çıktıların, belirlenimci ve denetlenebilir bir sembolik omurga (Datalog, SHACL ve Lean 4\) tarafından nasıl geçitlendiğini ve yönetildiğini inceleyen bütünsel bir sayısal-sembolik çıkarım döngüsü kontrol mimarisi sunmaktadır. Platformun RDF-star tabanlı bitemporal veri katmanı, hiperboyutlu vektör hesaplama (VSA/HDC) hızlandırıcısı ve paratutarlı mantık altyapısı üzerine inşa edilen bu mimari, "olasılıksallığı sarmalayan belirlenimcilik" (determinism wrapping probabilism) ilkesini operasyonel hale getirmektedir.

## **1\. Üç Çıkarım Modunun Birleşik Döngüde Entegrasyonu**

Platformun çıkarım döngüsü, insan zihnindeki çift süreçli bilişsel kuramı (Dual-Process Theory) andıran bir biçimde, hızlı ve sezgisel örüntü tanıma süreçleri (Sistem 1\) ile yavaş, denetimli ve kurallara dayalı mantıksal muhakeme süreçlerini (Sistem 2\) bütünleştirmektedir1. Bu bağlamda, tümdengelim (deduction), tümevarım (induction) ve geriye çıkarım (abduction) modları tek bir bilişsel döngüde birleştirilmiştir.

       \[Ham Veri / Olay Akışları\]  
                   |  
                   v  
     \+---------------------------+  
     |   Geriye Çıkarım (LLM)    | \<------------------+  
     | \- Hipotez Üretimi         |                    |  
     | \- ABL-Refl Hata Belirleme |                    |  
     \+---------------------------+                    |  
                   |                                  |  
            \[Aday İddialar\]                           |  
                   v                                  |  
     \+---------------------------+            \[Hata İzi / SHACL\]  
     |   Tümdengelim (Omurga)    |                    |  
     | \- Warded Datalog± Chase   |                    |  
     | \- DatalogMTL Bitemporal   | \-------------------+  
     \+---------------------------+  
                   |  
         \[Doğrulanmış Bilgiler\]  
                   v  
     \+---------------------------+  
     |    Tümevarım (Sinyal)     |  
     | \- Kural Keşfi / VSA       |  
     | \- OntoClean / gUFO Filtre |  
     \+---------------------------+

Aşağıdaki tabloda, her bir çıkarım modunun platform içindeki rolü, hangi bileşen tarafından sahiplenildiği ve karşı karşıya kaldığı sınırlandırmalar özetlenmektedir:

| Çıkarım Modu | Sahibi Olan Organ | Matematiksel / Mantıksal Temel | Birleşik Döngüdeki Rolü | Temel Güvenlik ve Sınırlandırma Mekanizması |
| :---- | :---- | :---- | :---- | :---- |
| **Tümdengelim (Deduction)** | Belirlenimci Sembolik Omurga | Warded Datalog±2, DatalogMTL4, SHACL6 | Mevcut olgulardan kesin ve tutarlı çıkarımlar türetmek, zaman kısıtlarını işletmek ve yapısal doğrulamaları yapmak. | Korumalı kurallar (warded rules) aracılığıyla PTIME karmaşıklığı7, izomorfizm denetimleri ve DRedMTL ile durma garantisi4. |
| **Geriye Çıkarım (Abduction)** | Olasılıksal Çeper Organları (Büyük Dil Modelleri \- LLM) | Müfredatlı Geriye Çıkarımsal Öğrenme (C-ABL)9, ABL-Refl1 | Eksik veya çelişkili gözlemleri tamamlayacak en olası hipotezleri ve ara sembolik kavramları (pseudo-labels) üretmek1. | ABL-Refl yansıma vektörü (reflection vector) ile hata tespiti ve sembolik çözücülerin kısıtlarıyla hipotez alanının daraltılması1. |
| **Tümevarım (Induction)** | Arka Plan Derleme Motoru | İndüktif Mantık Programlama (ILP), Hiperboyutlu Vektör Uzayı Sinyalleri (VSA) | Karar izlerinden ve ham veri akışlarından yeni aday kuralları ve kavramsal örüntüleri keşfetmek7. | gUFO üst ontolojisine meta-tiplendirme14, OntoClean ilkeleri ve önceliklendirilmeyen inanç revizyonu16. |

### **Omurganın Tümdengelimsel Rolü ve Chase Prosedürü**

Tümdengelimsel akıl yürütme, platformun sarsılmaz bilgi iskeletidir. Burada Warded Datalog± dilinin kullanılmasının nedeni, dilde varlıksal nicelikleyicilerin (existential quantifiers) kullanılmasına izin verilmesine rağmen çıkarım sürecinin veri karmaşıklığında PTIME sınırları içinde kalmasının garanti edilmesidir2.  
Varlık kuralları (tuple-generating dependencies \- TGDs) baş kısımlarında varlıksal değişkenler içerdiğinden, çıkarım sırasında "kovalama" (chase) prosedürü altında sonsuz sayıda etiketli boş değer (labeled nulls) üreterek durma sorununa yol açabilir18. Warded Datalog± bu sorunu, tehlikeli değişkenlerin yalnızca tek bir gövde atomunda (ward) görünmesine izin vererek ve bu ward atomunun diğer gövde atomlarıyla yalnızca zararsız değişkenleri paylaşmasını şart koşarak çözer2.  
Platformun tümdengelim motoru, bu kısıtları uygulayarak kovalama grafını (chase graph) izomorfizm denetimleri altında daraltır ve her bir çıkarım adımını kesin olarak sonlandırır2.  
Metrik ve yoğun zaman boyutundaki çıkarımlar için ise DatalogMTL motoru devreye girer4. Zaman boyutunda meydana gelen olaylar ve bitemporal kayıtlar, rasyonel sayı çizgisi üzerinde tanımlanmış olan metrik zaman operatörleri ile işlenir4.  
Zaman kısıtlarının omurga tarafından yürütülmesi, olasılıksal modellerin zaman algısındaki tutarsızlıkları ve kronolojik halüsinasyonları tamamen engeller.

### **Çeperin Geriye Çıkarımsal (Abduktif) Rolü**

Geriye çıkarım, gözlemlenen şaşırtıcı bir olguyu açıklayabilecek en makul öncüllerin veya hipotezlerin bulunması sürecidir. Bu süreç doğası gereği kesinlik taşımaz ve NP-hard veya daha yüksek hesaplama karmaşıklığına sahiptir. Platform, bu geniş hipotez arama uzayını yönetmek için olasılıksal çeper organlarında yer alan LLM'leri konumlandırır12.  
Büyük dil modelleri, geniş parametrik hafızaları sayesinde mantıksal boşlukları dolduracak aday sembolik kavramları hızlıca üretebilir1. Ancak, saf geriye çıkarım süreçleri çıkarım kısayollarına (reasoning shortcuts) oldukça duyarlıdır; yani model, nihai hedef etiketini doğru tahmin etse bile, bunu mantıksal olarak geçersiz ara kavramlar üzerine inşa edebilir12.  
Bu riski bertaraf etmek amacıyla, platformda Müfredatlı Geriye Çıkarımsal Öğrenme (Curriculum Abductive Learning \- C-ABL) mimarisi uygulanmaktadır9. C-ABL, bilgi tabanının içsel bağımlılık yapısını analiz ederek onu mantıksal olarak kendi içinde tutarlı, artan karmaşıklığa sahip alt bilgi tabanlarına ayırır9.  
Eğitim ve çıkarım aşamalarında mantıksal kısıtlar aşamalı olarak döngüye dahil edilerek modelin hipotez arama uzayı dramatik biçimde daraltılır9.  
Buna ek olarak uygulanan Abduktif Yansıma (Abductive Reflection \- ABL-Refl) mekanizması, sezgisel LLM çıktısıyla eşzamanlı bir yansıma vektörü (reflection vector) üreterek olası hata noktalarını belirler ve yalnızca bu hatalı bölgelerin sembolik motor tarafından abduktif olarak onarılmasını sağlar; bu da karmaşık optimizasyon süreçlerinin gecikmesini minimize eder1.

## **2\. Sertifikalı El Sıkışmalar ve Kanıt Taşıyan Eylemler**

Olasılıksal modellerin ürettiği kararların veya eylem tekliflerinin sembolik omurga tarafından kabul edilerek bitemporal deftere (ledger) işlenmesi, kesin kurallara bağlı bir sertifikalandırma protokolüne tabidir. Bu sürece "Kanıt Taşıyan Etmen Eylemleri" (Proof-Carrying Agent Actions \- PCAA) ve "Kanonik Eylem Doğrulama ve Onaylama" (Canonical Action Verification and Attestation \- CAVA) katmanları rehberlik eder22.

\+-------------------------------------------------------------------------+  
|                  CAVA ALTI AŞAMALI PROTOKOL AKIŞI                       |  
\+-------------------------------------------------------------------------+  
|  1\. YAKALAMA (Capture): Ham olay verisi ve bağlamın toplanması.         |  
|  2\. NORMALLEŞTİRME (Normalize): C(a) kanonik eylem nesnesinin inşası.   |  
|  3\. YORUMLAMA (Interpret): Risk ve politika desenlerinin tespiti.       |  
|  4\. PARMAK İZİ (Fingerprint): Kriptografik özetin (hash) hesaplanması.   |  
|  5\. BAĞLAMA (Bind): PCAA sertifikası ve onayların parmak izine ilişiği. |  
|  6\. KAPATMA (Close): Eylemin kesin çıktısı ve delillerinin kaydı.        |  
\+-------------------------------------------------------------------------+

### **CAVA Normalleştirme Protokolü ve Kanonik Eylem Nesnesi**

Sistemde gerçekleşen her türlü heterojen eylem teklifi ![][image1], öncelikle CAVA katmanı tarafından yakalanarak biçimsel ve yapısal bir kanonik eylem nesnesine (![][image2]) dönüştürülür23.  
Bu dönüşüm, yürütülen komutun veya çağrılan aracın parametrelerini, etki alanlarını ve olası yan etkilerini standart bir şemada birleştirir22. Tanım gereği bir kanonik eylem nesnesi şu bileşenlerden oluşur23:  
![][image3]  
Burada ![][image4] şema sürümünü, ![][image5] çalışma zamanı ailesini, ![][image6] çalıştırılabilir dosya veya araç kimliğini, ![][image7] normalize edilmiş operasyonu, ![][image8] risk kategorisini, ![][image9] etkilenen sistemler kümesini, ![][image10] geri döndürülebilirlik derecesini, ![][image11] hedef/konu bağlamını ve ![][image12] ise sınırlı adaptör meta verilerini temsil etmektedir23.  
Normalleştirme işleminin ardından, eylemin anlamsal özünü temsil eden benzersiz bir kriptografik parmak izi hesaplanır23:  
![][image13]  
Bu parmak izi, eylemin sunum biçiminden (UI metni, doğal dil promptu veya sarmalayıcı kod biçimleri) tamamen bağımsızdır; eylemin anlamsal içeriği en ufak bir değişikliğe uğrasa dahi parmak izi değişir ve bu durum onay kaymasını (approval drift) engeller22.

### **PCAA Kanıt Sertifikası ve El Sıkışma Sözleşmesi**

Hesaplanan kanonik parmak izi, PCAA motoruna iletilir22. PCAA, eylemin yürütülebilmesi için gerekli olan tüm onay zincirlerini, politika uygunluk belgelerini ve varsayım kabullerini içeren kriptografik bir "kanıt taşıyan sertifika" üretir22.  
Eylem ancak ve ancak bu PCAA sertifikası belirlenimci mantık kuralları ve SHACL şekilleri tarafından tam olarak doğrulandığında icra edilebilir hale gelir6. Eylemin icrasından sonra ortaya çıkan sonuçlar, sistemin append-only Merkle-DAG defterine bitemporal olarak kaydedilir22.

### **Hata ve Reddedilme Patikaları: Hata Yayılımının Engellenmesi**

Eğer olasılıksal bir organın sunduğu teklif CAVA/PCAA doğrulama adımlarında başarısız olursa, sistem kesin bir reddedilme patikasını işletir25. Bu patika, hata yayılımını (compounding error) engellemek amacıyla tasarlanmıştır. Ardışık yürütülen çok adımlı çıkarımlarda, bir önceki adımdaki küçük bir anlamsal hata bir sonraki adıma aktarıldığında katlanarak büyür.  
Bunu önlemek için platform, reddedilen her eyleme karşılık çeper organına doğal dil tabanlı muğlak hata mesajları yerine, **byte-özdeş biçimsel diyagnostik izler** iletir26.  
Bu diyagnostik iz, Warded Datalog± kovalama ormanından (warded forest) çıkarılan kanıt ağacı kesitlerini veya SHACL doğrulama raporunun (validation report) biçimsel çıktılarını içerir6.  
Sayısal çeper organı (örneğin LLM), bu byte-özdeş hata bilgisini doğrudan kendi iç hata düzeltme (repair) döngüsüne alarak, çıkarım sürecini anlamsal kaymaya uğratmadan lokal olarak yeniden düzenler6.

## **3\. Eğrilebilir/Yumuşak Çıkarım ve Sert Sembolik Çıkarım Karşılaştırması**

Platform, veri işleme ve akıl yürütme süreçlerinde iki temel hesaplama paradigmasını birbirinden kesin sınırlarla ayırmaktadır: Differentiable (Eğrilebilir/Yumuşak) muhakeme katmanı ve Hard (Sert) sembolik muhakeme katmanı12.

### **Paradigmatik Rol Dağılımı ve VSA/HDC Rolü**

Eğrilebilir muhakeme, gradyan tabanlı optimizasyona izin veren sürekli vektör uzaylarında gerçekleştirilir. Bu katman, yüksek gürültülü sensör verilerinin işlenmesi, doğal dil anlama ve belirsizlikle ilk karşılaşma anlarında kullanılır12.  
Bu düzlemde, Hiperboyutlu Vektör Uzayları (VSA/HDC) bir retrieve-and-rerank (getir ve yeniden derecelendir) hızlandırıcısı olarak konumlandırılmıştır. VSA, sembolik ilişkileri yüksek boyutlu (örneğin 10.000 boyutlu) rastgele dağılmış vektörlerin matematiksel işlemleri (bağlama, toplama, kaydırma) ile temsil eder.  
Bu sayede, bitemporal defter üzerindeki milyarlarca kenar arasında ![][image14] karmaşıklığında yakınlık aramaları ve benzerlik taramaları alt saniyeler düzeyinde gerçekleştirilebilir. Ancak, tek bir vektörün temsil kapasitesindeki üst tavan (representational ceiling) kabul edilmiştir; VSA asla sistemin mutlak doğruluk kaynağı (source of truth) olamaz.  
Sert sembolik çıkarım ise kesin mantıksal doğruluk gerektiren, hata toleransı sıfır olan iş kuralları, yasal uyumluluklar, bitemporal tutarlılık denetimleri ve ontolojik çıkarımlar için kullanılır6. Bu katman, kesikli mantık kurallarını temel alır ve geriye dönük kesin bir kanıt ağacı (provenance) üretebilir.

### **Kural Derleme ve Ontolojik Yönetim Patikası**

Çeper organları tarafından tümevarımsal olarak keşfedilen yeni aday kurallar, doğrudan çalışma zamanı motoruna enjekte edilemez. Aday kuralların platformun kalıcı bilgi tabanına dahil edilebilmesi için şu üç aşamalı **Kural Derleme Patikası**ndan geçmesi zorunludur:

\[Aday Kural Üretimi (Çeper)\]  
            |  
            v  
\+-----------------------+  
|  1\. gUFO Tiplendirme  |  \--\> Sınıflandırma ve biçimsel kategorizasyon  
\+-----------------------+  
            |  
            v  
\+-----------------------+  
|  2\. OntoClean Filtre  |  \--\> Rigidity, Identity ve Unity denetimleri  
\+-----------------------+  
            |  
            v  
\+-----------------------+  
|  3\. İnanç Revizyonu  |  \--\> Çekirdek büzülmesi (Kernel Contraction)  
\+-----------------------+  
            |  
            v  
\[Sembolik Omurgaya Entegrasyon\]

#### **1\. gUFO Üst Ontolojisi Meta-Tiplendirmesi**

Aday kuralın içerdiği tüm yüklemler ve kavramlar, gUFO üst ontolojisinin yaklaşık 100 adet sabit, ağırlığı 1.0 olan sınıfları ile ilişkilendirilir14.  
Kuralın nesneleri mi (*gufo:Object*), olayları mı (*gufo:Event*) yoksa ilişkileri mi (*gufo:Relationship*) tanımladığı belirlenir14. Tipler düzeyinde ise kavramların özsel türler mi (*gufo:Kind*), roller mi (*gufo:Role*) yoksa aşamalar mı (*gufo:Phase*) olduğu kesin olarak atanır14.

#### **2\. OntoClean Metaproporite Doğrulaması**

Atanan meta-tipler, OntoClean metodolojisinin katı felsefi kurallarına göre denetlenir16. Örneğin, her kavramın Rigidity (Katılık), Identity (Kimlik) ve Unity (Birlik) metaproporite değerleri doğrulanır17.  
Sistem, "katı olmayan (non-rigid) veya anti-katı (anti-rigid) bir kavram, katı (rigid) bir kavramı taksonomik olarak kapsayamaz (subsume edemez)" kısıtını katı bir biçimde uygular17.  
Örneğin, geçici bir durum olan Öğrenci (anti-rigid) kavramının, özsel bir nitelik olan İnsan (rigid) kavramını sarmalamasına izin verilmez; aksi takdirde kural derleme işlemi derhal durdurulur ve kural reddedilir17.

#### **3\. Önceliklendirilmeyen İnanç Revizyonu ve Çekirdek Büzülmesi (Kernel Contraction)**

Eğer aday kural OntoClean süzgecinden başarıyla geçerse, mevcut bilgi tabanı ile tutarlılığı sınanır16. Burada **Önceliklendirilmeyen İnanç Revizyonu** (Non-Prioritized Belief Revision) ilkesi uygulanır. Klasik inanç revizyonu yaklaşımlarının aksine, yeni gelen bilgi otomatik olarak "doğru" kabul edilip eski bilgiler silinmez16.  
Eğer yeni kural TBox düzeyinde yapısal bir çelişkiye yol açarsa, sistem çelişkiye neden olan tüm minimal aksiyom kümelerini (çekirdekleri \- kernels) belirler16.  
Ardından, aksiyomların epistematik yerleşiklik (epistemic entrenchment) derecelerine göre bir **Çekirdek Büzülmesi** (Kernel Contraction) işlemi gerçekleştirilerek minimum bilgi kaybıyla tutarlılık yeniden tesis edilir16. Bu süreç, yeni kuralın reddedilmesiyle de sonuçlanabilir.

## **4\. Sayısal-Sembolik Doğrulama, Karşıt Kanıtlar ve Öznel Mantık Güven Değerlendirmesi**

Platform içindeki doğrulama (verification) asimetriktir: olasılıksal organlar ve LLM'ler hiçbir zaman karar verici veya "hakim" olamaz; onlar yalnızca kanıt sunan birer "karşıt tanık" veya eleştirmendir26.

### **Hakem Olarak Lean 4 ve SHACL**

Bir eylemin veya çıkarımın geçerliliği, belirlenimci sembolik omurgadaki iki ana hakem tarafından değerlendirilir6:

> 1. **SHACL (Shapes Constraint Language)**: Bilgi grafının yapısal kısıtlarını, RDF-star üçlülerinin bütünlüğünü ve bitemporal sınır değerlerini doğrular6.  
> 2. **Lean 4 Etkileşimli Teorem Kanıtlayıcı (Interactive Theorem Prover)**: Karmaşık matematiksel iddiaları, program doğrulama kanıtlarını ve ilişkisel bağımlılıkların mantıksal geçerliliğini kurumsal aksiyom kütüphanelerini (Mathlib tabanlı biçimsel kütüphaneler) kullanarak en temel matematiksel temellere kadar doğrular6.

LLM tabanlı taktik tahmin politikaları (tactic policies) ve arama algoritmaları (Monte Carlo Ağaç Araması \- MCTS) yalnızca Lean 4 içerisinde kanıt arama sürecini hızlandırmak için kullanılır; nihai kanıtın derlenmesi ve onaylanması tamamen belirlenimci Lean 4 çekirdeği (kernel) tarafından gerçekleştirilir6.

### **Belirsizlik Modellemesi: Öznel Mantık ve Dunn'ın Görüş Dörtyüzlüsü**

Platform, eksik, birbiriyle çelişen veya belirsiz bilgileri işlemek için Audun Jøsang'ın Öznel Mantık (Subjective Logic) kuramını genişleterek Jon Michael Dunn'ın Görüş Dörtyüzlüsü (Opinion Tetrahedron) modeliyle bütünleştirmiştir34.  
Klasik Öznel Mantıkta bir ![][image15] önermesine dair binom görüş, inanç (![][image16]), inanmama (![][image17]) ve belirsizlik (![][image11]) bileşenlerinden oluşan bir üçlüyle temsil edilir ve bu bileşenlerin toplamı bire eşittir (![][image18])37.  
Ancak bu model, aynı anda hem olumlu hem de olumsuz yönde güçlü kanıtların bulunduğu "çelişki" (conflict) durumlarını yeterince temsil edemez. Platform, bu kısıtlamayı aşmak amacıyla **Dunn'ın Görüş Dörtyüzlüsünü** entegre etmiştir34:  
![][image19]  
Burada ![][image20] derecesi, sistemdeki çelişki (conflict) veya paratutarlı bilgi miktarını temsil eder34. Dörtyüzlünün dört köşesi, Belnap-Dunn'ın dört değerli mantığındaki (![][image21]) doğruluk değerlerine karşılık gelmektedir35:

* **İnanç Köşesi (![][image22])**: Sadece doğru bilgi aktarılan durumlar (![][image23])35.  
* **İnanmama Köşesi (![][image24])**: Sadece yanlış bilgi aktarılan durumlar (![][image25])35.  
* **Belirsizlik Köşesi (![][image26])**: Hiçbir bilgi aktarılmayan durumlar (bilgi boşluğu \- ![][image27])35.  
* **Çelişki Köşesi (![][image28])**: Hem doğru hem de yanlış bilgi aktarılan tutarsız durumlar (bilgi fazlalığı \- ![][image22])35.

                     \[Belirsizlik: u\] (N)  
                           / \\  
                          /   \\  
                         /     \\  
                        /   \*   \\  \<-- Görüş Noktası: (b, d, u, c)  
                       /         \\  
       \[İnanç: b\] (T) /\_\_\_\_\_\_\_\_\_\_\_\\ \[İnanmama: d\] (F)  
                      \\           /  
                       \\         /  
                        \\       /  
                         \\     /  
                          \\   /  
                           \\ /  
                     \[Çelişki: c\] (B)

Farklı çeper organlarından gelen bağımsız görüşlerin birleştirilmesinde **Kanıta Dayalı Öznel Mantık** (Evidence-Based Subjective Logic \- EBSL) konsensüs operatörü (![][image29]) kullanılır38.  
EBSL, klasik öznel mantıktaki güven azaltma (discounting) operatörlerinin yol açtığı matematiksel tutarsızlıkları ve "çift sayma" (double counting) hatalarını, kanıt uzayında doğrudan ağırlıklandırma yaparak çözer38.  
Eğer bir ![][image15] olgusu hakkında iki farklı çeper organı çelişkili bilgiler sunarsa, konsensüs operatörü bu kanıtları birleştirir ve görüş dörtyüzlüsündeki çelişki koordinatını (![][image20]) yükseltir35.  
Çelişki miktarı önceden tanımlanmış bir eşik değeri aştığında, platformun **C5 Ayrım Kuralı** (C5 Separation Rule) devreye girer. Bu kurala göre:

* **TBox (Şema) Düzeyindeki Çelişkiler**: Doğrudan inanç revizyonu sürecine (çekirdek büzülmesine) tabi tutulur16.  
* **ABox (Olgu) Düzeyindeki Çelişkiler**: Sistem mantıksal patlamaya (explosion) uğratılmadan, Belnap-Dunn paratutarlı mantığı (LET \- Logic of Entailment and Truth) çerçevesinde yalıtılır39.

Böylece, çelişkili olgular bilgi grafının geri kalanındaki tümdengelimsel süreçleri zehirlemeden, yerel olarak analiz edilebilir durumda tutulur34.

## **5\. Çıkarım Döngüsünün Maliyet ve Gecikme Profili**

Sayısal-sembolik entegrasyonda en büyük operasyonel risklerden biri, sembolik omurganın kendi içindeki kısıt denetimleri veya kural doğrulamaları sırasında farkında olunmadan arkada gizlice bir LLM çağrısı yapmasıdır.  
Böyle bir durum, sistemin gecikme (latency) profilini tamamen öngörülemez hale getirecek ve doğrulanabilir güvenlik garantilerini ortadan kaldıracaktır.

### **Belirlenimci Omurga Varsayımı ve Gecikme Güvencesi**

Platformun mimari tasarımı, **Sert Belirlenimci Omurga Varsayımı** üzerine kurulmuştur. Bu varsayıma göre, CAVA/PCAA sertifika kontrolleri, SHACL şekil doğrulamaları ve Warded Datalog± tümdengelim adımları tamamen yerel, derlenmiş kod blokları (C++/Rust) üzerinde yürütülür ve asla çeperdeki olasılıksal organlara veya ağ üzerinden çağrılan dış LLM API'lerine bağımlı olamaz22.  
Bu tasarım sayesinde, doğrulama katmanının gecikme profili tamamen sabittir ve mikrosaniyeler ile düşük milisaniyeler düzeyinde gerçekleşir.  
Aşağıdaki tablo, çıkarım döngüsündeki farklı aşamaların tipik gecikme ve hesaplama maliyeti profillerini karşılaştırmalı olarak göstermektedir:

| Çıkarım Aşaması | İşlem Türü | Tipik Gecikme Profili | Hesaplama Kaynağı | Öngörülebilirlik |
| :---- | :---- | :---- | :---- | :---- |
| **CAVA Normalleştirme** | Deterministik yapısal şema haritalama ve hash üretimi23 | \< 1 ms | Yerel CPU (Rust) | Tamamen Belirlenimci |
| **PCAA Sertifika Kontrolü** | Kriptografik imza doğrulaması ve yerel politika denetimi22 | \< 2 ms | Yerel CPU (Kripto Hızlandırıcı) | Tamamen Belirlenimci |
| **Datalog± / MTL Çıkarımı** | Seminaïve kovalama (chase) ve bitemporal sabitleme4 | 10 ms \- 200 ms (Kenar boyutuna göre) | Bellek içi Grafik İşleme Motoru | Deterministik Sınırlandırılmış |
| **VSA Yakınlık Taraması** | Hiperboyutlu vektör uzayında cosine similarity araması7 | \< 5 ms (10^7 kenar için) | Vektör Hızlandırıcı / GPU | Yüksek Öngörülebilirlik |
| **Geriye Çıkarım (LLM)** | Çeper organında müfredatlı kavram üretimi ve ABL-Refl1 | 500 ms \- 5000 ms (Token boyutuna göre) | Dış GPU Kümesi / LLM API | Olasılıksal Varyans |

### **Anlamsal Seviyede Ölçeklenebilirlik Çözümleri: Risk OQ-023'ün Yönetilmesi**

Platformun önündeki en büyük mimari risk, **OQ-023** koduyla tanımlanan sembolik çıkarım katmanındaki performans darboğazıdır. Yapılan testler, veri depolama katmanında ![][image30] kenardan oluşan grafik taramalarının (graph scan) alt saniyeler düzeyinde çalıştığını göstermiştir; dolayısıyla sistem ölçeklenebilirlik riski depolama katmanında değil, kovalama prosedürünün durma denetimlerinde, homomorfik olmayan kuralların ardışık yürütülmesinde ve inanç revizyonu zincirlerindedir.  
Bu riski yönetmek ve ölçeklenebilirliği anlamsal düzeyde çözmek amacıyla platformda şu üç ileri düzey mekanizma uygulanmaktadır:

#### **1\. Homomorfik Ayrıştırılabilirlik (Homomorphic Decomposability) Kontrolü**

Warded Datalog± kuralları, etkilendikleri etiketli boş değerlerin (labeled nulls) kovalama sırasında farklı işlemciler arasında dağıtılmasını zorlaştırdığı için geleneksel olarak paralel değerlendirmeye uygun değildir ve PTIME-complete yapısıyla doğası gereği ardışıktır3.  
Bu engeli aşmak amacıyla platform, kuralları analiz ederek onların **homomorfik olarak ayrıştırılabilir** (homomorphically decomposable) olup olmadığını denetleyen EligiblePropagation algoritmasını yürütür18.  
Aşağıdaki yalancı kod (pseudocode), platformda uygulanan homomorfik ayrıştırılabilirlik analizini biçimsel olarak göstermektedir:

Python  
def check\_eligible\_propagation(rules\_set, relational\_schema):  
    """  
    Sözdizimsel kuralların homomorfik ayrıştırılabilirliğini denetler.  
    Benedetto ve diğerleri (VLDB 2024\) tarafından sunulan teori temel alınmıştır.  
    """  
    positions\_dict \= {} \# (kural, atom) \-\> korunan pozisyonlar  
      
    for rule in rules\_set:  
        head \= rule.head\_atom  
        for body\_atom in rule.body\_atoms:  
            for variable in body\_atom.variables:  
                \# Eğer değişken zararsızsa ve başlık atomunda yer alıyorsa  
                if not is\_harmful(variable, rule, rules\_set) and variable in head.variables:  
                    positions\_dict\[(rule, body\_atom)\] \= get\_positions(variable, body\_atom)  
                    positions\_dict\[(rule, head)\] \= get\_positions(variable, head)  
                      
    shared\_positions \= {}  
    for rule in rules\_set:  
        for predicate in get\_all\_predicates(rule):  
            for atom in filter\_atoms\_by\_predicate(rule, predicate):  
                if predicate not in shared\_positions:  
                    shared\_positions\[predicate\] \= positions\_dict.get((rule, atom), set())  
                else:  
                    shared\_positions\[predicate\] &= positions\_dict.get((rule, atom), set())  
                      
    \# Eğer herhangi bir ara türetilmiş yüklemin ortak pozisyon kümesi boşsa,   
    \# homomorfik ayrıştırma yapılamaz.  
    for predicate in get\_intensional\_predicates(rules\_set):  
        if predicate not in relational\_schema and len(shared\_positions.get(predicate, set())) \== 0:  
            return False  
              
    return True

Eğer bu denetim başarılı olursa, platform veri tabanını kurallara uygun biçimde bağımsız işlemcilere dağıtarak kovalama işlemini hiçbir işlemci arası iletişim gerektirmeksizin %100 paralel olarak yürütür ve doğruluğu garanti eder18.

#### **2\. DRedMTL ile Artımlı Zaman Değişiklik Yönetimi**

Zaman boyutundaki verilerin güncellenmesinde, DatalogMTL çıkarımlarının sıfırdan yeniden hesaplanması ExpSpace-complete doğası nedeniyle imkansızdır5.  
Platform, AAAI 2026'da Zhao, Chen ve Hu tarafından önerilen **DRedMTL (Delete/Rederive for DatalogMTL)** algoritmasını kullanmaktadır4.  
DRedMTL, bitemporal defterdeki bir silme veya güncelleme durumunda, yalnızca etkilenen periyodik zaman aralıklarını saptayarak yerel düzeyde silme (delete) ve alternatif kanıtlar üzerinden yeniden türetme (re-derive) adımlarını işletir4.  
Bu sayede, zaman serisi güncellemelerinin karmaşıklığı doğrusal zamana düşürülür.

#### **3\. Hypertree Ayrıştırması (Hypertree Decomposition)**

Gövde kısımları karmaşık birleşmeler (joins) içeren döngüsel Datalog kuralları için platform, hypertree ayrıştırma algoritmalarını çalıştırarak sorgu planlarını optimize eder45.  
Bu sayede, kovalama adımları sırasındaki birleşme genişlikleri (join width) minimuma indirilerek inanç revizyonu kaskatlarının bellek ve CPU üzerindeki yükü hafifletilir45.

## **6\. Neuro-Sembolik Mimari Karşılaştırması ve Karar**

Platformun tasarım aşamasında, literatürde yer alan alternatif sayısal-sembolik entegrasyon yaklaşımları detaylı bir biçimde incelenmiştir. Aşağıdaki tablo, bu mimarilerin temel parametreler düzeyindeki karşılaştırmasını sunmaktadır:

| Karşılaştırma Boyutu | Tamamen Diferansiyel / Gevşetme Tabanlı NeSy (Örn: DeepProbLog) | Gevşek Boru Hattı / Sarmalayıcı Entegrasyonu (Örn: LLM \+ Klasik RAG) | Belirlenimci Omurga ve Çeper Mimari Yapısı (Platform Modeli) |
| :---- | :---- | :---- | :---- |
| **Mantıksal Sıkılık ve Hata Toleransı** | Mantık kuralları sürekli kayıp fonksiyonlarına dönüştürülür; katı mantıksal doğruluk garanti edilemez12. | Mantıksal doğrulama dışsal boru hatlarına bırakılmıştır; LLM halüsinasyonları sistemi zehirleyebilir22. | **Sıfır hata toleransı.** Sembolik omurga doğrulaması geçilmeden hiçbir veri ledger'a yazılamaz22. |
| **Çıkarım Kısayollarına Direnç** | Çıkarım kısayollarına (reasoning shortcuts) karşı son derece zayıftır12. | LLM'lerin anlamsal kayması ve prompt manipülasyonu engellenemez22. | **Çok güçlü direnç.** C-ABL müfredat kontrolü ve biçimsel OntoClean filtreleri kural tabanını korur10. |
| **Denetlenebilirlik ve Köken (Provenance)** | Kararlar gradyanların ağırlık uzaylarında kaybolur; geriye dönük kesin kanıt ağacı üretilemez. | Doğal dil açıklamaları üretilebilir ancak bunlar biçimsel matematiksel kanıt değeri taşımaz31. | **Tam denetlenebilirlik.** Warded kovalama ormanından çıkarılan kesin kanıt ağaçları ve PCAA sertifikaları sunulur22. |
| **Çelişki Yönetimi** | Çelişkili veriler sürekli gradyan dağılımlarında gürültüye yol açar. | Çelişkiler klasik veri tabanı seviyesinde tutarsızlık kilitlenmelerine neden olur. | **Dunn Dörtyüzlüsü** ve paratutarlı Belnap-Dunn mantığı ile lokal çelişki yalıtımı sağlanır34. |
| **Zaman Boyutunda Çıkarım Yeteneği** | Yoğun zaman kısıtlarını diferansiyel olarak optimize etmek matematiksel olarak imkansızdır. | Zaman bilgisi doğal dil metni olarak işlenir; kronolojik sıra hataları kaçınılmazdır. | **DatalogMTL** ve DRedMTL ile metrik ve yoğun zaman boyutunda kesin, artımlı çıkarım güvencesi4. |

### **Biçimsel Karar ve Mimari Tercih Gerekçesi**

Yapılan mimari analizler ışığında, evrensel Karar Zekası Platformu için **Belirlenimci Omurga ve Olasılıksal Çeper Yapısı** (olasılıksallığı sarmalayan belirlenimcilik) tek geçerli bilimsel mimari şablon olarak seçilmiştir.  
DeepProbLog gibi tamamen diferansiyel yaklaşımlar, mantığı gradyan uzayında gevşeterek biçimsel doğruluk garantilerini ortadan kaldırmakta ve kurumsal risk uyumluluk standartlarını karşılayamamaktadır12.  
Gevşek sarmalayıcı boru hatları ise onay kayması, anlamsal parser ele geçirme (parser capture) ve kontrolsüz hata yayılımı gibi ölümcül güvenlik açıkları barındırmaktadır22.  
Platformun benimsediği mimari şablon, olasılıksal modelleri sadece "aday üreteçleri" ve "adversarial eleştirmenler" olarak konumlandırıp, mutlak onay yetkisini ve bitemporal defter yazma otoritesini kanonik CAVA parmak izlerine bağlı PCAA sertifikalarıyla donatılmış belirlenimci omurgaya vererek hem esnekliği hem de sarsılmaz mantıksal güvenliği aynı anda sunabilen yegane yapıdır22.

## **PROJECT UPDATE**

### **1\. Key Decisions and Rationale**

* **Decision**: Müfredatlı Geriye Çıkarımsal Öğrenme (C-ABL) mimarisinin, çeperdeki kural keşif ve ara sembolik kavram üretim süreçleri için standartlaştırılması9.  
  * *Rationale*: Kural tabanının büyümesiyle birlikte ortaya çıkan devasa geriye çıkarım (abduction) uzayı, geleneksel ABL optimizasyonlarını kitlemektedir9. C-ABL'in sunduğu otomatik bilgi tabanı bölme algoritması, çıkarım uzayını katlanarak daraltmakta ve çıkarım kısayollarının (reasoning shortcuts) oluşmasını engellemektedir10.  
* **Decision**: Çelişki yönetiminde Subjective Logic / EBSL inanç yapılarının **Dunn'ın Görüş Dörtyüzlüsü** uzayına haritalandırılması34.  
  * *Rationale*: Klasik olasılıksal yaklaşımlar çelişkili kanıt durumlarında ![][image31] kısıtını koruyabilmek için inanç veya inanmama değerlerini yapay olarak düşürmek zorundadır34. Dunn'ın dörtyüzlüsü, çelişkiyi (![][image20]) bağımsız bir koordinat olarak ölçerek, bilginin eksik olmasından kaynaklanan belirsizlik (![][image11]) ile bilginin çelişmesinden kaynaklanan karmaşayı (![][image20]) birbirinden net bir biçimde ayırmakta ve paratutarlı yalıtımı matematiksel olarak tutarlı hale getirmektedir34.  
* **Decision**: Zaman boyutundaki artımlı veri güncellemeleri için **DRedMTL** motorunun entegre edilmesi4.  
  * *Rationale*: Zaman serisi güncellemelerinde tüm temporal grafın yeniden hesaplanması operasyonel olarak imkansızdır4. DRedMTL, periyodik materializasyon yapıları üzerinde çalışarak yalnızca değişen zaman aralıklarını günceller ve durma garantisi sunar4.

### **2\. Conflicts with the Settled Substrate and Resolutions**

* **Conflict**: *Korumalı Datalog± Durma Garantisi vs. Paralel Hesaplama İhtiyacı*: Warded Datalog± PTIME-complete bir sınıftır ve kovalama süreci doğası gereği ardışıktır; bu durum Risk OQ-023 altında milyarlarca kenarlı graf sistemlerinde ciddi gecikmelere yol açmaktadır3.  
  * *Resolution*: Bu çelişki, kural tabanı üzerinde EligiblePropagation analizi yapılarak çözülmüştür18. Homomorfik olarak ayrıştırılabilir olduğu kanıtlanan kurallar için veri tabanı anlamsal pozisyonlara göre hash'lenerek bağımsız işlemcilere paralel olarak dağıtılır; böylece ardışıklık zorunluluğu yalnızca homomorfik olmayan çekirdek kurallarla sınırlandırılmış olur18.  
* **Conflict**: *Subjective Logic'in EBSL Güven Azaltma Operatörleri vs. Belnap-Dunn ABox Paratutarlı Yalıtımı*: Klasik Subjective Logic, çelişki anında mantıksal patlamayı engelleyen bir FDE (First Degree Entailment) altyapısına sahip değildir35.  
  * *Resolution*: Bu çelişki, EBSL konsensüs işlemlerinin çıktısını doğrudan Dunn Dörtyüzlüsü koordinatlarına eşleyerek çözülmüştür35. Eğer bir olgudaki çelişki koordinatı ![][image20] belirli bir eşiği aşarsa, o olgu üzerindeki tümdengelim adımları klasik iki değerli mantık yerine paratutarlı LET (Logic of Entailment and Truth) mantığına kaydırılarak yalıtılır39.

### **3\. New Open Questions Raised**

* *C-ABL Müfredat Aşama Geçişlerinin Dinamikleştirilmesi*: Mevcut C-ABL uygulamalarında alt bilgi tabanları arasındaki geçişler statik doğruluk eşik değerlerine bağlıdır46. Çalışma zamanı performansına ve anlık belirsizlik (![][image11]) dalgalanmalarına göre bu geçişleri dinamik olarak ayarlayacak bir kontrol teorisi geri besleme döngüsü tasarlanabilir mi46?  
* *Hypertree Ayrıştırmasının Dinamik Ontolojilerdeki Maliyeti*: Dinamik olarak sürekli yeni kuralların enjekte edildiği ve inanç revizyonunun çalıştığı ortamlarda, hypertree ayrıştırma planlarının çalışma zamanında (on-the-fly) yeniden hesaplanmasının getireceği ek yük, elde edilen birleşme (join) kazancını gölgeler mi45?

### **4\. Proposed ADR Entries**

# **ADR-026: Çeper Kurallarının gUFO ve OntoClean Süzgecinden Geçirilerek Biçimsel Derlenmesi**

* **Durum**: Kabul Edildi  
* **Bağlam**: Olasılıksal dil modelleri ve sinir ağları tarafından tümevarımsal olarak keşfedilen kurallar, yapısal mantık hataları ve ontolojik tutarsızlıklar barındırabilir12. Bunların doğrudan çalıştırılması platformun bilgi bütünlüğünü bozacaktır.  
* **Karar**: Keşfedilen tüm aday kurallar, gUFO üst ontolojisine meta-tiplendirilecek ve OntoClean metodolojisinin Rigidity, Identity ve Unity kurallarına göre elenecektir14. Sadece bu süzgeçten geçen ve inanç revizyonu çekirdek büzülmesi (kernel contraction) aşamasını tamamlayan kurallar omurga motoruna derlenecektir16.  
* **Sonuçlar**: Mantıksal tutarlılık ve anlamsal kararlılık %100 oranında korunur29. Ancak, yeni kuralların devreye girme süresinde ek doğrulama gecikmeleri (yaklaşık 50-100 ms) meydana gelecektir.

# **ADR-027: Bitemporal Zaman Çıkarımlarında DRedMTL Artımlı Güncelleme Protokolü**

* **Durum**: Kabul Edildi  
* **Bağlam**: Zaman serisi ve olay akışı güncellemelerinde, DatalogMTL temporal fixpoint hesaplamalarının her olayda sıfırdan yapılması ExpSpace karmaşıklığı nedeniyle sistemi kilitlemektedir4.  
* **Karar**: Bitemporal olay defterindeki tüm veri ekleme ve silme işlemlerinde, temporal kovalama çıktılarının güncellenmesi için DRedMTL algoritması zorunlu hale getirilmiştir4.  
* **Sonuçlar**: Temporal güncellemelerin gecikme profili milisaniyeler düzeyine indirilmiştir47. Artık sonsuz zaman aralıkları periyodik materializasyon formlarında güvenle saklanabilmektedir4.

### **5\. Self-Assessed Confidence Rating**

* **Güven Derecesi**: ![][image32]  
* **En Zayıf Referans**: Zexun Wang ve diğerleri tarafından 2026 yılında arXiv'de yayınlanan *"CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems"*23 ve *"Proof-carrying agent actions"*22 çalışma belgeleridir.  
  * *Gerekçe*: CAVA ve PCAA protokolleri, olasılıksal etmenlerin eylemlerini kanonik hale getirmek ve imza doğrulamasıyla yetkilendirmek için mükemmel bir systems-level güvenlik katmanı sunmaktadır22. Ancak bu literatür, çok yeni bir çalışma belgesi (preprint) niteliğindedir23. Warded Datalog± kovalama teorisi2 veya OntoClean felsefi metodolojisi17 gibi onlarca yıllık akademik akran denetiminden (peer-review) geçmiş klasik temellere kıyasla, endüstriyel ölçekteki kararlılığına dair daha fazla bağımsız ampirik kanıta ihtiyaç duyulmaktadır23. Yine de, platformun sunduğu "belirlenimcilik sarmalı" için alternatifsiz birer sistem tasarımı oluşturmaktadırlar22.

#### **Alıntılanan çalışmalar**

> 1. Efficient Rectification of Neuro-Symbolic Reasoning Inconsistencies by Abductive Reflection \- LAMDA, [https://www.lamda.nju.edu.cn/publication/hu25aaai.pdf](https://www.lamda.nju.edu.cn/publication/hu25aaai.pdf)  
> 2. Vadalog \- Wikipedia, [https://en.wikipedia.org/wiki/Vadalog](https://en.wikipedia.org/wiki/Vadalog)  
> 3. The Space-Efficient Core of Vadalog \- arXiv, [https://arxiv.org/pdf/1809.05951](https://arxiv.org/pdf/1809.05951)  
> 4. Incremental Maintenance of DatalogMTL Materialisations \- AAAI Publications, [https://ojs.aaai.org/index.php/AAAI/article/view/39025/42987](https://ojs.aaai.org/index.php/AAAI/article/view/39025/42987)  
> 5. Goal-Driven Reasoning in DatalogMTL with Magic Sets \- arXiv, [https://arxiv.org/html/2412.07259v5](https://arxiv.org/html/2412.07259v5)  
> 6. Automating Formal Verification with Reinforcement Learning and Recursive Inference, [https://arxiv.org/html/2605.30914v1](https://arxiv.org/html/2605.30914v1)  
> 7. Vadalog \- Grokipedia, [https://grokipedia.com/page/vadalog](https://grokipedia.com/page/vadalog)  
> 8. Reasoning in Warded Datalog+/- with Harmful Joins \- CEUR-WS.org, [https://ceur-ws.org/Vol-3194/paper35.pdf](https://ceur-ws.org/Vol-3194/paper35.pdf)  
> 9. NeurIPS Poster Curriculum Abductive Learning, [https://neurips.cc/virtual/2025/poster/118073](https://neurips.cc/virtual/2025/poster/118073)  
> 10. Curriculum Abductive Learning \- arXiv, [https://arxiv.org/html/2505.12275v2](https://arxiv.org/html/2505.12275v2)  
> 11. Efficient Rectification of Neuro-Symbolic Reasoning Inconsistencies by Abductive Reflection (Extended Abstract) \- IJCAI, [https://www.ijcai.org/proceedings/2025/1212.pdf](https://www.ijcai.org/proceedings/2025/1212.pdf)  
> 12. Curriculum Abductive Learning for Mitigating Reasoning Shortcuts \- IJCAI, [https://www.ijcai.org/proceedings/2025/0727.pdf](https://www.ijcai.org/proceedings/2025/0727.pdf)  
> 13. Machine Learning and Information Theory Concepts towards an AI Mathematician | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/380871957\_Machine\_Learning\_and\_Information\_Theory\_Concepts\_towards\_an\_AI\_Mathematician](https://www.researchgate.net/publication/380871957_Machine_Learning_and_Information_Theory_Concepts_towards_an_AI_Mathematician)  
> 14. gUFO: A Lightweight Implementation of the Unified Foundational Ontology (UFO), [https://nemo-ufes.github.io/gufo/](https://nemo-ufes.github.io/gufo/)  
> 15. unibz-core/Scior: Identification of ontological categories for OWL ontologies. \- GitHub, [https://github.com/unibz-core/Scior](https://github.com/unibz-core/Scior)  
> 16. Ontological Analysis For Description Logics Knowledge Base Debugging, [https://cdn.aaai.org/ocs/10290/10290-45259-1-PB.pdf](https://cdn.aaai.org/ocs/10290/10290-45259-1-PB.pdf)  
> 17. Welty, C.A.: Evaluating ontological decisions with ontoclean. Commun. ACM 45(2), 61-65, [https://www.researchgate.net/publication/220421934\_Welty\_CA\_Evaluating\_ontological\_decisions\_with\_ontoclean\_Commun\_ACM\_452\_61-65](https://www.researchgate.net/publication/220421934_Welty_CA_Evaluating_ontological_decisions_with_ontoclean_Commun_ACM_452_61-65)  
> 18. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- (extended abstract) \- CEUR-WS.org, [https://ceur-ws.org/Vol-4182/paper62.pdf](https://ceur-ws.org/Vol-4182/paper62.pdf)  
> 19. On the Relationship between Shy and Warded Datalog+/- \- KR Proceedings, [https://proceedings.kr.org/2022/39/kr2022-0039-baldazzi-et-al.pdf](https://proceedings.kr.org/2022/39/kr2022-0039-baldazzi-et-al.pdf)  
> 20. DatalogMTL: Computational Complexity and Expressive Power \- IJCAI, [https://www.ijcai.org/proceedings/2019/0261.pdf](https://www.ijcai.org/proceedings/2019/0261.pdf)  
> 21. Analysis for Abductive Learning and Neural-Symbolic Reasoning Shortcuts, [https://proceedings.mlr.press/v235/yang24ac.html](https://proceedings.mlr.press/v235/yang24ac.html)  
> 22. PCAA: Proof-Carrying Agent Actions \- OSuite.ai, [https://ond.cc/research/pcaa](https://ond.cc/research/pcaa)  
> 23. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/pdf/2607.13716](https://arxiv.org/pdf/2607.13716)  
> 24. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- ResearchGate, [https://www.researchgate.net/publication/410158079\_CAVA\_Canonical\_Action\_Verification\_and\_Attestation\_for\_Runtime\_Governance\_of\_Agentic\_AI\_Systems](https://www.researchgate.net/publication/410158079_CAVA_Canonical_Action_Verification_and_Attestation_for_Runtime_Governance_of_Agentic_AI_Systems)  
> 25. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/html/2607.13716v1](https://arxiv.org/html/2607.13716v1)  
> 26. Technical Report for AI4Math-2026 Track 2: Mechanically Orchestrated LLM Sub-Agents for Theorem Proving in Lean 4 | OpenReview, [https://openreview.net/forum?id=AJYBzF6wBn¬eId=GHGkcmyMTm](https://openreview.net/forum?id=AJYBzF6wBn&noteId=GHGkcmyMTm)  
> 27. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- arXiv, [https://arxiv.org/pdf/1807.08709](https://arxiv.org/pdf/1807.08709)  
> 28. Three decades of paraconsistent annotated logics: a review paper on some applications, [https://www.researchgate.net/publication/336542955\_Three\_decades\_of\_paraconsistent\_annotated\_logics\_a\_review\_paper\_on\_some\_applications](https://www.researchgate.net/publication/336542955_Three_decades_of_paraconsistent_annotated_logics_a_review_paper_on_some_applications)  
> 29. OntoClean in OWL with a DL reasoner – A tutorial \- UCT, [https://people.cs.uct.ac.za/\~mkeet/OEbook/ontocleantutorialOE19.pdf](https://people.cs.uct.ac.za/~mkeet/OEbook/ontocleantutorialOE19.pdf)  
> 30. Concept Contraction in the Description Logic EL \- KR Proceedings, [https://proceedings.kr.org/2020/74/kr2020-0074-rienstra-et-al.pdf](https://proceedings.kr.org/2020/74/kr2020-0074-rienstra-et-al.pdf)  
> 31. Evaluation of LLMs for Mathematical Formalization in Lean \- arXiv, [https://arxiv.org/html/2606.05632v1](https://arxiv.org/html/2606.05632v1)  
> 32. Distilling LLM Feedback for Lean Theorem Proving \- arXiv, [https://arxiv.org/pdf/2605.30861](https://arxiv.org/pdf/2605.30861)  
> 33. Major Breakthroughs in Lean 4-Based Auto-Formalized Mathematics, [https://www.cs.virginia.edu/\~rmw7my/Courses/AgenticAISpring2026/Major%20Breakthroughs%20in%20Lean%204-Based%20Auto-Formalized%20Mathematics.html](https://www.cs.virginia.edu/~rmw7my/Courses/AgenticAISpring2026/Major%20Breakthroughs%20in%20Lean%204-Based%20Auto-Formalized%20Mathematics.html)  
> 34. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 35. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 36. Subjective logic \- Grokipedia, [https://grokipedia.com/page/Subjective\_logic](https://grokipedia.com/page/Subjective_logic)  
> 37. Subjective logic \- Wikipedia, [https://en.wikipedia.org/wiki/Subjective\_logic](https://en.wikipedia.org/wiki/Subjective_logic)  
> 38. Evidence-based discounting rule in subjective logic \- SciSpace, [https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf](https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf)  
> 39. NON-CLASSICAL PROBABILITIES FOR DECISION MAKING IN SITUATIONS OF UNCERTAINTY \- ojs tnkul, [https://ojs.tnkul.pl/index.php/rf/article/download/14909/14359/](https://ojs.tnkul.pl/index.php/rf/article/download/14909/14359/)  
> 40. Evidence-Based Subjective Logic and Sybil-resistance \- Applications \- Ethereum Research, [https://ethresear.ch/t/evidence-based-subjective-logic-and-sybil-resistance/5075](https://ethresear.ch/t/evidence-based-subjective-logic-and-sybil-resistance/5075)  
> 41. Evidence-based Subjective Logic | Encyclopedia MDPI, [https://encyclopedia.pub/entry/32600](https://encyclopedia.pub/entry/32600)  
> 42. An expansion of first-order Belnap-Dunn logic | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/270528823\_An\_expansion\_of\_first-order\_Belnap-Dunn\_logic](https://www.researchgate.net/publication/270528823_An_expansion_of_first-order_Belnap-Dunn_logic)  
> 43. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- \- VLDB Endowment, [https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf](https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf)  
> 44. Incremental Maintenance of DatalogMTL Materialisations \- arXiv, [https://arxiv.org/pdf/2511.12169](https://arxiv.org/pdf/2511.12169)  
> 45. Enhancing Datalog Reasoning with Hypertree Decompositions \- IJCAI, [https://www.ijcai.org/proceedings/2023/0377.pdf](https://www.ijcai.org/proceedings/2023/0377.pdf)  
> 46. Curriculum Abductive Learning \- OpenReview, [https://openreview.net/forum?id=QzE4SDwcCr](https://openreview.net/forum?id=QzE4SDwcCr)  
> 47. \[2511.12169\] Incremental Maintenance of DatalogMTL Materialisations \- arXiv, [https://arxiv.org/abs/2511.12169](https://arxiv.org/abs/2511.12169)  
> 48. \[2607.13716\] CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/abs/2607.13716](https://arxiv.org/abs/2607.13716)




---

## BIBLE INTEGRATION RECORD (2026-07-22, v0.5.4)

Integrated into COMPANY_BIBLE.md v0.5.4 → **ADR-036** (dual-process loop; deduction spine / C-ABL+ABL-Refl abduction / OntoClean-gated rule compilation) and **ADR-037** (hard deterministic-spine guarantee — validates spike S3's conditional: cert checks never call an LLM). Doc's self-proposed ADR-026/027 renumbered (both taken). Contributes to ADR-034/035. Best-cited Phase-4 doc. Opened OQ-030. CAVA/PCAA preprints logged to R-4.
