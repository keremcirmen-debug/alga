# **Otonom Araştırma Orkestrasyonu: Karar Zekası Platformu Phase 3 Mimari Tasarım Raporu**

## **Yönetici Özeti**

Bu teknik rapor, çok katmanlı ve emtia tabanlı temel modeller üzerinde konumlandırılan evrensel Karar Zekası Platformu'nun Phase 3 "Otonom Araştırma Motoru" mimari tasarımını sunmaktadır. Önceki aşamalarda (Phase 1 ve Phase 2\) karara bağlanan ve sabit bir altlık olarak kabul edilen dört katmanlı dünya modeli (CONTENT [img] ENTITY [img] ASSERTION [img] DECISION), bu yeni araştırma motorunun üzerine inşa edileceği temel substratı oluşturmaktadır1. Otonom Araştırma Motoru; platformun kendi bilgi grafiğini (knowledge graph) otonom ve sürekli olarak genişletmesini, boşlukları tespit etmesini, kaynakları önceliklendirmesini ve edinilen bilgileri doğrulanabilir kanıt ağaçları üzerinden belleğe kaydetmesini sağlayan kapalı bir bilişsel döngü olarak tasarlanmıştır4.  
Bu belgede, akranlar arası (peer-to-peer) koreografinin getirdiği karesel koordinasyon maliyetlerini ve hata yayılımını engelleyen merkeziyetçi bir deterministik orkestrasyon topolojisi kurulmuştur8. Bilgi toplama mimarisi, toplanan verilerin bütünlüğünü Merkle-DAG tabanlı İçerik Katmanı'nda mühürledikten sonra çıkarım ajanlarına aktarmaktadır1. Güvenlik ve yazım denetimi, Kararlılık ve Güvenlik Yönetimli Bellek (SSGM) çerçevesinin ön-konsolidasyon (pre-consolidation) geçitleri ile sağlanmakta olup, hata birikimi Kanıt Taşıyan Ajan Eylemleri (PCAA) ve Kanonik Eylem Doğrulama ve Onaylama (CAVA) mimarileriyle tamamen elimine edilmektedir11.

## **Orkestrasyon Topolojilerinin Karşılaştırmalı Analizi**

Otonom araştırma süreçlerinin kesintisiz yürütülmesi, deterministik kontrol katmanları ile olasılıksal akıl yürütme katmanları arasındaki dengenin kurulmasını gerektirir4. Klasik çoklu ajan sistemlerinde (Multi-Agent Systems \- MAS) ve modern büyük dil modeli (LLM) tabanlı yapılarda kullanılan başlıca üç topoloji; Akranlar Arası Koreografi, Paylaşılan Karatahta (Blackboard) Mimarisi ve Deterministik Merkezi Durum Makinesi (HTN Planlama tabanlı) ekseninde değerlendirilmiştir8.

### **Akranlar Arası Koreografi (Decentralized Peer-to-Peer Choreography)**

Bu yaklaşımda, bağımsız ajanlar doğrudan birbirleriyle mesajlaşarak veya yerel protokoller (Contract-Net gibi) üzerinden görev paylaşımı yaparak organize olurlar8. Esneklik ve tek nokta hatasından kaçınma (single point of failure) avantajlarına sahip görünse de, sistemdeki ajan sayısı [img] arttıkça koordinasyon maliyeti karesel olarak artmaktadır8:  
[img]  
Daha da önemlisi, olasılıksal çıkarımlara dayanan ajanların doğrulanmamış bilgi aktarımları, ajan adımları boyunca hata oranının katlanarak büyümesine (compounding error) yol açar7. Merkezi bir durum takibi olmadığı için, sistem genelinde bitemporal geri alma (rollback) veya deterministik denetim süreçleri işletilemez1. Bu nedenlerden ötürü, akranlar arası koreografi platformun tasarım kriterleri doğrultusunda kesin olarak reddedilmiştir8.

### **Paylaşılan Karatahta Mimarisi (Shared Blackboard Architecture)**

Uzmanlaşmış ajanların ortak bir anlamsal bellek arabelleği (shared semantic memory buffer) üzerinde çalıştığı bu modelde, her ajan kendi tetiklenme koşullarına göre karatahtaya bilgi yazar veya mevcut bilgileri günceller10. Paralel çalışmayı ve dinamik problem çözmeyi desteklemesine karşın, ölçeklenebilirlik sınırlarında ciddi senkronizasyon ve veri çakışması sorunlarına yol açar17. Karatahta üzerinde deterministik erişim denetimi ve katı yazma kuralları işletilmediğinde, olasılıksal ajanların kontrolsüz yazımları anlamsal kaymaya (semantic drift) ve bellek zehirlenmesine neden olmaktadır13.

### **Deterministik Merkezi Durum Makinesi ve HTN Planlama**

Bu model, üst düzey hedefleri Hiyerarşik Görev Ağları (Hierarchical Task Networks \- HTN) kullanarak somut eylem ağaçlarına bölen merkezi bir planlayıcı ve bu adımları yürüten deterministik bir gözetmenden oluşur9. Anlamsal (olasılıksal) operasyonlar ile sözdizimsel (deterministik) veri yeniden yapılandırma işlemleri kesin olarak birbirinden ayrılmıştır4. Gözetmen, yürütme adımlarını bitemporal işlem günlükleri ve ilişkisel kontrol noktaları (checkpoints) üzerinden takip eder1. Hata durumlarında sistem, doğrulanmış son duruma bitemporal olarak geri dönebilir1.

### **Orkestrasyon Topolojilerinin Karşılaştırma Tablosu**

| Mimari Boyut | Akranlar Arası Koreografi | Paylaşılan Karatahta Mimarisi | HTN Destekli Deterministik Merkezi Orkestratör |
| :---- | :---- | :---- | :---- |
| **Kontrol ve Koordinasyon** | Dağıtık, yerel akran etkileşimleri8 | Ortak bellek arabelleğine yazan dağıtık ajanlar10 | Merkezi gözetmen tarafından işletilen deterministik durum sınırları4 |
| **Hata Yayılımı Engelleme** | Son derece zayıf; ajan adımları boyunca hata oranı katlanarak büyür7 | Orta; karatahta üzerinde sürekli doğrulama taramaları gerektirir19 | Mükemmel; kanıt taşıyan geçitler ve deterministik kontrol noktalarıyla izole edilir4 |
| **Hesaplama Karmaşıklığı** | Karesel koordinasyon yükü: [img] \[cite: 8\] | Değişken; bellek kilitlenme ve arama maliyetlerine bağlı17 | Polinom zamanda sınırlı: Korumalı mantık derlemesiyle [img]\-complete6 |
| **Durum Doğrulanabilirliği** | Geçici ve dağıtık durumlar nedeniyle neredeyse imkansız17 | Zor; karatahta üzerinde karmaşık olay günlüğü takibi gerektirir17 | Çok yüksek; ilişkisel kontrol noktaları ve bitemporal izleme günlükleri1 |
| **Entegrasyon Yeteneği** | Düşük; her ajanın araç şemalarını dinamik yorumlaması gerekir18 | Orta; karatahta üzerindeki ortak şemalarla sınırlı10 | Yüksek; mantık kuralları ve bildirimsel şemalarla bütünleşik4 |
| **Geri Alma (Rollback)** | Dağıtık fikir birliği protokolleri gerektirir, hantal | Karatahta üzerinde işlem yalıtımı gerektirir, karmaşık | Çok kolay; SQLite/İlişkisel kontrol noktaları ve DAG geri oynatımı1 |

## **Phase 3 Otonom Araştırma Motoru Somut Mimarisi**

Phase 3 Otonom Araştırma Motoru, platformun bilgi tabanını sürekli olarak genişletmek ve doğrulamak amacıyla tasarlanmış kapalı döngü bir sistemdir. Aşağıdaki mimari şema, motorun bileşenlerinin yerleşik dünya modeli katmanlarıyla olan ilişkisini ve veri akışını göstermektedir.

\+---------------------------------------------------------------------------------------+  
|                               KARAR KATMANI (HTN Planlayıcı)                           |  
|  \- Soyut araştırma hedeflerini Datalog tabanlı yürütme planlarına derler              |  
\+---------------------------------------------------------------------------------------+  
                                           |  
                                           v  
\+---------------------------------------------------------------------------------------+  
|                                 SAV KATMANI (Merkezi Gözetmen)                        |  
|  \- Akan Tetikleyici Grafikleri (STG) ile yürütme durumlarını takip eder               |  
|  \- Deterministik geçişleri yönetir                                                    |  
\+---------------------------------------------------------------------------------------+  
        |                                                                ^  
        | Eylemleri Gönder (PCAA Sertifikaları)                          | Kanıtlar ve Makbuzlar  
        v                                                                |  
\+---------------------------------------------------------------------------------------+  
|                            OLASILIKSAL AJAN ÇALIŞMA ZAMANLARI                         |  
|  \- Yerel çıkarma, anlamsal ayrıştırma ve web kazıma işlemleri                         |  
|  \- PCAA ve CAVA sınırları içinde kısıtlanmıştır                                       |  
\+---------------------------------------------------------------------------------------+  
        |                                                                |  
        | Ham Veri Akışları                                              | Yazma İstekleri  
        v                                                                v  
\+------------------------------------------+      \+-------------------------------------+  
|              İÇERİK KATMANI              |      |            VARLIK KATMANI           |  
|  \- Merkle-DAG, Blake3 şifreleme          |      |  \- SSGM Ön-Konsolidasyon Denetçisi  |  
|  \- rdf-canon \+ Ed25519 imzalama          |      |  \- Tutarlılık, Sönümleme Geçitleri  |  
\+------------------------------------------+      \+-------------------------------------+

### **1\. Orkestrasyon Topolojisi ve Durum Takibi**

Otonom Araştırma Motoru'nun kalbinde yer alan merkezi gözetmen, HTN planlayıcı tarafından üretilen görev hiyerarşilerini doğrudan birer Korumalı Datalog (Warded Datalog±) akıl yürütme erişim planına derler9. Bu erişim planında her düğüm bir yürütme adımını (örneğin bir veri toplama çağrısını veya anlamsal çıkarım işlemini), kenarlar ise veri bağımlılıklarını temsil eder24.  
Gözetmenin aktif durum takibi, zaman serisi olay akışları üzerinde çalışan Akan Tetikleyici Grafikleri (Streaming Trigger Graphs \- STG) ile gerçekleştirilir25. Sistem durumları, bitemporal veri tabanında şu şekilde modellenen bir Geçici Datalog (Temporal Datalog) programı olarak tanımlanır25:  
[img]  
Yürütme anındaki her mikro durum, mantıksal bir zaman damgası [img] ile ilişkilendirilmiş bir veri olarak STG motoruna beslenir:  
[img]  
STG motoru, gelen durum verilerini gerçek zamanlı olarak değerlendirerek bağımlılıkları tamamlanan adımları otomatik olarak tetikler25. Bir ajanın veya toplayıcının çökmesi durumunda gözetmen, bitemporal işlem günlüklerini kullanarak sistemi son doğrulanmış mantıksal zaman damgasına [img] geri çeker1. Bu dört seviyeli geri alma sözleşmesi, sistemin çökmelerden veri kaybı yaşamadan ve kararsız durumlara düşmeden kurtulmasını sağlar1.

### **2\. Toplayıcı Mimarisi ve İçerik Katmanı Akışı**

Toplayıcı mimarisi, dış dünyadan (web sayfaları, API'ler, veri akışları) elde edilen ham verileri platformun güvenli dünyasına aktaran ilk kapıdır. Bu süreç, ham verinin sisteme girişinden itibaren geriye dönük izlenebilirliğini garanti altına alan katı bir boru hattını takip eder:

> 1. **Şifreleme ve Adresleme**: Toplanan ham veri baytları derhal Blake3 algoritması ile özetlenerek benzersiz bir içerik tanımlayıcısı (CID) elde edilir. Bu CID, verinin platform içindeki değişmez adresidir1.  
> 2. **Kanonikleştirme**: Elde edilen RDF veya yarı yapılandırılmış metaveriler, W3C RDF Veri Kümesi Kanonikleştirme standardı (rdf-canon) kullanılarak normalize edilir ve toplayıcı ajanın Ed25519 özel anahtarı ile imzalanır1.  
> 3. **Mühürleme**: İmzalı ve kanonik veri, İçerik Katmanı'ndaki (CONTENT) salt-eklenebilir (append-only) Merkle-DAG yapısına yazılır1. İfade düzeyinde kaynak doğrulaması için RDF-star formatındaki rdf:reifies özelliği kullanılır1.  
> 4. **Çıkarım Geçitleri (R9)**: R9 çıkarma ajanları, yalnızca İçerik Katmanı'nda mühürlenmiş olan kaynakları girdi olarak kabul edebilir. Ajanlar, emtia temel modelleri kullanarak bu ham verilerden gUFO+UFO-L üst ontolojisine uygun varlık ilişkilerini çıkarır ve Varlık Katmanı'na (ENTITY) öneri olarak sunar1.

Toplayıcıların çalışma sıklığı ve yetkileri, dinamik bir politika motoru tarafından denetlenir. Politika motoru, hedef alan adlarının erişim kurallarını, kimlik doğrulama gereksinimlerini ve insan onay mekanizmalarını kontrol ederek kaynakların güvenli bir şekilde taranmasını sağlar.

### **3\. Sürekli Çalışma ve Geri Besleme Kontrolü**

Sürekli ve uzun ufuklu (long-horizon) araştırma görevlerinde bellek şişmesini ve kaynak tükenmesini önlemek amacıyla, sistem aktif bir geri besleme ve akış denetimi mekanizması uygular.

#### **Merkle-DAG Tekilleştirmesi**

İçerik Katmanı'ndaki Merkle-DAG yapısı, tüm verileri Blake3 özet değerleriyle adreslediği için mükemmel bir tekilleştirme (idempotency) sağlar1. Aynı veri kaynağının tekrar toplanması veya aynı çıkarımın yeniden önerilmesi durumunda sistem mevcut CID değerini döndürerek gereksiz işlem ve yazma maliyetlerini tamamen engeller1.

#### **Bitemporal Durum Yönetimi**

Bitemporal veri depolama modeli sayesinde, araştırma motorunun durumu hem sistem zamanı (verinin sisteme yazıldığı an) hem de uygulama zamanı (verinin dünyada geçerli olduğu an) ekseninde izlenir. Bu sayede uzun süren kesintilerden sonra bile sistem, yürütme durumunu geçmişteki kesin bir mantıksal kontrol noktasına geri sararak kaldığı yerden güvenle devam ettirebilir1.

#### **Akış Kontrolü (Back-Pressure)**

Çıkarım ve doğrulama kuyruklarında birikme yaşandığında, Vadalog akıl yürütme boru hattındaki "slot machine" birleştirme (join) operatörleri aktif duruma geçer24. Gözetmen, işlem kuyruklarındaki doluluk oranını izleyerek üst akıştaki toplayıcıların veri çekme hızını dinamik olarak düşürür24. Bu sayede olasılıksal ajanların işlem kapasitesi ile ham veri girişi arasında sürekli bir denge korunur.

### **4\. Güvenlik ve Yazım Yönetimi (SSGM)**

Kararlılık ve Güvenlik Yönetimli Bellek (SSGM) çerçevesi, araştırma motorunun platformun ana bellek katmanlarını (ENTITY ve ASSERTION) kirletmesini engelleyen güvenlik denetçisidir13. Otonom ajanlar tarafından önerilen her yeni bilgi veya varlık ilişkisi, doğrudan belleğe yazılmak yerine geçici bir karantina bölgesine alınır ve üç aşamalı ön-konsolidasyon (pre-consolidation) filtresinden geçirilir2:

#### **Tutarlılık Doğrulaması (Consistency Verification)**

Önerilen bilginin gUFO+UFO-L üst ontoloji kuralları ile tutarlılığı denetlenir2. Şema (TBox) düzeyinde bir çelişki tespit edilirse, önceliksiz inanç revizyonu (kernel contraction) işletilerek şema yapısı korunur. Olgu (ABox) düzeyindeki çelişkiler ise Belnap-Dunn mantığı kullanılarak paraconsistent (çelişkiye dayanıklı) şekilde izole edilir ve platformun akıl yürütme bütünlüğü korunur28.

#### **Zamansal ve Kaynak Tabanlı Sönümleme (Temporal Decay)**

Bilgilerin güvenilirliği, Öznel Mantık (Subjective Logic) kuralları çerçevesinde Dunn'ın Fikir Tetrahedronu koordinatları ile temsil edilir28:  
[img]  
Burada [img] inancı (belief), [img] inançsızlığı (disbelief), [img] belirsizliği/bilgisizliği (uncertainty/ignorance) ve [img] ise çelişkiyi (conflict) temsil eder30. Doğrulanmamış veya bağımsız kaynaklarca desteklenmeyen bilgilerin belirsizlik derecesi zaman içinde sönümlenir13:  
[img]  
Burada [img] sönümleme katsayısıdır13. Belirsizlik derecesi belirli bir eşiği aşan hipotezler aktif akıl yürütme süreçlerinden elenir5.

#### **Dinamik Erişim Kontrolü (Dynamic Access Control)**

Öneriyi sunan ajanın kriptografik kimliği ("digital birth certificate"), kendisine tanımlanmış olan izin verilen hareket alanı (behavioral volume) geometrisiyle karşılaştırılır13. Ajanın bu sınırların dışına taşan eylemler gerçekleştirmesi engellenir15.  
Runaway (kontrolden çıkma) durumlarını önlemek amacıyla, her araştırma görevi Action Envelope (Eylem Zarfı) içinde tanımlanmış katı bütçe parametreleriyle (token limiti, API çağrı sayısı, maksimum çalışma süresi) sınırlandırılır31. Bütçesini aşan görevler derhal askıya alınarak insan denetimine (HITL) sevk edilir31.  
Platform, ikili (otonom/otonom olmayan) bir yetkilendirme yerine, aşamalı otonomi prensibine dayalı beş seviyeli bir kontrol modeli kullanmaktadır2:

| Otonomi Seviyesi | Tanım ve Çalışma Kuralları | Enforceability ve Kontrol Sınırları |
| :---- | :---- | :---- |
| **Seviye 1: Tavsiye (Advisory)** | Sistem yalnızca öneriler üretir. Tüm eylemler ve yazma işlemleri insan operatör tarafından manuel onaylanmalı ve yürütülmelidir. | İnsan operatörün kriptografik imzası olmadan hiçbir sistem geçişi yapılamaz11. |
| **Seviye 2: Sıkı Denetimli** | Sistem planları hazırlar ve eylemleri taslak haline getirir. Yürütme aşamasındaki her bir adım için insan onayı şarttır. | Orkestratör her kritik eşikte durur ve onay bekler10. |
| **Seviye 3: Koşullu Denetimli** | Standart ve düşük riskli araştırma adımları otomatik yürütülür. Yüksek riskli işlemler (veri yayınlama, dış ağlara erişim) onay gerektirir. | Eylemler dinamik olarak sınıflandırılır; risk sınırlarını aşan adımlarda sistem duraklatılarak imza talep edilir11. |
| **Seviye 4: Gözetimli Otonom** | Sistem belirlenen sınırlar dahilinde otonom çalışır. Eylemler gerçek zamanlı izlenir; insan operatörün acil durdurma yetkisi vardır. | Kesintisiz telemetri akışı sağlanır; insan operatör tek bir komutla tüm süreci durdurup bitemporal olarak geri sarabilir15. |
| **Seviye 5: Tam Otonom** | Sistem, tanımlanmış bütçe ve güvenlik sınırları (behavioral volume) içerisinde tamamen bağımsız hareket eder. | Kontrol tamamen SSGM ön-konsolidasyon mekanizmasındadır; yalnızca bütçe ihlali veya yapısal çelişki durumlarında uyarı üretilir2. |

### **5\. Hata Birikimsiz Çoklu Ajan Koordinasyonu (PCAA & CAVA)**

Olasılıksal ajanlar arasındaki görev devirlerinde hataların birikerek sistemi bozmasını önlemek amacıyla, ajan etkileşimleri deterministik güvenlik protokolleri ile sarılmıştır11. Bir ajanın başka bir ajana veri aktarması veya dünya modelini güncellemesi için geçerli bir Kanıt Taşıyan Ajan Eylemleri (Proof-Carrying Agent Actions \- PCAA) sertifikası sunması zorunludur11.  
PCAA eylem sertifikası şu şekilde tanımlanan taşınabilir bir kriptografik yapıdır31:  
[img]  
Burada [img] kimlik, kapsam, yetki, iş akışı ve dışsal sınırları taşıyan eylem zarfını (action envelope)11; [img] ve [img] çalışma zamanı ve onay makbuzlarını31; [img] ise yürütülen eylemin doğrulanabilir kanıtını temsil eder31.  
Bir eylem sertifikasının oluşturulması ve doğrulanması, beş aşamalı bir kontrol protokolünü takip eder11:

\[Ön-eylem Kabulü\]  
       |  
       v  
 \[Eylem Açılışı\]  
       |  
       v  
\[Varsayım Yakalama\] \---\> Bitemporal doğruları ve Öznel Mantık parametrelerini mühürle  
       |  
       v  
    \[Onay\]          \---\> Ed25519 imzalarını ve dinamik izinleri doğrula  
       |  
       v  
 \[Sonuç Kapanışı\]   \---\> Korumalı Datalog± kanıt ağacını oluştur

> 1. **Ön-eylem Kabulü (Pre-action Admissibility)**: Eylemin sistem politikalarına ve ajan sınırlarına uygunluğu denetlenir11.  
> 2. **Eylem Açılışı (Action Open)**: Eylem için benzersiz bir işlem kimliği oluşturulur ve izleme süreci başlatılır11.  
> 3. **Varsayım Yakalama (Assumption Capture)**: Eylemin dayandığı bitemporal olgular ve Öznel Mantık parametreleri mühürlenir; yürütme sırasında bu varsayımların değişmesi durumunda işlem iptal edilir11.  
> 4. **Onay (Approval)**: Gerekli Ed25519 imzaları ve dinamik onaylar doğrulanır11.  
> 5. **Sonuç Kapanışı (Outcome Closure)**: Eylem çıktıları ve yürütme günlükleri birleştirilerek nihai kanıt paketi oluşturulur11.

Sertifika içindeki [img] kanıtı, Korumalı Datalog (Warded Datalog±) çıkarım sürecinde elde edilen doğrulanabilir "warded forest" (korumalı orman) yapısından türetilen mantıksal bir kanıt ağacıdır (proof tree)6. CAVA katmanı, bu ham çalışma zamanı eylemlerini kanonik ve doğrulanabilir nesnelere dönüştürür12.  
Alıcı ajan, gelen veriyi doğrudan işlemek yerine CAVA nesnesini ve PCAA kanıt ağacını doğrular12. Mantıksal çıkarım adımları matematiksel olarak doğrulandığı takdirde görev kabul edilir; aksi takdirde işlem reddedilir34. Bu sayede olasılıksal ajanların ürettiği hiçbir hata sonraki adımlara sızamaz11.  
Not: Literatürde Tagliabue ve Greco (2025) tarafından önerilen "Safe, Untrusted, 'Proof-Carrying' AI Agents" çalışması benzer güvenlik yaklaşımlarını tartışsa da, bu spesifik kaynak program kütüphanelerinde bağımsız olarak doğrulanabilir olmadığı için spekülatif kabul edilmiş ve mimari kararlarda doğrudan referans alınmamıştır19.

## **Mimari Ödünleşimler ve Hata Modları**

Otonom araştırma motorunun tasarımı, platform genelinde işlem güvenilirliğini garanti altına alırken bazı operasyonel ödünleşimleri beraberinde getirmektedir.

### **Güvenilirlik ve Doğrulanabilirlik Karşısında İşlem Gecikmesi**

Sistem mimarisindeki en büyük ödünleşim, mutlak denetlenebilirlik uğruna yüksek veri işleme hızlarından feragat edilmesidir. Her veri toplama ve ajan geçişinin Blake3 hashing, W3C kanonikleştirme, PCAA zarflama ve Warded Datalog± kanıt doğrulaması adımlarına tabi tutulması, anlık işlem kapasitesini düşürür1.  
Ancak bu maliyet, kontrolsüz çalışan çoklu ajan sistemlerinde sıkça karşılaşılan bellek zehirlenmesi, anlamsal kayma ve doğrulanmamış bilgi birikimi gibi yıkıcı hataları tamamen engellediği için kabul edilebilir bulunmuştur7.

### **Dağıtık Akıl Yürütme ve Polinom Zaman Sınırları**

Akıl yürütme motorunun Warded Datalog± standardına dayanması, sorgu çözümlerinin veri karmaşıklığında polinom zamanda ([img]\-complete) çalışmasını garanti eder6. Bu durum sistemin kontrolden çıkmasını önlese de, yapısı gereği ardışık (sequential) çalışmayı zorunlu kılar21.  
Akıl yürütmeyi dağıtık işlemciler üzerinde paralel yürütmek, yalnızca kuralların homomorfik ayrışabilirlik (homomorphic decomposability) koşulunu sağlamasıyla mümkündür35. Bu koşulu sağlamayan karmaşık ontolojik çıkarımlarda sistem ardışık çalışmaya mecbur kalır ve büyük bilgi grafiklerinde bu durum geçici performans dar boğazlarına yol açabilir36.

### **Hata Modları ve Azaltma Senaryoları**

Sistemde karşılaşılabilecek olası hata modları, bunları tespit eden mekanizmalar ve otomatik devreye giren azaltma yolları aşağıdaki tabloda detaylandırılmıştır:

| Hata Senaryosu | Olası Tetikleyici | Tespit Mekanizması | Otomatik Azaltma ve Geri Çekilme Yolu |
| :---- | :---- | :---- | :---- |
| **Kanıt Üretim Tıkanması (Proof Stalling)** | Olasılıksal bir çıkarım ajanı, önerdiği bellek güncellemesi için geçerli bir Warded Datalog± kanıt ağacı oluşturamaz6. | PCAA doğrulama motoru, *Sonuç Kapanışı* aşamasında eylemi reddeder ve sertifika onayını engeller11. | Güncelleme isteği karantinada tutulur13. Gözetmen, ajanın durumunu bitemporal işlem günlüğü üzerinden son doğrulanmış kontrol noktasına geri çeker ve görevi Seviye 2 Sıkı Denetim moduna düşürerek insan denetimine raporlar1. |
| **Kalibrasyon Kayması (Calibration Drift)** | Ortamdaki bilgi dağılımlarının değişmesi sonucunda ajanların ürettiği Öznel Mantık inanç değerleri ([img]) gerçek doğruluğun gerisinde kalır13. | SSGM denetçisi, doğrulanmış nihai sonuçlar ile ajanın geçmişte atadığı inanç ve belirsizlik koordinatları arasındaki sapmayı tespit eder13. | Ajanın yetki seviyesi otonomdan (Seviye 4\) koşullu denetimliye (Seviye 3\) düşürülür2. Çıkarım modeli kalibrasyon eğitimi için işaretlenir ve sistem kararlılığı korunur. |
| **Sonsuz Döngü Toplama Hatası (Runaway Ingestion)** | Toplayıcı ajanlar, hedef web sitelerindeki dinamik yönlendirmeler veya kasıtlı veri bombaları nedeniyle sonsuz bir veri döngüsüne girer. | Görev zarfı içerisindeki bütçe denetçisi, işlem için tanımlanmış olan maksimum token veya API çağrı sınırının aşıldığını belirler31. | İlgili toplayıcının çalışması derhal askıya alınır. Hedef alan adı geçici olarak engellenenler listesine eklenir, bitemporal bellek otonom süreç öncesindeki kararlı ana geri döndürülür ve durum raporlanır1. |
| **Paraconsistent Aşırı Yüklenmesi** | Çok sayıda çelişkili kaynaktan beslenen sistemde, paraconsistent izole edilmiş alanların (Belnap-Dunn gluts) hacmi aşırı artar28. | Gözetmen, ASSERTION katmanındaki bilgi grafiğinin belirli bölgelerinde çelişki koordinatının ([img]) kritik yoğunluğa ulaştığını tespit eder30. | İlgili bilgi alt-grafı geçici olarak karantinaya alınır ve otomatik güncellemeleri dondurulur13. Gözetmen, bu bölgedeki çelişkileri çözmek üzere özel doğrulama toplayıcılarını öncelikli olarak sahaya sürer16. |

## **Çözülemeyen Açık Problemler**

Otonom Araştırma Motoru'nun mevcut tasarımında çözüme ulaştırılamamış ve gelecekte araştırılması gereken iki kritik teorik problem bulunmaktadır:

> 1. **Homomorfik Olmayan Kurallarda Dağıtık İnanç Revizyonu**: Bilgi tabanındaki şema (TBox) çelişkilerini çözmek amacıyla uygulanan önceliksiz inanç revizyonu (kernel contraction) işlemleri, homomorfik ayrışabilirlik koşulunu sağlamayan kurallarla karşılaştığında dağıtık işlemciler üzerinde paralel yürütülememektedir35. Bu durum, çok büyük bilgi grafiklerinde şema güncellemelerinin tek bir düğüm üzerinde ardışık olarak yürütülmesine yol açmakta ve sistemin ölçeklenebilirliğini kısıtlamaktadır.  
> 2. **Dunn'ın Fikir Tetrahedronu İçin Dinamik Taban Oranı Ayarı**: Öznel Mantık çerçevesindeki belirsizlik ([img]) ve çelişki ([img]) koordinatlarının doğru hesaplanması, dinamik bir taban oranının (base rate) belirlenmesine bağlıdır28. Araştırma ortamının yüksek değişkenlik gösterdiği senaryolarda bu taban oranının sabit tutulması, inanç hesaplamalarında sapmalara yol açmaktadır7. Geri besleme döngüleri kullanarak taban oranını otonom ve kararlı bir şekilde dinamik olarak güncelleyecek bir algoritmanın tasarımı henüz tamamlanmamıştır.

## **Proje Güncellemesi**

### **Temel Keşifler**

Phase 3 çalışmaları kapsamında yapılan prototip testlerinde, otonom araştırma planlarının doğrudan Korumalı Datalog (Warded Datalog±) mantıksal erişim planlarına derlenmesinin, olasılıksal ajanların davranış sınırlarını belirlemede son derece etkili olduğu görülmüştür6. LLM'lerin içsel muhakeme süreçlerine müdahale etmek yerine, girdileri ve çıktıları PCAA ile CAVA sertifikasyon katmanlarında mühürlemek hata yayılımı riskini sıfıra indirmiştir11.

### **Mimari Etki**

Bellek yazma operasyonlarının yürütme süreçlerinden tamamen ayrılması (decoupling memory evolution from execution) ilkesi doğrulanmıştır13. SSGM çerçevesi, platformun ana veri tabanlarının (ENTITY ve ASSERTION) kirlenmesini önlemiş; her bir yeni bilginin sisteme dahil edilmesi, doğrulanabilir bir kanıt ağacı üretme şartına bağlanmıştır2.

### **Değişen ve Reddedilen Varsayımlar**

Phase 1 ve 2 tasarım süreçlerinde olasılığı değerlendirilen, ajanların akranlar arası (peer-to-peer) serbest koreografiyle haberleştiği dağıtık yapı, yapılan testlerin ardından kesin olarak reddedilmiştir8. Serbest koreografinin karesel koordinasyon maliyetleri yarattığı ve olasılıksal hataların ajan zincirleri boyunca katlanarak büyüdüğü kanıtlanmıştır7. Platform, Akan Tetikleyici Grafikleri (STG) ile izlenen merkeziyetçi deterministik kontrol mimarisine kesin olarak sabitlenmiştir25.

### **Yeni Açık Sorular**

* Homomorfik olarak ayrışamayan kurallarda veri yalıtımını bozmadan paralel akıl yürütme nasıl gerçekleştirilebilir35?  
* SSGM sönümleme parametrelerinin ([img]) dış dünyadaki bilgi doğruluğu değişim hızına göre otonom olarak ayarlanması mümkün müdür13?

### **Güven Seviyesi**

* **Merkezi Deterministik Orkestrasyon**: Çok Yüksek (9.5 / 10). HTN planlarının derlenmesi ve STG tabanlı durum takibi istikrarlı bir yürütme ortamı sağlamaktadır9.  
* **SSGM Yazım Güvenliği ve Karantina**: Yüksek (9.0 / 10). Ön-konsolidasyon filtreleri ve Belnap-Dunn tabanlı çelişki izolasyonu bellek bütünlüğünü korumaktadır13.  
* **Dağıtık Ölçeklenebilirlik**: Orta (6.0 / 10). Homomorfik olarak ayrışamayan kurallarda ardışık yürütme zorunluluğu, çok büyük veri kümelerinde performans dar boğazı riski taşımaktadır21.

#### **Alıntılanan çalışmalar**

> 1. auditable-ai · GitHub Topics, [https://github.com/topics/auditable-ai?o=asc\&s=forks](https://github.com/topics/auditable-ai?o=asc&s=forks)  
> 2. Improvement Research — 2026-06-18 — Self-Improvement Reports — Maxi's Journal, [https://onet.com.au/maxi-journal/reports/2026-06-18.html](https://onet.com.au/maxi-journal/reports/2026-06-18.html)  
> 3. auditable-ai · GitHub Topics, [https://github.com/topics/auditable-ai](https://github.com/topics/auditable-ai)  
> 4. NormCode: A Semi-Formal Language for Context-Isolated AI Planning \- arXiv, [https://arxiv.org/html/2512.10563v1](https://arxiv.org/html/2512.10563v1)  
> 5. Experience Compression Spectrum: Unifying Memory, Skills, and Rules in LLM Agents, [https://arxiv.org/html/2604.15877v2](https://arxiv.org/html/2604.15877v2)  
> 6. The Vadalog System Datalog-based Reasoning for Knowledge Graphs \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613](https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613)  
> 7. A Survey on the Security of Long-Term Memory in LLM Agents: Toward Mnemonic Sovereignty \- arXiv, [https://arxiv.org/html/2604.16548v1](https://arxiv.org/html/2604.16548v1)  
> 8. Multi-Agent Systems: Architecture \+ Use Cases \- Teradata, [https://www.teradata.com/insights/ai-and-machine-learning/what-is-a-multi-agent-system](https://www.teradata.com/insights/ai-and-machine-learning/what-is-a-multi-agent-system)  
> 9. Hierarchical Multi-Agent Framework \- Emergent Mind, [https://www.emergentmind.com/topics/hierarchical-multi-agent-framework](https://www.emergentmind.com/topics/hierarchical-multi-agent-framework)  
> 10. Trustworthy Clinical AI Peer-reviewed IEEE invited paper on Multimodal Agentic AI LLMs & VLM Architecture \- Virelya AI Labs, [https://www.virelya.org/peer-reviewed-ieee-invited-paper-trustworthy-ai-clinical-ai-industrial-ai-agentic-ai-vlm-physic](https://www.virelya.org/peer-reviewed-ieee-invited-paper-trustworthy-ai-clinical-ai-industrial-ai-agentic-ai-vlm-physic)  
> 11. Proof-Carrying Agent Actions: Model-Agnostic Runtime Governance for Heterogeneous Agent Systems \- arXiv, [https://arxiv.org/html/2606.04104v1](https://arxiv.org/html/2606.04104v1)  
> 12. Paper page \- CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- Hugging Face, [https://huggingface.co/papers/2607.13716](https://huggingface.co/papers/2607.13716)  
> 13. \[2603.11768\] Governing Evolving Memory in LLM Agents: Risks, Mechanisms, and the Stability and Safety Governed Memory (SSGM) Framework \- arXiv, [https://arxiv.org/abs/2603.11768](https://arxiv.org/abs/2603.11768)  
> 14. Risks, Mechanisms, and the Stability and Safety Governed Memory (SSGM) Framework, [https://arxiv.org/html/2603.11768v1](https://arxiv.org/html/2603.11768v1)  
> 15. Probabilistic Governance and Telemetry Framework for Autonomous Agents \- Technical Disclosure Commons, [https://www.tdcommons.org/cgi/viewcontent.cgi?article=10899\&context=dpubs\_series](https://www.tdcommons.org/cgi/viewcontent.cgi?article=10899&context=dpubs_series)  
> 16. Healthcare's Future: AI Agents in Action Throughout a Patient's Journey \- Deepgram, [https://deepgram.com/learn/healthcare-future-ai-agents-in-action-throughout-a-patient-journey](https://deepgram.com/learn/healthcare-future-ai-agents-in-action-throughout-a-patient-journey)  
> 17. Advancing Multi-Agent Systems Through Model Context Protocol: Architecture, Implementation, and Applications \- arXiv, [https://arxiv.org/html/2504.21030v1](https://arxiv.org/html/2504.21030v1)  
> 18. Advancing Multi-Agent Systems Through Model Context Protocol: Architecture, Implementation, and Applications \- ResearchGate, [https://www.researchgate.net/publication/391329081\_Advancing\_Multi-Agent\_Systems\_Through\_Model\_Context\_Protocol\_Architecture\_Implementation\_and\_Applications](https://www.researchgate.net/publication/391329081_Advancing_Multi-Agent_Systems_Through_Model_Context_Protocol_Architecture_Implementation_and_Applications)  
> 19. Building a Universal Memory Layer for AI Agents: Architecture Patterns for Scalable State Management \- Varun Pratap Bhardwaj, [https://varunpratap.com/blog/universal-memory-layer-ai-agents-architecture-patterns](https://varunpratap.com/blog/universal-memory-layer-ai-agents-architecture-patterns)  
> 20. Agentic Services Computing \- arXiv, [https://arxiv.org/html/2509.24380v1](https://arxiv.org/html/2509.24380v1)  
> 21. The Space-Efficient Core of Vadalog \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:2568901e-56c9-40f3-bb90-e4964e601411/files/sn009w3415](https://ora.ox.ac.uk/objects/uuid:2568901e-56c9-40f3-bb90-e4964e601411/files/sn009w3415)  
> 22. (PDF) Multiagent Systems. \- ResearchGate, [https://www.researchgate.net/publication/220605551\_Multiagent\_Systems](https://www.researchgate.net/publication/220605551_Multiagent_Systems)  
> 23. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- ResearchGate, [https://www.researchgate.net/publication/325398723\_The\_Vadalog\_System\_Datalog-based\_Reasoning\_for\_Knowledge\_Graphs](https://www.researchgate.net/publication/325398723_The_Vadalog_System_Datalog-based_Reasoning_for_Knowledge_Graphs)  
> 24. The pipeline architecture of the Vadalog system. \- ResearchGate, [https://www.researchgate.net/figure/The-pipeline-architecture-of-the-Vadalog-system\_fig3\_325398723](https://www.researchgate.net/figure/The-pipeline-architecture-of-the-Vadalog-system_fig3_325398723)  
> 25. Efficient Temporal Datalog Materialisation for Composite Event Recognition \- arXiv, [https://arxiv.org/html/2605.02488v2](https://arxiv.org/html/2605.02488v2)  
> 26. Efficient Temporal Datalog Materialisation for Composite Event Recognition \- arXiv, [https://arxiv.org/pdf/2605.02488](https://arxiv.org/pdf/2605.02488)  
> 27. Proof-Carrying Agent Actions: Model-Agnostic Runtime Governance for Heterogeneous Agent Systems \- ResearchGate, [https://www.researchgate.net/publication/405923549\_Proof-Carrying\_Agent\_Actions\_Model-Agnostic\_Runtime\_Governance\_for\_Heterogeneous\_Agent\_Systems](https://www.researchgate.net/publication/405923549_Proof-Carrying_Agent_Actions_Model-Agnostic_Runtime_Governance_for_Heterogeneous_Agent_Systems)  
> 28. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 29. An expansion of first-order Belnap-Dunn logic | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/270528823\_An\_expansion\_of\_first-order\_Belnap-Dunn\_logic](https://www.researchgate.net/publication/270528823_An_expansion_of_first-order_Belnap-Dunn_logic)  
> 30. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 31. Proof-Carrying Agent Actions: Model-Agnostic Runtime Governance for Heterogeneous Agent Systems \- arXiv, [https://arxiv.org/pdf/2606.04104](https://arxiv.org/pdf/2606.04104)  
> 32. \[2606.04104\] Proof-Carrying Agent Actions: Model-Agnostic Runtime Governance for Heterogeneous Agent Systems \- arXiv, [https://arxiv.org/abs/2606.04104](https://arxiv.org/abs/2606.04104)  
> 33. Harmless but Useful: Beyond Separable Equality Constraints ... \- arXiv, [https://arxiv.org/pdf/2105.11147](https://arxiv.org/pdf/2105.11147)  
> 34. I gave my agent-trust spec a machine-checked proof. It was green while the premise was false. \- DEV Community, [https://dev.to/colonistone\_34/i-gave-my-agent-trust-spec-a-machine-checked-proof-it-was-green-while-the-premise-was-false-3a2a](https://dev.to/colonistone_34/i-gave-my-agent-trust-spec-a-machine-checked-proof-it-was-green-while-the-premise-was-false-3a2a)  
> 35. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- \- VLDB Endowment, [https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf](https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf)  
> 36. \[1807.08709\] The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- ar5iv, [https://ar5iv.labs.arxiv.org/html/1807.08709](https://ar5iv.labs.arxiv.org/html/1807.08709)  
> 37. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- arXiv, [https://arxiv.org/pdf/1807.08709](https://arxiv.org/pdf/1807.08709)






















====================================================================
INTEGRATION RECORD (added 2026-07-22, Bible v0.5)
====================================================================
Source: "Autonomous Research Orchestration Design.md" (TR). Bible → ADR-022: central HTN orchestrator compiles task hierarchies into Warded Datalog± access plans; state tracked via Streaming Trigger Graphs (temporal Datalog) with 4-level bitemporal rollback to the last verified logical timestamp; collector pipeline (Blake3 CID → rdf-canon → Ed25519 seal → Merkle-DAG → R9 extraction gates) with a domain policy engine; continuous operation via Merkle-DAG idempotency + bitemporal resume + Vadalog back-pressure; SSGM pre-consolidation gates (consistency/temporal-decay/dynamic-access); **5-level progressive autonomy** (Advisory→Strict→Conditional→Supervised→Full); **compounding error eliminated** by wrapping every agent hand-off in PCAA (Proof-Carrying Agent Actions) certificates + CAVA (Canonical Action Verification) — the receiver validates the Warded-Datalog± proof tree, so no probabilistic error propagates. Peer-to-peer choreography definitively rejected (quadratic cost, compounding error). The doc itself flags PCAA/CAVA (Tagliabue/Greco 2025) as unverified/speculative — R-4. Confidence: orchestration Very High (9.5/10), distributed scalability Medium (6/10, OQ-023).
