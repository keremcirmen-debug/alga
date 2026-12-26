# Özet

EBSL tabanlı Subjective Logic (Öznellik Mantığı) belgelere dayalı bilginin kanıt (p,n) değerlerinden türetilen (inanç-belirtimsizlik-şüphe vb.) fikirlerle (düşünceler) ele alınmasını sağlar【3†L118-L127】【25†L11-L18】. Bu yaklaşımla epistemik belirsizlik (bilgi eksikliğinden kaynaklanan) birincil olarak modellenir; aleatorik belirsizlik (örneklem/intrinsik rastgelelik) ise lokal MEBN/PR-OWL alt modellerinde ele alınır. Güven ağı üzerinde, EBSL indirim kuralı (☒) kullanılarak bilgi yoluyla taahhüt taşınır; çoklu kaynaklardan gelen görüşler ise cumulative (CBF), averaging (ABF) veya constraint (BCF) füzyon operatörleriyle birleştirilir. Bu operatörlerin seçimi, kaynakların birbirinden bağımsızlığına göre yapılır: bağımsızsa CBF (kanıt toplama), bağımlı/örtüşmüyorsa ABF (ortalama), güçlü çelişkide BCF (çelişki inancını koruma) tercih edilir. Çok aşamalı akıl yürütmede güven, ara aşamalarda belirsizlik artışıyla yayılır; PSL yumuşak kuralları ise görüşlerde ek belirsizlik (düşük “güven”) olarak işlenir. Parakonstant (Belnap) “Both” değeri çelişkiyi gösterir; bu genelde iki zıt görüşün eşit ağırlıklı olduğu bir durumu ifade eder (örneğin b=d≈0.5, u≈0).

Üst tasarım önerisi: Evrensel Karar Zekası platformumuzda, kanıt (p,n) → (b,d,u,a) dönüşümü EBSL ile yapılır【3†L118-L127】. EBSL indirim kuralı, X’in güvendiği Y’nin görüşünü ağırlıklandırır【5†L222-L230】. Karar vermede ise karmaşık hesaplamalar için PSL benzeri yumuşak kural motoru kullanılabilir; bir sonuç, X’in görüşü (b,d,u) ve “her iki görüş birden” çelişki durumunda esasen u yükseltecek biçimde işlenir. Aşırı özgüvene karşı kalibrasyon olarak güven skorları gözlenip yeniden değerlendirilir, gerektiğinde belirsizlik arttırılır.

Özetle, Subjective Logic/EBSL temel alınacak; PR-OWL/MEBN yalnızca aleatorik alt modellerde, sonuçlarını SL’ye dönüştürecek şekilde kullanacağız. Bu, bellek ve performansı kontrol altında tutarken belirsizlikleri uygun şekilde ayırmamızı sağlar【25†L11-L18】【5†L222-L230】.

## Analiz ve Karşılaştırma

Aleatorik vs Epistemik Belirsizlik: Aleatorik, doğal rastlantısallık; epistemik, bilgi eksikliği demektir【25†L11-L18】. Subjective Logic’te (SL) (b,d,u,a) fikri, kanıt koleksiyonu (p,n) üzerinden epistemik belirsizliği (u) açıkça tutar【3†L118-L127】. Bu nedenle epistemik belirsizlikler SL ile yönetilir; aleatorik süreçler için PR-OWL/MEBN gibi olasılıksal alt-modeller tercih edilebilir. Örneğin bir hava durumu modeli aleatorik nedenlerden bahsederken, gözlemci ve sensör güveni epistemik bir meseledir. PR-OWL/MEBN karmaşık olasılık ilişkilerini ifade eder fakat küresel bilgi grafiği için ağırdır. Bu nedenle MEBN yapıları, ancak spesifik alanlarda (örn. fiziksel süreç simülasyonu) “yerel aleatorik” belirsizlikleri modellemek için kullanılır; sonuçlar daha sonra (örn. Dirichlet dağılımı üzerinden) Subjective Logic’e dönüştürülür. Bu yaklaşım, SL’nin epistemik açıklarını yönetirken, intrinsik rastlantısallığı PR-OWL alt yapısı içinde tutar【25†L11-L18】.

Görüşlerin Füzyonu (CBF/ABF/BCF):

CBF (Kümülatif İnanç Füzyonu): Gerçekten bağımsız kaynaklardan gelen kanıtları toplar. İki bağımsız görüşün (p_x,n_x) ve (p_y,n_y) kanıtları basitçe toplanarak yeni görüş elde edilir【5†L153-L161】.

ABF (Ortalama İnanç Füzyonu): Kaynakların bağımsız olmadığı veya kısmen örtüştüğü durumlar için uygundur. Kanıtlar toplansa bile fazlaca güven artmayacaksa bunları eşit ağırlıkla ortalamak daha iyidir. Pratikte eğer çoklu kaynakların aynı veriyi görmüş olma ihtimali varsa ABF kullanılır.

BCF (İnanç-Kısıtlama Füzyonu): Çelişen görüşler ve farklı baz oranları durumunda kullanışlıdır. Dempster kuralının Subjective Logic’e uyarlanmış halidir【9†L551-L559】. Çelişki yüksekse (örn. temyize uğrayan hipotezlerde) BCF kullanarak her görüşün inancını koruruz.

Seçim Kriterleri: Güven katsayısı şebekesinde kaynaklar arasında bağımsızlık bilgisi varsa CBF, yoksa ABF. Çelişkinin belirlendiği durumlarda BCF’ye başvurulur. Örneğin çok büyük ancak benzer veri setine dayanan raporlar ABF ile ortalanabilir. Birbirini dışlayan raporlar ise BCF ile yumuşatılır (uncertainty artar).

Güven İndirgeme ve Çoklu Kaynak:EBSL, ☒ operatörüyle güveni indirger (g(x) faktörüyle kanıtı ölçeklendirir)【5†L222-L230】. Bu sayede A'nın B'ye güvendiği derecesiyle B'den gelen kanaat kısmen aktarılır. İndirgeme operatörü dağıtılabilir: $x☒(y_1⊕y_2)=(x☒y_1)⊕(x☒y_2)$【5†L237-L242】, yani paralel olarak bağımsız alt-küme füzyonları yapılabilir. İpuçları: g(x) genelde x’in inancına (x_b) veya güven değerine dayanır (örneğin g(x)=x_b). Çok sayıda dolambaçlı güven yolu (10^8+ kanıt) için, güven matrisinin R_{ij} = A_{ij} ⊕ Σ_k (R_{ik} ☒ A_{kj}) denklemine göre çözülmesi önerilir【5†L267-L270】. Bu denklemin iteratif ya da matris yöntemiyle çözümü büyük şebekelerde tutarlı sonuçlar verir. Büyük füzyon zincirlerinde ölçeklenebilirlik açısından, en büyük yük indirgeme ve toplama adımlarındadır; EBSL’nin lineer cebirsel formülasyonları kullanılarak paralelleştirme mümkündür. Ancak kanıtlar biriktiğinde belirsizlik hızla azalabilir; bu yüzden basit doğrusal artış yerine kademeli (kümülatif) ya da sabitleme (uncertainty maximize) stratejileri uygulanabilir. Örneğin epistemik CBF yaparken, önce tüm bilgileri kümülatif olarak toplar, sadece nihai kararda belirsizliği yeniden maksimize eder【9†L508-L517】. Bu, aşama aşama güvenin aşırı düşmesini önler.

| Yaklaşım | Uncertainty Modeli | Avantajlar | Dezavantajlar |
|---|---|---|---|
| Öznellik Mantığı (EBSL) | (b,d,u,a) fikir + indirgeyici☒ | Açık epistemik belirsizlik; ağlarda ölüme dayanıklı; dağıtılabilir【5†L237-L242】【5†L267-L270】 | Katı olasılıksal bağlantılar modeli zor; hiperparametreler (g fonksiyonu vs) ayarlanmalı |
| PR-OWL/MEBN | Tam olasılıksal model (MEBN) | Ayrıntılı aleatorik modelleme; zengin mantık ifadeleri | Ölçeklenmez, büyük grafiklarla yavaş; epistemik belirsizlik açık tutulmaz |
| Klasik DS/Olasılık | Dempster-Shafer / Fuzzy vs Bayes | İyi bilinen yöntemler; istatistiksel kurallar | Belirsizlik tipi karışık; ağır hesap; çelişkilere duyarlı |
| PSL (Yumuşak Mantık) | Sürekli doğruluk değerleri [0,1] | Sabit skorlar; ölçeklenebilir optimizasyonlar | Epistemik belirsizlik modeli yok; güven bağı hesaba katılmaz |

Tablodan görüleceği gibi, Subjective Logic + EBSL belirsizliğe dair net teorik altyapı sunar ve bilgi-düşük ortamlarda avantajlıdır【25†L11-L18】. PR-OWL/MEBN ise karmaşık probabilistik ilişkilerde güçlü fakat ölçek problemi vardır. Soft logic (PSL) benzeri yaklaşımlar hesaplaması kolay olsa da belirsizliği dolaylı işler.

## Önerilen Tasarım Detayı

Temel Temsiliyet: RDF/RDFS/OWL ontoloji katmanında her iddiaya Subjective Logic fikri (b,d,u,a) bağlı tutulacak. (b,d,u) kanıta (p,n) sayımlarıyla ilişkilidir【3†L118-L127】. Ontoloji+Assertion katmanında (b,d,u) değiş tokuşu yapılabilir; RDF-star formatında bitemporal kanıtlar kaydedilir.

İndirme Kuralı: Kaynak güveni ilişkileri için EBSL’in ☒ kuralını kullanacağız【5†L222-L230】. Örneğin Akıllı A’ya yönelik kanıt olarak B’den gelen (b_B,d_B,u_B,a_B) görüş, A’nın B’ye olan güven görüşü x ile indirgendiğinde yeni görüş elde edilir. g(x) = x_b gibi bir fonksiyon doğal bir seçimdir (A’nın B’ye inancı kadar bilgi geçer). Bu, A’nın B’ye güvenini uç değerlerde 0 veya 1’den uzak tuttuğu için aşırı belirsizleşmeyi önler.

Birleştirme Operatörleri: Bir öğeyi birden çok kaynaktan değerlendireceksek CBF ya da ABF uygulanacak. Kaynaklar birbirinden bağımsızsa (ör. tamamen farklı anketörler, bağımsız sensörler) CBF kullanılarak inançlar toplanır (farklı kanıtlar sentezlenir)【5†L153-L161】. Kaynaklar örtüşüyorsa (ör. benzer veri kaynakları) ABF ile ortalama alınır (aşırı netlik engellenir). Çoklu çelişkide (A ve B birbirine tamamen zıt iddialar) BCF ile çözüm aranır; bu durumda genellikle sonuç çok yüksek belirsizlik verir.

Parakonstant Mantık: Çelişki durumunda kayıtlar izole edilmek üzere özel saklama alanına (Belnap “her ikisi” tipi) alınır. Bir “Both” durumu oluşursa onu ya yukarıdaki ABF/BCF yöntemiyle ele alırız ya da görüşü yüksek u (çoğunlukla b≈d, u büyür) yapan bir mantık uygularız. Örneğin iki zıt görüş eşit kanıt içeriyorsa b=d=0.5, u≈0 kabul edilebilir. Bu, karar işlem katmanına gelmeden önce iki görüşün çelişkisini simetrik belirsizlik olarak yansıtır.

PSL Entegrasyonu: OWL katmanındaki kurallar yerine, Karmaşık karar kuralları için Probabilistic Soft Logic benzeri yumuşak doğruluk modelleri (ör. weighted Horn kuralları) kullanılacak. Bunlar da (b,d,u) cinsinden yorumlanabilir: bir kural ağırlığı kadar inanç aktarımı yapılırken, kuralın kalibre edilmemişliği direkt olarak yüksek bir u ile sonuçlanır. Bu sayede kural hatalarının sonucu azbelirsizlikle alınır.

Geri Besleme Döngüsü: Nihai Karar katmanından çıkan eylem sonuçları geri dönüp kanıt katmanını günceller. Bu durumda yeni kanıtlar (p,n) Subjective Logic fikirlerine eklenir ve belirsizlikler yeniden hesaplanır. Böylece sistem sürekli yeniden denetim altında kalır.

## İyileştirmeler, Riskler ve Zorluklar

İşlem Maliyetleri ve Ölçek: 10^8+ kanıtı gerçek zamanlı birleştirmek zordur. Bu yüzden yukarıdaki operatörleri paralel ve kademeli kullanacağız. Örneğin, altküme füzyonları kümelenir (her alt-ağırlık için ayrı CBF/ABF); sonrasında sonuçlar birleştirilir. EBSL’nin dağıtılabilir doğası ([5†L237-L242]) bu açıdan faydalıdır. Buna rağmen sonuçların sürekli normalize edilmesi ve otomatik olarak karmaşıklık artışı yaşanmaması için merkezileştirilmiş zaman damgaları, delta uygulamaları kullanılabilir.

Aşırı Özgüven (Overconfidence): Kanıtlar arttıkça belirsizlik genellikle azalır, ama modeller gerçekte bu kadar kesin olmayabilir. Kalibrasyon adımı kritik: Bir birleştirme sonucu (b,d,u) verildikten sonra, geçmişte benzer durumlarda başarımı gözlemlenerek b ve u değerleri uygun şekilde düzeltilir. Örneğin güven aralıkları beklenenden fazla dar çıkıyorsa u sistematik olarak yükseltilir. İnsana iletişim için reliability diagramları, güven-skora karşı gerçek başa çıkma oranı grafikleri kullanılabilir; veya basitçe, kabul kararlarında belirli eşik değerler getirilir. Örneğin eylem özerkliği için ancak b>0.8 ve u<0.2 ise “tam otomatik” mod, aksi halde insan onayı gerektirecek bir puanlama politikası uygulanabilir. Bu tür progressive autonomy eşiği, Risk Yönetimi (RM-3) ile entegre olur.

Çatışan Kurallar: Parakonstant yaklaşımda, eğer birden çok kural veya kaynak çelişiyorsa hepsi saklanır ama nihai yorumdan izole edilir. Bu da bellek yükünü artırabilir. Ayrıca Subjective Logic’in DBEs (Directed Belief Estimates) üzerindeki aritmetiği bazen komplike sonuçlar doğurabilir; doğrusal olmayan etki için belki düzeltici önlemler (örneğin çelişki durumlarında u’yu 1’e çekmek) gerekir.

Açık Sorunlar: Özellikle çalma güvencesi (source indendence) belirlemek zor. Gerçek dünyada iki kaynağın ne kadar bağımsız olduğu her zaman belli değildir; bu ayrımı yapmak özneldir. Ayrıca çoklu aşamalı belirsizlik propagasyonu formülasyonu halen sıkıntılıdır: Her akıl yürütme adımında inanç kaybı ve belirsizlik artışı nasıl istikrarlı hesaplanır? PSL ile nasıl birleşeceği de açık: PSL doğruluk değerleri nasıl (b,d,u) içine alınır? Bunlar ileri araştırma gerektiriyor.

## Proje Güncellemesi

Başlıca Keşifler: Subjective Logic (EBSL) ana akıl zemini için uygundur; epistemik belirsizlikleri doğrudan yönlendirir ve kanıt temelli akışı yönetir【3†L118-L127】【5†L222-L230】. Yeni EBSL indirim kuralı (☒) indirgeme hatalarını ortadan kaldırıyor【5†L222-L230】, bu da karmaşık güven ağlarında tutarlılık sağlıyor【5†L267-L270】. Epistemik-kümülatif füzyon stratejisi (e-CBF) belirsizliği nihai değerlendirmeye kadar koruyor【9†L508-L517】.

Mimari Etkisi: Belirginleşti ki Subjective Logic katmanı, içerik/Ana Ontoloji katmanıyla doğrudan entegre çalışmalı; böylece W3C kriptografik imzalanmış RDF kayıtlarına (KANIT katmanı) kolayca referans verebiliyoruz. PR-OWL alt-modelleri yalnızca belirlenmiş olay/ölçek alt sorunlarında sınırlandırılmalı. PSL entegrasyonu, OWL kuralları yerine esnek bir inanç güncelleme mekanizması olarak düşünülüyor.

Değiştirilen/Kabul Edilmeyen Varsayımlar: Önceki projeksiyonlarda full probabilistic MEBN tabanlı belirsizlik düşünülüyordu. Şimdi bunu küçülttük: Evrensel sistemin tamamını MEBN yapmak fazla maliyetli bulundu. Bunun yerine SL merkezli bir kombine yaklaşım benimsendi. Ayrıca dogmatik fikirler (u=0) kullanımdan çıkarıldı; tüm inançlar nihai olarak bir miktar belirsizlik taşımalı. EBSL indirimde g(x) seçimine karar verilirken varsayılan olarak g(x)=x_b alıyoruz.

Açık Sorular: Güven inancının doğruluğu nasıl test edilecek? (Örnek: A çok güvenilir mi, yoksa aşırı optimism içeren bir görüş mü?). İndirgeme fonksiyonu g(x) bağlam bazlı mı olmalı (örn. görevin kritikliğine göre)? Uzun zincirler boyunca EBSL işlemleri toplu olarak nasıl hızlandırılabilir? Çok kaynaklı çelişkili iddiaları yönetirken BCF’yi pratikte nasıl ölçeklendireceğiz? Bu sorular çalışmalarla ele alınmalı.

Güven Seviyesi: Mimari prensiplerinin ve SL/EBSL matematiğinin geçerliliğine %90 güveniyoruz. Kalibrasyon stratejileri ve PSL ile entegrasyonun etkinliği ise %60-70 arası tahmin ediliyor; bunlarda deneysel doğrulamaya ihtiyacımız var. Genel olarak önerilen belirsizlik katmanının, mimariyle tutarlı ve tam bir şekilde epistemik belirsizliği yöneteceğine dair yüksek bir güven var【25†L11-L18】【5†L222-L230】.


====================================================================
INTEGRATION RECORD (added 2026-07-22, Bible v0.4)
====================================================================
Source: "Özet.docx" (TR; this is Research 12, Confidence & Uncertainty — shorter and lower-citation than siblings). Bible mapping → ADR-021 (Subjective Logic/EBSL primary for epistemic uncertainty; PR-OWL/MEBN confined to local aleatoric sub-models converted to SL via Dirichlet; fusion CBF/ABF/BCF selected by source (in)dependence — independent→CBF, overlapping→ABF, strong-conflict→BCF; trust discounting via EBSL scalar operator; large trust networks solved via the fixed-point trust-matrix equation R_ij = A_ij ⊕ Σ_k (R_ik ⊘ A_kj); **e-CBF** = epistemic cumulative fusion that maximizes uncertainty only at the final step to prevent overconfidence; calibration via progressive-autonomy thresholds e.g. b>0.8 ∧ u<0.2 → full autonomy else human approval, forward-link RM-3). Belnap "Both" maps to high-u (b≈d) — reconciled with R10's richer Opinion Tetrahedron (b,d,u,c), which is the preferred formalism. Dogmatic opinions (u=0) banned — all beliefs carry residual uncertainty. Confidence self-reported: SL/EBSL math ~90%, calibration+PSL integration 60-70% (needs empirical work). Weakest-cited doc of the wave; its math rests on established Subjective Logic literature but the doc itself provides few verifiable external sources (R-1/R-4). Open: source-independence detection, multi-stage uncertainty propagation stability, PSL↔(b,d,u) mapping.
