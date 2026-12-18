Melek Bank - Ödeme Bilgi Asistanı

Melek Bank, müşterilerine, kendilerine ait fatura bilgilerini ve ek hesap bilgilerini listeleme, faturalarının ve ek hesaplarının durumları hakkında bilgi verme, iade, para işlemi gerektirmeyen işlemleri çözümleme, fatura ödeme ya da ek hesap borcu ödeme ile ilgili yaşadıkları bir sorun olduğunda yardımcı olmayı amaçlamaktadır. 
Net emin olunmayan konular için netleştirmeye çalışacak, netleştiremesi durumunda temsilciye aktaracaktır. İade, ödeme işlemleri için de müşteri temsilcisine aktarmaktadır.

Bu repodaki, Melek Bank Ödeme Bilgi Sistemi'ne ait veriler sentetiktir, banka üslubu, banka kuralları ve fatura, ek_hesap ve hesap ile ilgili prosedürleri içermektedir.
Alt yapı olarak agentic_edu (https://github.com/YaseminOran/agentic_edu) eğitimini kullanmaktadır ve final projesidir.

Kullanılan Teknolojiler

Bulut model   => ollama (qwen ve bge-m3)
LLM platformu => langchain
Yazılım Dili  => Python
RAG           => FAISS prosedür işlemleri ve indexleme 

VSCode'da Docker Container'da yapılandırılmıştır.

Kurulum

Öncelikle yukarda bahsedilen teknolojiler kurulmalıdır.

python -m pip install -r requirements.txt
ollama pull qwen3.5:4b
ollama pull bge-m3
agentic-edu projesindeki readme.md'deki maddeler gerçekleştirilmeli ve .env file düzenlenmelidir.

Çalıştırma

python final/alan_kontrol.py final/Melek_Bank/alan.yaml   # dosyalar denetleyin (model çağırmaz)
export ALAN=final/benim_alanim/alan.yaml       # 4. iskeleti bu alana çevirin (Windows: set ALAN=...)
PYTHONPATH=src python -m asistan.rag.indeksle  # 5. prosedür indeksleri yapılır
python eval/calistir.py --set alan --model bulut # 6. ölçün (tek ajan)
python eval/calistir.py --set alan --mod cok  --model bulut # 7. ölçün (çok ajan)

Çalıştırma ait ekran görüntüleri test_ekran_goruntuleri kısmında bulunmaktadır.
SUNUM.md file'ında projeyle ilgili ayrıntılı bilgi paylaşılmış ve tek ajan-çok ajan karşılaştırması yapılmıştır.

