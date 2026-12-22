# Poly_APP yapılandırılmış duygudurum günlüğü

**Durum:** Ürün tasarım taslağı. Bipolar I veya II tanısı olan yetişkinlerin ayaktan izlemine yönelik. Aşağıdaki form, yazılımda henüz uygulanmamış özgün Türkçe bir prototip. Maddeler, yanıt seçenekleri ve doldurma sıklığı Türkçe kullanılabilirlik testine açık.

**Öneri:** İlk sürümde kısa Türkçe hasta günlüğü ve hekime yönelik zaman çizelgesi oluştur. Depresif belirtileri, olağandışı yükselmeyi ve işlev değişimini ayrı alanlarda göster. Günlüğe toplam klinik puan veya otomatik dönem etiketi üretme. Klinik ölçüm gerektiğinde, hekim Türkçe YMRS ya da BDRS değerlendirmesini ayrı girebilir. İşlev için FAST, dönemsel hasta özbildirimi için ISS-TR sonraki adaylar.

Bu belge, iki önceki raporun tasarım kararlarına dönüştürülmüş hâlidir. Öncelikli çalışmaların PubMed özetleri çapraz kontrol edildi. Klinik ölçeklerin dijital çoğaltma izinleri ve Poly_APP formunun klinik geçerliği henüz doğrulanmadı. [Duygudurum izlemi raporu](bipolar-duygudurum-izleme-raporu.md) · [Uygulama araştırması](dijital-duygudurum-takibi-uygulama-arastirmasi.md) · [Uygulama fikirleri](uygulama-fikirleri.md)

## 1. Diğer uygulamalardan hangi parçalar alınabilir?

| Sistem | Ne kullandı? | Hangi yarar gösterildi? | Poly_APP kararı |
| --- | --- | --- | --- |
| **SIMPLe** | Günlük beş alan: duygudurum, enerji, uyku süresi, sinirlilik ve ilaç uyumu. Daha ayrıntılı haftalık form, grafik ve kişiselleştirilmiş psikoeğitim. | 503 katılımcının 390’ı uygulamayı kullandı. Kullanıcılardan 173’ü takip anketini tamamladı ve kullanım zamanla azaldı. Gözlemsel çalışma nüks azalmasını test etmedi. | Günlük ve haftalık formu ayır. İlk pilotta kayıt süresini, atlanan soruları ve zaman içindeki kullanım düşüşünü ölç. Bir ölçek gerekiyorsa ikinci katmana koy. [SIMPLe](https://pmc.ncbi.nlm.nih.gov/articles/PMC8851334/) |
| **ChronoRecord ve ASERT** | ChronoRecord bir günlük puanla uzun dönemli çizelge oluşturdu. ASERT mani ve depresyon alanlarını ayrı değerlendirip YMRS ve MADRS ile karşılaştırdı. | ChronoRecord hasta kaydı ile klinik ölçüm arasında eşzamanlı geçerlik gösterdi. 99 kişilik ASERT çalışması klinisyen ölçekleriyle tanımlanan kötüleşmeyi ayırt etmeyi test etti. İleriye dönük klinik atak tahmini ayrı bir çalışma gerektirir. | Zaman çizelgesini al. Birbirine eşzamanlı olabilecek belirti yönlerini tek bir duygudurum puanında birleştirme. Günlüğü klinisyen değerlendirmesiyle aynı zaman aralığında ayrı katmanlarda göster. [ChronoRecord](https://pmc.ncbi.nlm.nih.gov/articles/PMC10484643/) · [ASERT](https://pmc.ncbi.nlm.nih.gov/articles/PMC8386400/) |
| **KIOS ve eMoods** | KIOS etkileşen belirtilere dayalı geri bildirim ve hatırlatma sundu. eMoods’un araştırmadaki eski sürümü aktif kayıt karşılaştırıcısıydı. | 52. haftada veri girişi KIOS’ta %84,4, eMoods’ta %54’tü. Klinik sonuçta fark saptanmadı. Hatırlatma, geri bildirim ve sürüm farkları nedeniyle yarar tek bir bileşene atfedilemez. | Ayarlanabilir kayıt hatırlatıcısını ve kısa görsel özeti dene. Kullanım devamlılığını klinik yarardan ayrı değerlendir. [KIOS RCT](https://pmc.ncbi.nlm.nih.gov/articles/PMC10730767/) |
| **ERPonline ve MoodSwings 2.0** | ERPonline kişisel erken işaret ve eylem planı. MoodSwings forum ve yapılandırılmış web psikoeğitimi. | ERPonline bazı zaman noktalarında depresyon/hipomani işaretlerini izlemeyi artırdı. Klinik sonuç etkisi gösterilmedi. MoodSwings’in 304 kişilik çalışmasında, forum ve psikoeğitim modülü alan grupta yalnız foruma göre depresif belirtilerde iyileşme bildirildi. | Günlüğün yanına “Kişisel planım” ekranı koy. Klinik ekiple hazırlanmış kısa açıklamalar eklenebilir. Psikoeğitim çalışmasının sonucunu günlük veya uyarı özelliğine atfetme. [ERPonline](https://pmc.ncbi.nlm.nih.gov/articles/PMC5384993/) · [MoodSwings](https://pubmed.ncbi.nlm.nih.gov/29931798/) |
| **LiveWell, SmartBipolar ve BipoSense** | LiveWell uygulama, koç, web ve iyilik planını birleştirdi. SmartBipolar telefon üzerinden izlem ve klinik geri bildirimi karşılaştırdı. BipoSense aktif ve pasif telefon verilerinde erken sinyaller aradı. | LiveWell’de birincil nükse kadar süre sonucu anlamlı değildi. SmartBipolar’da aynı programa klinik geri bildirim eklemek duygudurum oynaklığında anlamlı fark göstermedi. BipoSense erken sinyalleri çalışmanın klinik yararlılık eşiğine ulaşmadı. | Önce anlaşılır kayıt ve hekim incelemesini test et. Algoritma, pasif veri ve bildirim politikasını ayrı bir pilotta değerlendir. [LiveWell](https://pmc.ncbi.nlm.nih.gov/articles/PMC9857325/) · [SmartBipolar](https://pmc.ncbi.nlm.nih.gov/articles/PMC13129000/) · [BipoSense](https://pubmed.ncbi.nlm.nih.gov/40738339/) |

Erken işareti tanıma eğitimi ve ekipten zamanında yardım istemenin klinik kanıtı, tek başına bir formun veya bildirimin etkisiyle aynı değildir. Örneğin Perry ve arkadaşlarının çalışmasında ilk mani nüksüne kadar geçen süre uzadı, depresif nüks için anlamlı yarar gösterilmedi. İzlem denemelerinin daha yeni bir derlemesinde bipolar grupta belirti şiddetinde tutarlı bir yarar ve nüks veya yeniden yatışın azaldığını gösteren kanıt bildirilmedi. Poly_APP ilk pilotta klinik yararı varsaymak yerine günlük kaydın görüşmeyi ve kişisel planın kullanımını kolaylaştırıp kolaylaştırmadığını ölçebilir. [Erken işaret eğitimi çalışması](https://pubmed.ncbi.nlm.nih.gov/9888904/) · [İzlem müdahaleleri derlemesi](https://pmc.ncbi.nlm.nih.gov/articles/PMC12779106/)

## 2. İlk sürüm için Türkçe günlük

**Uygulama sıklığı:** Kişinin seçtiği bir saatte günde bir kayıt. Belirti soruları için referans “son 24 saat”. Uyku sorusu son ana uyku dönemini sorar. Bir dakikaya yakın doldurma süresi bir tasarım hedefidir ve pilotta ölçülür. Kullanıcı her soruyu atlayabilir. Örneğin “Değerlendiremiyorum” yanıtı, “Hiç” yanıtından farklı tutulur.

| Alan | Hastaya gösterilecek örnek Türkçe soru | Yanıt biçimi ve gerekçe |
| --- | --- | --- |
| **Uyku süresi** | Son ana uyku döneminde toplam ne kadar uyudun? | Saat ve dakika. Uyanış ve yatış saati istenirse açılan ayrıntılardır. Tek başına süre, azalmış uyku ihtiyacını veya uyku kalitesini açıklamaz. |
| **Az uykuya rağmen dinçlik** | Olağandan az uyuduysan, buna rağmen kendini dinç hissettin mi? | Evet / Hayır / Olağandan az uyumadım / Değerlendiremiyorum. Vardiya veya uykusuzluk sonrası yorgunluk ile az uykuyla dinç kalma deneyimi ayrılır. |
| **Çökkünlük** | Kendini ne kadar çökkün hissettin? | Hiç / Biraz / Orta düzeyde / Belirgin. Depresif belirti yönünün ayrı izlenmesi için. |
| **İlgi ve keyif kaybı** | Genelde keyif aldığın şeylere ilgin ne kadar azaldı? | Aynı dört yanıt. İlgi kaybı kişinin çökkünlük sorusuna verdiği yanıttan farklı seyredebilir. |
| **Olağandışı yükselme** | Kendini olağandan ne kadar daha coşkulu hissettin? | Aynı dört yanıt. Yükselme, çökkünlükten bağımsız gösterilir. Kişi ikisini birden bildirebilir. |
| **Enerji** | Enerjin kendi olağan düzeyine göre nasıldı? | Çok düşük / Biraz düşük / Olağan / Biraz yüksek / Çok yüksek. Enerjinin her iki yöndeki değişimini saklar. |
| **Düşünce hızlanması** | Düşüncelerin olağandan ne kadar hızlı ilerledi? | Aynı dört yanıt. İsteğe bağlı kişisel işaretler arasında konuşma hızlanması, çok sayıda işe başlama veya olağandışı harcama ayrıca eklenebilir. |
| **Sinirlilik** | Olağana göre ne kadar daha çabuk sinirlendin? | Aynı dört yanıt. Sinirlilik hem bağlama hem farklı belirti örüntülerine eşlik edebildiği için tek başına dönem etiketi üretmez. |
| **Günlük işlev** | Günlük sorumluluklarını sürdürmek ne kadar zor oldu? | Hiç / Biraz / Orta düzeyde / Belirgin. İsteğe bağlı etkilenen alanlar: iş veya okul, ev işleri, ilişkiler ve özbakım. İşlev, belirti şiddetinden ayrı izlenir. |

Dört düzeyli soruların tamamında son seçenek olarak “Değerlendiremiyorum” sunulur. Ekranda sayı yerine yanıt metni gösterilir. Alanların dereceleri toplanıp ortak bir puana çevrilmez. Kısa bağlam seçicileri isteğe bağlıdır. Örneğin vardiya, seyahat, hastalık, stres veya rutin değişikliği. İlaç alımı önceki ürün taslağındaki ayrı modülde tutulur ve günlük aynı soruyu yeniden sormaz. Kişisel işaret listesi, kendisi ve bakım ekibiyle tanımlanan ek alanlar için kullanılır. [Yetişkinlerde nüks öncesi işaretler derlemesi](https://pmc.ncbi.nlm.nih.gov/articles/PMC7315869/) · [Yazılı klinik plan önerileri](https://www.nice.org.uk/guidance/cg185/chapter/Recommendations)

### Türkçe yazım ve kullanılabilirlik

- Hastaya “aktivasyon”, “hipersomni” veya “ötimi” gibi klinik terim doldurtma. Hekim panelinde bu terimler klinik değerlendirme alanında kullanılabilir. Hasta ekranında “az uyudum ama dinçtim” ve “günlük işlerimi sürdürmekte zorlandım” gibi gözlenebilir ifadeler kullan.
- Sessiz düşünce hızlanması, kaygıyla gelen uykusuzluk ve hoş bir olay sonrası doğal coşku gibi durumlara kurgusal senaryolar ekle. Türkçe konuşan katılımcıdan soruyu kendi sözleriyle açıklamasını iste. “Olağan”ın kimin ve hangi dönemin olağanı olduğunu anlayıp anlamadığını kontrol et.
- Sağlık okuryazarlığı, vardiyalı çalışma ve erişilebilirlik ihtiyaçları farklı kişilerle aynı formu dene. Ekran okuyucu etiketleri ve grafikte metinle ifade edilen işaretler kullan. Yardım metni değişirse sürümle kaydet. Uygulama bu soruları ölçüm aracı olarak doğrulayana kadar “Poly_APP günlük gözlem formu” adıyla sunulur.

## 3. Hangi Türkçe ölçek, kimin ekranında?

| Ölçek | Yerel çalışma ve anlamı | Poly_APP uyarlaması |
| --- | --- | --- |
| **YMRS — Young Mani Derecelendirme Ölçeği** | Türkçe çalışma mani döneminde yatırılan 30 kişiyle yapıldı. İç tutarlılık 0,79. Mani belirti şiddeti için klinisyen ölçümüne destek sağlar. | Hekim panelinde, yükselme şüphesinin ve tedavi seyrinin değerlendirildiği görüşmede seçilebilir. Günlük sorularından YMRS puanı türetilmez. [Türkçe çalışma](https://pubmed.ncbi.nlm.nih.gov/12794663/) |
| **BDRS — Bipolar Depresyon Derecelendirme Ölçeği** | Türkiye’de üç merkezde bipolar depresyonu olan 81 kişi. İç tutarlılık 0,786 ve MADRS ile korelasyon 0,808. | Hekim panelinde bipolar depresyon şiddeti izlenirken kullanılabilir. Depresif ve eşlik eden karma belirti alanları hekimce yorumlanır. [Türkçe çalışma](https://pubmed.ncbi.nlm.nih.gov/24889342/) |
| **FAST — İşlevsellik Kısa Testi** | 70 bipolar katılımcı ve 134 sağlıklı kontrol. Mani, depresyon ve remisyondan katılımcılar vardı. Test-tekrar test katsayısı 0,945. | İşlevselliği görüşmeler arasında değerlendirmek için dönemsel klinisyen seçeneği. Günlük işlev sorusu FAST’in yerine geçmez ve günlük yanıtlarla puanı hesaplanmaz. [Türkçe çalışma](https://pubmed.ncbi.nlm.nih.gov/22949289/) |
| **ISS-TR — Türkçe özbildirim** | 200 ayaktan bipolar katılımcı ve 49 sağlıklı kontrol. Test-tekrar test korelasyonu mani için 0,654, depresyon/iyilik hâli için 0,356. | Ayrı bir hasta özbildirim modülü için aday. İlk pilotta kısa günlüğün üzerine rutin olarak eklemeyi ertele. Kullanım amacı, özgün uygulama yönergesi, tekrar sıklığı ve alt ölçeklerin yorumunu ekiple netleştir. [Türkçe çalışma](https://pmc.ncbi.nlm.nih.gov/articles/PMC5378207/) |
| **ASRM ve ASERT — sonraki araştırma adayları** | ASRM kısa mani özbildirimi, ASERT iki belirti yönünü ayrı ölçen dijital özbildirim örneği. Bu incelemede yetişkin bipolar örneklemine özgü Türkçe dijital uyarlamaları doğrulanmadı. | İlk sürümde yerelleştirilmiş klinik araç olarak sunulmaz. İleride gerekli olursa yayımlanmış Türkçe sürüm, hak sahipliği ve yerel ölçüm doğrulaması araştırılır. [ASRM](https://pubmed.ncbi.nlm.nih.gov/9359982/) · [ASERT](https://pmc.ncbi.nlm.nih.gov/articles/PMC8386400/) |

Türkçe bir ölçeğin geçerlik çalışması, ölçeğin sorularını uygulamada yayımlama iznini veya mobil uygulamasının eşdeğerliğini tek başına göstermez. İlk prototipte hekimin zaten gerçekleştirdiği ölçümün **adı, sonuç tarihi, puanı ve kaynağı** elle girilebilir. Dijital form eklenecekse özgün Türkçe sürüm ve kullanım koşulları doğrulanır. Maddeler, değerlendirme aralığı ve puanlama korunur. Yeni bir çeviri ya da uyarlama için hedef kullanıcıyla anlama görüşmeleri, ölçüm karşılaştırması ve hedef örneklemde geçerlik çalışması planlanır.

## 4. Veriyi yapılandırma

| Kayıt türü | Asgari alanlar | Uygulamadaki kural |
| --- | --- | --- |
| **Hasta günlüğü** | Hasta kimliği, gözlem başlangıcı ve bitişi, yerel tarih ve saat dilimi, gönderim zamanı, form sürümü, madde bazında yanıtlar, varsa bağlam ve revizyon. | Hasta kendi kaydını düzeltirse önceki sürüm izlenebilir. Hekim açıklaması ve yakın gözlemi ayrı kayıt olur. Geç veya geriye dönük gönderim, gözlem günüyle aynı şey değildir. |
| **Standart ölçek sonucu** | Ölçek adı ve sürümü, dil, uygulama biçimi, değerlendiren rol, ölçüm zamanı ve kapsadığı dönem, toplam/alt puanlar, eksik maddeler. | Yetkili ölçeğin kendi puanlama kuralı kullanılır. Verinin dışarıdan hekim tarafından girildiği ya da uygulamada toplandığı belirtilir. |
| **Klinik değerlendirme** | Yetkili hekim, değerlendirme zamanı, gözlenen dönem aralığı, durum, varsa belirsizlik ve karma özellikler, dayanak kayıtlar. | Hekim ötimik, depresif, hipomanik, manik veya belirsiz değerlendirme girebilir. Başlangıç ve bitiş tarihleri kesin, tahmini veya bilinmiyor olarak işaretlenebilir. Eksik günlük, ötimik bir gün olarak etiketlenmez. |
| **Kişisel işaret ve eylem planı** | Hastayla belirlenen olağan düzen, gözlenebilir kişisel işaretler, plan sürümü, iletişim ve yedek yol, gözden geçirme tarihi. | Uygulama örüntüyü görünür kılar. Klinik iletişim ve döneme ilişkin bildirim hekim değerlendirmesine dayanır. |
| **İsteğe bağlı pasif özet veya yakın gözlemi** | Kaynak, kapsanan tarih aralığı, toplama kapsamı, izin durumu ve gözlemi yapan rol. | Kaynak görünür kalır. Yakın ilk sürümde izin verilen özeti salt okunur görür. Sağlık verisi içeren örnek kayıtlar GitHub’a eklenmez. |

### Kurgusal günlük satırı

```json
{
  "subject_id": "sentetik-01",
  "schema_version": "daily-journal-v1-draft",
  "source": "patient_self_report",
  "locale": "tr-TR",
  "local_date": "2026-12-01",
  "time_zone": "Europe/Istanbul",
  "window_start": "2026-11-30T20:00:00+03:00",
  "window_end": "2026-12-01T20:00:00+03:00",
  "submitted_at": "2026-12-01T20:03:00+03:00",
  "revision": 1,
  "answers": {
    "sleep_minutes": 270,
    "alert_despite_less_sleep": "yes",
    "low_mood": "some",
    "interest_loss": "none",
    "unusual_elevation": "some",
    "energy_vs_usual": "higher",
    "racing_thoughts": "marked",
    "irritability": "unable_to_assess",
    "functional_difficulty": "some"
  },
  "context_tags": ["shift_change"]
}
```

Bu örnekte uyku süresi, dinçlik, çökkünlük ve hızlanma birlikte görülebiliyor. `none` gerçek bir yanıttır. `unable_to_assess` kullanıcının değerlendiremediğini bildirir. `null` yanıt verilmediğinde kullanılır. Kaydın tamamı yoksa gün ayrıca “kayıt yok” olarak gösterilir. Tarih aralığı filtrelerinde farklı saat dilimleri, geç gönderim ve yaz saati değişimi ele alınır.

## 5. Hekim ekranı ve erken uyarı

1. **Zaman çizelgesi.** Hekim ekranında uyku, depresif belirtiler, yükselme/hızlanma ve işlev yan yana görülebilir. Kaynağı renk dışında metinle de belirt. Klinik dönem etiketleri zaman çizelgesinde ayrı bir şerit, klinik ölçekler tarihli işaretler olarak gösterilebilir.
2. **Kişisel düzen.** Varsa hekimin görece dengeli dönem olarak değerlendirdiği yeterli ve güncel kayıtlardan başlangıç çizgisi oluştur. Veri azsa yalnız kayıtların seyrini göster. Vardiya ve seyahat ile kayıt eksiği gibi bağlamlar görünür kalsın. Başlangıç çizgisi klinik tanı eşiği değildir.
3. **Gözlemi açıklayan özet.** Örneğin “Son iki kayıtta uyku süresi olağandan kısa, dinçlik ve düşünce hızı arttı. Bir vardiya değişikliği kaydedildi.” Bu cümle, örüntüyü hekimle konuşmaya yarayan kurgusal bir örnektir. İki gün evrensel bir eşik olarak alınmaz. İlk prototipte otomatik uyarı göndermeden, bu kanıtların zaman çizelgesinde anlamlı gösterilip gösterilmediği test edilir.
4. **İnceleme ve eylem.** Daha sonraki bir pilotta kişiye özgü uyarı kuralı yapılandırılırsa, hangi kayıtların işareti oluşturduğu ve verinin ne kadar eksik olduğu gösterilir. Hekim işareti inceleyip klinik değerlendirmesini ayrı kaydeder. Hastaya ne zaman ve nasıl ulaşılacağı kişisel bakım planında yazılıdır. Uygulama, ekibin kaydı anlık izlediği veya müdahale edeceği izlenimini yaratmamalı. Acil yardım bilgisi kalıcı olarak erişilebilir olmalı.
5. **Pasif veri ayrı deneme.** Android ekran ve seçili uygulama süreleri, gerekli kullanım erişimi verilirse cihazda günlük özetlenebilir. Gece etkileşimi uyku süresi olarak gösterilmez. Eksik izin veya düşük olay kapsamı “0 dakika” sayılmaz. Bu veriyi eklemek tek başına bir atağı tespit etme iddiasını desteklemez. [Android UsageStatsManager](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/java/android/app/usage/UsageStatsManager.java) · [Telefonla erken sinyal çalışması](https://pubmed.ncbi.nlm.nih.gov/40738339/)

## 6. Prototip ve pilot için karar sırası

| Aşama | Ne yapılır? | Başarı nasıl değerlendirilir? |
| --- | --- | --- |
| **1. Kurgusal akış** | Dokuz alanlı günlük, kaydı düzeltme, eksik gün ve hekim zaman çizelgesi. Kurgusal olağan gün, vardiyalı ve yorgun gün, az uykuya rağmen dinçlik ve aynı kayıtta çökkünlükle hızlanma örneklerini kullan. | Kaynaklar birbirine karışmadan görünür. Eksik gün normal sayılmaz. Yanıt düzeltildiğinde zaman çizelgesi doğru sürümü gösterir. |
| **2. Türkçe kullanılabilirlik** | Hasta ve hekimlerle soruların anlaşılması ve günlük deneyimi test edilir. Günlük sorularını azaltma veya kişiselleştirme kararı ölçülen yüke göre verilir. | Doldurma süresi, madde bazında atlama, yanlış anlama, haftalar içinde devamlılık ve hekimin görüşmeye hazırlıkta hangi alanı kullandığı kaydedilir. |
| **3. Ölçüm pilotu** | Hekimin YMRS/BDRS sonuçları ve klinik görüşme bulguları ayrı tutulup aynı döneme ait günlükle karşılaştırılır. Ölçüm karşılaştırması için hangi değerlendirmelerin günlüğe kör yapılabileceği önceden belirlenir. | Zaman uyumu, alan bazında ilişki, kişinin kendi içindeki değişim ve eksik verinin dağılımı incelenir. Bu aşamada formun atağı önceden bildirdiği sonucuna varılmaz. |
| **4. Erken uyarı pilotu** | Önce sessiz pilot. Kayıtlar hekim değerlendirmesine göre mani, hipomani ve depresyon için önceden belirlenmiş zaman pencerelerinde incelenir. Bir kural veya model geliştirilirse test verisi kişi düzeyinde ayrı tutulur, ayrıca zamansal ileri test yapılır. | Dönem bazında kaçırılan olay, kişi-ay başına yanlış işaret, gerçek nükse kadar süre, kapsam eksikliği ve işaretten temasa kadar süre raporlanır. Hastaya otomatik bildirim açma kararı bu sonuçlara ve klinik iş akışına dayanır. |

**İlk ürün kararı:** Hasta ekranındaki kısa günlük ile hekim ekranındaki zaman çizelgesini birlikte çizmek. İlk klinik ölçek adayları hekim için YMRS ve BDRS. İlk sürümün değerini, bir hastanın hangi değişiklikleri bildirdiğinin ve hangi günlerde verinin eksik olduğunun görüşmede anlaşılabilmesi belirler.
