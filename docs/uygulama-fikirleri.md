# Poly_APP uygulama fikirleri

**Durum:** İlk ürün taslağı. Sesli nottaki fikirlerden derlendi. Aşağıdaki geliştirme sırası öneridir. Ölçek seçimi, klinik uyarı ölçütleri ve pasif veri toplama henüz karara bağlanmadı.

## Amaç

Bipolar bozuklukta duygudurum değişikliklerini düzenli kaydetmek, mani ve depresyonla ilişkili örüntüleri ayrı ayrı görünür kılmak ve klinik değerlendirmeyi kolaylaştırmak. Uygulama üç kullanıcı rolüne ayrılır: hasta, hasta yakını ve hekim.

## Hasta

- **Yapılandırılmış duygudurum kaydı.** Hastanın temel takibi kısa ve sabit sorularla yapılır. Uyku süresi ve uyku ihtiyacı, enerji, hızlanma ve sinirlilik, çökkünlük ve ilgi kaybı, günlük işlev gibi alanlar ayrı kaydedilir. İsteğe bağlı kısa not bağlam sağlayabilir. Ölçek yanıtları, günlük gözlem ve hekimin değerlendirmesi kendi kaynaklarıyla gösterilir.
- **Bilimsel ölçekler.** Önceki araştırmalardan az sayıda araç seçilir. Yükselme ve depresyon için ayrı ölçümler değerlendirilir. Özbildirim için ASRM ve ISS-TR, klinisyen uygulaması için YMRS ve BDRS bir başlangıç listesi olabilir. Her adayın Türkçe geçerliği, hedef örneklemi, klinik amacı, doldurma yükü ve dijital kullanım koşulları incelenir. Diğer uygulamaların kullandığı ölçeklerin hangi sonuçlar için desteklendiği, uygulamanın kendi etki çalışmalarından ayrı gözden geçirilir. Kullanıcının uygulama incelemeleriyle bilimsel kaynak taraması aynı karar tablosunda birleştirilebilir.
- **İlaç kaydı ve hatırlatma.** Hasta, hâlihazırda kullandığı ilaçları ve planlanan saatleri ekler. Her planlanan alım için “aldım”, “almadım” veya “bildirim yok” ayrı tutulur. Hatırlatıcı seçenekleri hastaya bırakılır. Alım bildirilmediyse bildirim “Bugünkü alımı henüz kaydetmedin” diyebilir. Haftalık özetin hekime gönderilmesi hastanın paylaşım iznine ve hekimin tercihine bağlıdır. Kayıt ve hatırlatma akışı ilaç veya doz değişikliği önermez.

## Hasta yakını

- Uzaktaki bir yakın, hastanın izniyle açılmış bir davet üzerinden paylaşılan duygudurum özetini ve paylaşılması uygun görülen hekim değerlendirmesini salt okunur olarak görebilir.
- Yakın, hastanın kayıtlarını veya hekimin değerlendirmesini düzenleyemez. Hasta paylaşılan alanları ve erişim süresini kontrol edebilir, erişimi geri alabilir.
- Sesli notta yakının kendi duygudurumunu anlatabilmesi de geçti. Bunun yakının kendi iyilik hâli kaydı mı, hastaya dair ayrı bir gözlem mi olacağı açık karar olarak kaldı. İlk taslakta yakın ekranı salt okunur. İleride yakından özbildirim veya gözlem kabul edilirse, bu kayıtlar hastanın özbildiriminden ayrı tutulur.

## Hekim

- Hekim uygulamaya başvurur. Mesleki yetkisi doğrulanıp başvurusu onaylandıktan sonra hekim rolü açılır. Doğrulama yöntemi ve tekrar doğrulama süreci daha sonra seçilir.
- Hekim yalnızca kendisiyle eşleştirilmiş ve paylaşımı etkin olan hastaların kayıtlarına erişir. Panelde yapılandırılmış günlük, ölçek geçmişi, paylaşılmış ilaç özeti ve varsa incelenmeyi bekleyen sinyaller yer alabilir. Hasta atamasının nasıl yapılacağı ve ilişkinin nasıl sonlandırılacağı açık karardır.
- Mani veya depresyon dönemine ilişkin klinik değerlendirmeyi hekim kaydeder ve gerekiyorsa iletişimi başlatır. Hekim, dayanak kayıtları ve değişimin zaman çizelgesini görebilir. Hastaya veya yakına gösterilen hekim değerlendirmesinde tarih ve kaynağı görünür olur.

## Erken uyarı ve pasif veri

1. **İlk deneme aktif kayıtla başlar.** Kişinin olağan uyku, enerji ve işlev düzeyiyle son kayıtlar karşılaştırılır. Yükselme ve depresyonla ilişkili örüntüler ayrı değerlendirilir. Örnek otomatik özet: “Son kayıtlarda uyku ihtiyacı ve etkinlik düzeyi olağan örüntünden farklı görünüyor.” Bu gözlem, hekimin değerlendireceği bir inceleme işaretidir.
2. **Pasif verinin yapılabilirliği ayrıca araştırılır.** Ekran süresi ile sosyal medya veya mesajlaşma gibi kategorilerde geçirilen toplam sürenin, iOS ve Android’de izinli biçimde alınıp alınamadığı küçük bir teknik denemede kontrol edilir. Varsa kişisel olağan düzeye göre değişim kaydedilir. Mesaj içeriği veya kişi listesi bu fikrin kapsamına girmez. İzin verilmemesi, geri çekilmesi veya cihazdan veri gelmemesi ayrıca gösterilir.
3. **Olası uyarı klinik akışta sınanır.** Ekran süresi değişimi tek başına dönem sınıflaması için kullanılmaz. İlk pilot, işaretin hekim için anlaşılır ve yararlı olup olmadığını, yanlış uyarıları, kaçırılan dönemleri ve uyarı yükünü ölçebilir. Hasta ve yakına döneme ilişkin klinik bildirim, hekimin değerlendirmesine dayanır.

## Önerilen geliştirme sırası

1. Kurgusal verilerle hasta için yapılandırılmış günlük ve hekim için aynı kaydın zaman çizelgesini prototiple. Hasta eşleştirme, rol sınırları ve paylaşımı geri alma akışını bu prototipe dahil et.
2. Ölçek adaylarını önceki araştırma raporları ışığında daralt. Ardından ilaç saatlerini, alım kaydını ve isteğe bağlı haftalık hekim özetini dene.
3. Hasta yakınının izinli ve salt okunur özetini ekle. Yakının kendi kaydının kapsamını ve paylaşılacak alanları kullanıcıyla gözden geçir.
4. Pasif veri erişimini her platformda ayrı sınayarak veri kapsamına karar ver. Hekim onaylı örnek kayıtlarla erken uyarı akışını değerlendir.

## İzleme ve karar kaydı

| Konu | Durum | Bir sonraki karar |
| --- | --- | --- |
| Hasta, yakın ve hekim rolleri | Ürün fikri olarak kaydedildi | Her rolün erişebileceği alanlar ve onay akışı |
| Yapılandırılmış günlük ve ölçekler | Günlük önerildi, ölçekler aday | İlk sürümdeki soru sayısı, ölçekler ve uygulama sıklığı |
| Hekim doğrulama ve hasta eşleştirme | Açık | Doğrulama yöntemi, eşleştirme onayı ve erişimin sona ermesi |
| Yakın görünümü | Salt okunur görünüm önerildi | Özbildirim veya gözlem eklenip eklenmeyeceği |
| İlaç hatırlatma ve hekim özeti | Ürün fikri olarak kaydedildi | Özetin içeriği, paylaşım tercihi ve gönderim sıklığı |
| Ekran süresi ve otomatik sinyal | Araştırılacak | Platform izinleri, veri kapsamı ve klinik pilot ölçütleri |

Kararlar değiştiğinde tarih, karar, gerekçe ve ilgili GitHub işi bu bölümde tutulabilir. Başlangıç kaynakları için önceki raporlara bakılabilir. [Duygudurum izlemi ve erken uyarı](bipolar-duygudurum-izleme-raporu.md) · [Dijital uygulamalar ve kanıt incelemesi](dijital-duygudurum-takibi-uygulama-arastirmasi.md)
