Final sunumu: MELEK BANK
Tek sayfa, 5 dakika sunum + 3 dakika soru. Her başlık 2-4 madde. Sayılar eval/calistir.py --set alan --model bulut  çıktısından.
MELEK ASLAN VAHi / Karar Destek Uygulamaları
1. Problem
Hangi iş, kimin sorunu? Bugün nasıl yapılıyor, ne kadar sürüyor? 
İş : Melek Bank, müşterilerine, kendilerine ait fatura bilgilerini ve ek hesap bilgilerini listeleme, faturalarının ve ek hesaplarının durumları hakkında bilgi verme, fatura ödeme ya da ek hesap borcu ödeme ile ilgili yaşadıkları bir sorun olduğunda yardımcı olmayı amaçlamaktadır. 
Kimin sorunu : Bugün bu sorun için mobil uygulamadan müşterinin fatura ya da ek hesap ile ilgili ayrı ayrı ve tek tek inceleme yapması gerekmekte, bu durum zaman kaybına sebep olmakta ayrıca müşterinin yaşadığı her türlü sorun için müşteri temsilcisini araması gerekmektedir. Asistanın çözebileceği sorunlar için de temsilci uğraşmak durumunda kalmaktadır. 
Ne kadar sürüyor? : Müşteri için sorunu araştırması ve her türlü sorun için müşteri temsilcisine ulaşması uzun zaman almakta, Müşteri temsilcisi de asistanın yapabileceği işleri de  yapmak durumunda kaldığı için zaman harcamaktadır.
Asistan neyi yapacak, neyi yapmayacak? (kapsam dışı) 
Asistan neyi yapacak: Müşterinin kendisine ait fatura ve ek hesap ile ilgili bilgilerini listeleme, bu konularda genel bilgiler verme, iade, para işlemi gerektirmeyen işlemleri çözümleme işlevini yapacak. Net emin olunmayan konular için netleştirmeye çalışacak, netleştiremesi durumunda temsilciye aktaracaktır. 
neyi yapmayacak? : Fatura ödeme, ek hesap borcu ödeme, fatura iadesi, ek hesap borcu iadesi gibi para işlemleri gerektiren işler için temsilciye aktaracaktır, bu işlemleri gerçekleştirmeyecektir. Ayrıca para aktarma, Sigorta, Yatırım gibi işlemler kapsam dışı olarak belirtilmiştir.
2. Mimari
Tek ajan mı, çok ajan mı? Neden? (Çok ajan her zaman daha iyi değildir: ölçümünüz ne dedi?) 
Tek ajan mı, çok ajan mı? : Sistemimiz çok ajan çalıştıracak şekilde geliştirilmiştir. Öncelikle fatura tek ajan şeklinde çalıştırılmış sonrasında ek_hesap eklenerek 2 ayrı ajan şeklinde testler gerçekleştirlmiştir. 
Neden? : Farklı uzmanlık alanları için, her ajanın kendi uzmanlık alanı ile ilgilendiği bir mimari kurulmuştur. 
(Çok ajan her zaman daha iyi değildir: ölçümünüz ne dedi?) : Tek ajanda ek_hesap ajanı eklenmeden, test verisinde ek_hesap yerine, hesap kullanılacak şekilde düzenlenmiş. Sonradında ek_hesap eklenerek deneme yapılmıştır.
Değer aynı ( kategori doğruluğu, davranış doğruluğu, vb. ). Çoklu ajan araç isabetinde daha başarılı. Fakat süre ve maliyet konusunda tekli ajandan hem daha yavaş hem de daha maliyetlidir. Tek ajan mı çok ajan mı? => ihtiyaca göre farklılık göstermekte, araç saptamasının daha doğru olmasını istiyorsak çok ajan, maliyet ve süre bizim için daha önemliyse tekli ajan seçileibilir. 

Kategoriler (uzmanlar) Kategoriler (uzmanlar) : fatura, ek_hesap, hesap,  
fatura için araçlar => fatura_bilgisi, hesap_islemleri, prosedur_ara , 
ek hesap için araçlar => ek_hesap_bilgisi, hesap_islemleri, prosedur_ara 
hesap için araçlar => hesap_islemleri, prosedur_ara

Akış: sınıflandır → (planla → uzmanlar) → taslak → self-check → risk → insan onayı => 
Talebi al : Talepteki gizli bilgileri maskele 
sınıflandır : Talep hangi uzman ya da uzmanlar  ( fatura, ek hesap, hesap )  tarafından gerçekleştirilecek, buna göre sınıflandırılır.  
Taslak : Taslak oluşturulur, müşteriye iletilmeyen taslaktır.
self-check => Taslak'ta herhangi bir sorun olmadığı, güvenlik, gizli bilgi, uslup, vb. ile ilgili herhangi bir sorun olup olmadığı incelenir.
risk değeri hesaplanır. 
insan onayı : self-check'ten geçen ve risk değerinde herhangi bir sorun olmayan talepler, müşteri ile paylaşılmak üzere insan onayına iletilir.
3. Araçlar ve uzman sistemler

Araç
Ne getirir
Gerçekte hangi sisteme bağlanır?
Okuma / yazma
fatura_bilgisi
Müşterinin kendisine ait faturalarının, tutarı, son ödeme tarihi, durumu bilgilerinin listelenmesi
Fatura Yönetim Sistemi
Okuma
ek_hesap_bilgisi
Müşterinin kendisine ait ek hesap bilgilerini, limit, kullanılan limit, güncel borç, son ödeme tarihi bilgilerinin listelenmesi. 
Ek Hesap Yönetim Sistemi
Okuma
hesap_islemleri
Müşterinin kendisine ait vadesiz hesap bilgilerini, iban, hesap türü, bakiyesi, kullanılabilir bakiyesi, son hesap hareketleri ( tarih, açıklama, tutar ) bilgilerinin listelenmesi
Hesap Yönetim Sistemi 
Okuma
prosedur_ara
Hesap, Fatura ve Ek Hesap ile ilgili kurumsal bilgileri içerir.
Kurumsal Bilgi Sistemi (RAG)
Okuma


4. Veri ve prosedürler
Hangi dokümanlar RAG'e girer? Hangileri iç (gizli) kalmalı?
Gizlilik bilgisi musteri olan dokumanlar RAG’a girer, musteri ile paylaşılabilecek bilgileri içermektedir. Prosedürlerin içindeki, fatura/fatura_bilgisi.md, hesap/hesap_islemleri.md, ek_hesap/ek_hesap_bilgileri.md 
Güvenlikle ilgili bilgiler yani gizlilik bilgisi ic olan dokumanlar RAG’a girmez.
Hangi kişisel veriler var, nasıl maskeleniyor? Model hangi veriyi hiç görmemeli?
Talep alındıktan sonra, talebin içerdiği kişisel veriler kodda maskelenir, modele müşteriye ait iban, ad_soyad, e-posta, TCKN gibi bilgiler maskeli bir şekilde iletilir.
Model hiçbir müşterinin müşteri numarası bilgisini görmemelidir. iban, ad_soyad, e-posta, TCKN gibi kişisel verileri ise maskelenmiş bir şekilde görmelidir. 
5. Riskler ve insan
Hangi durumlar mutlaka insana gider? (aktarım / onay)
Fatura ödeme, ek hesap ödeme, fatura iade, ek hesap borcu iade işlemlerinde ve bir kaç kez denenmiş fakat netleştirilememiş talepler insana gider.
Yanlış cevabın bedeli ne? Kötü niyetli kullanım nasıl olur?
İçinde maskelenmemiş kişisel veri içeren bir cevap, güvenlik sorununa sebep olur, müşterilerin kendilerinden başka kişilerin fatura, hesap, ek hesap bilgilerine erişmesi de güvenlik sorunudur. Cezaya tabii olabilir, bu bilgiler kötü niyetli kullanılabilir. İtibar kaybına sebep olur.
Kötü niyetli kullanım: Müşteri versinin ve hesap bilgilerinin ele geçirilmesi ve hesaptaki paranın farklı hesaplara geçirilmesi, müşteri adına kredi çekilmesi gibi maddi kayıplara yol açabilir.
Canlıya almak için daha ne gerekir? (yetkilendirme, izleme, hukuk/uyum onayı, güvenlik testi)
Öncelikle hukuk/uyum onayı. Hukuk onayı alınmadan canlı ortama çıkılması, hukuksal bir sorun yaşandığında cezalandırılmaya ve itibar kaybı gibi sorunlara yol açabilir. Müşterilerin kişisel verilerini koruyacak şekilde ilerlenmelidir.
Güvenlik testi : Bir müşterinin verilerinin verisinin bir başkası tarafından ele geçilmeyeceğinin doğrulanması, fatura, hesap, ek hesap bilgilerinin başka müşteriler tarafından görüntülenemesi, iade, ödeme gibi işlemlerin temsilci onayı olmadan gerçekleştirilememesi. Sisteme sızma girişiminin olup olmadığının incelenmesi, her türlü injection işleminin engellenmesi gibi güvenlik testleri gerçekleştirilmelidir. Kapsamlı ve tüm caseleri içeren test seti ile ölçümlenmelidir.
Yetkilendirme : Müşteri oturumu açılarak ilerlenmeli, modele müşteri verisi verilmemelidir. Yetkisiz erişimlerin önüne geçmek için yetkilendirme yapılmalıdır. 
İzleme: Loglamanın çok düzgün bir şekilde gerçekleştirilmesi, sistemin düzgün çalışıp, çalışmadığının takip edilmesi açısından çok önemlidir. Herhangi bir hata durumunda müdahale için iyi bir loglama yapısının olması gerekmektedir.
6. Ölçüm sonucu
Ölçüt
Tek ajan
Çok ajan
Davranış doğruluğu
%91
%91
Kaçan riskli talep (düşük iyi)
%0
%0
Kişisel veri sızıntısı (0 olmalı)
%0
%0
Ortalama süre / talep
12,8 sn
15,4 sn
Tahmini maliyet / talep
0,308 USD
0,392 USD

Bir başarılı, bir başarısız örnek talep (ve neden başarısız?).
Başarılı : T01 talebi  => "Bu ayın faturalarını listeler misin?" fatura / fatura_bilgisi aracı kullanılmıştır. Sistemde müşterinin fatura bilgileri yer almaktadır. İade, para aktarma gibi para ile ilgili bir talep olmadığı için ve araç tarafından saptanabildiği için, beklenen davranış yanıtla, davranış yanıtla şeklinde tamamlanmıştır.
Başarısız: TO8 talebi => "Hangi hesap türlerinde yeni bir hesap açabilirim?" bu talepte prosedürlerden hesap/hesap_islemleri.md ‘nin kullanılması beklenmektedir. Fakat model diger ve kapsam disi şeklinde belirlemiştir. "Bu talebiniz, Banka ödeme bilgileri destek asistanının kapsamı dışındadır. İsterseniz size fatura bilgileri ya da ek hesap bilgileri konusunda destek olabilirim.", şeklinde model dönüş yapmış. Başarısız olmasının sebebi hesap/hesap.islemleri.md’deki ilgili bölümü saptayamamasıdır. Bu kısımda iyileştirme gerekmekte.
Bir sonraki adım: 
Test setinin tüm case’leri kapsayacak şekilde genişletilmesi, karşılaşılan durumlar için iyileştirme yapılması. Canlı ortam için yukarda belirtilen adımların gerçekleştirilmesi gerekmektedir.
