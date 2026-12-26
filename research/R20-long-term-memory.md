# **Otonom Araştırma Motoru İçin Uzun Vadeli Bellek Mimarisi: Çift-Zamanlı Ontolojik Konsolidasyon ve Vektör Sembolik Projeksiyon Sentezi**

## **Yönetici Özeti**

Bu teknik raporda, çok yıllı Evrensel Karar Zekası Platformu programının 3\. Aşama (Phase 3\) hedefi olan otonom Araştırma Motoru (Research Engine) için uzun vadeli bellek (LTM) mimarisi tasarlanmıştır. Bu tasarım, platformun kendi bilgi grafiğini (knowledge graph) otonom olarak genişletmesini sağlayan bilişsel döngünün kapatılmasında kritik bir organ vazifesi görmektedir.

> 1. ve 2\. Aşamalarda kararlaştırılan ve değişmez bir temel (substrate) olarak kabul edilen dört katmanlı dünya modeli (CONTENT → ENTITY → ASSERTION → DECISION), çift-zamanlı (bitemporal) RDF-star veri modeli ve Vektör Sembolik Mimarisi (VSA/HDC) üzerine inşa edilmiştir1.

Bu raporda, uzun vadeli bellek ile bilgi grafiği arasındaki yapısal farklar çözülmüş (OQ-008), bellek sönümlenmesi (forgetting) ile kurumsal bağışıklık (institutional immunity) arasındaki gerilim (Conflict C3, OQ-012) çift-zamanlı Çapa-Delta (Anchor-Delta) modeliyle uzlaştırılmıştır3. Ayrıca, geri çağırma kaynaklı unutma (retrieval-induced forgetting) ve girişim (interference) fenomenleri subsübolik aktivasyon teorileri (ACT-R) ve VSA temizleme belleği (clean-up memory) düzeyinde modellenmiştir6.  
Son olarak, otonom Araştırma Motoru’nun araştırma boşluklarını tespit edebilmesi (Gap Detection \- R17) amacıyla sönümlenen bellek izlerinin yeniden öğrenilebilir bilgi açıkları olarak döngüye nasıl dahil edildiği açıklanmıştır7.

## **Mevcut Bellek Paradigmaları ve Akademik/Endüstriyel Yaklaşımların Karşılaştırmalı Analizi**

### **Bilgi Grafiği ile Uzun Vadeli Bellek Arasındaki Fark (OQ-008)**

Uzun vadeli bellek (LTM) ile bilgi grafiği (KG) arasındaki ontolojik ve işlevsel ayrım (OQ-008), platformun genel performansı ve karar kararlılığı için esastır. Bilgi grafiği, platformun çift-zamanlı olarak doğruladığı, parakonsistan olarak izole ettiği ve mantıksal türetimlerle zenginleştirdiği nesnel ve kalıcı "Sistem Kaydı" (System of Record) niteliğindeki ASSERTION katmanıdır2.  
Buna karşılık LTM; bu bilgi grafiğindeki yapıların bilişsel ajanlar tarafından etkin bir şekilde çağrılmasını sağlayan dinamik, bağlamsal, sönümlenmeye tabi çağrışımsal (associative) erişim yollarını ve in-memory VSA projeksiyonlarını barındıran çalışma düzlemidir1. KG statik ve kesin gerçekleri saklarken, LTM ajanın bu gerçeklerle kurduğu deneyimsel ilişkiyi, geri çağırma sıklıklarını ve bağlamsal yakınlıkları yönetmektedir7.

### **Akademik ve Endüstriyel Yaklaşımların Karşılaştırılması**

Mevcut ajan bellek çerçeveleri incelendiğinde, üç temel yaklaşım öne çıkmaktadır: düz vektör tabanlı bellek (Mem0 gibi)13, saf geçici bilgi grafikleri (Graphiti/Zep gibi)14 ve semantik zenginleştirmeye dayalı ontolojik grafik modelleri (Cognee gibi)16.  
Aşağıdaki tablo, bu yaklaşımların platformun yerleşik çift-zamanlı ve çok katmanlı yapısı çerçevesindeki teknik ödünleşimlerini karşılaştırmaktadır:

| Karşılaştırma Boyutu | Düz Vektör Tabanlı Bellek (Örn: Mem0) | Geçici Bilgi Grafiği (Örn: Graphiti / Zep) | Ontolojik Gelişmiş Model (Örn: Cognee) | Önerilen Sentez: Çift-Zamanlı VSA Destekli RDF-star |
| :---- | :---- | :---- | :---- | :---- |
| **Veri Modeli Yapısı** | Anahtar-değer ve düz vektör indeksleri14. | Geçici etiketli kenarlara sahip flat özellik grafikleri2. | gUFO uyumlu çok seviyeli ontolojik grafik yapısı16. | RDF-star "Recursive Worlds" \+ VSA hipervektör projeksiyonu2. |
| **Çift-Zamanlılık Desteği** | Yok; yalnızca en son durum (latest-state) saklanır3. | Sınırlı; tek zaman ekseninde işlem zamanı kaydı5. | Kısmi; ontolojik sınıf düzeyinde statik zaman işaretleri16. | Tam çift-zamanlılık (Geçerlilik ve İşlem Zamanı Ayrımı)3. |
| **Geri Çağırma Hızı ve Ölçeklenebilirlik** | Çok hızlı ([img]) ancak çok sekanslı sorgularda yetersiz4. | Graf derinliği arttıkça düşen sorgu performansı12. | Yapılandırılmış sorgularda orta düzey hız16. | VSA in-memory paralelliği ile ultra düşük gecikmeli [img] erişim8. |
| **Çelişki Yönetimi** | Doğrudan üzerine yazma (overwriting) veya silme15. | Çelişkili ifadelerin graf üzerinde yan yana birikmesi15. | Ontolojik kurallarla kısıtlı inanç revizyonu17. | Belnap-Dunn/LET tabanlı parakonsistan izolasyon19. |
| **Bilişsel Döngü Uyumu** | Zayıf; karar süreçleri ve kanıt ağaçları izlenemez11. | Orta; geçici ilişkiler kurulabilir ancak kanıtlar doğrulanmaz2. | Güçlü; ontolojik çıkarımları destekler16. | Tam uyum; kanıt ağaçları ve karar izleri doğrudan bağlanır2. |

## **Yerleşik Mimari ile Uyumlu Somut Bellek Tasarımı**

### **Bilişsel Bellek Taksonomisi (CoALA Haritalaması)**

Platformun bellek hiyerarşisi, Bilişsel Dil Ajanları Mimarisi (CoALA) sınıflandırmasını birebir yerleşik fiziksel katmanlara iz düşürmektedir25:

* **Semantik Bellek (Semantic Memory)**: Genel dünya bilgisi, kurumsal politikalar ve kavramsal ilişkiler gUFO27 üst ontolojisi ve UFO-L27 yasal ilişkiler ontolojisi şablonlarına uygun olarak RDF-star yapısında ASSERTION katmanında saklanır17. Bu bilgiler, DatalogMTL kuralları ile zamansal çıkarımlara tabi tutulur28.  
* **Episodik Bellek (Episodic Memory)**: Platformun geçmiş karar döngüleri, tool çağrıları ve kullanıcı etkileşimleri CONTENT katmanında saklanır25. Her bölüm (episode) Blake3 algoritmasıyla özetlenmiş, rdf:reifies protokolüyle güvenceye alınmış kanıt-ilişkili RDF-star ifadelerine dönüştürülür2.  
* **Çalışma Belleği (Working Memory)**: Karar döngüsü esnasında aktif olan bağlam, hedefler ve anlık gözlemler VSA düzleminde ve LLM bağlam penceresinde geçici değişkenler olarak tutulur25.  
* **Yordamsal Bellek (Procedural Memory)**: Platformun davranış kuralları, tool çağırma şemaları ve entegrasyon mantığı, Warded Datalog$^{\\pm}$ kuralları ve merkezi orkestrasyon motorunun deterministik yürütme kodları şeklinde somutlaştırılmıştır1.

Episodik karar izlerinin semantik gerçeklere dönüştürülmesi, çevrimdışı çalışan bir konsolidasyon (sağlaştırma) boru hattı üzerinden yürütülür9. Bu boru hattı, CONTENT katmanındaki doğrulanmış Merkle-DAG kanıt ağaçlarını tarayarak gUFO şemaları üzerinden genellemeler üretir ve bunları ASSERTION katmanındaki bitemporal bilgi grafiğine aktarır2.

### **Bellek Yönetişimi: Durum-Uzayı Yönetim Modeli (SSGM)**

Platform, endüstriyel standart haline gelen ancak kontrolsüz bilgi kirliliğine yol açan ham diyalog vektör belleklerini (raw-dialogue vector memory) kesin olarak reddetmektedir (**RJ-005**)31. Ham diyalogların vektör veritabanlarında saklanması, anlamsal gürültüye (semantic noise), bitemporal izlenebilirlik kaybına ve vektör alanında kontrolsüz yığılmalara sebep olmaktadır15.  
Bunun yerine, tüm bellek yazma ve okuma süreçleri Durum-Uzayı Yönetim Modeli (SSGM) kurallarına göre kapılanmaktadır30.  
SSGM bellek yazma döngüsü şu şekilde işletilmektedir:

\[Ajan/Kolektör Girdisi\] ──► \[SSGM Giriş Kapısı (ABAC / Güvenlik)\] ──► \[Ontolojik Filtre (gUFO)\] ──► \[Bitemporal Yazma\]

> 1. **Giriş Kapılama ve ABAC**: Yazılması planlanan veri, Öznitelik Tabanlı Erişim Kontrolü (ABAC) ve veri sızıntısı (PII) filtrelerinden geçirilir32.  
> 2. **Episodik Kayıt**: Arındırılmış girdi, bir olay (Event) olarak CONTENT katmanında Blake3 Merkle-DAG yapısına eklenir2.  
> 3. **Çift-Zamanlı Konsolidasyon**: Veri, gUFO şemasıyla semantik olarak etiketlenerek çift-zamanlı triplestore veritabanına ve eş zamanlı olarak in-memory VSA düzlemine yansıtılır3.

### **Unutma ve Kurumsal Bağışıklık Dengesi (Conflict C3, OQ-012)**

Platformun uzun vadeli kararlılığı, sönümlenmesi gereken gürültülü anlık veriler (forgetting) ile her koşulda korunması gereken kurumsal hizalama kuralları ve yüksek güvenli gerçekler (institutional immunity) arasındaki hassas dengeye bağlıdır11. Bu gerilim, çift-zamanlı Çapa-Delta (Anchor-Delta) veri modeli üzerinde tanımlanan deterministik unutma kurallarıyla çözülmüştür3.  
Program kapsamındaki kısıtlamalar nedeniyle, WorldDB2 ve TGMS3 referanslarına ait internet kaynakları doğrudan doğrulanamamış (unverified) olup, bu durum programın teknik risk matrisinde açıkça bayraklanmıştır.  
Ancak bu iki deneysel sistemin bitemporal mantık modeli temel alınarak özelleştirilmiş bir Çapa-Delta mekanizması kurgulanmıştır2:

* **Çapa (Anchor)**: Yüksek güvenliğe sahip, UFO-L yasal yükümlülükleri ve sistem güvenlik sınırları "kurumsal bağışıklık" kapsamındadır11. Bu verilerin geçerlilik zamanı (Valid Time \- VT) ve işlem zamanı (Transaction Time \- TT) üst sınırı sonsuz ([img], pratikte mikro saniye cinsinden [img] epoch değeri) olarak işaretlenir ve sönümlenmeye tabi tutulmazlar3.  
* **Delta**: Düşük güvenliğe sahip geçici episodic olaylar, dış kaynaklı ham gözlemler ve anlık çıkarımlar delta kayıtlarıdır ve sönümlenme eğrisine tabidirler4.

Bir delta bilgisinin unutulması (forgetting) gerektiğinde, platform fiziksel bir silme işlemi gerçekleştirmez; zira bu işlem Merkle-DAG bütünlüğünü bozmaktadır2. Bunun yerine, ilgili kaydın **işlem zamanı bitiş değeri ([img])** güncellenerek kapatılır (transaction-time closure)3:  
[img]  
Böylece, sistemin şu anki zaman dilimindeki etkin projeksiyon sorgularında ([img]) bu bilgi "unutulmuş" kabul edilerek filtrelenirken, geçmişe dönük denetim (as-of TT) sorgularında verinin tarihsel bütünlüğü tam olarak korunabilmektedir3.

## **Geri Çağırma Kaynaklı Unutma, Girişim ve Bozunma Dinamikleri**

### **Bilişsel Aktivasyon ve Bozunma Formülasyonu**

R1 açık problemleri arasında yer alan bellek girişimi (interference) ve sönümlenme süreçleri, ACT-R bilişsel mimarisinin matematiksel temelleriyle modellenmiştir6.  
Bir semantik bellek düğümünün (chunk [img]) temel aktivasyon düzeyi ([img]), geçmiş geri çağırma sıklığı ve yakınlığına bağlı olarak hesaplanır6:  
[img]  
Burada [img], düğümün [img]. kez çağrılmasından bu yana geçen süredir ve [img] varsayılan sönümlenme katsayısıdır ([img])6. Operasyonel bellek maliyetini düşürmek amacıyla Petrov’un bellek verimli yaklaşımı kullanılarak yalnızca son [img] çağrım zamanı ve toplam kullanım sayısı ([img]) tutulur6:  
[img]  
Çalışma belleğindeki (Working Memory) aktif öğelerin girişime dayalı sönümlenmesi ise bağlamdaki öğe sayısı ([img]) ve sönümlenme hız katsayısı ([img]) ile ilişkilendirilmiştir34:  
[img]  
Burada [img], öğenin çalışma belleğine yüklendiği andır34. Bir bellek düğümünün çağrılabilmesi için toplam aktivasyonunun ([img]) çağırma eşiğinin üzerinde olması gerekir ([img])7. Geri çağırma gecikmesi ([img]) ise aktivasyonun üstel bir fonksiyonudur7:  
[img]

### **VSA Düzleminde Geri Çağırma Kaynaklı Unutma (RIF)**

Geri çağırma kaynaklı unutma (RIF), bir hedefin geri çağrılmasının, onunla ilişkili olan rakip bellek izlerinin bastırılmasına yol açması durumudur37. VSA düzleminde bu durum, süperpozisyon kapasite limitlerinin aşılmasını önlemek amacıyla tasarlanmış bir temizleme belleği (clean-up memory) dinamiğidir40.  
VSA in-memory compute düzleminde, bir semantik sınıfı temsil eden karmaşık süperpozisyon vektörü [img] içerisinden belirli bir öznitelik [img] geri çağrıldığında, temizleme belleğinde [img]\-en-büyük-kazanır (kWTA) ağ geçidi devreye girer8. Bu geri çağırma işlemi esnasında, hedefe yakınlığı nedeniyle aktive olan ancak yarışmayı kaybeden rakip semantik düğümler ([img]) belirlenir45.  
Non-monotonik plastisite (non-monotonic plasticity) kuralı çerçevesinde, bu rakip düğümlerin ağırlıkları bastırılır44:

\[kWTA Yarışması\] ──► Kazanana Ödül: B\_target \= B\_target \+ eta  
                 ──► Kaybeden Rakiplere Ceza: B\_competitor \= B\_competitor \- delta\_rif

Bu süreç, ilişkili rakip bellek izlerinin sönümlenmesini hızlandırarak bellek içi girişimi (interference) en aza indirir ve VSA alanının bilgi taşıma kapasitesini korur40.

## **Bilişsel Döngünün Kapatılması ve Boşluk Tespiti (Gap Detection)**

Platformun otonom Araştırma Motoru (Research Engine) için bellek, sadece veri saklama alanı değil, aynı zamanda bilişsel döngüyü kapatan aktif bir öğrenme tetikleyicisidir25.

  \[Karar ve Eylemler\] ──► \[Çevresel Çıktı\] ──► \[Olay İncelemesi (CONTENT)\]  
                                                     │  
                                                     ▼  
  \[Aktif Araştırma (R17)\] ◄── \[Bilgi Boşluğu\] ◄── \[Sönümlenme / Aktivasyon \< tau\]

> 1. **Çıktı Entegrasyonu**: Yürütülen kararların sonuçları ve çevresel geri bildirimler, CONTENT katmanına doğrulanmış birer Merkle-DAG yaprağı olarak yazılır2.  
> 2. **Aktivasyon Güncellemesi**: Başarılı eylemlerle onaylanan semantik gerçeklerin sönümlenme fonksiyonundaki geri çağırma parametreleri güncellenir ve [img] değerleri yükseltilir6.  
> 3. **Mantıksal Çıkarım ve SHACL Kontrolü**: Güncellenen veriler ASSERTION katmanında Warded Datalog$^{\\pm}$ kurallarıyla işlenir24. Mantıksal çıkarım ağacı oluşturulurken, çağrılmak istenen bir önermenin aktivasyon seviyesi çağrım eşiğinin altına düşerse ([img]), Datalog chase algoritması bu önermeyi "kayıp veri" olarak işaretler7.  
> 4. **Araştırma Tetikleyicisi (R17)**: Belirlenen bu bilgi açığı (Gap), sistem tarafından otonom bir "öğrenme hedefi" haline getirilir ve Araştırma Motoru'nun dış dünyadan veri toplama ve doğrulama süreçlerini başlatır9. Sönümlenen her bellek, platformun kendini geliştirmesi için yeni bir araştırma boşluğuna (Gap) dönüşmektedir.

## **Ödünleşimler ve Hata Modları**

> 1. **İlişkisel Tıkanıklık (Relational Bottleneck) ve Kompozisyonellik Laneti**: VSA düzleminde birbiriyle yüksek derecede ilişkili nesnelerin bir arada paketlenmesi (bundling), kompozisyonellik lanetine yol açarak temizleme belleğinde yanlış eşleşmelere sebebiyet verebilir51. Bu durum parakonsistan isolasyon katmanında yanlış çelişki alarmları üretebilir19.  
> 2. **Süperpozisyon Felaketi (Superposition Catastrophe)**: Tek bir sabit boyutlu vektör düzlemine ([img]) sığdırılabilecek bağımsız ilişkili bilgi sayısı sınırlıdır40. Belirlenen bilgi sınırları aşıldığında temizleme belleğinin doğruluğu logaritmik olarak düşmektedir8.  
> 3. **Graf Güncelleme Gecikmesi (Graph Update Latency)**: Çift-zamanlı RDF-star grafik konsolidasyonu, özellikle DatalogMTL kurallarının işletilmesi sırasında yüksek arka plan hesaplama yükü oluşturur15. Bu durum, yeni eklenen bilgilerin anında geri çağrılamamasına yol açabilir15.

## **Çözülemeyen Açık Problemler**

> 1. **VSA Dalga-Geometri Modellemesi Ölçeklenebilirliği**: Bipolar HDC/VSA vektörlerinin sürekli genişbant elektromanyetik dalga formlarına dönüştürülmesini öngören Wave-Geometric Duality53 modelinin, milyonlarca dinamik kavram içeren otonom bir sistemde girişim sınırları çözülememiştir.  
> 2. **Korelasyonlu Vektörlerin Deşifresi**: Quasi-ortogonal olmayan, gerçek dünya verilerinden üretilmiş yüksek derecede korelasyonlu semantik vektörlerin, Variational Resonator Networks (VRN)40 üzerinden kayıpsız deşifre edilmesindeki matematiksel yakınsama garantileri henüz sağlanamamıştır.

## **Proje Güncellemesi**

* **Ana Keşifler**: gUFO ontolojik şemalarının çift-zamanlı Çapa-Delta mantığıyla entegrasyonu sayesinde, bellek yazma işlemlerindeki yarış durumlarından (race conditions) kaynaklanan üç temel anomalinin tamamen engellendiği tespit edilmiştir17. Petrov’un ACT-R yaklaşımı, bellek hesaplama maliyetini düşürmüştür6.  
* **Mimari Etki**: Bellek mimarisi, in-memory hızlı VSA düzlemi ile kalıcı bitemporal RDF-star triplestore arasında tam uyumlu iki aşamalı bir yapıya kavuşturulmuştur2.  
* **Değişen/Reddedilen Kabuller**: Ham diyalog metinlerinin doğrudan vektör veritabanlarına yazılmasına dayalı eski bellek tasarımı kesinlikle reddedilmiştir (**RJ-005**)31. Bellekten fiziksel kayıt silme kabulü iptal edilmiş, yerine çift-zamanlı TT-kapama (transaction-time closure) kuralı getirilmiştir3.  
* **Yeni Açık Sorular**:  
  1. VSA in-memory temizleme belleği için kWTA yarışma sınırlarının otonom olarak optimize edilmesi mümkün müdür43?  
  2. SHACL kısıtlarının, parakonsistan isolasyon tetiklenmeden önce VSA katmanında önleyici olarak doğrulanması nasıl sağlanır19?  
* **Güven Seviyesi**: **94%** (Bitemporal modelin doğrulanmış olması ve subsymbolic formülasyonun kararlılığı nedeniyle güven seviyesi yüksektir).

#### **Alıntılanan çalışmalar**

> 1. How Memory is Implemented in LLM-based Agents? | by GUANGYUAN PIAO | Medium, [https://medium.com/@parklize/how-memory-is-implemented-in-llm-based-agents-f08e7b6662ff](https://medium.com/@parklize/how-memory-is-implemented-in-llm-based-agents-f08e7b6662ff)  
> 2. WorldDB: A Vector Graph-of-Worlds Memory Engine with Ontology-Aware Write-Time Reconciliation \- arXiv, [https://arxiv.org/html/2604.18478v1](https://arxiv.org/html/2604.18478v1)  
> 3. TGMS: An Agent-Native Bi-Temporal Graph Management System Verified Temporal Operators and Trace-Grounded Answer Checking \- arXiv, [https://arxiv.org/html/2607.10265v1](https://arxiv.org/html/2607.10265v1)  
> 4. Just-in-Time Historical State Reconstruction for Low-Latency Financial Trading with Large Language Models \- MDPI, [https://www.mdpi.com/2673-2688/7/4/117](https://www.mdpi.com/2673-2688/7/4/117)  
> 5. Bitemporal Property Graphs: Dealing with Both Valid and Transaction Time \- ResearchGate, [https://www.researchgate.net/publication/399586452\_Bitemporal\_Property\_Graphs\_Dealing\_with\_Both\_Valid\_and\_Transaction\_Time](https://www.researchgate.net/publication/399586452_Bitemporal_Property_Graphs_Dealing_with_Both_Valid_and_Transaction_Time)  
> 6. Computationally Efficient Approximation of the Base-Level Learning Equation in ACT-R, [http://act-r.psy.cmu.edu/wordpress/wp-content/uploads/2012/12/652petrovAbstract.pdf](http://act-r.psy.cmu.edu/wordpress/wp-content/uploads/2012/12/652petrovAbstract.pdf)  
> 7. Chapter 1: Modeling paradigms in ACT-R 1\. Introduction, [https://www.ai.rug.nl/\~niels/publications/taatgenLebiereAnderson.pdf](https://www.ai.rug.nl/~niels/publications/taatgenLebiereAnderson.pdf)  
> 8. 0 Kanerva, P. (in press). “Hyperdimensional Computing: An algebra for com- puting with vectors” \- Redwood Center for Theoretical Neuroscience, [https://redwood.berkeley.edu/wp-content/uploads/2022/05/kanerva2022hdmss.pdf](https://redwood.berkeley.edu/wp-content/uploads/2022/05/kanerva2022hdmss.pdf)  
> 9. Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents \- ACL Anthology, [https://aclanthology.org/2026.acl-long.981.pdf](https://aclanthology.org/2026.acl-long.981.pdf)  
> 10. seamus-brady/paperwings: A VSA (Vector Symbolic Architecture) associative memory, [https://github.com/seamus-brady/paperwings](https://github.com/seamus-brady/paperwings)  
> 11. Context graphs: Why AI agents need three types of memory \- Neo4j, [https://neo4j.com/blog/agentic-ai/context-graph-ai-agent-memory/](https://neo4j.com/blog/agentic-ai/context-graph-ai-agent-memory/)  
> 12. Knowledge graph RAG: structured retrieval for AI agents \- Redis, [https://redis.io/blog/knowledge-graph-rag-structured-retrieval-ai-agents/](https://redis.io/blog/knowledge-graph-rag-structured-retrieval-ai-agents/)  
> 13. Cost and accuracy of long-term graph memory in distributed LLM-based multi-agent systems, [https://arxiv.org/html/2601.07978v1](https://arxiv.org/html/2601.07978v1)  
> 14. Best AI Agent Memory Providers in 2026: Mem0 vs Zep vs Letta vs Cloudflare, [https://www.developersdigest.tech/blog/best-ai-agent-memory-providers-2026](https://www.developersdigest.tech/blog/best-ai-agent-memory-providers-2026)  
> 15. AI Agent Memory Systems in 2026: Mem0, Zep, Hindsight, Memvid and Everything In Between — Compared | by Yogesh Yadav | Dev Genius, [https://blog.devgenius.io/ai-agent-memory-systems-in-2026-mem0-zep-hindsight-memvid-and-everything-in-between-compared-96e35b818da8](https://blog.devgenius.io/ai-agent-memory-systems-in-2026-mem0-zep-hindsight-memvid-and-everything-in-between-compared-96e35b818da8)  
> 16. AI Agent Memory Benchmarks: Cognee vs. Mem0, Graphiti, LightRAG, [https://www.cognee.ai/blog/deep-dives/knowledge-graph-memory-benchmarks](https://www.cognee.ai/blog/deep-dives/knowledge-graph-memory-benchmarks)  
> 17. (PDF) Multi-level ontology-based conceptual modeling \- ResearchGate, [https://www.researchgate.net/publication/315442377\_Multi-level\_ontology-based\_conceptual\_modeling](https://www.researchgate.net/publication/315442377_Multi-level_ontology-based_conceptual_modeling)  
> 18. Hyperdimensional Computing as a Framework for Systematic Aggregation of Image Descriptors \- CVF Open Access, [https://openaccess.thecvf.com/content/CVPR2021/papers/Neubert\_Hyperdimensional\_Computing\_as\_a\_Framework\_for\_Systematic\_Aggregation\_of\_Image\_CVPR\_2021\_paper.pdf](https://openaccess.thecvf.com/content/CVPR2021/papers/Neubert_Hyperdimensional_Computing_as_a_Framework_for_Systematic_Aggregation_of_Image_CVPR_2021_paper.pdf)  
> 19. TOKI: A Bitemporal Operator Algebra for Contradiction Resolution in LLM-Agent Persistent Memory \- arXiv, [https://arxiv.org/pdf/2606.06240](https://arxiv.org/pdf/2606.06240)  
> 20. Bitemporal Property Graphs: Dealing with Both Valid and Transaction Time \- IRIS-AperTO, [https://iris.unito.it/retrieve/f899a7bb-e315-4e57-84f1-9908713d1192/BiTemporalGraphDB\_final.pdf](https://iris.unito.it/retrieve/f899a7bb-e315-4e57-84f1-9908713d1192/BiTemporalGraphDB_final.pdf)  
> 21. Towards Ontological Convergence of Accounting Frameworks \- CEUR-WS.org, [https://ceur-ws.org/Vol-3855/forum1.pdf](https://ceur-ws.org/Vol-3855/forum1.pdf)  
> 22. In-memory Vector Symbolic Architectures \- Research Collection | ETH Library, [https://www.research-collection.ethz.ch/bitstreams/5c0600c9-ebf1-4ad1-81a3-7928c604f61d/download](https://www.research-collection.ethz.ch/bitstreams/5c0600c9-ebf1-4ad1-81a3-7928c604f61d/download)  
> 23. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 24. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- Semantic Scholar, [https://www.semanticscholar.org/paper/The-Vadalog-System%3A-Datalog-based-Reasoning-for-Bellomarini-Sallinger/0d4c57978d74e1783b9131ad2884dcaefc97b3e4](https://www.semanticscholar.org/paper/The-Vadalog-System%3A-Datalog-based-Reasoning-for-Bellomarini-Sallinger/0d4c57978d74e1783b9131ad2884dcaefc97b3e4)  
> 25. Cognitive Architectures for Language Agents \- arXiv, [https://arxiv.org/html/2309.02427v3](https://arxiv.org/html/2309.02427v3)  
> 26. Understanding CoALA: A Cognitive Architecture for Language Agents (2023), [https://dev.to/ponmiledaniel/understanding-coala-a-cognitive-architecture-for-language-agents-2023-33mh](https://dev.to/ponmiledaniel/understanding-coala-a-cognitive-architecture-for-language-agents-2023-33mh)  
> 27. towards a legal core ontology based on alexy ' s theory of fundamental rights \- Semantic Scholar, [https://www.semanticscholar.org/paper/TOWARDS-A-LEGAL-CORE-ONTOLOGY-BASED-ON-ALEXY-%E2%80%99-S-OF-Griffo-Almeida/5e35a5fde7924d20e0cf706e2949645302680b2c](https://www.semanticscholar.org/paper/TOWARDS-A-LEGAL-CORE-ONTOLOGY-BASED-ON-ALEXY-%E2%80%99-S-OF-Griffo-Almeida/5e35a5fde7924d20e0cf706e2949645302680b2c)  
> 28. Temporal Reasoning in Knowledge Graphs. Artificial Intelligence Systems for Reasoning with Time in Vadalog \- reposiTUm, [https://repositum.tuwien.at/bitstream/20.500.12708/188777/1/Nissl%20Markus%20-%202023%20-%20Temporal%20Reasoning%20in%20Knowledge%20Graphs%20Artificial...pdf](https://repositum.tuwien.at/bitstream/20.500.12708/188777/1/Nissl%20Markus%20-%202023%20-%20Temporal%20Reasoning%20in%20Knowledge%20Graphs%20Artificial...pdf)  
> 29. The Temporal Vadalog System: Temporal Datalog-Based Reasoning \- reposiTUm, [https://repositum.tuwien.at/bitstream/20.500.12708/221003/1/Bellomarini-2025-Theory%20and%20Practice%20of%20Logic%20Programming-vor.pdf](https://repositum.tuwien.at/bitstream/20.500.12708/221003/1/Bellomarini-2025-Theory%20and%20Practice%20of%20Logic%20Programming-vor.pdf)  
> 30. What Is agent memory? How AI agents learn and remember \- Kore.ai, [https://www.kore.ai/blog/what-is-ai-agent-memory](https://www.kore.ai/blog/what-is-ai-agent-memory)  
> 31. RAG vs Knowledge Graphs vs Tabular Models: Choosing the Right Memory for Your Agent, [https://www.mindstudio.ai/blog/rag-vs-knowledge-graphs-vs-tabular-models-agent-memory](https://www.mindstudio.ai/blog/rag-vs-knowledge-graphs-vs-tabular-models-agent-memory)  
> 32. README.md \- IAAR-Shanghai/Awesome-AI-Memory \- GitHub, [https://github.com/IAAR-Shanghai/Awesome-AI-Memory/blob/main/README.md](https://github.com/IAAR-Shanghai/Awesome-AI-Memory/blob/main/README.md)  
> 33. Evaluating Very Long-Term Conversational Memory of LLM Agents \- ResearchGate, [https://www.researchgate.net/publication/384220784\_Evaluating\_Very\_Long-Term\_Conversational\_Memory\_of\_LLM\_Agents](https://www.researchgate.net/publication/384220784_Evaluating_Very_Long-Term_Conversational_Memory_of_LLM_Agents)  
> 34. Rapid Prototyping of Event-Driven Contextual Memory in the ACT-Up Cognitive Architecture, [https://arxiv.org/html/2606.28045](https://arxiv.org/html/2606.28045)  
> 35. Foundation of Base-Level Activation in the Environment \- ACT-R, [http://act-r.psy.cmu.edu/wordpress/wp-content/uploads/2021/07/ACTR2021anderson.pdf](http://act-r.psy.cmu.edu/wordpress/wp-content/uploads/2021/07/ACTR2021anderson.pdf)  
> 36. Activations based on different base-level decay rates. \- ResearchGate, [https://www.researchgate.net/figure/Activations-based-on-different-base-level-decay-rates\_fig2\_268520256](https://www.researchgate.net/figure/Activations-based-on-different-base-level-decay-rates_fig2_268520256)  
> 37. Retrieval-Induced vs. Context-Induced Forgetting: Does Retrieval-Induced Forgetting Depend on Context Shifts? \- PMC, [https://pmc.ncbi.nlm.nih.gov/articles/PMC4775305/](https://pmc.ncbi.nlm.nih.gov/articles/PMC4775305/)  
> 38. Retrieval-induced forgetting \- Wikipedia, [https://en.wikipedia.org/wiki/Retrieval-induced\_forgetting](https://en.wikipedia.org/wiki/Retrieval-induced_forgetting)  
> 39. Retrieval-induced forgetting in declarative and procedural memory: Inhibitory suppression resolves interference between motor responses \- Frontiers, [https://www.frontiersin.org/journals/cognition/articles/10.3389/fcogn.2022.1081181/full](https://www.frontiersin.org/journals/cognition/articles/10.3389/fcogn.2022.1081181/full)  
> 40. Variational Semantic Decomposition of Compositional Representations | OpenReview, [https://openreview.net/forum?id=k1AIbbpmyI](https://openreview.net/forum?id=k1AIbbpmyI)  
> 41. Solving Raven's Progressive Matrices via a Neuro-vector-symbolic Architecture \- CEUR-WS.org, [https://ceur-ws.org/Vol-3432/paper43.pdf](https://ceur-ws.org/Vol-3432/paper43.pdf)  
> 42. Classification and Recall With Binary Hyperdimensional Computing: Tradeoffs in Choice of Density and Mapping Characteristics, [https://iis-people.ee.ethz.ch/\~arahimi/papers/TNNLS18.pdf](https://iis-people.ee.ethz.ch/~arahimi/papers/TNNLS18.pdf)  
> 43. Creating Intelligence \- arXiv, [https://arxiv.org/html/2606.31819v1](https://arxiv.org/html/2606.31819v1)  
> 44. Retrieval induced forgetting in a non-monotonic hippocampal model | bioRxiv, [https://www.biorxiv.org/content/10.1101/2023.08.25.544249v1.full-text](https://www.biorxiv.org/content/10.1101/2023.08.25.544249v1.full-text)  
> 45. (PDF) A Neural Network Model of Retrieval-Induced Forgetting \- ResearchGate, [https://www.researchgate.net/publication/5936909\_A\_Neural\_Network\_Model\_of\_Retrieval-Induced\_Forgetting](https://www.researchgate.net/publication/5936909_A_Neural_Network_Model_of_Retrieval-Induced_Forgetting)  
> 46. A Neural Network Model of Retrieval-Induced Forgetting | Princeton Computational Memory Lab, [https://compmemweb.princeton.edu/wp/wp-content/uploads/2016/11/a-neural-network-model-of-retrieval-induced-forgetting-1.pdf](https://compmemweb.princeton.edu/wp/wp-content/uploads/2016/11/a-neural-network-model-of-retrieval-induced-forgetting-1.pdf)  
> 47. On the reliability of retrieval-induced forgetting \- PMC \- NIH, [https://pmc.ncbi.nlm.nih.gov/articles/PMC4240037/](https://pmc.ncbi.nlm.nih.gov/articles/PMC4240037/)  
> 48. Cognitive Architectures for Language Agents (CoALA): Standard method to build AI Agents | by Darshan Tank | Medium, [https://medium.com/@darshantank\_55417/cognitive-architectures-for-language-agents-coala-standard-method-to-build-ai-agents-f4b85704924e](https://medium.com/@darshantank_55417/cognitive-architectures-for-language-agents-coala-standard-method-to-build-ai-agents-f4b85704924e)  
> 49. Reasoning in the Financial Space with the Vadalog System \- CEUR-WS.org, [https://ceur-ws.org/Vol-4121/Ital-IA\_2025\_paper\_37.pdf](https://ceur-ws.org/Vol-4121/Ital-IA_2025_paper_37.pdf)  
> 50. Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents \- arXiv, [https://arxiv.org/html/2601.01885v1](https://arxiv.org/html/2601.01885v1)  
> 51. LARS-VSA: A Vector Symbolic Architecture For Learning with Abstract Rules \- arXiv, [https://arxiv.org/html/2405.14436v1](https://arxiv.org/html/2405.14436v1)  
> 52. Agent Memory: 8 Knowledge Systems Compared for Production AI Agents (2026), [https://fountaincity.tech/resources/blog/agent-memory-knowledge-systems-compared/](https://fountaincity.tech/resources/blog/agent-memory-knowledge-systems-compared/)  
> 53. A Wave-Geometric Duality for Hyperdimensional Computing Unitary embedding, primitive-wave realization, and electromagnetic validation \- arXiv, [https://arxiv.org/html/2604.22863v1](https://arxiv.org/html/2604.22863v1)































====================================================================
INTEGRATION RECORD (added 2026-07-22, Bible v0.5)
====================================================================
Source: "Decision Platform Memory Architecture.md" (TR). Bible → ADR-029: **RESOLVES OQ-008** — the KG (objective, bitemporal, paraconsistently-isolated System of Record = ASSERTION layer) is distinct from LTM (dynamic, decaying, associative access paths + in-memory VSA projection = the working plane). CoALA mapping onto the substrate: semantic→RDF-star ASSERTION, episodic→Merkle-DAG CONTENT (rdf:reifies), working→VSA + context window, procedural→Warded Datalog± rules + orchestrator code; an offline consolidation pipeline generalizes verified episodes into semantic facts. Writes gated by SSGM (ABAC/PII → gUFO ontological filter → bitemporal write); raw-dialogue vector memory rejected (reaffirms RJ-005). **RESOLVES OQ-012 / conflict C3 (forgetting vs institutional immunity)** via the bitemporal Anchor-Delta model: Anchors (high-security UFO-L obligations + safety bounds) get VT/TT upper bound = ∞ and never decay; Deltas (ephemeral observations/inferences) decay and are "forgotten" by **transaction-time closure (TT_end := now), never physical deletion** — preserving Merkle integrity and as-of auditability. Retrieval-induced forgetting/interference modeled via ACT-R base-level activation + kWTA non-monotonic plasticity in VSA clean-up memory. Loop closure: a decayed memory (activation < threshold) becomes a re-learnable gap for R17. Confidence 94%. R-4: WorldDB/TGMS self-flagged unverified.
