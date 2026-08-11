# **R38 — Doğrulanabilir Çıkarım ve Güven Altyapısı Mimarisi**

Karar Zekası Platformu'nun (Decision Intelligence Platform) operasyonel bütünlüğünü korumak ve sisteme güvenmeyen üçüncü tarafların bile platform çıktılarını mekanik olarak doğrulayabilmesini sağlamak amacıyla tasarlanan fiziksel altyapı katmanı, platformun sunduğu tüm "denetlenebilirlik" (auditability) ve "kanıt taşıma" (proof-carrying) iddialarını mimari bir niyet olmaktan çıkarıp matematiksel ve donanımsal bir gerçekliğe dönüştürür.  
Mevcut tasarım, önceki aşamalarda kesinleştirilmiş olan (settled) bitemporal veri modeli, korumalı tümdengelimsel omurga (warded deductive spine), vektör sembolik hızlandırıcı düzlemi ve karar katmanı kısıtlarıyla tam bir uyum içinde çalışacak şekilde yapılandırılmıştır. Bu kapsamda altyapı katmanı, "olasılıksallığı sarmalayan belirlenimcilik" (determinism wrapping probabilism) ve "yabancı hesaplama rejimleri için monoton kayıttan dışarıya projeksiyon" (project out of the monotone record) meta-örüntülerini donanım ve kriptografi düzeyinde fiziksel olarak gerçekleştirir.

## **Güven İddialarının Ayrıştırılması ve Doğrulama Eşlemesi**

Platformun doğruluk ve güven iddiaları, birbirini dışlayan ve her biri farklı bir hesaplama/kriptografi katmanına karşılık gelen dört ana boyutta ayrıştırılır. Bu iddiaların fiziksel olarak doğrulanabilmesi için belirlenen teknolojiler, işlem maliyetleri ve entegrasyon yöntemleri aşağıdaki tabloda yapılandırılmıştır:

| Güven İddiası Boyutu | Doğrulama Teknolojisi | Birincil Hesaplama Metriği (Prover/Üretici) | Doğrulama Gecikmesi / Maliyeti (Verifier) | Fiziksel Entegrasyon Modeli |
| :---- | :---- | :---- | :---- | :---- |
| **Mantıksal Çıkarım Doğruluğu** | Korumalı Chase (Warded Chase) Kanıt Ağaçları | Korumalı Datalog$^{+-}$ kurallarının yürütülmesi sırasında adım izlerinin (step traces) bellekte üretilmesi | $O(1)$ ağaç izi doğrulaması ($\< 1$ ms) | Akıl yürütme çekirdeği (Reasoning Kernel) içinde, sorgu yürütme anında in-process olarak doğrulanır. |
| **Envanter Değişmezliği** | Merkle-DAG \+ rdf-canon \+ Ed25519 Dijital İmzalar | Her işlem dalgası (delta transaction) için canonical RDF-star serileştirme ve imzalama | $O(\\log N)$ Merkle yol doğrulaması ve tekil imza kontrolü ($\< 100$ $\\mu$s) | Dağıtık düğümler arasında veri yayılımı (state gossip) ve CRDT birleştirme yollarında kesintisiz çalışır. |
| **Uzak Hesaplama Güvenilirliği** | zk-SNARK (Nova/SuperNova) ve Donanımsal TEE (Intel TDX / AMD SEV-SNP) | Nova katlama adımı başına $60\\text{--}140$ ms; TEE yürütme ek yükü ($1.05\\times\\text{--}1.2\\times$) | zk-SNARK doğrulaması: \~406 ns; TEE uzaktan onaylama (attestation): $10\\text{--}50$ ms | Ağır matematiksel çözücüler ve nedensel projeksiyonlar için GPU/ASIC kanıtlayıcı düğümlerine offload edilir. |
| **Olasılıksal Sınır Güvenliği** | Kanıt Taşıyan İddia Adaptörleri (PCAA/CAVA) | Sıfır LLM çağrısı; belirlenimci SHACL/TBox sınırlarının kontrolü | $O(1)$ belirlenimci ayrıştırıcı yürütümü ($\< 10$ $\\mu$s) | Probabilistik organların platform sınırına bağlandığı API uçlarında ve geçitlerde (gate) anlık uygulanır. |

## **Kriptografik Doğrulanabilir Hesaplama ve Sıfır Bilgi Sınırı**

Platformun en önemli fiziksel gereksinimi, yüksek frekanslı veri akışları (high-frequency delta appends) altında veri geçmişinin ve soykütüğünün (state lineage) üçüncü taraflarca kriptografik olarak doğrulanabilmesidir. Klasik sıfır bilgi kanıt sistemleri (örneğin Groth16 veya PLONK), her veri ekleme adımında saniyeler hatta dakikalar süren kanıt üretim süreleri nedeniyle bu gereksinimi doğrudan karşılayamaz.

### **Rekürsif Özetleme Darboğazı (OQ-042)**

Sıfır bilgi devrelerinde (ZK circuits) rekürsif durum geçişlerini doğrulamak, geleneksel kriptografik özet fonksiyonlarının devre içi temsillerinin yüksek kısıt (constraint) karmaşıklığı nedeniyle aşırı maliyetlidir. Standart SHA-256 ve Keccak-256 fonksiyonları, doğrusal olmayan bit düzeyinde işlemler gerçekleştirdikleri için aritmetik alanlar üzerinde devasa devre boyutlarına yol açar:  
$$\\text{Kısıt}\_{\\text{SHA-256}} \\approx 25.000 \\quad \\text{ve} \\quad \\text{Kısıt}\_{\\text{Keccak-256}} \\approx 150.000 \\quad \\text{(blok başına) \[cite: 11\]}$$  
Buna karşın, ZK dostu (SNARK-friendly) Poseidon özet fonksiyonu, Hades tasarım stratejisini kullanarak kısıt maliyetini permütasyon başına $\\approx 287\\text{--}412$ aralığına indirger. Ancak, Poseidon'un x86/ARM işlemciler üzerindeki yerel (native) düz metin hesaplama performansı oldukça düşüktür; bu durum kanıt gerektirmeyen standart veritabanı indeksleme ve Merkle-DAG tarama işlemlerini ciddi şekilde yavaşlatır.  
Bu iki alanlı (dual-domain) performans açmazını çözmek için platform, **Reinforced Concrete** özet fonksiyonunu entegre eder. USENIX Security 2021'de Grassi ve arkadaşları tarafından sunulan bu mimari, asal alanları kompakt kovalara (compact buckets) ayıran özgün yapısıyla, ZK devresi içindeki düşük kısıt avantajını korurken yerel x86/ARM düz metin hesaplamalarında Poseidon'a kıyasla 15 kata kadar daha hızlı çalışır.

| Özet (Hash) Fonksiyonu | Yerel x86/ARM Hızı | ZK Devre Kısıt Maliyeti (Blok Başına) | Birincil Sınırlılık / Arıza Modu |
| :---- | :---- | :---- | :---- |
| **SHA-256** | Donanımsal komut setleriyle optimize ($\< 1$ $\\mu$s) | $\\approx 25.000$ kısıt | Rekürsif SNARK zincirlerinde devre kısıt patlaması. |
| **Keccak-256** | Çok hızlı ($\< 2$ $\\mu$s) | $\\approx 150.000$ kısıt | Rekürsif doğrulamada kullanılmasını engelleyecek seviyede yüksek kanıt oluşturma süresi. |
| **Poseidon** | Çok yavaş (\~100 $\\mu$s) | $\\approx 287\\text{--}412$ kısıt | Devre dışı yerel veritabanı indekslemesinde ve DAG dolaşımında sistem genelinde yavaşlama. |
| **Reinforced Concrete** | Hızlı (\~6--8 $\\mu$s) | $\\approx 350\\text{--}450$ kısıt | Görece yeni bir standart olması; farklı asal alanlarda geniş kapsamlı kriptanaliz ihtiyacı. |

### **Katlama Şemaları ve Nova Entegrasyon Performansı**

Yüksek frekanslı işlemleri doğrulanabilir kılmak adına, her geçişte tam bir SNARK kanıtlayıcı devresi koşturmak yerine, durum geçişlerini biriktiren (accumulator) katlama şemaları (Folding Schemes) entegre edilmiştir. Kothapalli ve Setty tarafından geliştirilen **Nova** ve **SuperNova** mimarileri, Relaxed R1CS (Rank-1 Constraint System) örneklerini tek bir örnekte birleştirerek rekürsif kanıt yükünü neredeyse tamamen ortadan kaldırır.  
Matematiksel olarak, Relaxed R1CS yapısı şu şekilde ifade edilir:  
$$A w \\circ B w \= u C w \+ E$$  
Burada $A, B, C$ kısıt matrislerini, $w$ tanık (witness) vektörünü, $u \\in \\mathbb{F}$ bir ölçeklendirme faktörünü ve $E$ katlama sırasındaki çapraz terimlerin birikimini takip eden hata (error) vektörünü temsil eder. İki farklı Relaxed R1CS adımı, Fiat-Shamir sezgiseli üzerinden üretilen rastgele bir $r \\in \\mathbb{F}$ sınamasıyla tek bir adımda katlanır:  
$$E' \= E\_1 \+ r T \+ r^2 E\_2$$  
$$u' \= u\_1 \+ r u\_2$$  
$$w' \= w\_1 \+ r w\_2$$  
Burada $T$, katlama işlemi sırasında oluşan çapraz terimlerin taahhüdünü (commitment) ifade eder. Nova, her adımda sadece devre boyutuyla orantılı 2 adet çoklu skaler çarpım (MSM) işlemi gerektirdiğinden, adım başına kanıt süresi tüketici sınıfı donanımlarda $60\\text{--}140$ milisaniyeye kadar düşer.

| Metrik / Parametre | Nova Modu (Üretim / Production) | Taahhüt Modu (Geliştirme / Dev) |
| :---- | :---- | :---- |
| **Kurulum Süresi (Setup Time)** | $\\approx 1.46$ saniye | $\\approx 93$ milisaniye |
| **Adım Başına Kanıt Süresi** | $60\\text{--}140$ milisaniye | $\\approx 240$ mikrosaniye |
| **Nihai Kanıt Üretim Süresi** | $\\approx 1.96$ saniye | $\\approx 4$ mikrosaniye |
| **Doğrulama Süresi (Verification)** | $\\approx 406$ nanosaniye | $\\approx 346$ nanosaniye |
| **Kanıt Boyutu (Proof Size)** | $\\approx 10$ KB | $32$ bayt |
| **Sıfır Bilgi Özelliği (Zero-Knowledge)** | Evet | Hayır |

### **Çift Katmanlı Hibrit Epok zk-SNARK Mimarisi**

Nova'nın sunduğu yüksek performansa rağmen, saniyede 1.000'den fazla işlemin aktığı kurumsal veri envanterlerinde, her tekil delta eklemesinde anlık SNARK kanıtı üretmek işlemci darboğazı yaratır. Bu nedenle sistem, **Çift Katmanlı Hibrit Epok zk-SNARK Mimarisi** üzerinde çalışacak şekilde yapılandırılmıştır:

1. **Sıcak Yol (Anlık/Dağıtık Katman)**: Yeni durum güncellemeleri, Kanıt Taşıyan CRDT'ler (Proof-Carrying CRDTs) aracılığıyla lock-free bir şekilde sisteme kabul edilir ve ağdaki diğer düğümlere dağıtılır. Düğümler, gelen güncellemelerin geçerliliğini yerel olarak in-memory çalışan PCAA/CAVA kurallarıyla milisaniyeler düzeyinde denetler.  
2. **Soğuk Yol (Asenkron Kanıt Derleme Katmanı)**: Belirlenen işlem sınırlarında (örneğin her $10.000$ işlemde bir veya her 10 saniyelik epokta) bir asenkron kanıtlayıcı (background prover), birikmiş işlem geçmişini bir **Reckle Ağacı** (Reckle Tree) yapısında birleştirir. Rekürsif SNARK ve Merkle ağacı yapısını birleştiren Reckle Ağaçları, verilerde bir güncelleme olduğunda kanıtın tüm zinciri baştan koşturmadan $O(\\log N)$ sürede dinamik olarak güncellenmesini sağlar. Bu sayede epok sonlarında tek bir kompakt $10$ KB boyutunda Nova kanıtı üretilerek bitemporal ledger'a kalıcı olarak mühürlenir.

## **Güvenilir Çalıştırma Ortamları (TEE) ve Uzaktan Onaylama**

Kriptografik sıfır bilgi kanıtlarının üretim yükünün pratik sınırları aştığı durumlarda—özellikle korumalı tümdengelimsel omurganın (Warded Datalog$^{+-}$, SHACL kısıtları ve DatalogMTL ile DRedMTL artımsal görünüm bakımı) yürütülmesinde—platform donanımsal olarak izole edilmiş **Güvenilir Çalıştırma Ortamlarını (Trusted Execution Environments \- TEE'ler)** devreye alır. Intel SGX/TDX veya AMD SEV-SNP sınıfı donanımlar, belirlenimci akıl yürütme motorunu ana bilgisayardaki diğer işlemlerden ve hatta işletim sisteminden tamamen soyutlar.

### **Uzaktan Onaylama (Remote Attestation) ve Güven Sınırları**

TEE kullanımı platforma şu temel güvenlik güvencelerini kazandırır:

* **Yürütüm Bütünlüğü (Execution Integrity)**: Ana bilgisayar veya hipervizör, DRedMTL motorunun durum geçiş kurallarını ve özyinelemeli temporal mantık adımlarını manipüle edemez. Yürütülen tüm mantıksal çıkarımlar, tam olarak Datalog kurallarına uygun şekilde gerçekleşir.  
* **Uzaktan Onaylanabilirlik**: TEE işlemcisi, enklav içinde yüklenen yazılımın kriptografik özetini ($\\text{MRENCLAVE}$) ve donanım yalıtım durumunu imzalayarak bir uzaktan onaylama raporu üretir. Bu rapor, sisteme güvenmeyen dış istemcilere, akıl yürütme motorunun yetkisiz müdahalelerden uzak ve orijinal kod tabanıyla çalıştığını kanıtlar.

Ancak TEE'ler mutlak bir güvenlik garantisi sunmaz ve şu kısıtlarla yönetilmelidir:

* **Donanımsal Yan Kanallar**: Spectre, Meltdown ve L1 Terminal Fault (L1TF) gibi mikro-mimari yan kanal saldırıları, bellek erişim sürelerini analiz ederek enklav içindeki verileri sızdırabilir. Platform, bu riskleri en aza indirmek için sabit zamanlı (constant-time) arama algoritmaları ve bellek erişim modelleri kullanır.  
* **Güven Kökü Bağımlılığı (Trust-Root Caveats)**: Uzaktan onaylama doğrulaması nihai olarak işlemci üreticisinin (Intel/AMD) özel imza anahtarlarına ve sertifika altyapısına dayanır.

### **Sıfır Ağ Erişimi (Zero-Network-Call) Attestasyonu**

Spike S7 ve S7b çalışmalarında tespit edilen en büyük zafiyet, belirlenimci sertifika kontrol mekanizmalarının dış dünyaya sızıntı yapabilme veya ağ üzerinden manipüle edilebilme ihtimalidir. Bu durum, belirlenimci omurganın güvenilirliğini doğrudan zedeler.  
Altyapı katmanı bu sorunu donanım düzeyinde çözer. TEE enklavı başlatılırken, enklavın sanal soket (vsock) ve fiziksel ağ arayüzleri donanımsal olarak tamamen devre dışı bırakılır. Üretilen uzaktan onaylama raporu, enklavın dış ağ bağlantısının fiziksel olarak kesildiğini doğrulayan şu kısıtı içerir:  
$$\\text{Isolation\\\_Enforced} \= \\text{True} \\quad \\wedge \\quad \\text{Network\\\_Adapters\\\_Mapped} \= \\text{False}$$  
Bu sayede platform, "sertifika kontrol mekanizmasının hiçbir harici ağ çağrısı yapmadan yerel olarak çalıştığını" ve S7'de yazılımsal olarak uygulanan spine\_lock güvencesinin donanım seviyesinde mühürlendiğini dış taraflara matematiksel olarak garanti eder.

## **Olasılıksal Organların Doğrulanması ve Model Sabitleme**

Yapay sinir ağları ve büyük dil modelleri (LLM) gibi olasılıksal çevre organların doğrudan doğrulanması matematiksel olarak imkansızdır. Bu nedenle, doğrulanabilirlik iddiası organın içsel mantığına değil, **organın platformla olan etkileşim sınırına (gate)** ve **durum kaydına (ledger)** uygulanır.

### **Model Kimliği, Parametre Sabitleme ve Soykütüğü**

Bir olasılıksal organ bir karar önerisi sunduğunda, bu öneri monoton envantere yazılmadan önce, ilgili kararı üreten tüm çalışma ortamı parametreleriyle birlikte mühürlenir. Bu kapsamda her organ çıktısı, envantere şu meta-veri setiyle birlikte kaydedilir:

* **Ağırlık Kodlarının Kriptografik Özeti (Model Weights Hash)**: Kullanılan modelin parametrelerinin tam SHA-256 özeti.  
* **Sistem Talimatı Özeti (System Prompt Hash)**: Modele verilen yönlendirmenin tam metin özeti.  
* **Çıkarım Parametreleri**: Sıcaklık ($T \= 0.0$), rassallık tohumu (seed), top\_p ve maksimum jeton kısıtları.  
* **PCAA Doğrulama Sertifikası**: Çıktının belirlenimci SHACL ve C5 kurallarını ihlal etmediğini gösteren, sıfır LLM çağrısıyla çalışan sertifika.

Bu sayede, bir üçüncü taraf denetçi, yıllar sonra bile kararın alındığı andaki tüm olasılıksal parametreleri geriye dönük olarak denetleyebilir.

### **GPU Rassallığı ve Stokastik Çözümleme Tutarlılığı**

Modeller $T \= 0$ (greedy decoding) ile çalıştırılsa bile, modern GPU ve TPU mimarilerindeki paralel matris çarpım kütüphaneleri tam belirlenimci (deterministic) bir çıktıyı garanti etmez. Floating-point (kayan nokta) aritmetiğindeki toplama işleminin birleşme özelliği (associative property) IEEE 754 standardına göre tam olarak korunmaz:  
$$(a \+ b) \+ c \\neq a \+ (b \+ c)$$  
Büyük paralel işlemcilerde, iş parçacıklarının (threads) donanımsal zamanlama sırası dinamik olarak değiştiğinden, çok küçük yuvarlama farkları birikir ve softmax katmanındaki logit değerlerinde mikro düzeyde oynamalara neden olur. Birbirine çok yakın olasılıktaki iki kelime sınırında, bu mikro farklar farklı bir jetonun seçilmesine (token divergence) yol açarak çıktının tamamen sapmasına neden olabilir.  
Bu donanımsal rassallığı engellemek için altyapı katmanı üç zorunlu önlem uygular:

1. **Donanımsal Belirlenimcilik Bayrakları**: GPU çalışma alanında CUBLAS\_WORKSPACE\_CONFIG=:4096:8 gibi parametreler zorunlu kılınarak atomik olmayan işlemler tamamen engellenir ve %5-15 oranında performans kaybı göze alınarak byte-identical logit kararlılığı sağlanır.  
2. **Konteyner Tabanlı Yerel Yürütüm**: Kritik karar adımları, dış sağlayıcıların (API) kontrol edilemeyen bulut altyapıları yerine, platformun kendi denetimindeki sabit sürücü ve kütüphane sürümlerine sahip izole TEE enklavlarında koşturulur.  
3. **Çoklu Bölge Konsensüsü (Consensus Voting)**: Harici bulut modellerinin kullanılması zorunlu olduğunda, aynı girdi üç farklı bağımsız erişim noktasına gönderilir ve üretilen jeton dizileri üzerinde bir fikir birliği (voting) protokolü işletilerek nihai kanonik çıktı belirlenir.

### **Üçüncü Taraf Model Amortismanı ve Kayıt Devamlılığı**

Proje sürecinde harici bir üçüncü taraf model kimliğinin aniden yayından kaldırılması veya değiştirilmesi riskine karşı, platform yerel bir **Model Taklit Katmanı (Model Emulation Layer)** barındırır. Bir model harici olarak kullanılamaz hale geldiğinde, ledger üzerindeki geçmiş kararların denetlenebilirliğini korumak amacıyla, arşivlenmiş model parametreleri açık kaynaklı eşdeğer ağırlıklar üzerinden yerel konteynerlerde emüle edilerek denetim süreçlerinin kesintisiz çalışması sağlanır.

## **Federe ve Kurumlar Arası Güven ile Geri Alma Semantiği**

Platform, ortak bir fiziksel altyapıyı paylaşmayan, birbirine güvenmeyen bağımsız kurumların federe bir ağ üzerinde veri ve karar alışverişi yapabilmesini sağlar.

### **Dağıtık Durum Birleştirme ve Kanıt Taşıyan CRDT'ler**

Federe ağ üzerindeki düğümler, durum güncellemelerini anlık olarak koordine etmek için **Kanıt Taşıyan CRDT'ler (Proof-Carrying CRDTs)** kullanır. Her replica, ürettiği delta durum güncellemesini bir **HashDAG** yapısına bağlar ve güncellemenin platformun tutarlılık kurallarına uygun olduğunu ispatlayan sıfır bilgi kanıtını delta paketine ekler.  
                    \[Yerel Düğüm Durumu (Yarı-Latis Noktası A)\]  
                                        |  
                                        v  
                            \[Uzak Güncelleme B Alındı\]  
                                        |  
                                        v  
                         \[B'nin Taşıdığı Kanıtı Doğrula\]  
                                   /         \\  
                         Geçerli  /           \\  Geçersiz (Byzantine)  
                                 /             \\  
                                v               v  
                 \[En Küçük Üst Sınırı Hesapla\]  \[Güncellemeyi Reddet\]  
                     Durum C \= A  B             \[Düğümü Kara Listeye Al\]  
                                |  
                                v  
                   \[Durum Geçişini Kaydet\] \[cite: 25\]

Bu sayede, ağdaki hiçbir katılımcı diğerinin tüm geçmiş verilerini görmek zorunda kalmadan, sadece gelen güncellemenin matematiksel olarak doğru olduğunu doğrular ve lock-free bir şekilde kendi yerel durumunu birleştirir (merge).

### **Monoton ve Sadece-Ekleme Yapılan Ledger Üzerinde Geri Alma (Revocation) Semantiği**

Platformun temel kuralı olan "kesin monotonluk ve sadece-ekleme" (strictly monotone and append-only) prensibi gereği, ledger üzerine yazılan hiçbir veri fiziksel olarak silinemez veya mutasyona uğratılamaz. Bu durum, **"Daha önce geçerli kabul edilen ve envantere işlenen bir sertifika veya iddia, silinmeden nasıl geçersiz kılınabilir?"** sorusunu doğurur.  
Platform bu problemi iki katmanlı bir geri alma mimarisiyle çözer:

#### **1\. İki Zamanlı (Bitemporal) Kapatma**

Bir iddianın geri alınması, envanterden fiziksel olarak silinmesini gerektirmez. İki zamanlı (bitemporal) RDF-star veri modelinde, her iddianın gerçek dünyadaki geçerliliğini gösteren Geçerlilik Zamanı ($VT$) ve sisteme kaydedildiği aralığı gösteren İşlem Zamanı ($TT$) bulunur.  
Bir iddia geri alındığında, envantere yeni bir güncelleme kaydı (delta) eklenir. Bu kayıt, önceki iddianın İşlem Zamanı ($TT$) üst sınırını güncel işlem anıyla kapatır:  
$$\\text{Eski\\\_İddia} \\implies TT \= \[t\_0, t\_{\\text{revocation}})$$  
Yeni geçerli durum ise aynı çıpa (anchor) altına yeni bir delta olarak eklenir. Tarihsel denetim sorguları sistemin geçmişteki durumunu tam doğrulukla yeniden inşa edebilirken, güncel durum sorguları işlem zamanı kapatılmış olan geçersiz iddiaları otomatik olarak eler.

#### **2\. Dinamik Kriptografik Akümülatörler ile Üye Olmama Kanıtları**

Geri alınmış iddiaları, tüm ledger geçmişini baştan sona dolaşmadan üçüncü taraflara hızlıca ispatlamak için çift doğrusal eşleme tabanlı (bilinear pairing) **Dinamik Kriptografik Akümülatörler** kullanılır.  
Aktif ve geçerli tüm iddiaların kriptografik özetlerinden oluşan set $S \= \\{a\_1, a\_2, \\dots, a\_n\\}$ olsun. Akümülatör değeri $V$, bu setin tek bir grup elemanı üzerindeki matematiksel birleşimidir:  
$$V \= g^{\\prod\_{i=1}^{n} (a\_i \+ \\gamma)}$$  
Burada $g \\in G\_1$ bir jeneratör ve $\\gamma$ ise güvenilir doğrulayıcılar tarafından yönetilen gizli bir parametredir. Bir iddianın ($a\_x$) hala geçerli olduğunu (geri alınmadığını) kanıtlamak için, akümülatör içindeki varlığını gösteren bir üyelik tanığı (membership witness) $\\pi\_x$ üretilir:  
$$\\pi\_x \= g^{\\prod\_{i \\neq x} (a\_i \+ \\gamma)}$$  
Doğrulayıcı, tek bir eşleme işlemiyle iddianın akümülatörde olduğunu doğrular:  
$$e(\\pi\_x, g^{a\_x} \\cdot g^{\\gamma}) \== e(V, g)$$  
Eğer $a\_x$ iddiası geri alınırsa, yetkili doğrulayıcılar akümülatör değerini günceller:  
$$V\_{\\text{yeni}} \= V^{\\frac{1}{a\_x \+ \\gamma}}$$  
Bu adımdan sonra, geri alınan iddia için geçerli bir üyelik tanığı oluşturulması matematiksel olarak imkansız hale gelir. Diğer tüm geçerli iddiaların tanıkları ise **Reckle Ağacı** güncelleme algoritmaları sayesinde tüm ağacı baştan hesaplamaya gerek kalmadan $O(\\log N)$ sürede yeni akümülatör değerine göre güncellenir.

# **PROJE GÜNCELLEMESİ (PROJECT UPDATE)**

### **1\. Temel Kararlar ve Gerekçeleri**

* **Karar 1: Çift Katmanlı Hibrit Epok zk-SNARK Yapısına Geçiş.**  
  * *Gerekçe*: Spike S1 ve S4 deneysel sonuçları, büyük veri setlerinde ve geniş projeksiyon alanlarında her tekil işlem için anlık sıfır bilgi kanıtı üretmenin donanımsal olarak imkansız olduğunu göstermiştir. Sıcak yolda Kanıt Taşıyan CRDT'ler ile lock-free dağıtık mutasyon yürütülürken, soğuk yolda epok bazında Reckle Ağaçları kullanılarak kanıtların arka planda katlanması en optimum performans-güvenlik dengesini sağlar.  
* **Karar 2: Devre İçi Özetlemede "Reinforced Concrete" Kullanımı.**  
  * *Gerekçe*: Standart özet fonksiyonlarının ZK kısıt maliyeti çok yüksek, Poseidon'un ise yerel x86 hızı çok düşüktür. Reinforced Concrete, her iki dünyada da yüksek performans göstererek veritabanı indekslemesini aksatmadan sıfır bilgi kanıtı üretilmesine imkan tanır.  
* **Karar 3: Belirlenimci Omurganın Donanımsal TEE İçinde Koşturulması.**  
  * *Gerekçe*: Korumalı Datalog$^{+-}$ kurallarının ve DRedMTL temporal mantık motorunun bütünlüğü, sistem yöneticilerinin bile müdahale edemeyeceği donanımsal bir güven alanı gerektirir. TEE, ağ izolasyonunu donanım seviyesinde zorunlu kılarak yan bilgi sızıntılarını tamamen engeller.  
* **Karar 4: Bitemporal Kapatma ve Dinamik Akümülatör Entegrasyonu.**  
  * *Gerekçe*: Platformun sadece-ekleme yapılan monoton yapısı nedeniyle veri silme yapılamaz. Geri alma işlemlerinin bitemporal işlem zamanı güncellemeleriyle modellenmesi ve akümülatör üye olmama kanıtlarıyla anlık olarak doğrulanması, monotonluk prensibini korumanın tek geçerli yoludur.

### **2\. Settled Substrate ve Deneysel Bulgularla Çelişkiler ile Çözümleri**

* **S7/S7b Sertifika Yetersizliği Çelişkisi**: Spike S7 sonuçları, belirlenimci C1-C5 kurallarının semantik yakın kelimelerde ("invested in" \-\> "partnered\_with") ve layer boundary ihlallerinde yanlış kabul (false-accept) ürettiğini kanıtlamıştır.  
  * *Çözüm ve Sınır*: Altyapı katmanı olarak, bu açığı kapatmak için ek LLM çağrıları yapmayı kesinlikle reddediyoruz; çünkü bu durum ADR-037 ile güvenceye alınan "0-call" (sıfır LLM çağrısı) kuralını doğrudan ihlal eder. Çözüm, semantik kuralların ve sözlük genişletmelerinin daha sıkı tanımlanması için R39 (Semantik Katman) çalışmasına devredilmiştir. Altyapımız, R39'dan gelen doğrulama kurallarının TEE içinde, tamamen yalıtılmış ve ağ bağlantısı donanımsal olarak kesilmiş bir biçimde sızıntısız yürütülmesini garanti etmekle sınırlıdır.  
* **S4 Büyük Nedensel Projeksiyon Boyutları Çelişkisi**: Nedensel projeksiyonların "birkaç yüz düğüm" yerine tüm grafiğin %50'sine ulaşması, her karşıolgusal analizde tüm alt grafiğin kopyalanması ve harici bir çözücüye aktarılması sırasında ciddi ağ ve serileştirme darboğazı yaratır.  
  * *Çözüm*: Projeksiyonlar harici bir ağ katmanına gönderilmez. Doğrudan platformun ana bellek alanındaki geçici (transient) TEE korumalı bellek bölgelerinde materialize edilir ve bellek içi işaretçilerle çözücülere sunulur.

### **3\. Yeni Açılan Sorular (New Open Questions)**

* **OQ-074**: Derin öğrenme çıkarım iş yükleri (olasılıksal organlar) ile Nova/SuperNova sıfır bilgi kanıtlayıcı motorlarının aynı GPU donanım kaynaklarını paylaşması durumunda oluşacak işlemci zamanlama (scheduling) çakışmaları ve bellek yetersizliği darboğazları nasıl çözülecektir?  
* **OQ-075**: DRedMTL temporal mantık motorunun özyinelemeli çıkarımları sırasında ortaya çıkan büyük boyutlu bellek sayfalarının, TEE şifreli bellek sınırını (Encrypted Page Cache) aşması durumunda oluşacak donanımsal sayfalama (paging) gecikmeleri nasıl minimize edilecektir?  
* **OQ-076**: Dinamik kriptografik akümülatörlerin gizli parametresinin ($\\gamma$) federe yapıda merkeziyetsiz eş zamanlı yönetimi için gereken eş zamanlı güvenli hesaplama (Multi-Party Computation) protokolünün ağ gecikmesi üst sınırı nedir?

### **4\. Önerilen ADR Girişleri (Proposed ADR Entries)**

* **ADR-071: Çift Katmanlı Epok Tabanlı Kriptografik Lineage Doğrulaması**  
  * *Karar*: Yüksek frekanslı mutasyonlar Kanıt Taşıyan CRDT'ler ile lock-free işlenirken, kalıcı kanıt üretimi epok bazında Reckle Ağaçları ve Nova katlama şemalarıyla asenkron arka plan sürecine devredilecektir.  
* **ADR-072: TEE Tabanlı Ağ İzolasyonlu Sertifika Denetimi**  
  * *Karar*: PCAA/CAVA sertifika denetleyicileri, harici manipülasyonu engellemek için ağ arayüzleri donanımsal olarak kapatılmış TEE enklavlarında koşturulacak ve uzaktan onaylama raporları bu izolasyon durumunu doğrulayacaktır.  
* **ADR-073: Monoton Envanter Üzerinde Bitemporal Akümülatör Tabanlı Geri Alma**  
  * *Karar*: Geri alma işlemleri, veritabanından fiziksel silme yapılmadan bitemporal işlem zamanı kapatmasıyla yürütülecek ve güncel geçerlilik durumları dinamik kriptografik akümülatörler üzerinden üye olmama kanıtlarıyla doğrulanacaktır.

### **5\. Öz Değerlendirme ve Güven Derecesi**

* **Güven Derecesi**: **4.7 / 5.0**  
* **Zayıf Referans**: PaPoC 2025'te Nick Marx, Florian Jacob, Hannes Hartenstein tarafından yayınlanan "Proof-Carrying CRDTs allow Succinct Non-Interactive Byzantine Update Validation" çalışması.  
* **Gerekçe**: Kanıt Taşıyan CRDT'ler, dağıtık ve Bizans hata toleranslı sistemlerde durum birleştirmeyi lock-free hale getiren mükemmel bir teorik altyapı sunmaktadır. Ancak, bu teknolojinin çok yüksek işlem hacimlerine sahip ve karmaşık SHACL kısıtlarının uygulandığı gerçek dünya kurumsal ağlarındaki performans kararlılığı ve pratik gecikme süreleri endüstriyel olarak henüz çok geniş ölçekte test edilmemiştir. Mimarinin bu bölümünün saha testlerinde yakından izlenmesi gerekmektedir.



---

## BIBLE INTEGRATION RECORD (Phase 6, integrated 2026-07-24, Bible v0.8)

- **Role:** Phase 6 Wave 2 - makes the auditability claim mechanically checkable.
- **OQ-042 ANSWERED, and the answer is "no" at append rate.** Per-delta recursive SNARK proving is
  infeasible; **ADR-080** adopts the epoch fallback the prompt anticipated - hot path = lock-free
  PC-CRDT, cold path = epoch-batched Nova folding over Reckle trees (~10 KB proof, ~406 ns verify).
  -> **RJ-031**.
- **ADR-081** Reinforced Concrete hash - resolves the dual-domain bind (Poseidon is cheap in-circuit
  but ~100 us natively, which would cripple ordinary DAG traversal and indexing).
- **ADR-082 is the decision that matters most to this program:** TEE enclaves with hardware-disabled
  network adapters, attesting `Network_Adapters_Mapped = False`. This promotes spike S7's in-process
  `spine_lock` from a software convention into a **hardware-attested guarantee** - the zero-call
  property becomes externally verifiable rather than self-asserted.
- **ADR-083** organ provenance pinning (weights hash, system-prompt hash, decode parameters,
  determinism flags) plus a Model Emulation Layer - motivated explicitly by this program's own
  experience of a third-party model id being withdrawn mid-project. **ADR-084** revocation on a
  monotone ledger = bitemporal transaction-time closure plus dynamic accumulator non-membership proofs.
- **Correctly refuses to solve OQ-043 itself** and defers to R39, limiting its own claim to executing
  R39's rules leak-free inside an attested enclave. Exactly the separation the prompt asked for.
- Proposed ADR-071/072/073 -> ADR-080..084 (third collision on that range). OQ-074/075/076 ->
  OQ-046/053/054.
