# Karar Zekası Dünya Modelleri İçin Evrensel Ontoloji Tasarımı: Temel-Öğrenilmiş Sınırı, Dinamik Evrim ve Kurumsal Gerçeklik

## Temel ve Öğrenilmiş Katman Sınırı ve Bilgi Edinme Darboğazının Çözümü

Karar zekası platformları için evrensel bir dünya modeli tasarlarken karşılaşılan en kritik mimari zorluk, mantıksal tutarlılığı garanti eden katı ve değişmez bir yapısal çerçeve ile sürekli değişen gerçek dünya verilerini yakalayan esnek bir dinamik katman arasındaki dengenin kurulmasıdır1. Bu tasarım, ontoloji mühendisliği literatüründe "Temel" (Foundational) ve "Öğrenilmiş" (Learned) katmanlar arasındaki sınırın kesin olarak çizilmesini ve bu iki katmanın birbirini bozmadan nasıl etkileşime gireceğinin belirlenmesini gerektirir1.

### Tarihsel Başarısızlıklar ve Çözüm Arayışları

Önerilen evrensel ontoloji mimarisi, geçmişteki iki büyük yapay zeka ve semantik web dalgasının başarısızlık nedenlerini doğrudan adresleyerek tasarlanmıştır:

1980'lerin Bilgi Edinme Darboğazı (Knowledge-Acquisition Bottleneck): Erken dönem uzman sistemler, tüm alan bilgisinin insan uzmanlar tarafından elle girilmesini gerektiriyordu4. Bu süreç son derece yavaş, hata payı yüksek ve sürdürülemez bir iş gücü gerektiriyordu; bu durum sistemlerin ölçeklenmesini engellemiştir5.

Semantik Web Ontolojilerinin Yüksek Açıklama/Etiketleme Maliyeti (Annotation Cost): Top-down (yukarıdan aşağıya) semantik web projeleri, web üzerindeki verilerin insanlar tarafından semantik etiketlerle (RDF/OWL) işaretlenmesine bel bağlamıştı4. Bu yüksek anotasyon maliyeti, geniş çaplı benimsenmenin önündeki en büyük engeli oluşturmuştur4.

Bu darboğazları aşmak için önerilen model, temel üst seviye ontolojiyi küçük, statik ve elle inşa edilmiş bir çekirdek olarak sınırlandırırken; alan ontolojisini (domain ontology) tamamen makine tarafından öğrenilen, metinlerden ve veri akışlarından otomatik olarak çıkarılan dinamik bir katman haline getirir3. Böylece insanlar yalnızca yapısal kuralları tasarlar, içerik ise algoritmalar tarafından sürekli ve düşük maliyetle doldurulur3.

### Temel (Foundational) Katman Yapısı

Temel katman, gerçekliğin en soyut ve değişmez kategorilerini temsil eden el yapımı üst düzey ontolojidir (Upper Ontology)1. Bu katman, yaklaşık 100 sınıf ve sınırlı sayıda temel ilişkiden oluşur ve şu kategorileri barındırır8:

Süregelenler (Endurants/Continuants): Zaman içinde tamamen var olan ve niteliksel değişikliklere rağmen kimliğini koruyan varlıklar (örneğin nesneler, organizasyonlar, fiziksel kişiler)10.

Süreçsel Varlıklar (Perdurants/Occurrents): Zaman içinde aşamalar halinde açığa çıkan olaylar ve süreçler1.

Türler (Kinds): Nesnelerin temel kimlik koşullarını sağlayan katı (rigid) sınıflar11.

Roller (Roles): Nesnelerin ilişkisel ve geçici durumlarını tanımlayan anti-katı (anti-rigid) sınıflar11.

İlişkilendiriciler (Relators): İki veya daha fazla nesne arasındaki bağıntıyı somutlaştıran (reified) ve her iki nesneye de varoluşsal olarak bağımlı olan varlıklar (örneğin evlilik sözleşmesi, iş anlaşması)10.

Nitelikler (Qualities): Doğrudan ölçülebilen veya değer uzaylarına yansıtılabilen özellikler10.

Eğilimler (Dispositions): Belirli durumlarda tetiklenerek olaylara yol açan potansiyel yetenekler veya zayıflıklar10.

Olaylar (Events): Süreçsel varlıkların zaman içindeki somut gerçekleşmeleri11.

### Öğrenilmiş (Learned) Katman Yapısı ve Yönetişim (Governance)

Öğrenilmiş katman, doğal dil işleme (NLP), büyük dil modelleri (LLM) ve bilgi grafiği çıkarma algoritmaları aracılığıyla yapılandırılmamış metinlerden otomatik olarak elde edilir3. Örneğin, bir finans belgesinden çıkarılan VarlıkYöneticisi veya RiskPrimi gibi terimler bu katmana aittir3.

Öğrenilmiş katmanın doğrusal olmayan, gürültülü ve istatistiksel doğasının temel katmanın mantıksal bütünlüğünü bozmasını engellemek için üç seviyeli bir Yönetişim (Governance) Modeli uygulanır14:

Meta-Tip Sınırlaması (Meta-Typing Constraints): Makine tarafından öğrenilen hiçbir yeni sınıf, temel katmandaki bir üst sınıfı doğrudan değiştiremez veya onunla çelişen bir hiyerarşi kuramaz11. Her yeni sınıf, temel katmandaki bir meta-tipin (örneğin gufo:Kind veya gufo:Role) bir örneği (instance) veya alt sınıfı (subclass) olarak etiketlenmek zorundadır11.

OntoClean Metaproporites Denetimi: Öğrenilmiş sınıfların taksonomik ilişkileri OntoClean kuralları ile dinamik olarak doğrulanır13. Eğer algoritma, anti-katı (anti-rigid) bir sınıf olan Müşteri sınıfının, katı (rigid) bir sınıf olan TüzelKişi sınıfının üst sınıfı olduğunu iddia ederse, sistem bu subsumption (altlama) ilişkisini otomatik olarak reddeder21.

Kaynak Güven Değerlendirmesi (Resource Confidence Filtering): Her çıkarılan aksiyom ve ilişki, bir güven skoru () ile derecelendirilir19. Bu skor, çıkarma şablonunun güvenilirliği, kaynağın otoritesi ve dilsel kanıtların sıklığına dayanır19. Belirli bir eşik değerinin altındaki aksiyomlar doğrudan ana bilgi tabanına entegre edilmez, izole bir kum havuzunda (sandbox) tutulur4.

## Temel Üst Ontoloji Seçimi ve Karşılaştırmalı Analiz

Karar zekası dünya modeli için en uygun temel ontolojiyi belirlemek amacıyla Unified Foundational Ontology (UFO, özellikle OWL uyumlu gUFO implementasyonu)10, Basic Formal Ontology (BFO)1, Descriptive Ontology for Linguistic and Cognitive Engineering (DOLCE)1, Suggested Upper Merged Ontology (SUMO)1 ve gist8 çerçeveleri karşılaştırmalı analize tabi tutulmuştur.

### Üst Ontoloji Değerlendirme Matrisi

| Değerlendirme Kriteri | UFO (gUFO) | BFO | DOLCE | SUMO | gist |
|---|---|---|---|---|---|
| Felsefi Yaklaşım | Bilişsel ve dilsel yanlılığa sahip tanımlayıcı (descriptive) yaklaşım10. | Gerçekçi (realist) yaklaşım; dünyayı olduğu gibi yansıtır1. | Tanımlayıcı, bilişsel düzeyde insan ortak aklını yansıtır1. | Biçimsel, matematiksel ve kısmen realist1. | Pragmatik, minimalist, iş dünyası odaklı8. |
| Kimlik & Katılık (Identity & Rigidity) | OWL 2 punning kullanarak "Kind", "Role" ve "Phase" ayrımını doğrudan destekler11. | Katı tür teorisine sahiptir; ancak dynamic roller ve evreler için yerleşik desteği zayıftır23. | Kimlik kriterlerini ve katılık durumlarını dolaylı yoldan kurallar vasıtasıyla destekler1. | Flattish sınıf taksonomisi; roller standart ilişkiler olarak modellenir1. | Katı biçimsel metaproperlere sahip değildir; esnek ama mantıksal olarak zayıftır8. |
| Olay & Süreç Modelleme | Olay mereolojisi, tarihsel bağımlılık ve nesne katılımı ilişkileri güçlüdür11. | Continuant/Occurrent ayrımı katıdır; ancak nesne katılımı süreçsel olarak sınırlıdır12. | Endurant/Perdurant katı ayrımı ve güçlü katılım (participation) ilişkisi1. | Fiziksel/Soyut ayrımı üzerinden zamansal parça-bütün ilişkileri barındırır1. | Temel olay takibi mevcuttur; ancak gelişmiş olay mereolojisinden yoksundur8. |
| Sosyal & Kurumsal Nesne Desteği | UFO-C, UFO-S ve UFO-L ile taahhütler, haklar, roller ve kurumsal güçler için tam destek24. | Sosyal gerçeklik desteği zayıftır; ek dış kütüphanelere ihtiyaç duyar27. | "Descriptions and Situations" (DnS) modülü ile güçlü sosyal ontoloji desteği31. | Düşük; kurumsal yapılar temel düzeyde modellenmiştir26. | Orta; anlaşma, kişi ve organizasyon gibi kavramları basit düzeyde sunar8. |
| Mantıksal Akıl Yürütme Sürdürülebilirliği | Yüksek; OWL 2 DL sınırları dahilinde kalacak şekilde optimize edilmiştir33. | Yüksek; tıp ve biyoloji alanındaki OWL sürümleri oldukça kararlıdır23. | Orta; tam FOL (First-Order Logic) sürümü çok ağırdır, OWL sürümleri basitleştirilmiştir1. | Düşük; KIF dilinde yazılmış binlerce aksiyom OWL altında yavaş çalışır1. | Çok Yüksek; son derece küçük ve az sayıda aksiyom içerir8. |
| Araç Desteği & Olgunluk | OntoUML, Protégé doğrulama eklentileri ve gUFO kütüphaneleri ile çok güçlüdür10. | Biyomedikal dünyasında (OBO Foundry) standarttır; araç desteği çok yaygındır25. | Akademik topluluklarda yüksek; ancak endüstriyel araç desteği UFO kadar dinamik değildir1. | Güçlü çeviri araçları vardır ancak modern web semantiği entegrasyonu zayıftır1. | Kurumsal mimari projelerinde sınırlı ama sadık bir kitleye sahiptir8. |

### Parça-Bütün (Part-Whole) İlişkileri Karşılaştırması

Karar zekası platformlarında parça-bütün ilişkilerinin doğru şekilde modellenmesi, mantıksal çıkarım hatalarını önlemek için elzemdir26. Klasik ontolojiler mereolojik parça-bütün ilişkilerini tek bir genel ilişkiyle çözmeye çalışırken, bu durum nesnelerin süreçlerin parçası olması gibi mantık hatalarına yol açar26.

DOLCE ve GFO: Yalnızca temel mereolojik parthood (parçalılık) ve proper parthood ilişkilerine odaklanır, alan odaklı özelleşmiş ilişkileri desteklemez26.

SUMO: Planların alt planları gibi alana özgü parça-bütün ilişkilerini ("subPlan", "initiallyContainsPart") kendi içinde barındırarak taksonomiyi kalabalıklaştırır26.

gUFO (UFO): Nesneleri yapısal özelliklerine göre üç alt sınıfa ayırarak parça-bütün ilişkilerini disipline eder11:

gufo:FunctionalComplex: Parçaları (bileşenleri) bütün içinde farklı roller üstlenen karmaşık nesnelerdir (örneğin organları olan bir insan veya motoru olan bir araba)11. Parçalar gufo:isComponentOf ilişkisiyle bağlanır11.

gufo:Collection: Tek tip veya homojen parçalardan oluşan koleksiyonlardır (örneğin iskambil destesi, orman)11. Üyeler gufo:isCollectionMemberOf ilişkisiyle bağlanır11.

gufo:Quantity: Homojen maddeler veya kütlelerdir (örneğin bir parça kil, su kütlesi)11. Alt parçalar gufo:isSubQuantityOf ilişkisiyle bağlanır11.

### Mimari Tavsiye ve Hibrid Yaklaşım

Karar zekası platformunun dünya modeli için gUFO (Unified Foundational Ontology'nin OWL 2 DL sürümü) temel alınmalı ve bu yapı legal/sosyal ilişkiler için UFO-L (Legal Core Ontology) ile hibridize edilmelidir11.

Bu hibrid yaklaşımın mantıksal gerekçeleri şunlardır:

Dinamik Tip Değişimi: BFO ve SUMO gibi realist ontolojiler, nesnelerin zaman içinde rol ve durum değiştirmesini (örneğin bir Şirket nesnesinin bir anlaşmada Alıcı rolüne geçmesini) modellemekte zorlanırken, gUFO bunu punning mekanizmasıyla OWL 2 DL standartlarında çözmektedir11.

Kurumsal Gerçekliğin Temsili: Karar süreçleri doğrudan haklar, yükümlülükler, yetki devirleri ve kurumsal güçler üzerinden döner28. gUFO + UFO-L hibridi, Hohfeldian analiz biçimini temel ontolojik seviyeye taşıyarak bu ilişkileri reifiye edebilen (nesneleştirebilen) yegane yapıdır28.

## Dinamik Ontoloji Evrimi ve İnanç Revizyonu

Karar zekası dünya modeli canlı bir organizmadır; zamanla yeni kavramların eklenmesi, mevcut kavramların anlam kaymasına uğraması (concept drift) ve veri şemalarının güncellenmesi kaçınılmazdır39. Bu değişimlerin, bilgi tabanındaki mevcut tarihsel verileri ve mantıksal çıkarımları bozmadan yapılması gerekir41.

### Veritabanı Şeması Evrimi ve Ontoloji Evrimi Farkı

Ontoloji evrimi, klasik ilişkisel veritabanı şeması evriminden (database schema evolution) kökten farklıdır40. Noy ve Klein tarafından ortaya konduğu üzere, veritabanı şeması evriminde birincil amaç mevcut verinin bütünlüğünü korumak ve eski şemaya göre yazılmış sorguların yeni şemada çalışmasını sağlamaktır40. Ontolojilerde ise sorgu sonuçları yalnızca ham veriyi değil, ontolojinin kendi yapısını da (örneğin bir sınıfın tüm alt sınıflarını) döndürebilir43. Dolayısıyla, ontolojideki bir değişiklik veriye erişim yollarını doğrudan değiştirebilir ve mantıksal tutarsızlıklara yol açabilir43.

### Betimleyici Mantıklarda (Description Logics) AGM Paradigmasının Sınırları

İnanç revizyonu (Belief Revision) literatürünün temeli olan AGM paradigması (Alchourrón, Gärdenfors, Makinson), üç temel işlem tanımlar: genişleme (), daralma () ve revizyon ()44. Ancak AGM paradigmasının doğrudan Betimleyici Mantıklara (DL) ve OWL tabanlı ontolojilere uygulanması şu iki engelle karşılaşır:

Sonsuz Mantıksal Kapanım: AGM, inançların mantıksal kapanım altında kapalı olduğunu varsayar ()44. Bu durum, bilgisayar sistemleri için hesaplanamaz olan sonsuz kümeler üretir44. Pratik uygulamalarda bunun yerine sonlu ve mantıksal olarak kapalı olmayan İnanç Tabanları (Belief Bases) kullanılmalıdır39.

AGM Uyumsuzluğu:  ve  gibi zengin mantıksal ifadelere sahip betimleyici mantıkların AGM-uyumlu olmadığı (non-compliant) kanıtlanmıştır47. Yani bu mantıklarda, AGM'nin tüm rasyonellik postülatlarını (özellikle daraltılan inancın geri yüklenmesini garanti eden Kurtarma/Recovery postülatını) sağlayan bir daraltma operatörü tanımlamak matematiksel olarak imkansızdır47.

### Önceliksiz (Non-Prioritized) İnanç Tabanı Revizyonu

Öğrenilmiş katmandan gelen gürültülü verilerin sisteme dahil edilmesi için, yeni bilginin her zaman mutlak önceliğe sahip olduğu klasik revizyon yerine, Önceliksiz İnanç Revizyonu (Non-Prioritized Belief Revision) modelleri tercih edilmelidir39. Bu bağlamda, Mazzieri ve Dragoni tarafından geliştirilen ve sonlu inanç tabanları üzerinde çalışan çerçeve sisteme entegre edilmiştir39.

Bu çerçevede, her aksiyoma  kaynak güvenilirliği ve tarihsel doğrulama geçmişine dayanarak sayısal bir ağırlık  atanır19. Revizyon süreci şu matematiksel adımlarla yürütülür39:

#### 1. Tutarsızlık Algılama

Yeni bir  aksiyomu inanç tabanına () sunulduğunda, mevcut tabanla çelişip çelişmediği denetlenir. Eğer  ise, doğrudan basit bir genişleme işlemi uygulanır39:

#### 2. Çelişki Kümelerinin Belirlenmesi

Eğer yeni aksiyom mevcut yapı ile çelişiyorsa (), sistem çelişkiye yol açan en küçük alt kümeleri (Minimal Unsatisfiable Subsets - MUS) belirler44:

#### 3. Epistemik Kökleşmişlik (Epistemic Entrenchment) ve Eleme

Çelişkiyi çözmek için her çelişki kümesinden en az bir aksiyomun elenmesi gerekir44. Hangi aksiyomun eleneceği, ağırlıklarına göre belirlenen epistemik kökleşmişlik ilişkisine () dayanır46:

Her çelişki kümesi içindeki en zayıf (en düşük güven derecesine sahip) aksiyom elenmek üzere seçilir46:

#### 4. Kısmi Karşılaşma Daraltması (Partial Meet Contraction)

Eski tabanın tutarlılığını koruyan en uygun maksimal tutarlı alt kümelerin kesişimi alınarak daraltılmış taban oluşturulur44:

Burada  seçim fonksiyonu, kalan aksiyomların toplam güven ağırlığını maksimize edecek şekilde çalışır44.

#### 5. Revizyonun Tamamlanması

Levi Özdeşliği (Levi Identity) kullanılarak revizyon nihayete erdirilir51:

Eğer yeni gelen  bilgisinin güven derecesi , feda edilmesi gereken mevcut aksiyomların ağırlığından küçükse,  bilgisi reddedilir39. Bu yöntem, makine tarafından öğrenilen yanlış bir bilginin temel katmandaki doğrulanmış yapıları bozmasını kesin olarak engeller18.

## Sosyal ve Kurumsal Gerçekliğin Modellenmesi

Karar verme mekanizmaları, fiziksel dünyadan ziyade kurumsal kurallar, yetki sınırları ve taahhütler üzerinde çalışır52. Bu kurumsal gerçekliğin modellenmesi, John Searle'ün sosyal ontoloji kuramı ile Giancarlo Guizzardi'nin UFO-C (Sosyal Varlıklar) ve UFO-L (Hukuk) ontolojilerinin entegrasyonuyla gerçekleştirilir29.

### Searle'ün Yapıcı Kurallarının (Constitutive Rules) UFO-C ile Formalizasyonu

John Searle'ün kurumsal gerçeklik teorisi şu temel formüle dayanır52:

Bu formül, fiziksel bir nesnenin veya kişinin (), kolektif kabul gören belirli bir bağlam () içinde, kendisine deontik güçler (haklar, yükümlülükler) yükleyen kurumsal bir statüye () dönüşmesini ifade eder52.

Oyun teorisi perspektifinden bakıldığında, Searle'ün yapıcı kuralları aslında daha temel regulative (düzenleyici) kurallardan ("eğer X ise Y yap") türetilebilir56. Ortak kabul gören kurallar, aktörler arasındaki bir korele dengeyi (correlated equilibrium) temsil eder56. Aktörler kurallara uymayı kendi çıkarlarına uygun buldukları sürece kurumsal gerçeklik varlığını sürdürür56.

UFO-C bu kurumsal ve oyun teorik yapıyı şu şekilde somutlaştırır54:

Oyuncu (): Fiziksel bir varlık veya bağımsız ajan (örneğin bir insan veya bir yazılım aracı)11.

Kurumsal Statü/Rol (): Bir ajan tarafından oynanan sosyal rol (gufo:Role)11. Rol, oyuncuya ek kurumsal sorumluluklar ve yetkiler yükler17.

Bağlam (): Rolün geçerli olduğu normatif alan veya organizasyonel sınır (gufo:Relator olarak modellenen sosyal ilişkilendirici)15.

Örneğin, "Fiziksel Kişi A (), İş Sözleşmesi () bağlamında Yazılım Mühendisi () rolünü üstlenir"11.

### Deontik Mantık ve Hohfeldian İlişkiler (UFO-L)

Yalnızca rolleri tanımlamak yeterli değildir; karar zekası motorunun bu roller arasındaki yetki ve sorumlulukları da hesaplayabilmesi gerekir28. Bu amaçla UFO-L, Hohfeldian Analitik Sistemi'ni temel ontolojik seviyede entegre eder28. Hohfeld'e göre kurumsal ilişkiler, birbirini tamamlayan ve çelişen sekiz temel hukuki pozisyondan (Legal Positions) oluşur ve iki temel boyuta ayrılır28:

#### 1. Davranış Düzenleyici Normlar (Conduct-Regulating Norms)

Hak (Right/Claim) - Yükümlülük (Duty/Obligation) İlişkisi: Eğer Rol A'nın, Rol B'den belirli bir işi yapmasını talep etme hakkı varsa, Rol B'nin de Rol A'ya karşı o işi yapma yükümlülüğü vardır28.

İzin (Permission) - Haksızlık (NoRight) İlişkisi: Eğer Rol A bir eylemi yapma iznine sahipse, Rol B'nin o eylemi engellemeye hakkı yoktur28.

#### 2. Yetki Düzenleyici Normlar (Power-Regulating Norms)

Güç/Yetki (Power) - Tabi Olma (Subjection/Liability) İlişkisi: Eğer Rol A, Rol B'nin kurumsal pozisyonunu tek taraflı olarak değiştirme gücüne sahipse (örneğin bir yöneticinin bütçeyi onaylaması veya bir personeli işten çıkarması), Rol B bu güç karşısında tabi olma durumundadır28.

Bağışıklık (Immunity) - Yetkisizlik (Disability) İlişkisi: Eğer Rol A, Rol B'nin müdahalelerine karşı bağışıklığa sahipse, Rol B Rol A'nın haklarını değiştirebilecek yetkiye sahip değildir (disability)28.

Karar zekası dünya modelinde, bir kararın icra edilmesi her zaman bir Güç-Tabi Olma ilişkisinin tetiklenmesi ve bunun sonucunda yeni Hak-Yükümlülük ilişkilerinin doğması veya sonlanması olarak modellenir29.

## Önerilen Üst Ontoloji Spesifikasyonu ve Yönetişim Modeli

### Yapısal OWL 2 DL Spesifikasyonu (Turtle Formatı)

Aşağıdaki Turtle spesifikasyonu, gUFO ve UFO-L prensiplerine uygun olarak karar zekası dünya modelinin çekirdek kurumsal ilişkilerini tanımlamaktadır11.

Kod snippet'i

@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .@prefix owl: <http://www.w3.org/2002/07/owl#> .@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .@prefix gufo: <http://purl.org/nemo/gufo#> .@prefix uwm: <https://w3id.org/uwm/ontology/core#> .uwm:DecisionIntelligenceWorldModel a owl:Ontology ;    rdfs:label "Karar Zekasi Evrensel Dunya Modeli Ontolojisi" ;    owl:imports <http://purl.org/nemo/gufo> .# =========================================================================# 1. TEMEL AJAN VE ROL SINIFLARI (PUNNING YAPILARI)# =========================================================================uwm:InstitutionalAgent rdfs:subClassOf gufo:SocialAgent ;    rdf:type gufo:Kind ;    rdfs:comment "Kurumsal ve tüzel ajanları (örneğin şirketler, devlet kurumları) temsil eder." .uwm:PhysicalPerson rdfs:subClassOf gufo:PhysicalAgent ;    rdf:type gufo:Kind ;    rdfs:comment "Gerçek fiziksel kişileri temsil eder." .uwm:InstitutionalRole rdfs:subClassOf gufo:Role ;    rdf:type gufo:RoleMixin ;    rdfs:comment "Ajanların kurumsal bağlamlarda üstlendiği rolleri temsil eder." .# =========================================================================# 2. SEARLE'ÜN YAKLAŞIMI VE BAĞLAMSAL İLİŞKİLENDİRİCİLER# =========================================================================uwm:InstitutionalContext rdfs:subClassOf gufo:Relator ;    rdf:type gufo:Kind ;    rdfs:comment "Searle'ün formülündeki 'Context C' yapısının somutlaştırılmış halidir." .uwm:countsAs rdf:type owl:ObjectProperty ;    rdfs:domain gufo:ConcreteIndividual ;    rdfs:range uwm:InstitutionalRole ;    rdfs:comment "Bir brute nesne veya ajanın (X) kurumsal role (Y) dönüşmesini sağlar." .uwm:mediatedByContext rdf:type owl:ObjectProperty ;    rdfs:subPropertyOf gufo:mediatedBy ;    rdfs:domain uwm:InstitutionalRole ;    rdfs:range uwm:InstitutionalContext ;    rdfs:comment "Rolün hangi kurumsal bağlam altında geçerli olduğunu tanımlar." .# =========================================================================# 3. HOHFELDIAN DEONTİK VE YETKİ İLİŞKİLERİ (UFO-L)# =========================================================================uwm:LegalRelator rdfs:subClassOf gufo:Relator ;    rdf:type gufo:Kind ;    rdfs:comment "Karşılıklı hukuki ve kurumsal pozisyonları barındıran ilişkilendiricidir." .uwm:LegalPosition rdfs:subClassOf gufo:Aspect ;    rdfs:comment "Ajanlara yüklenen hak, yükümlülük veya yetki gibi hukuki durumların ana sınıfıdır." .# Davranış İlişkileri (Conduct)uwm:RightClaim rdfs:subClassOf uwm:LegalPosition ;    rdf:type gufo:Kind ;    rdfs:comment "Bir ajanın diğerinden eylem talep etme hakkı (Ought-To-Be)." .uwm:DutyObligation rdfs:subClassOf uwm:LegalPosition ;    rdf:type gufo:Kind ;    rdfs:comment "Bir ajanın yerine getirmekle yükümlü olduğu görev (Ought-To-Do)." .# Yetki İlişkileri (Power)uwm:InstitutionalPower rdfs:subClassOf uwm:LegalPosition ;    rdf:type gufo:Kind ;    rdfs:comment "Kurumsal şemayı tek taraflı değiştirme yetkisi." .uwm:SubjectionLiability rdfs:subClassOf uwm:LegalPosition ;    rdf:type gufo:Kind ;    rdfs:comment "Karşı tarafın yetki kullanımı karşısında tabi olma durumu." .# =========================================================================# 4. HOHFELDIAN KORELASYON ÖZELLİKLERİ# =========================================================================uwm:holdsPosition rdf:type owl:ObjectProperty ;    rdfs:subPropertyOf gufo:hasAspect ;    rdfs:domain gufo:Agent ;    rdfs:range uwm:LegalPosition .uwm:correlativeTo rdf:type owl:ObjectProperty , owl:SymmetricProperty ;    rdfs:domain uwm:LegalPosition ;    rdfs:range uwm:LegalPosition ;    rdfs:comment "Hohfeldian eşleşmeyi (örneğin Hak ile Görevin zorunlu eşleşmesini) sağlar." .

### Sürekli Yönetişim ve Doğrulama Boru Hattı (Continuous Governance Pipeline)

Öğrenilmiş katmanın bütünlüğünü denetlemek ve temel katmanı korumak için tasarlanan sürekli yönetişim boru hattı beş adımdan oluşur:

[Veri Akışları] -> (1. Çıkarım & LLM) -> [Aday Aksiyomlar]                        |                        v         (2. gUFO Meta-Tip Sınıflandırması)                        |                        v         (3. OntoClean Kısıt Doğrulaması) ---> [İhlal Durumunda Pruning/Eşleme Reddi]                        |                        v         (4. Hohfeldian Reifikasyon Adımı)                        |                        v         (5. Önceliksiz İnanç Konsolidasyonu) -> [Dünya Modelinin Yeni Kararlı Durumu]

Aday Aksiyom Çıkarımı: Doğal dil işleme ve LLM entegre modülleri, kurumsal belgelerden yeni sınıflar ve ilişkiler üretir3. Her adaya bir başlangıç güven skoru () atanır19.

Meta-Tip Atama: Çıkarılan her yeni sınıfa gUFO taksonomisinden bir meta-tip atanır11. Örneğin, yeni keşfedilen Müteahhit sınıfı gufo:Role olarak etiketlenir11.

OntoClean Denetimi: Mantıksal akıl yürütücü, yeni taksonominin OntoClean kısıtlarını ihlal edip etmediğini kontrol eder21. Katılık (rigidity) veya bağımlılık (dependency) kurallarına uymayan tüm subsumption önerileri elenir (pruning)6.

Hohfeldian Reifikasyon: Dinamik ilişkiler basit ikili nesne özellikleri yerine reifiye edilmiş ilişkilendiriciler (gufo:Relator) olarak yeniden yapılandırılır11. Bu sayede, tarafların yüklendiği hak ve görevler zaman damgalarıyla izlenebilir hale gelir11.

Önceliksiz İnanç Konsolidasyonu: Yeni aksiyomlar, ağırlıklı inanç tabanı revizyon algoritmasından geçirilir39. Temel üst ontolojinin ağırlığı her zaman $1.0$ (mutlak değişmez) olarak kabul edildiğinden, öğrenilmiş katmandan gelen hiçbir çelişkili aksiyom temel katmana zarar veremez39. Çelişkiler, öğrenilmiş katmanın en zayıf halkası elenerek çözülür ve dünya modelinin sürekli tutarlı kalması sağlanır2.

#### Alıntılanan çalışmalar

Matching BFO, DOLCE, GFO and SUMO: an evaluation of OAEI 2018 matching systems - CEUR-WS.org, https://ceur-ws.org/Vol-2519/paper7.pdf

Knowledge management for autonomous systems in an open world - SPIE Digital Library, https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13680/136800L/Knowledge-management-for-autonomous-systems-in-an-open-world/10.1117/12.3069565.full

On the Pertinence of LLMs for Ontology Learning - CEUR-WS.org, https://ceur-ws.org/Vol-3874/paper1.pdf

An Overview of Ontology Learning Tasks - SciELO México, https://www.scielo.org.mx/scielo.php?script=sci_arttext&pid=S1405-55462018000100137

The State of the Art in Ontology Learning: A Framework for Comparison, https://www.csd.uoc.gr/~hy566/The%20State%20of%20the%20Art%20in%20Ontology%20Learning%20-%20A%20Framework%20for%20Comparison.pdf

Ontology Learning for the Semantic Web - IEEE Computer Society, https://www.computer.org/csdl/magazine/ex/2001/02/x2072/13rRUwkxc1P

Upper ontologies, https://cw.fel.cvut.cz/b181/_media/courses/osw/lecture-06upperontologies-s.pdf

semanticarts/gist: Semantic Arts gist upper enterprise ontology - GitHub, https://github.com/semanticarts/gist

gist - Semantic Arts, https://www.semanticarts.com/gist/

ONTrust: A Reference Ontology of Trust - arXiv, https://arxiv.org/html/2602.07662v1

gUFO: A Lightweight Implementation of the Unified Foundational Ontology (UFO), https://nemo-ufes.github.io/gufo/

A Multi-Axial Mindset for Ontology Design: Lessons from Wikidata's Polyhierarchical Structure - arXiv, https://arxiv.org/html/2512.12260v1

OntoClean - Wikipedia, https://en.wikipedia.org/wiki/OntoClean

Inferring Ontological Categories of OWL Classes Using Foundational Rules - ResearchGate, https://www.researchgate.net/publication/376746987_Inferring_Ontological_Categories_of_OWL_Classes_Using_Foundational_Rules

(PDF) A Commitment-based Reference Ontology for Services. - ResearchGate, https://www.researchgate.net/publication/274700112_A_Commitment-based_Reference_Ontology_for_Services

[Literature Review] gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs - Moonlight, https://www.themoonlight.io/en/review/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-graphs

How an Aggregate View of Social Roles Meets Dispositions - CEUR-WS.org, https://ceur-ws.org/Vol-2969/paper59-SoLEE.pdf

The Mercurial Top-Level Ontology of Large Language Models - arXiv, https://arxiv.org/html/2405.01581v1

Dynamic Iterative Ontology Learning - Christopher Brewster, https://cbrewster.com/papers/Brewster_RANLP07.pdf

gUFO: A Lightweight Implementation of the Unified Foundational Ontology - ResearchGate, https://www.researchgate.net/profile/Giancarlo-Guizzardi-2/publication/339747587_gUFO_A_Lightweight_Implementation_of_the_Unified_Foundational_Ontology_UFO/links/5e6cd84a299bf12e23c4026e/gUFO-A-Lightweight-Implementation-of-the-Unified-Foundational-Ontology-UFO.pdf

(PDF) AEON–An approach to the automatic evaluation of ontologies - ResearchGate, https://www.researchgate.net/publication/228340696_AEON-An_approach_to_the_automatic_evaluation_of_ontologies

OCIP – An OntoClean Evaluation System Based on a Constraint Prolog Extension Language - IME-USP, https://www.ime.usp.br/~ontobras/wp-content/uploads/2015/09/OCIP-%E2%80%93-An-OntoClean-Evaluation-System-Based-on-a-Constraint-Prolog-Extension-Language.pdf

A Method for Evaluating and Standardizing Ontologies - IJCAI, https://www.ijcai.org/Proceedings/11/Papers/495.pdf

Unified Foundational Ontology, https://cw.fel.cvut.cz/b201/_media/courses/osw/lecture-06ufo-s.pdf

Ontology Engineering - UCT, https://people.cs.uct.ac.za/~mkeet/OEbook/slides/L6TD1OE19.pdf

A Note on the Compatibility of Part-Whole Relations with Foundational Ontologies - CEUR-WS.org, https://ceur-ws.org/Vol-2050/FOUST_paper_5.pdf

GIST Upper Ontology (GIST) - Docs, https://ontolearner.readthedocs.io/benchmarking/general_knowledge/gist.html

Applying UFO-L Legal Core Ontology to Bridge Legal and Accounting Domains - CEUR-WS.org, https://ceur-ws.org/Vol-4129/paper2.pdf

er2018-Conceptual Modeling of Legal Relations-camera-ready_hardcoded - UFES, https://www.inf.ufes.br/~gguizzardi/ER2018-LegalRelations.pdf

An Ontology of Production, Products and By-Products - UniNE, https://web1.unine.ch/anontologyofproductsandbyproducts/wp-content/uploads/2024/04/Ontology-of-Production-Description-3.pdf

What is DUL? - Webtool, https://webtool.frame.net.br/docs/DUL/introduction

LODE: Linking Open Descriptions of Events - CIDOC CRM, https://cidoc-crm.org/sites/default/files/14783A.pdf

gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs, https://research.utwente.nl/en/publications/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-gr/

gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs - arXiv, https://arxiv.org/html/2603.20948v1

Foundational Ontologies meet Ontology Matching: A Survey - UFES, https://www.inf.ufes.br/~gguizzardi/Foundational_Ontologies_meet_OntologyMatching_A_Survey.pdf

IMPLEMENTING BETTER ONTOLOGIES WITH GUFO - IAOA, https://iaoa.org/jowo/resources/JOWO2022_resources/gufo-tutorial-jowo-2022.pdf

gist – a minimalist upper ontology | Semantic Arts, https://www.semanticarts.com/gist-v1/

(PDF) Using a Foundational Ontology for Reengineering a Software Process Ontology. - ResearchGate, https://www.researchgate.net/publication/220541502_Using_a_Foundational_Ontology_for_Reengineering_a_Software_Process_Ontology

Ontology Revision as Non-Prioritized Belief Revision - CEUR-WS.org, https://ceur-ws.org/Vol-292/paper7.pdf

Ontology Evolution: Not the Same as Schema Evolution - ResearchGate, https://www.researchgate.net/publication/248289911_Ontology_Evolution_Not_the_Same_as_Schema_Evolution

Ontology evolution: a process-centric survey - Open Research Online, https://oro.open.ac.uk/39267/1/S0269888913000349a.pdf

Ontology Versioning and Evolution for Semantic Web-Based Applications - ePrints Soton - University of Southampton, https://eprints.soton.ac.uk/263067/1/9month.pdf

Ontology Evolution - VU Research Portal, https://research.vu.nl/ws/portalfiles/portal/29675469/KAIS03.pdf

Base Revision in Description Logics - Preliminary Results - Knowledge Media Institute, https://kmi.open.ac.uk/events/iwod/papers/paper-10.pdf

Author(s): - Renata Wassermann - IME-USP, https://www.ime.usp.br/~logprob/articles2010/line2/Was10.pdf

Logic of Belief Revision - Stanford Encyclopedia of Philosophy, https://plato.stanford.edu/archives/spr2022/entries/logic-belief-revision/

A Survey of Revision Approaches in Description Logics - CEUR-WS.org, https://ceur-ws.org/Vol-353/QiYang.pdf

Logic of Belief Revision - Stanford Encyclopedia of Philosophy, https://plato.stanford.edu/entries/logic-belief-revision/

Belief Change, Ontology Repair and Evolution - IME-USP, https://www.ime.usp.br/~renata/KR22Tutorial.html

strengthening parametrized-difference belief revision, https://repository-empedu-rd.ekt.gr/empedu-rd/bitstream/123456789/1071/2/Aravanis%20-%20Strengthening%20parametrized-difference%20belief%20revision%20%282020%29.pdf

Multiple Revision in Description Logics - CEUR-WS.org, https://ceur-ws.org/Vol-2438/paper3.pdf

(PDF) Toward a Social Ontology for Conceptual Modeling - ResearchGate, https://www.researchgate.net/publication/288348992_Toward_a_Social_Ontology_for_Conceptual_Modeling

Modeling Service Dynamics: a Case Study - UFES, https://www.inf.ufes.br/~gguizzardi/SEBD.pdf

A Commitment-based Reference Ontology for Services - UFES, https://www.inf.ufes.br/~gguizzardi/UFO-S.pdf

Unified Foundational Ontology (UFO) - Organisational structure. - ResearchGate, https://www.researchgate.net/figure/Unified-Foundational-Ontology-UFO-Organisational-structure_fig6_220920356

(PDF) A Unified Social Ontology - ResearchGate, https://www.researchgate.net/publication/272246581_A_Unified_Social_Ontology

Aris based on UFO - Organisational structure. | Download Scientific Diagram - ResearchGate, https://www.researchgate.net/figure/Aris-based-on-UFO-Organisational-structure_fig7_220920356

Legal Power-Subjection Relations: Ontological Analysis and Modeling Pattern - https ://ris.utwen te.nl, https://ris.utwente.nl/ws/files/300281715/978_3_031_17995_2_5.pdf

Modeling the dynamics of contractual relations - PMC, https://pmc.ncbi.nlm.nih.gov/articles/PMC10126499/


====================================================================
PROJECT UPDATE (integration record — added 2026-07-22, Bible v0.3)
====================================================================
- Source: "Universal Ontology Design.docx" (Turtle/formulas partly degraded in extraction; original docx is the reference).
- Executive Summary: Resolves the foundational-vs-learned boundary (conflict C2 / OQ-011). Fixed, hand-built upper ontology = gUFO (the OWL 2 DL implementation of UFO), ~100 classes, hybridized with UFO-L for legal/social/deontic reality (Hohfeldian positions, Searle constitutive rules, power-subjection relations). Everything below is a machine-learned domain layer, extracted by NLP/LLM.
- Governance model (three gates) that protects the fixed core from the noisy learned layer: (1) meta-typing constraints — every learned class must be tagged as an instance/subclass of a gUFO meta-type (Kind/Role/Phase/Relator...), never overriding the core; (2) OntoClean metaproperty validation — rejects subsumptions that violate rigidity/identity/dependency (e.g., an anti-rigid Role subsuming a rigid Kind); (3) resource-confidence filtering — low-confidence axioms held in a sandbox. Consolidation uses NON-PRIORITIZED belief-base revision (Mazzieri-Dragoni), because classical AGM is provably non-compliant for expressive DLs (SHOIN/SROIQ) and assumes uncomputable infinite logical closure. The fixed upper ontology carries weight 1.0, so no learned axiom can ever corrupt it.
- Comparative analysis (gUFO / BFO / DOLCE / SUMO / gist) on philosophy, identity&rigidity, event modeling, social-object support, reasoning tractability, tooling. gUFO wins on dynamic type change (punning: a Company becoming a Buyer in a deal) and institutional reality; BFO is realist but weak on roles/phases; DOLCE strong but heavy in full FOL; SUMO intractable under OWL; gist minimal but logically weak.
- Architecture Impact: resolves OQ-011 and conflict C2. Feeds ADR-011 (upper ontology = gUFO + UFO-L) and the continuous-governance pipeline. Introduces belief-revision-based consolidation, which now sits alongside R7/R8's paraconsistent isolation — see new conflict C5.
- Confidence: Medium-High. gUFO, UFO-L, OntoClean, AGM/DL results, non-prioritized belief revision are all established peer-reviewed literature.
- Recommended Next: R8 (Entity Resolution) and R9 (Extraction) must implement the three governance gates; the belief-revision vs paraconsistency reconciliation (C5) is a live design question.
