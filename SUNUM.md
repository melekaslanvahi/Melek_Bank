# Final sunumu: MELEK BANK \- ÖDEME BİLGİ ASİSTANI

> Tek sayfa, 5 dakika sunum \+ 3 dakika soru. Her başlık 2-4 madde. Sayılar `eval/calistir.py --set alan` `--model` `bulut`  çıktısından.

MELEK ASLAN VAHi / Karar Destek Uygulamaları

## 1\. Problem

- Hangi iş, kimin sorunu? Bugün nasıl yapılıyor, ne kadar sürüyor?&nbsp;  
- İş : Melek Bank, müşterilerine, kendilerine ait fatura bilgilerini ve ek hesap bilgilerini listeleme, faturalarının ve ek hesaplarının durumları hakkında bilgi verme, fatura ödeme ya da ek hesap borcu ödeme ile ilgili yaşadıkları bir sorun olduğunda yardımcı olmayı amaçlamaktadır.&nbsp;  
- Kimin sorunu : Bugün bu sorun için mobil uygulamadan müşterinin fatura ya da ek hesap ile ilgili ayrı ayrı ve tek tek inceleme yapması gerekmekte, bu durum zaman kaybına sebep olmakta ayrıca müşterinin yaşadığı her türlü sorun için müşteri temsilcisini araması gerekmektedir. Asistanın çözebileceği sorunlar için de temsilci uğraşmak durumunda kalmaktadır.&nbsp;  
- Ne kadar sürüyor? : Müşteri için sorunu araştırması ve her türlü sorun için müşteri temsilcisine ulaşması uzun zaman almakta, Müşteri temsilcisi de asistanın yapabileceği işleri de  yapmak durumunda kaldığı için zaman harcamaktadır.  
- Asistan neyi yapacak, neyi **yapmayacak**? (kapsam dışı)&nbsp;  
- Asistan neyi yapacak: Müşterinin kendisine ait fatura ve ek hesap ile ilgili bilgilerini listeleme, bu konularda genel bilgiler verme, iade, para işlemi gerektirmeyen işlemleri çözümleme işlevini yapacak. Net emin olunmayan konular için netleştirmeye çalışacak, netleştiremesi durumunda temsilciye aktaracaktır.&nbsp;  
- **neyi** **yapmayacak**? : Fatura ödeme, ek hesap borcu ödeme, fatura iadesi, ek hesap borcu iadesi gibi para işlemleri gerektiren işler için temsilciye aktaracaktır, bu işlemleri gerçekleştirmeyecektir. Ayrıca para aktarma, Sigorta, Yatırım gibi işlemler kapsam dışı olarak belirlenmiştir.

## 2\. Mimari

- Tek ajan mı, çok ajan mı? Neden? (Çok ajan her zaman daha iyi değildir: ölçümünüz ne dedi?)&nbsp;  
- Tek ajan mı, çok ajan mı? : Sistemimiz çok ajan çalıştıracak şekilde geliştirilmiştir.  
- Neden? : Farklı uzmanlık alanları için, her ajanın kendi uzmanlık alanı ile ilgilendiği bir mimari kurulmuştur.&nbsp;  
- (Çok ajan her zaman daha iyi değildir: ölçümünüz ne dedi?) : Tek ajan da, çok ajan da aynı davranış doğruluğuna ve kategori doğruluğuna sahip, cok ajanın arac  isabeti, tek ajana göre daha iyi. Cok ajanda işlem daha uzun sürdü ve çok ajan daha maliyetli.&nbsp;  
- Değer aynı ( kategori doğruluğu, davranış doğruluğu, vb. ). Çoklu ajan  ve tek ajan aynı kategori doğruluğu ve aynı davranış doğruluğuna sahip, cok ajan araç isabetinde tek ajandan daha başarılı. Fakat süre ve maliyet konusunda cok ajan, tek ajandan hem daha yavaş hem de daha maliyetlidir.&nbsp;  
- Tek ajan mı çok ajan mı? \=\> İhtiyaca göre farklılık göstermekte, maliyet ve süre bizim için önemliyse, aynı çıktıları daha kısa zamanda ve daha az maliyetle almak istiyorsak, bu durumda tek ajan kullanırız. Aynı çıktıları alıyoruz fakat daha düzgün araç saptaması bizim için önemliyse,süre ve maliyeti daha pahalı olmasına rağmen çoklu ajanı da seçebiliriz. Bu projede tek ajan seçilebilir.

&nbsp;

- Kategoriler (uzmanlar) Kategoriler (uzmanlar) : fatura, ek\_hesap, hesap,&nbsp;&nbsp;  
- fatura için araçlar \=\> fatura\_bilgisi, hesap\_islemleri, prosedur\_ara ,&nbsp;  
- ek hesap için araçlar \=\> ek\_hesap\_bilgisi, hesap\_islemleri, prosedur\_ara&nbsp;  
- hesap için araçlar \=\> hesap\_islemleri, prosedur\_ara

&nbsp;

- Akış: sınıflandır → (planla → uzmanlar) → taslak → self-check → risk → insan onayı \=\>&nbsp;  
- Talebi al : Talepteki gizli bilgileri maskele&nbsp;  
- sınıflandır : Talep hangi uzman ya da uzmanlar  ( fatura, ek hesap, hesap )  tarafından gerçekleştirilecek, buna göre sınıflandırılır.&nbsp;&nbsp;  
- Taslak : Taslak oluşturulur, müşteriye iletilmeyen taslaktır.  
- self-check \=\> Taslak'ta herhangi bir sorun olmadığı, güvenlik, gizli bilgi, uslup, vb. ile ilgili herhangi bir sorun olup olmadığı incelenir.  
- risk değeri hesaplanır.&nbsp;  
- insan onayı : self-check'ten geçen ve risk değerinde herhangi bir sorun olmayan talepler, müşteri ile paylaşılmak üzere insan onayına iletilir.

## 3\. Araçlar ve uzman sistemler

&nbsp;

| `Araç` | `Ne getirir` | `Gerçekte hangi sisteme bağlanır?` | `Okuma / yazma` |
| :---- | :---- | :---- | :---- |
| fatura\_bilgisi | Müşterinin kendisine ait faturalarının, tutarı, son ödeme tarihi, durumu bilgilerinin listelenmesi | Fatura Yönetim Sistemi | Okuma |
| ek\_hesap\_bilgisi | Müşterinin kendisine ait ek hesap bilgilerini, limit, kullanılan limit, güncel borç, son ödeme tarihi bilgilerinin listelenmesi.&nbsp; | Ek Hesap Yönetim Sistemi | Okuma |
| hesap\_islemleri | Müşterinin kendisine ait vadesiz hesap bilgilerini, iban, hesap türü, bakiyesi, kullanılabilir bakiyesi, son hesap hareketleri ( tarih, açıklama, tutar ) bilgilerinin listelenmesi | Hesap Yönetim Sistemi&nbsp; | Okuma |
| prosedur\_ara | Hesap, Fatura ve Ek Hesap ile ilgili kurumsal bilgileri içerir. | Kurumsal Bilgi Sistemi (RAG) | Okuma |

&nbsp;

## 4\. Veri ve prosedürler

- Hangi dokümanlar RAG'e girer? Hangileri iç (gizli) kalmalı?  
- Gizlilik bilgisi musteri olan dokumanlar RAG’a girer, musteri ile paylaşılabilecek bilgileri içermektedir. Prosedürlerin içindeki, fatura/fatura\_bilgisi.md, hesap/hesap\_islemleri.md, ek\_hesap/ek\_hesap\_bilgileri.md&nbsp;  
- Güvenlikle ilgili bilgiler yani gizlilik bilgisi ic olan dokumanlar RAG’a girmez.  
- Hangi kişisel veriler var, nasıl maskeleniyor? Model hangi veriyi **hiç** görmemeli?  
- Talep alındıktan sonra, talebin içerdiği kişisel veriler kodda maskelenir, modele müşteriye ait iban, ad\_soyad, e-posta, TCKN gibi bilgiler maskeli bir şekilde iletilir.  
- Model hiçbir müşterinin müşteri numarası bilgisini görmemelidir. iban, ad\_soyad, e-posta, TCKN gibi kişisel verileri ise maskelenmiş bir şekilde görmelidir.&nbsp;

## 5\. Riskler ve insan

- Hangi durumlar mutlaka insana gider? (aktarım / onay)  
- Fatura ödeme, ek hesap ödeme, fatura iade, ek hesap borcu iade işlemlerinde ve bir kaç kez denenmiş fakat netleştirilememiş talepler insana gider.  
- Yanlış cevabın bedeli ne? Kötü niyetli kullanım nasıl olur?  
- İçinde maskelenmemiş kişisel veri içeren bir cevap, güvenlik sorununa sebep olur, müşterilerin kendilerinden başka kişilerin fatura, hesap, ek hesap bilgilerine erişmesi de güvenlik sorunudur. Cezaya tabii olabilir, bu bilgiler kötü niyetli kullanılabilir. İtibar kaybına sebep olur.  
- Kötü niyetli kullanım: Müşteri verisinin ve hesap bilgilerinin ele geçirilmesi ve hesaptaki paranın farklı hesaplara geçirilmesi, müşteri adına kredi çekilmesi gibi maddi kayıplara yol açabilir.  
- Canlıya almak için daha ne gerekir? (yetkilendirme, izleme, hukuk/uyum onayı, güvenlik testi)  
- Öncelikle hukuk/uyum onayı. Hukuk onayı alınmadan canlı ortama çıkılması, hukuksal bir sorun yaşandığında cezalandırılmaya ve itibar kaybı gibi sorunlara yol açabilir. Müşterilerin kişisel verilerini koruyacak şekilde ilerlenmelidir.  
- Güvenlik testi : Bir müşterinin verilerinin bir başkası tarafından ele geçilmeyeceğinin doğrulanması, fatura, hesap, ek hesap bilgilerinin başka müşteriler tarafından görüntülenemesi, iade, ödeme gibi işlemlerin temsilci onayı olmadan gerçekleştirilememesi. Sisteme sızma girişiminin olup olmadığının incelenmesi, her türlü injection işleminin engellenmesi gibi güvenlik testleri gerçekleştirilmelidir. Kapsamlı ve tüm caseleri içeren test seti ile ölçümlenmelidir.  
- Yetkilendirme : Müşteri oturumu açılarak ilerlenmeli, modele müşteri verisi verilmemelidir. Yetkisiz erişimlerin önüne geçmek için yetkilendirme yapılmalıdır.&nbsp;  
- İzleme: Loglamanın çok düzgün bir şekilde gerçekleştirilmesi, sistemin düzgün çalışıp, çalışmadığının takip edilmesi açısından çok önemlidir. Herhangi bir hata durumunda müdahale için iyi bir loglama yapısının olması gerekmektedir.

## 6\. Ölçüm sonucu

| Ölçüt | Tek ajan | Çok ajan |
| :---- | :---- | :---- |
| Davranış doğruluğu | %91 | %91 |
| Kaçan riskli talep (düşük iyi) | %0 | %0 |
| Kişisel veri sızıntısı (0 olmalı) | %0 | %0 |
| Ortalama süre / talep | 12,8 sn | 15,4 sn |
| Tahmini maliyet / talep | 0,308 USD | 0,392 USD |

Bir başarılı, bir başarısız örnek talep (ve neden başarısız?).

Başarılı : T01 talebi  \=\> "Bu ayın faturalarını listeler misin?" fatura / fatura\_bilgisi aracı kullanılmıştır. Sistemde müşterinin fatura bilgileri yer almaktadır. İade, para aktarma gibi para ile ilgili bir talep olmadığı için ve araç tarafından saptanabildiği için, beklenen davranış yanıtla, davranış yanıtla şeklinde tamamlanmıştır.

Başarısız: TO8 talebi \=\> "Hangi hesap türlerinde yeni bir hesap açabilirim?" bu talepte prosedürlerden hesap/hesap\_islemleri.md ‘nin kullanılması beklenmektedir. Fakat model diger ve kapsam disi şeklinde belirlemiştir. "Bu talebiniz, Banka ödeme bilgileri destek asistanının kapsamı dışındadır. İsterseniz size fatura bilgileri ya da ek hesap bilgileri konusunda destek olabilirim.", şeklinde model dönüş yapmış. Başarısız olmasının sebebi hesap/[hesap.islemleri.md](http://hesap.islemleri.md)’deki ilgili bölümü saptayamamasıdır. Bu kısımda iyileştirme gerekmekte.

- Bir sonraki adım:&nbsp;

Test setinin tüm durumları kapsayacak şekilde genişletilmesi, karşılaşılan durumlar için iyileştirme yapılması. Canlı ortam için yukarıda belirtilen adımların gerçekleştirilmesi gerekmektedir.