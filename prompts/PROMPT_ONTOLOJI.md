# Derin Araştırma İstemi #4 — Ontolojiyi Besleyecek Kaynaklar

> Bunu Gemini Deep Research'e olduğu gibi yapıştır. Bu istem **fiyat ve piyasa
> verisi hakkında değil.** Onu ayrı bir istem (`PROMPT_VERI_KAYNAKLARI_3.md`)
> kapsıyor. Burada aradığım şey **anlam katmanı**: varlıklar, kimlikler,
> ilişkiler, kurallar ve failler.

---

## Ne kuruyoruz

Türkiye sermaye piyasaları için bir karar zekâsı sistemi. Elimizde 981.831 KAP
bildirimi, 1,7 milyon fiyat satırı ve XBRL etiketli binlerce finansal tablo var.
Her kayıt **iki zaman ekseni** taşıyor: olayın gerçekleştiği an (`valid_time`) ve
piyasanın onu **öğrenebildiği** an (`tx_time`). Sorgular ikincisine göre
filtreleniyor, böylece geçmişi simüle ederken sızıntı olmuyor.

Kurulu ve tek tek çalıştığı doğrulanmış akıl yürütme motorlarımız: **pycozo**
(Datalog), **meteor-reasoner** (DatalogMTL), **pySHACL**, **z3-solver**,
**clingo** (ASP), **pyoxigraph** (RDF-star), **PyNaCl** (Ed25519), **DuckDB**,
**networkx**, artı kendi yazdığımız Belnap-Dunn dört değerli mantık.

**Sorun şu: hiçbiri gerçek veriye bağlı değil, çünkü ortada bir ontoloji yok.**
Bu araştırma o boşluğu doldurmak için.

---

## Sistemin şu an yapamadığı ve ontolojinin çözmesi gereken şeyler

Somut olsun diye kendi eksiklerimizi yazıyorum; araştırmanı bunlara göre yönlendir.

1. **Şirket ile hisse kodunu ayıramıyoruz.** Kod değişiyor, şirket kalıyor.
   Birleşme, bölünme, borsadan çıkma, isim değişikliği hepsi aynı torbada.
2. **Fail (kurum) kavramı yok.** Bir sektör düzenleme yüzünden düştüğünde,
   geri testimiz hareketi o hafta bildirim yapan şirkete yazıyor.
3. **Rejim kavramı yok.** 2010-2026 arasını tek bir dünyaymış gibi havuzluyoruz.
4. **Ölçü birimi değişimini takip etmiyoruz.** 2023'te enflasyon muhasebesine
   geçilmiş (kendi verimizde görüyoruz: düzeltme içeren rapor oranı %64'e, sonra
   %96'ya çıkıyor) — yani 2022 ile 2024 bilançosu aynı cetvelle ölçülmemiş.
5. **Çelişkiyi taşıyacak yapımız yok.** İki kaynak farklı şey söylediğinde
   birini seçip diğerini atıyoruz ve neyi attığımızı unutuyoruz.

---

## Araştırmanı istediğim altı başlık

### 1. Hazır finansal ontolojiler ve standartlar — sıfırdan yazmayalım

- **FIBO (Financial Industry Business Ontology):** kapsamı ne, lisansı ne,
  Python'dan kullanılabilir bir dağıtımı var mı (OWL/RDF dosyaları nerede)?
  Bizim ihtiyacımızın ne kadarını karşılar, nerede yetersiz kalır?
- **ISO 20022** ve **ISO 15022** kurumsal işlem (corporate action) kod
  listeleri: temettü, bölünme, birleşme, sermaye artırımı gibi olayların
  standart kodları. Bu listeler bedava alınabiliyor mu? Bizim KAP konularımızı
  bu standarda eşlemek mantıklı mı?
- **XBRL taksonomileri:** KAP'ın `kap-fr_*` taksonomisinin resmî etiket
  dosyaları nerede yayımlanıyor? Bizde 1.157 farklı etiket var ve isimleri
  şifreli (örnek: `kap-fr_CurrentBorowings` — evet, KAP tek 'r' ile yazmış).
  Bunları Türkçe/İngilizce adlarına ve **hesap gruplarına** (dönen varlık,
  duran varlık, kısa vadeli yükümlülük…) bağlayan bir kaynak var mı?
  IFRS taksonomisiyle eşleşiyor mu?
- **LKIF / ELI / Akoma Ntoso** gibi hukuk ontolojileri: mevzuatı yapılandırmak
  için kullanılıyor mu, Türkiye'de karşılığı var mı?
- **schema.org, Wikidata, GLEIF** — şirket kimliği için kullanılabilir mi?

### 2. Kimlik — aynı şeyin farklı isimleri

Ontolojinin en temel işi "bu ikisi aynı varlık mı" sorusunu cevaplamak.

- Türkiye'de bir şirketi tanımlayan kimlikler: **MERSİS numarası, vergi
  numarası, MKK üye OID'i, LEI kodu, ticaret sicil numarası.** Hangileri
  bedava ve toplu olarak erişilebilir? Birbirine bağlayan açık bir eşleşme
  tablosu var mı?
- **Ticaret Sicil Gazetesi:** kuruluş, birleşme, unvan değişikliği, adres,
  sermaye değişikliği, yönetim değişikliği kayıtları. Arşivi ne kadar geriye
  gidiyor, arama var mı, makine okunabilir mi, ücretli mi?
- **Hisse kodu tarihçesi:** bir kodun geçmişte hangi şirkete ait olduğunu,
  kod değişikliklerini ve borsadan çıkışları veren bir kaynak var mı?
  (Bu bizim en somut boşluğumuz.)
- **Kişi kimliği:** yönetim kurulu üyeleri ve üst yöneticiler. KAP bunları
  yayımlıyor; ama aynı kişinin farklı şirketlerdeki görevlerini birleştirmek
  için ek bir kaynak var mı? Bağlı taraf ilişkilerini kurmak için kritik.

### 3. Sahiplik ve kontrol — Datalog'un asıl işi

Kurduğumuz Datalog motoru geçişli ilişki türetmek için var: A, B'nin %60'ına;
B, C'nin %55'ine sahipse, A dolaylı olarak C'yi kontrol eder. Bunu besleyecek
veri lazım.

- **Ortaklık yapısı:** KAP'ın "Ortaklık Yapısı" ve "Şirket Genel Bilgi Formu"
  bildirimleri dışında, hissedarlık oranlarını **tarihli** veren kaynak var mı?
- **Nihai fayda sahibi (ultimate beneficial owner)** kayıtları Türkiye'de açık
  mı?
- **Bağlı taraf işlemleri** nasıl tespit edilir?
- **Eşik kuralları:** SPK mevzuatında pay edinimi bildirim eşikleri (%5, %10,
  %25 gibi) tam olarak nedir, ne zaman değişti? Bunları Z3 ile ispat kuralı
  olarak kodlayacağız, **yürürlük tarihleriyle birlikte** istiyorum.
- **Çağrı (tender offer) zorunluluğu** hangi eşikte doğuyor?

### 4. Fail ve karar — Resmî Gazete ve düzenleyici kurumlar

Sistemimiz devletin ne yaptığını bilmiyor. Ontolojide eksik olan ilişki:
*kurum → karar → etkilenen*.

- **Resmî Gazete arşivi:** ne kadar geriye gidiyor, tam metin arama var mı,
  makine okunabilir uç (API / RSS / toplu indirme) var mı, yoksa yalnızca PDF
  mi? Günlük sayılar nasıl adreslenir?
- **En kritik alan:** bir düzenlemenin **yayım tarihi** ile **yürürlük tarihi**
  ayrı ayrı alınabiliyor mu? Geçmişe dönük yürürlük ("1 Ocak'tan geçerli olmak
  üzere") bizim iki eksenli modelimizin en saf örneği ve ayrı alan olarak
  istiyoruz.
- Kurum bazlı filtreleme mümkün mü? Bizi ilgilendirenler: **TCMB, BDDK, SPK,
  EPDK, Hazine ve Maliye, KGK, Rekabet Kurumu.** Hacmin geri kalanı (atamalar,
  bireysel kararlar) bizi ilgilendirmiyor.
- Bu kurumların **kendi siteleri** daha yapılandırılmış bir karar arşivi
  sunuyor mu? (TCMB duyuruları, BDDK kararları, SPK haftalık bülteni)
- **SPK haftalık bülteni** özellikle önemli: halka arz ve izahname onayları,
  para cezaları, işlem yasakları — tarihli ve şirket bazlı. Geçmişe dönük
  bedava erişilebiliyor mu, biçimi ne?
- **KGK'nın enflasyon muhasebesi (TMS 29) kararı:** hangi tarihte yayımlandı,
  hangi dönemden itibaren zorunlu oldu, hangi şirketler kapsam dışında kaldı?
- **Rekabet Kurumu birleşme-devralma izinleri:** tarihli, taraflı ve sonuçlu.

### 5. Sınıflandırma ve rejim

- **Sektör sınıflandırması:** BIST'in kendi sektör kodları, **NACE**, **GICS**.
  Bir hisseyi sektörüne bağlayan bedava ve **tarihli** bir kaynak var mı?
  (Şirketler sektör değiştirebiliyor ve bugünkü sınıflandırmayı geçmişe
  uygulamak sessiz bir hata kaynağı.)
- **Rejim kavramı:** ekonomide "rejim" (para politikası rejimi, kur rejimi,
  sermaye kontrolü dönemleri) resmî olarak tanımlanmış ve tarihlenmiş bir
  kaynak var mı? Türkiye için akademik ya da kurumsal bir kronoloji?
- **Muhasebe standardı geçişleri:** Türkiye'de TMS/TFRS geçiş tarihleri,
  hangi dönemde hangi standart zorunluydu?
- **Takvim:** BIST tatil günleri, yarım günler, seans saatlerinin tarihsel
  değişimi. Bunları veren makine okunabilir bir kaynak var mı?

### 6. Çelişki ve kaynak izi — teori tarafı

- **RDF-star ve named graphs** ile kaynak izi (provenance) tutmanın
  yerleşik kalıpları neler? **PROV-O** ontolojisi bizim iki zaman eksenimizle
  nasıl birleştirilir?
- **Bitemporal modelleme** ile RDF/OWL'u birleştiren yayınlanmış çalışmalar
  var mı? (Çoğu ontoloji zamanı iyi ele almıyor.)
- **Çok değerli mantıkla** (Belnap-Dunn, paraconsistent logic) çelişkili
  kaynakları taşıyan pratik uygulamalar — finans alanında örnek var mı?
- **Varlık icadı (existential rules / Warded Datalog±):** Python'dan
  kullanılabilir, bakımı yapılan bir motor var mı? Vadalog dağıtılmıyor,
  `vlog` PyPI'da boş kabuk, Nemo'nun Python dağıtımı yok. Başka seçenek?

---

## Rapordan beklediklerim — biçim şartları

**Her iddianın yanına kanıt seviyesini yaz:**

- **(A)** Kaynağı gerçekten çağırdım / dosyayı açtım, cevabı gördüm
- **(B)** Belgelenmiş ama ben çağırmadım
- **(C)** Çıkarım / tahmin

**Şu üç hatayı yapma, bize daha önce pahalıya mal oldu:**

1. **HTTP 200 veri kanıtı değildir.** SPK ve Rekabet Kurumu 200 dönüp gövdede
   "404 İçerik Bulunamadı" yazıyordu. Bir ucun çalıştığını söylüyorsan
   **gövdeden örnek göster.**
2. **Belgede geçen bir uç, var olan bir uç değildir.** Önceki araştırmada
   verilen dört KAP ucunun dördü de 404 döndü; hepsi gerçek bir MKK belgesinde
   yazıyordu ama o belge ücretli entegrasyonu anlatıyormuş.
3. **"Var" ile "bedava ve erişilebilir" aynı şey değildir.** Kayıt, kurum
   onayı, sözleşme veya ücret gerekiyorsa açıkça yaz.

**Her kaynak/standart için tablo hâlinde ver:**

| alan | ne yazılacak |
|---|---|
| Tam URL / paket / dosya | çalışan, tıklanabilir |
| Ne tür | ontoloji / kod listesi / veri seti / mevzuat arşivi |
| Erişim | bedava / kayıt / ücretli |
| Biçim | OWL / RDF / CSV / JSON / PDF / HTML |
| Geçmiş derinliği | en eski tarih |
| **Tarihli mi** | **kayıtlar ne zaman geçerli olduğunu söylüyor mu** |
| **Yürürlük ayrı mı** | **yayım tarihi ile yürürlük tarihi ayrı alan mı** |
| Lisans | türev çalışmaya izin var mı |
| Kanıt seviyesi | (A) / (B) / (C) |

**Sonda somut bir öneri ver:** yukarıdakilerden hangilerini birleştirerek
**en az sayıda kaynakla en çok ilişkiyi** kurabiliriz? Sıfırdan ontoloji
yazmak yerine hangi hazır standardı temel almalıyız, ve o standardın bizim
iki zaman eksenimizi taşıyıp taşımadığını açıkça söyle.

**Türkçe yaz.**
