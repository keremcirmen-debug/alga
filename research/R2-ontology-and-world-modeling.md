# Karar Zekası Sistemleri İçin Evrensel Bir Dünya Modelinin Teorik Ontolojik Temelleri

## Evrensel Dünya Modelinin Temsiliyet Altyapısı

Dünya modelleri, algısal girdileri anlamlandırarak rasyonel eylemlere dönüştüren karar zekası (Decision Intelligence) sistemlerinin en temel bileşenidir1. Geleneksel bilgi temsil yaklaşımları, verileri düz tablolar veya statik ilişkisel veri tabanları olarak modelleme eğilimindedir; oysa gerçek dünya, durmaksızın değişen, belirsiz ve çok boyutlu bir yapıya sahiptir2. Bu nedenle evrensel bir Dünya Modeli, fiziksel ve kurumsal dünyayı yalnızca satırlar ve birleşimler (joins) olarak değil, insanların dünyayı anlamlandırma biçimine uygun olarak nesneler, ilişkiler, nitelikler, olaylar ve eylemler bütünü olarak temsil etmelidir2. Karar zekasının en kritik gereksinimi, dinamik ve öngörülemeyen ortamlarda gerçek zamanlı simülasyonlar yürütebilmektir2. Bu dinamizmi yakalamak amacıyla, evrensel ontoloji dört katmanlı bir temsiliyet altyapısı üzerine inşa edilmektedir1.

| Katman Adı | Ontolojik İşlevi | Veri Karakteristiği | Teorik Temeli |
|---|---|---|---|
| İçerik Katmanı (Evidence Layer) | Kanıtların ve ham gözlemlerin değiştirilemez kaydı2. | Salt-eklenir (append-only), içerik-adreslemeli (content-addressed), silinemez dokümanlar2. | Kriptografik özetler, yönlü döngüsüz graflar (DAG)4. |
| Varlık Katmanı (Identity Layer) | Gerçek dünyadaki nesnelerin tekilleştirilmesi ve çözümlenmesi2. | Benzersiz kimlikler, taksonomik sınıflar, kalıcı özdeşlikler5. | Sınıflandırılmış modal mantık, denklik bağıntıları6. |
| Olgu Katmanı (Assertion Layer) | Çift zamanlı ve epistemik olarak nitelendirilmiş beyanlar2. | Zaman aralıkları, güven dereceleri ve köken verileri ile ilişkilendirilmiş iddialar8. | Çift zamanlı mantık, RDF 1.2 triple terimleri8. |
| Karar Katmanı (Cognitive Layer) | Tercihlerin, risk profillerinin ve karar izlerinin modellenmesi11. | Amaç hiyerarşileri, karar verme seremonileri bağlamında üretilen izler11. | Çoklu Varlıklı Bayesian Ağlar, Sübjektif Mantık14. |

İçerik Katmanı, e-postalar, çağrı kayıtları, web oturumları ve sensör telemetrileri gibi ham veri kaynaklarını asla düzenlemeden veya silmeden barındıran temel kanıt izidir2. Varlık Katmanı, bu içeriklerin bahsettiği kişi, kurum, yer ve ürün gibi somut veya soyut nesneleri tekilleştirerek özdeşlik çözümlemesi (identity resolution) gerçekleştirir2. Olgu Katmanı, varlıkların zaman içindeki durumlarına dair geçici iddiaları barındırır; bu katman statik ilişkiler yerine, her iddianın ne zaman geçerli olduğunu ve sistem tarafından ne zaman kaydedildiğini çift zamanlı (bitemporal) olarak takip eder2. Son olarak Karar Katmanı, sistemin otonom, yarı otonom veya tavsiye niteliğindeki işletim modlarını yöneten, karar vericilerin değer yargılarını, tercihlerini ve geçmiş karar izlerini saklayan bilişsel katmandır11. Bu katmanlı ontoloji, büyük dil modellerinin (LLM) bir trilyon satırlık düz veri tabanları yerine, doğrudan insanlar gibi akıl yürütebileceği yapılandırılmış, dil biçimli bir altlık üzerinde çalışmasına olanak tanır2.

## UFO-A Tabanlı Varlık ve Öznitelik Ontolojisi

Bir Dünya Modelinde varlığın (Entity) ne olduğunu tanımlamak, ontolojik tutarlılığın ilk adımıdır16. Bu modelde varlık, ontolojik düzeyde zaman içinde varlığını sürdüren, zamansal parçaları olmayan ve var olduğu her an bütünüyle mevcut olan bir Endurant (kalıcı varlık) olarak tanımlanır5. Söz konusu tasarım, felsefi mantık, bilişsel psikoloji ve dilbilim kuramlarının bir sentezi olan Birleşik Kurucu Ontoloji (UFO-A) mikroteorilerine dayanmaktadır5. UFO-A standartlarına göre, varlıklar ve onların sınıflandırıcıları olan evrenseller katılık (rigidity) ve kimlik (identity) ilkeleri üzerinden yapılandırılır5.

Katı evrenseller, bir varlığın özünü tanımlayan ve o varlığın tüm olası dünyalarda ve tüm yaşam döngüsü boyunca taşımak zorunda olduğu nitelikleri belirler5. Varlığın temel sınıflandırıcısı olan "Tür" (Kind), bu katı yapıyı temsil eder ve nesneye özgün kimlik koşullarını (identity conditions) sağlar; örneğin Person veya Organization birer türdür5. Türlerin katı özelleşmeleri olan alt türler (Subkinds) de aynı katılık özelliğine sahiptir5. Ancak karar zekasında nesnelerin dinamik durumlarını temsil etmek için katı olmayan evrensellere ihtiyaç duyulur5. Bunlar, içsel durum değişikliklerine bağlı olan Fazlar (Phases) ve ilişkisel bağlamlara bağlı olan Roller (Roles) olarak ikiye ayrılır5. Bir insanın yaşam döngüsündeki Adult veya Deceased durumları fazlara örnek teşkil ederken, iş dünyasındaki Employee veya Supplier sıfatları ancak başka bir kurumla girilen ilişki çerçevesinde var olabilen rolleri tanımlar5.

Varlıkların öznitelikleri, ontolojik olarak bağımsız nesneler değildir; varlık üzerinde taşınan ve ona bağımlı olan "Anlık Durumlar" (Moments) olarak modellenir5. Bu anlık durumlar üç sınıfta incelenir: doğrudan ölçülebilen Nitelikler (Qualities), varlığın belirli koşullar altında sergileyebileceği potansiyel davranışları belirleyen Eğilimler (Dispositions) ve doğrudan ölçülemeyen ancak kendi içsel yapısına sahip olan karmaşık zihinsel veya sosyal Durumlar (Modes)5. Bir nesnenin fiziksel boyutu bir nitelik, camın kırılganlığı bir eğilim, bir ajanın niyet veya taahhütleri ise bir durumdur5. Bir varlığın öz kimliği ile onun geçici fazlarının ve üstlendiği ilişkisel rollerinin ontolojik düzeyde ayrıştırılması, karar zekasında nesnelerin anlamsal olarak sürüklenmesini (semantic drift) önler ve sistemin çoklu bağlamlarda tutarlı akıl yürütmesini sağlar5.

## UFO-B Kurallarıyla Olay ve Durumsal Dönüşüm Dinamikleri

Karar verme süreci, dünyada meydana gelen değişimleri algılamayı ve gelecekteki olası durumları tahmin etmeyi gerektirir1. Bu dinamizmi yönetmek için ontolojide olay (Event), zaman içinde yayılan, zamansal parçalara (timeslices) sahip olan ve bütünüyle tek bir anda mevcut olamayan bir Perdurant (süreçsel varlık) olarak tanımlanır5. UFO-B kurallarına dayanarak tasarlanan olay ontolojisi, dünyadaki statik durumlar ile dinamik süreçler arasındaki köprüyü kurar6.

Olaylar, ontolojik düzeyde bağımsız varlıklar değildir; meydana gelebilmek için her zaman en az bir kalıcı varlığın katılımına (Participation) ihtiyaç duyarlar17. Bir ajanın bilinçli yönlendirmesiyle gerçekleşen olaylar eylem (Action) olarak sınıflandırılırken, doğa olayları veya fiziksel süreçler otonom olaylar olarak değerlendirilir5. Sistemik durum geçişleri ve nedensellik zinciri, olayların tetiklediği ve sonuçlandırdığı yapılar üzerinden kurgulanır19. Bu dinamik süreç şu ontolojik nedensellik döngüsüyle formüle edilir17:

Bu döngüye göre, bir sistemin içinde bulunduğu mevcut durum, o sistemdeki varlıkların saklı eğilimlerini aktifleştirir17. Aktif hale gelen bu eğilimler bir olayın patlak vermesine yol açar17. Gerçekleşen olay ise mevcut durumu dönüştürerek yepyeni bir durumsal gerçeklik meydana getirir17.

Olayların karmaşık yapıları parçalara bölünebilir (Event Mereology)6. Küresel bir tedarik zincirinde yaşanan tedarik kesintisi karmaşık bir olaydır; bu olay kendi içinde hammadde gecikmesi, liman grevi ve gümrük blokajı gibi birbirine zamansal ve nedensel olarak bağlı atomik olaylardan oluşur5. Karar Zekası Motoru, her olayı gerçek dünyada vuku bulduğu zaman aralığıyla (Valid Time) ilişkilendirerek geçmişin kronolojik ve nedensel analizini yapabilir8.

## Materyal İlişkiler ve Bağlamsal İlişkilendirme Katmanı

Dünya Modelinde nesneleri birbirine bağlayan ilişkiler, basit grafik veri tabanlarındaki gibi düz ve anlamsız çizgilerden ibaret olamaz2. Ontolojik temsil yeteneğini en üst düzeye çıkarmak için ilişkiler formal ve materyal olmak üzere iki ana sınıfta ele alınır5:

Formal İlişkiler: Doğrudan nesnelerin özniteliklerinden türeyen ve var olmak için aracı bir varlığa ihtiyaç duymayan ilişkilerdir5. Mekansal konum ilişkileri (insideOf), büyüklük karşılaştırmaları (greaterThan) ve taksonomik hiyerarşiler (subClassOf) bu sınıftadır5.

Materyal İlişkiler: Varlıkların kendi dışındaki faktörlerle kurduğu ve var olabilmesi için aracı bir nesnenin varlığını şart koşan ilişkilerdir5. Bu aracı nesneye ontolojide Relator (İlişkilendirici) adı verilir5. Relator'lar materyal ilişkilerin temel "doğrulayıcılarıdır" (truthmakers)5.

Örneğin, iki firma arasındaki ortaklık ilişkisi havada asılı duran bir bağ değildir; bir PartnershipAgreement (Relator) nesnesi sayesinde mevcuttur5. Bu sözleşme kendi başına bir varlıktır; imzalanma tarihi, geçerlilik süresi, tarafların birbirine karşı yükümlülükleri ve her iki tarafın üstlendiği roller bu Relator nesnesi üzerinde taşınır5. Relator ortadan kalktığında, materyal ilişki de otomatik olarak sonlanır5.

Bu bağlamda nitelik grafları (Property Graphs) ile RDF-star (RDF 1.2) mimarileri arasındaki fark önem kazanır23. Nitelik grafları ilişkilere sadece anahtar-değer çiftleri ekleyebilirken ve bu çiftler üzerinde standart mantıksal akıl yürütme motorları çalıştırılamazken; RDF-star yapısı, ilişkileri birinci sınıf anlamsal nesneler haline getirerek onlara kanıt, zaman ve güven öznitelikleri atamamıza izin verir23.

| Boyut | Nitelik Grafları (Property Graphs) | RDF-star (RDF 1.2) Altyapısı |
|---|---|---|
| Yapısal Temsil | Kenarlara (edges) bağlanan basit anahtar-değer çiftleri23. | Triple terimleri (triple terms) ve beyan düzeyinde reifikasyon10. |
| Mantıksal Çıkarım | Standart şemalardan bağımsız olduğu için anlamsal akıl yürütme yapılamaz23. | OWL ve DL mantık kurallarıyla tam uyumlu çıkarım motorları çalıştırılabilir9. |
| Derinlik Modellemesi | İlişkilerin üzerine yeni ilişkiler kurmak şema karmaşıklığı yaratır23. | İç içe geçmiş triple terimleri (nested triple terms) ile sınırsız katman desteği10. |

## Özdeşlik Çözümlemesi ve Epistemik Sınırlar

Açık dünya varsayımı (Open World Assumption) altında çalışan karar zekası sistemlerinde, farklı veri akışlarından gelen nesnelerin gerçek dünyada tek bir varlığa karşılık gelip gelmediğini belirlemek (Identity Resolution) en kritik zorluklardan biridir2. Klasik Semantik Web ontolojilerinde kullanılan owl:sameAs bağıntısı iki kaynağı koşulsuz olarak eşitler7. Ancak bu koşulsuz denklik, modal veya epistemik durumlar söz konusu olduğunda "Superman Paradoksu" olarak adlandırılan mantıksal çökmelere sebebiyet verir30. Eğer sistem ClarkKent ile Superman kaynaklarını unconditionally eşitlerse, bir ajanın "Clark Kent'in gözlük taktığına inandığı ancak Superman'in gözlük taktığına inanmadığı" yönündeki epistemik inanç dünyasını temsil etmesi imkansız hale gelir; çünkü mantıksal ikame kuralı gereği Superman de otomatik olarak gözlüklü ve mild-mannered bir muhabir haline gelecektir30.

Bu teorik engeli aşmak için evrensel Dünya Modeli, Bilişsel Dünyalar (Cognitive Worlds) adı verilen epistemik sınırlar ve bağlama duyarlı özdeşlik mekanizmaları kullanır30. Bilişsel dünyalar, kökeni ve gözlemcisi bakımından homojen olan, tutarlı inanç bölgeleridir30. Özdeşlik çözümleme işlemi, bu bilişsel dünyaların sınırları dahilinde bağlamsal ve geçici olarak işletilir30. İki farklı kaynağın eşitliği genel geçer bir sameAs yerine, belirli bir bilişsel dünya sınırları içinde geçerli olan bir denklik bağıntısı olarak ifade edilir7.

Varlık katmanındaki özdeşlik çözümleme süreci üç aşamalı bir süzgeç algoritması ile teorileştirilir4:

Yapısal Eşleme: Varlıkların kalıcı ve değiştirilemez niteliklerinin (örneğin vergi kimlik numaraları, biyometrik veriler veya fiziksel koordinatlar) karşılaştırılması5.

İlişkisel Eşleme: Varlıkların katıldığı materyal ilişkilerin (Relator), bu ilişkilerde üstlendikleri rollerin ve etkileşimde bulundukları diğer nesnelerin benzerliğinin analizi5.

Davranışsal Eşleme: Varlıkların zaman içindeki olaylara katılım geçmişleri ve durum geçişlerindeki tutarlılıkları ile sergiledikleri aktif eğilimlerin (Dispositions) örtüşme düzeyinin hesaplanması5.

Eşleme sonuçları, sistemde kesin bir evet-hayır kararı üretmek yerine, belirsizlik kütleleriyle nitelendirilmiş geçici hipotezler olarak kaydedilir ve yeni kanıtlar geldikçe dinamik olarak güncellenir4.

## Çift Zamanlılık ve Dallanan Zaman Modellemesi

Karar zekasının geriye dönük analizler yapabilmesi ve geleceğe yönelik simülasyonlar koşturabilmesi için zamanın tek boyutlu modellenmesi kesinlikle yetersizdir2. Tek boyutlu zaman modelleri, sistemin geçmişte neye inandığı bilgisini yok ederek geriye dönük düzeltmelerin (retroactive corrections) izlenebilirliğini ortadan kaldırır8. Bu problemi çözmek için evrensel Dünya Modeli, çift zamanlı (bitemporal) bir referans sistemine dayanır8:

Geçerlilik Zamanı (Valid Time - VT): Bir olgunun veya iddianın gerçek dünyada doğru olduğu zaman aralığıdır8.

İşlem Zamanı (Transaction Time - TT): Bir olgunun sistemin bellek tabanına kaydedildiği ve sistem tarafından inanılmaya başlandığı zaman aralığıdır8.

Çift zamanlı bir nesne  şu şekilde formalize edilmektedir8:

Burada  geçerlilik zaman aralığını,  ise işlem zaman aralığını temsil eder8. Bu sayede, örneğin bir tedarikçinin lisansının 1 Ocak'ta iptal edildiği gerçeği sisteme ancak 15 Mart'ta girilmişse, sistem 1 Şubat tarihinde kendisinin neye inandığını sorguladığında lisansı "geçerli" olarak görürken, bugün sorgulama yaptığında lisansın geriye dönük olarak 1 Ocak'tan itibaren "iptal edilmiş" olduğunu görebilir8. Bu durum, karar zekasında hatalı kararların kök neden analizini yapmak için zorunludur11.

Geleceğe yönelik simülasyon ve planlama boyutunda ise zaman, şimdiki andan () itibaren çoklu olası gelecek senaryolarına ayrılan dallanan bir yapıya (Branching Time) bürünür31. Geçmiş tekil, doğrusal ve kesin iken; gelecek, her biri farklı bir olasılık patikasına karşılık gelen ve bir ağaç yapısı oluşturan olası gelecek dillerinden meydana gelir31. Bu yapı, SNAP (zamandan bağımsız anlık varoluşlar) ile SPAN (zaman içinde yayılan süreçler) ontolojilerini bir araya getirerek dinamik bir spatiotemporal çerçeve sunar24.

## Belirsizliğin Sübjektif ve Olasılıksal Modellemesi

Karar verme ortamları her zaman eksik, gürültülü ve dolaylı verilerle doludur; bu durum belirsizliğin ontoloji düzeyinde birinci sınıf bir nesne olarak modellenmesini zorunlu kılar14. Belirsizlik teorik olarak ikiye ayrılır34:

Aleatorik Belirsizlik: Dünyanın doğasındaki fiziksel rastgeleselliği ve istatistiksel değişkenliği temsil eder35. Bu belirsizlik türü, PR-OWL ve Çoklu Varlıklı Bayesian Ağlar (MEBN) çerçevesinde olasılıksal teoriler (MTheories) ve mantıksal parçacıklar (MFrags) kullanılarak modellenir12.

Epistemik Belirsizlik: Bilgi eksikliğinden, kanıt yetersizliğinden veya cehaletten kaynaklanır34.

Epistemik belirsizliği en doğru şekilde yakalamak için ontolojiye Sübjektif Mantık (Subjective Logic) entegre edilmiştir34. Sübjektif Mantıkta, her bir olguya dair inanç derecesi, objektif bir olasılık değeri yerine belirli bir ajanın gözünden sübjektif bir görüş () olarak atanır34. Bir binomial sübjektif görüş şu parametrelerle tanımlanır34:

Bu formülde  inanç kütlesini (belief),  inançsızlık kütlesini (disbelief),  doğrudan cehaleti veya belirsizliği (uncertainty),  ise önsel olasılığı (base rate) temsil eder34. Bu parametreler şu kısıta tabidir34:

Söz konusu görüşün beklenen olasılık değeri () ise cehaletin önsel olasılıkla ağırlıklandırılması yoluyla hesaplanır34:

| Belirsizlik Boyutu | PR-OWL / MEBN Yaklaşımı | Sübjektif Mantık (Subjective Logic) |
|---|---|---|
| Temel Mantıksal Altyapı | Birinci dereceden olasılıksal mantık (Bayesyen Ağ genişletmesi)14. | Beta ve Dirichlet olasılık yoğunluk fonksiyonları cebiri36. |
| Epistemik Cehalet Temsili | Zor; cehalet genellikle üniform dağılımlarla simüle edilir14. | Doğrudan; belirsizlik kütlesi () cehaleti parametre olarak taşır34. |
| Hesaplama Maliyeti | Çıkarım işlemleri ağ büyüdükçe üstel olarak zorlaşır (NP-hard)37. | Cebirsel operatörler sayesinde son derece hızlı çıkarım yapılır36. |

## Çelişen Bilgilerin Parakonsistent Birlikte Varoluşu

Açık dünyada ve çok kaynaklı entegrasyon süreçlerinde, farklı bilgi kaynaklarının birbiriyle taban tabana çelişen iddialar ileri sürmesi kaçınılmazdır38. Klasik mantık sistemlerinde geçerli olan Patlama İlkesi (principle of explosion / ex falso quodlibet), sistemde tek bir çelişkinin var olması durumunda her türlü saçma önermenin mantıksal olarak doğru kabul edilmesine yol açar ve çıkarım motorunu çökertir41:

Bu durumun önüne geçmek için evrensel Dünya Modeli, çelişkileri tolere edebilen ve asgari tutarsız çıkarım (minimally inconsistent reasoning) yapabilen parakonsistent (tutarsızlığa toleranslı) mantık yapıları ile donatılmıştır41.

Ontolojinin mantıksal çekirdeği, Belnap-Dunn 4-Değerli Mantığı ile bunun bir uzantısı olan 6-Değerli Kanıt ve Gerçeklik Mantığı (LET) üzerine kurulmuştur41. Belnap-Dunn sisteminde her önerme dört olası doğruluk değerinden birini alır41:

Burada  doğrulanmış gerçekliği,  yanlışlığı,  her iki yönde de güçlü kanıtların bulunduğu çelişki durumunu (Both),  ise hiçbir kanıtın bulunmadığı cehalet durumunu (Neither) temsil eder41. LET sistemi ise bu dört değere ek olarak, çelişkinin bulunmadığı ve doğruluğu kesinleşmiş olan pozitif ve negatif güvenilir bilgiyi (classicality) simgeleyen iki ek değer ekleyerek altılı bir kafes yapısı oluşturur43.

Akıl yürütme sürecinde, birbiriyle çelişen iddialar geldiğinde sistem bunları yok etmek yerine çelişki bölgesini (Belnap kafesindeki  değerini) izole eder42. Bu izolasyon sayesinde, karar motorunun çelişki bulunmayan diğer alt graflarda rasyonel kararlar almaya devam etmesi sağlanır42. Yapay zeka hakemleri veya algılayıcı ajanlar, ikili değerlendirme (Bilateral Evaluation) çerçevesinde her iddiayı bağımsız doğrulama () ve bağımsız çürütme () sinyallerinden oluşan bir çift olarak raporlar; bu çiftler doğrudan parakonsistent ontolojik değerlere dönüştürülür41.

## Köken Temsili ve Beyan Düzeyinde Atıf Standartları

Karar zekasında bir olgunun sadece doğru olup olmadığı değil, o olgunun kaynağı, ne zaman beyan edildiği, hangi koşullar altında sisteme aktarıldığı ve bu beyanın arkasındaki rasyonel gerekçe de kararın doğrulanabilirliği için elzemdir11. Bu köken (Provenance) takibini sağlamak amacıyla ontoloji, RDF 1.2 standardının getirdiği gelişmiş reifikasyon ve triple terimleri (triple terms) altyapısını kullanır10.

Geleneksel RDF reifikasyonu anlamsal olarak hantal ve veri boyutu açısından verimsizdir23. RDF 1.2 ise nesne konumunda doğrudan başka bir ifadenin yer almasına izin veren triple terimlerini tanımlar10. Bu sayede, beyanın kendisi (iddia edilen olgu) ve bu beyana dair üst veriler ( provenance, zamanlama, inanç derecesi) birbirinden tamamen ayrıştırılır10. Beyan düzeyinde atıf işlemi, rdf:reifies predikatı kullanılarak bir reifier düğümü üzerinden gerçekleştirilir10:

Kod snippet'i

# Çekirdek iddianın triple terimi olarak reifiye edilmesi:beyan_1 rdf:reifies <<( :Tedarik_Zinciri_Yolu_1 :hasStatus :Blocked )>> .# Reifier düğümü üzerine doğrudan provenance ve sübjektif görüş eklenmesi:beyan_1 prov:wasAttributedTo :Uydusal_Gozlem_Sistemi_A ;          prov:generatedAtTime "2026-03-30T10:15:00Z"^^xsd:dateTime ;          ex:hasSubjectiveOpinion [              ex:belief 0.90 ;              ex:disbelief 0.05 ;              ex:uncertainty 0.05 ;              ex:baseRate 0.10          ] .

Bu yapı, nanopublikasyon (nanopublications) metodolojisiyle uyumludur30. Her bir bilgi paketi; iddianın kendisini barındıran beyan grafı (assertion), kaynağı ve güven derecesini barındıran köken grafı (provenance) ve bu paketin sisteme kaydedilme koşullarını barındıran yayın grafı (publication) olmak üzere üç ayrı adlandırılmış graf (named graph) olarak kapsüllenir26. Bu sayede karar zekası ajanları, kararların arkasındaki köken zincirini en uç noktaya kadar kesintisiz olarak takip edebilir ve açıklayabilir11.

## Kanıt Bağlantısı ve EBSL Dönüşümü

Karar zekasında "Yerleşik Gerçeklik" (Ground Truth), keyfi olarak atanmış olasılık değerleri veya sezgisel tahminler üzerine kurulamaz; her iddia mutlaka İçerik Katmanındaki somut kanıt belgelerine dayandırılmalıdır2. Kanıta Dayalı Sübjektif Mantık (EBSL) çerçevesinde, kanıtlar mutlak sayılar olarak sisteme dahil edilirken, bu kanıtlardan çıkarılan sübjektif görüşler göreceli inanç değerlerine dönüştürülür47.

Bir  önermesini destekleyen olumlu gözlemlerin (kanıtların) toplam miktarı , olumsuz gözlemlerin miktarı ise  olsun35. Bu ham kanıt vektörü , ontolojideki şu matematiksel dönüşüm bağıntısı ile sübjektif görüş parametrelerine () dönüştürülür35:

Burada , sistemdeki apriori belirsizlik kütlesini ve kanıt hassasiyetini belirleyen ağırlıktır (genellikle uniform apriori dağılım varsayımıyla  olarak kabul edilir)35.

Bu dönüşümün ontolojik önemi büyüktür:

+-----------------------------------------------------------+| Ham Kanıt Kayıtları (İçerik Katmanı)                      || Olumlu Kanıt Sayısı (r)  |  Olumsuz Kanıt Sayısı (s)      |+-----------------------------------------------------------+                             |                             | (EBSL Matematiksel Dönüşümü)                             v+-----------------------------------------------------------+| Sübjektif Görüş Parametreleri (Olgu Katmanı)             || İnanç (b)          | İnançsızlık (d)     | Belirsizlik (u) |+-----------------------------------------------------------+

Bu denklemlere göre, sisteme eklenen kanıt miktarı ne kadar azsa, belirsizlik kütlesi  o kadar büyüktür35. Belirsizlik kütlesinin tam olarak sıfıra inebilmesi (mutlak kesinlik) ancak sonsuz miktarda kanıtın () birikmesiyle mümkündür47. Bu durum, karar zekasının aşırı güven (overconfidence) tuzaklarına düşmesini engeller ve eksik veri durumunda otonom kararlar alırken rasyonel sınırlar içinde kalmasını güvence altına alır35.

## Güven Yayılımı ve Görüş Füzyonu Mekanizmaları

Karar zekasının karar zincirleri boyunca dolaylı bilgilere güvenebilmesi ve farklı kaynaklardan gelen bilgileri birleştirebilmesi için güven yayılımı (confidence propagation) ve görüş füzyonu (opinion fusion) mekanizmaları kullanılır36.

### Güven Yayılımı (Güven İskontosu)

Eğer  ajanı  ajanına güveniyorsa ve  ajanı bir  olgusu hakkında fikir beyan ediyorsa, 'nın  hakkındaki dolaylı görüşü iskontolama (discounting) işlemiyle hesaplanır35. Klasik Sübjektif Mantıktaki iskontolama operatörünün () kanıt uzayında tutarsız sonuçlar üretmesinden ötürü, evrensel Dünya Modeli Kanıta Dayalı Sübjektif Mantığın (EBSL) yeni iskontolama operatörünü () kullanır47:

Burada  fonksiyonu, 'nın 'ye duyduğu güven derecesini  aralığında bir skaler katsayıya (örneğin inanç derecesine  veya beklenen olasılığa ) dönüştürür47. Kanıt uzayındaki karşılığı ise son derece tutarlıdır:  ajanı tarafından sağlanan ham kanıtlar (), güven katsayısı  ile çarpılarak zayıflatılır ve 'nın inanç tabanına eklenir47:

### Görüş Füzyonu (Görüş Birleştirme)

Birden fazla bağımsız veya bağımlı kaynaktan gelen çelişik görüşlerin sentezlenmesi sürecinde, kaynakların epistemik ilişkilerine göre doğru füzyon kuralının seçilmesi gerekir49.

| Füzyon Türü | Ontolojik Varsayımı | Matematiksel Karakteristiği | Uygulama Alanı |
|---|---|---|---|
| Kümülatif Birleştirme (Cumulative Fusion - CBF) | Gözlemcilerin birbirlerinden tamamen bağımsız ve örtüşmeyen kanıt kümelerini değerlendirdiği varsayılır50. | Kanıtları toplar; birleştirilen görüş sayısı arttıkça belirsizlik () hızla azalır34. | Farklı bağımsız lojistik sensörlerin durum bildirimlerinin birleştirilmesi21. |
| Ortalama Birleştirme (Averaging Fusion - ABF) | Gözlemcilerin aynı kanıt kümesini değerlendirdiği veya kaynaklar arasında bağımlılık olduğu varsayılır50. | Görüşlerin ortalamasını alır; idempotenttir (aynı görüşler birleştiğinde sonuç değişmez)50. | Uzman analistlerin aynı pazar raporunu yorumlayarak ortak karara varması11. |
| Kısıtlı Birleştirme (Belief Constraint Fusion - BCF) | Kaynakların mutlak güvenilir olduğu ve çelişki durumunda taviz verilemeyeceği varsayılır50. | Çelişki durumunda uzlaşma aramaz; tamamen çelişen iki görüşün füzyonunu tanımsız kabul eder50. | Otonom güvenlik protokollerinin veya yasal kısıtların kesişim kümesinin bulunması13. |

## Sistemik Dinamikler ve Bütünleşik Akış

Bu raporda tasarlanan teorik Dünya Modeli ontolojisi, statik bir veri şemasından ziyade, kendi kendini güncelleyen dinamik bir bilişsel döngü olarak işlev görür1. Karar Zekası Motoru bünyesinde bu sistemik akış kesintisiz olarak şu adımlarla çalışır:

Kanıt Toplama: Çevreden gelen her türlü sinyal, döküman ve telemetri, İçerik Katmanına değiştirilemez ve salt-eklenir kriptografik kayıtlar olarak yazılır2.

Epistemik Nitelendirme: Ham kanıt miktarları (), EBSL dönüşüm formülleri kullanılarak sübjektif inanç ve belirsizlik kütlelerine dönüştürülür35.

Özdeşlik Çözümlemesi: Bilişsel dünyalar sınırları dahilinde yapısal, ilişkisel ve davranışsal süzgeçler çalıştırılarak nesneler tekilleştirilir; Superman paradoksunun oluşması engellenir4.

Olgu İlişkilendirmesi: Disambiguation işleminden geçmiş varlıklar arasındaki materyal ilişkiler, Relator nesneleri üzerinden ve RDF 1.2 triple terimleriyle reify edilerek Olgu Katmanına bitemporal olarak kaydedilir5.

Parakonsistent Akıl Yürütme: Eğer gelen bilgiler arasında çelişki varsa, Belnap-Dunn ve LET mantık kuralları devreye girerek tutarsızlığı asgari düzeyde tutar ve karar mekanizmasının kilitlenmesini önler41.

Simülasyon ve Gelecek Projeksiyonu: Karar katmanında, mevcut durumsal gerçeklik dallanan zaman yapısı üzerinden geleceğe doğru simüle edilir; alternatif kararların doğuracağı olası durumlar (situations) ve bunların tetikleyeceği yeni olaylar (events) analiz edilir3.

Karar Verme ve Geri Bildirim: En yüksek olasılıksal ve değersel faydayı sunan karar patikası seçilir, karar süreci ve insan onay izleri Karar Katmanına yazılır ve karar sonucunda meydana gelen gerçek dünya olayları tekrar İçerik Katmanına beslenerek döngü kapatılır2.

Bu bütünsel teorik ontoloji, karar zekası sistemlerinin sadece algısal düzeyde kalmayıp, karmaşık, değişken ve çelişkilerle dolu gerçek dünyayı computable (bilgisayarla hesaplanabilir) ve optimize edilebilir tutarlı bir sistem olarak haritalandırmasına olanak sağlar1.

#### Alıntılanan çalışmalar

Evolution of Large Model Technologies: World Models Drive Artificial Intelligence from Perception to Decision-Making (Invited) - ResearchGate, https://www.researchgate.net/publication/402118612_Evolution_of_Large_Model_Technologies_World_Models_Drive_Artificial_Intelligence_from_Perception_to_Decision-Making_Invited

The GTM Brain: Why the Next Trillion-Dollar Platform Will Own Decisions, Not Data - Warmly, https://www.warmly.ai/p/blog/gtm-brain-own-decisions

Decitron · Intelligent Decision Engine - Wenge AI, https://www.wenge.com/site/69c9202de4b03b4745b93856

WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation - arXiv, https://arxiv.org/html/2604.18478v1

Unified Foundational Ontology (UFO) - Nemo, https://dev.nemo.inf.ufes.br/seon/UFO.html

UFO: Unified Foundational Ontology - UFES, https://www.inf.ufes.br/~gguizzardi/Applied_Ontology__UFO__Unified_Foundational_Ontology.pdf

SODA Service-Oriented Ontology Development - ART Tor Vergata, https://art.torvergata.it/retrieve/e291c0d4-c4ec-cddb-e053-3a05fe0aa144/2012_SAOD_SODA%20A%20Service%20Oriented%20Data%20Acquisition%20Framework.pdf

Time Travel with the BiTemporal RDF Model - MDPI, https://www.mdpi.com/2227-7390/13/13/2109

GMEOW Ontology - Blackcat Informatics® Inc., https://blackcatinformatics.ca/gmeow/

RDF 1.2 Concepts and Abstract Data Model - W3C, https://www.w3.org/TR/rdf12-concepts/

Context Graphs in Industrial Operations: Different Stakes, Different Architecture | XMPro, https://xmpro.com/context-graphs-in-industrial-operations-different-stakes-different-architecture/

PR-OWL Decision: Toward Reusable Ontology Language for Decision Making under Uncertainty - CEUR-WS.org, https://ceur-ws.org/Vol-1788/STIDS_2016_T05_Matsumoto_etal.pdf

Life Sciences Intelligence Platform - Behavior Labs, https://www.behaviorlabs.ai/platform

PR-OWL Home, https://www.pr-owl.org/

Predictive Reasoning in Subjective Bayesian Networks Magdalena Ivanovska - NTNU, https://www.ntnu.no/ojs/index.php/nikt/article/view/5469/4942

A Unified Foundational Ontology and some Applications of it in Business Modeling, http://ftp.informatik.rwth-aachen.de/Publications/CEUR-WS/Vol-125/paper2.pdf

Using Events from UFO-B in an Ontology Collaborative Construction Environment - CEUR-WS.org, https://ceur-ws.org/Vol-938/ontobras-most2012_paper32.pdf

Probabilistic Ontology: Representation and Modeling Methodology - CGU Knowledge Base, https://basedeconhecimento.cgu.gov.br/bitstreams/776e14cf-9454-471c-9158-b15da40aaafd/download

A Temporal Web Ontology Language - tOWL, https://personal.eur.nl/frasincar/papers/SMC-PartB2012/smc-partb2012.pdf

A summary of UFO-B and its relations | Download Scientific Diagram - ResearchGate, https://www.researchgate.net/figure/A-summary-of-UFO-B-and-its-relations_fig2_334330316

Invibotech — Industrial AI & Digital Transformation, https://awesome-purpose-775206.framer.app/

Improving Temporal Knowledge Graph Reasoning with Hierarchical Semantic-Aware Contrastive Learning - AWS, https://ecmlpkdd-storage.s3.eu-central-1.amazonaws.com/preprints/2025/research/preprint_ecml_pkdd_2025_research_520.pdf

What Is RDF-star?| Graphwise Fundamentals, https://graphwise.ai/fundamentals/what-is-rdf-star/

Spatial and Temporal Knowledge Representation: Ontological Foundations, Semantic Web Standards - MDPI, https://www.mdpi.com/2079-9292/15/8/1590

Modelling temporal data in knowledge graphs: a systematic review protocol - PMC, https://pmc.ncbi.nlm.nih.gov/articles/PMC10907873/

What Is a RDF?| Graphwise Fundamentals, https://graphwise.ai/fundamentals/what-is-rdf/

Exploring reification syntax in RDF 1.2 Turtle - Semaku, https://semaku.com/post/rdf12-turtle-reification-syntax/

(PDF) Ontologies and Data Management: A Brief Survey - ResearchGate, https://www.researchgate.net/publication/343638918_Ontologies_and_Data_Management_A_Brief_Survey

Looking for Experts? What can Linked Data do for You? - CEUR-WS.org, https://ceur-ws.org/Vol-628/ldow2010_paper19.pdf

Provenance-Enhanced Statements in Knowledge Graphs - arXiv, https://arxiv.org/pdf/2606.15246

Temporal and real-time databases: a survey - Knowledge and Data Engineering, IEEE Transactions on, https://www.mgt.ncu.edu.tw/~ylchen/database/temporal-1.pdf

Time : A Multidimensional Concept - This is a self-archived version of an original article. This version may differ from the original in pagination and typographic, https://jyx.jyu.fi/bitstreams/f0558e8b-53b9-464a-8aa1-a2a2d95c0273/download

Introduction to Probabilistic Ontologies, https://rpenalozan.github.io/papers/Pena-RW20.pdf

Subjective logic - Grokipedia, https://grokipedia.com/page/Subjective_logic

PaTAS: A Parallel System for Trust Propagation in Neural Networks Using Subjective Logic, https://arxiv.org/html/2511.20586v1

Subjective logic - Wikipedia, https://en.wikipedia.org/wiki/Subjective_logic

Bayesian Deduction with Subjective Opinions, https://cdn.aaai.org/ocs/12867/12867-57573-1-PB.pdf

Audun Jøsang A Formalism for Reasoning Under Uncertainty - eBooks, https://content.e-bookshelf.de/media/reading/L-7822872-8782e9d792.pdf

Subjective Logic - Coefficient Giving, https://coefficientgiving.org/wp-content/uploads/Josang2013.pdf

Bayesian-knowledge driven ontologies: A framework for fusion of semantic knowledge under uncertainty and incompleteness - PMC, https://pmc.ncbi.nlm.nih.gov/articles/PMC10971756/

Sound and Complete Neurosymbolic Reasoning with LLM-Grounded Interpretations - arXiv, https://arxiv.org/html/2507.09751v3

Minimally inconsistent reasoning in Semantic Web - PMC - NIH, https://pmc.ncbi.nlm.nih.gov/articles/PMC5531629/

(PDF) From Belnap-Dunn four-valued logic to six-valued logics of evidence and truth *, https://www.researchgate.net/publication/373629780_From_Belnap-Dunn_four-valued_logic_to_six-valued_logics_of_evidence_and_truth

On six-valued logics of evidence and truth expanding Belnap-Dunn four-valued logic - arXiv, https://arxiv.org/abs/2209.12337

(PDF) Four imprints of Belnap's useful four-valued logic in computer science - ResearchGate, https://www.researchgate.net/publication/390213928_Four_imprints_of_Belnap's_useful_four-valued_logic_in_computer_science

RDF 1.2 N-Triples - W3C, https://www.w3.org/TR/rdf12-n-triples/

Evidence-based discounting rule in subjective logic - SciSpace, https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf

Evidence-Based Subjective Logic and Sybil-resistance - Applications - Ethereum Research, https://ethresear.ch/t/evidence-based-subjective-logic-and-sybil-resistance/5075

Fission of Opinions in Subjective Logic - UiO, https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2009-fusion.pdf

Categories of belief fusion - AWS, https://confcats_isif.s3.amazonaws.com/web-files/journals/entries/Categories%20of%20belief%20fusion.pdf

arXiv:0712.1182v1 [cs.AI] 7 Dec 2007, https://arxiv.org/pdf/0712.1182

The Framework and Practices of Digital Twin City - ResearchGate, https://www.researchgate.net/publication/362333243_The_Framework_and_Practices_of_Digital_Twin_City


====================================================================
PROJECT UPDATE (integration record — added 2026-07-22, Bible v0.2)
====================================================================
- Source: "Decision Intelligence Ontology Design.docx" (Turkish). Note: mathematical formulas were lost in text extraction; the original docx remains the formula reference.
- Executive Summary: A universal world-model ontology on four layers — Content/Evidence (append-only, content-addressed), Entity/Identity (UFO-A endurants, kinds/phases/roles, relators), Assertion (bitemporal, RDF 1.2 triple terms, subjective opinions), Decision/Cognitive (preferences, decision traces). Events per UFO-B; identity via cognitive-world-scoped equivalence (avoids the Superman paradox of owl:sameAs); uncertainty via Subjective Logic + EBSL; contradictions via paraconsistent Belnap-Dunn/LET logic; provenance via RDF 1.2 reification + nanopublications; belief fusion via CBF/ABF/BCF operators.
- Architecture Impact: The strongest single input to the Bible so far. Provisionally resolves OQ-001 (RDF 1.2/RDF-star over property graphs), OQ-002 (nanopublication-style evidence), OQ-003 (EBSL + fusion), OQ-005 (closed loop: decision outcomes feed back to the Content Layer).
- Changed Assumptions: the flat v0 pipeline is superseded by the 4-layer + cognitive-cycle model.
- Conflict Raised: R5 proposes a VSA/hypergraph substrate that is not obviously compatible with RDF-star — logged as OQ-010.
- Confidence: Medium-High for the conceptual model (UFO, bitemporality, subjective logic are established literature); Medium for the specific technology bet (RDF 1.2 tooling maturity unverified).
- Recommended Next: Phase 2 R6/R7 must produce a working formal spec and test RDF-star vs property-graph vs hybrid implementations against decision workloads.
