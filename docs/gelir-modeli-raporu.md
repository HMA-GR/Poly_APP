# Poly_APP gelir modeli raporu

**23 Aralık 2026 · Ürün ve fiyatlandırma önerisi**

**Öneri:** Hastaya temel Türkçe günlüğü ücretsiz sun. İlk geliri, psikiyatri muayenehanelerine ve küçük kliniklere satılan **ücretli pilot ve ardından klinik panel lisansı** üzerinden ara. Kurum, hastanın kayıtlarına erişim hakkı satın almaz. Ücret; izinli paylaşımı, hekim zaman çizelgesini, ekip iş akışını, kurulum ve desteği kullanan bir yazılım hizmeti için alınır. İlk satış vaadi, görüşme hazırlığı ve kayıt incelemesinin kolaylaşmasıdır. Klinik sonuç ve nüks öngörüsü ayrı çalışmalar gerektirir. [Yapılandırılmış günlük tasarımı](yapilandirilmis-duygudurum-gunlugu.md) · [Poly_APP uygulama fikirleri](uygulama-fikirleri.md)

## 1. Benzer ürünlerde para kimden geliyor?

Mağaza taramaları, yayımlanmış uygulama çalışmaları ve ekonomik değerlendirmeler incelendi. Ürünlerin gerçekleşen gelir dağılımı, mağazadaki liste fiyatı ve bir araştırmanın maliyet hesabı üç farklı bilgidir. Güncel geliştirici tarifeleri ve Türkiye mağaza sayfaları bu oturumda ağ kısıtı nedeniyle doğrudan doğrulanamadı. Aşağıda tarihli, doğrulanabilen bilgiler kullanıldı.

| Ürün veya pazar örneği | Model ve ödeyen taraf | Doğrulanan bilgi ve sınırı |
| --- | --- | --- |
| **Bipolar uygulama pazarı** | Ücretsiz indirme, uygulama içi satın alma veya abonelik. Bazı uygulamalarda başlangıçta tek seferlik ödeme. Ödeyen genellikle bireysel kullanıcı. | Almanya’da Ocak–Mart 2025 arasında incelenen 18 uygulamanın 14’ünde ücretli uygulama içi satın alma veya abonelik vardı. 2020 araştırmasında ayrıntılı incelenen 98 iOS sonucunun 72’si ücretsiz indiriliyordu ve bunların 41’i tüm içeriğe erişim için satın alma veya abonelik gerektiriyordu. O araştırmadaki ücretli indirmeler 0,99–49,99 USD arasındaydı. Bunlar geçmiş dönem gözlemleri. [Almanya 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12411593/) · [Mağaza araştırması 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7704602/) |
| **eMoods** | Bipolara özgü günlük ve hekime paylaşılabilen kayıt. Ücretsiz çekirdek kullanımın tarihli örneği. | KIOS karşılaştırmasında kullanılan eski eMoods sürümü ücretsizdi ve kullanıcı kayıtlarını indirip paylaşabiliyordu. Çalışma o sürümü tanımlar. Bugünkü premium paket, fiyat veya gelir dağılımı buradan çıkarılamaz. [KIOS–eMoods çalışması](https://pmc.ncbi.nlm.nih.gov/articles/PMC10730767/) |
| **Daylio ve Bearable** | Geniş tüketici kitlesine ulaşan duygudurum ve belirti günlüğü örnekleri. Kullanıcıya grafik ve ilişki özetiyle değer sunuyorlar. | İki ürün de yayımlanmış incelemelerde tanımlanıyor. Bu çalışma ürünlere özgü güncel ücretsiz/ücretli sınırları, Türkiye fiyatını ve gerçekleşen gelirlerini doğrulamadı. Genel pazarın freemium oranı tek bir ürüne atfedilmedi. [Daylio ve pazar incelemesi](https://pmc.ncbi.nlm.nih.gov/articles/PMC12411593/) · [Bearable özellik incelemesi](https://pmc.ncbi.nlm.nih.gov/articles/PMC11845897/) |
| **MoodMission ve Moodfit** | Deneme sonrasında ücretli erişim veya bazı içeriklerin ücretli olması. Ödeyen bireysel kullanıcı. | 2025 Almanya incelemesi, MoodMission’ın 24 saat sonra ücretli olduğunu bildirdi. Aynı incelemenin aktardığı Moodfit değerlendirmesinde psikoeğitim ve belirti yönetimi gibi işlevlerin ücretli erişime bağlandığı belirtildi. Güncel fiyat ve Türkiye’deki koşullar doğrulanmadı. [Ürün incelemesi](https://pmc.ncbi.nlm.nih.gov/articles/PMC12411593/) |
| **Daily You** | Açık kaynak ve gönüllü destek. Ürün, günlük için abonelik veya ücretli erişim şartı koymuyor. | Geliştirici, projeyi ücretsiz ve topluluk destekli olarak tanımlıyor ve bağış kanallarına yönlendiriyor. Klinik destek ve hekim paneli sunan bir yazılımın birim ekonomisi için doğrudan kıyas oluşturmaz. [Daily You proje açıklaması](https://github.com/Demizo/Daily_You#support-the-app) |
| **Kooth** | Kurumun programı satın aldığı model. İngiltere’de NHS, yerel yönetimler, hayır kuruluşları ve işletmeler programı sözleşmeyle finanse edebiliyor. | Bir ekonomik değerlendirmede, 2.160 çocuğu ve genci kapsayan geçmiş bir sözleşmeden 140.000 GBP örnek maliyet kullanıldı. Hizmet danışmanlık ve topluluk desteği içeriyor. Rakam Poly_APP birim fiyatına çevrilmedi. Bipolara özgü rakipten çok ödeyen kişi ile kullanıcıyı ayıran bir örnek. [Kooth ekonomik değerlendirmesi](https://pmc.ncbi.nlm.nih.gov/articles/PMC11129085/) |
| **MoodSwings 2.0 ve ERPonline** | Araştırma veya program tarafından finanse edilen web müdahalesi örnekleri. Ticari tarife doğrulanmadı. | ERPonline çalışması yaklaşık 19.340 GBP geliştirme ve yılda 2.176 GBP barındırma/bakım maliyeti raporladı. MoodSwings araştırması Avustralya sağlık sistemi bakışından maliyet-etkililik ölçtü ve örneklemde ortalama maliyet farkı istatistiksel olarak anlamlı değildi. Bu değerler satış fiyatı, tasarruf garantisi veya bugünkü Türkiye bütçesi olarak alınamaz. [ERPonline](https://pmc.ncbi.nlm.nih.gov/articles/PMC5384993/) · [MoodSwings](https://pmc.ncbi.nlm.nih.gov/articles/PMC9667380/) |
| **DiGA · Almanya** | Uygun dijital sağlık ürünleri için kamu sigortası geri ödeme kanalı. Payer, şartları karşılayan ürün için sağlık sigortası. | DiGA üzerine araştırma bu kanalın yeni gelir olasılığıyla beraber kanıt, pazar erişimi ve düzenleyici kapasite gerektirdiğini gösteriyor. 2025 bipolar pazar taramasında bu gruba özel bir DiGA saptanmamıştı. Türkiye’de Poly_APP için geri ödeme uygunluğu doğrulanmadı. [Geri ödeme iş modeli araştırması](https://pubmed.ncbi.nlm.nih.gov/43217224/) · [Bipolar pazar incelemesi](https://pmc.ncbi.nlm.nih.gov/articles/PMC12411593/) |

**Sonuç:** Tüketici aboneliği yaygın, ancak piyasa gözlemi tek başına ödeme isteğini, aboneliğin sürdürülebilirliğini veya klinik etkiyi göstermiyor. Poly_APP’in ürüne özel satış gerekçesi bir günlük daha sunmak yerine, hastanın kaydını izinli biçimde hekimin görüşme akışına taşımak olabilir. Benzer araştırmalarda hasta kullanımının artması her zaman klinik farkla sonuçlanmadı. Örneğin KIOS çalışmasında eMoods’a göre kayıt devamlılığı artarken klinik sonuçlar ayrışmadı. [KIOS çalışması](https://pmc.ncbi.nlm.nih.gov/articles/PMC10730767/)

## 2. Poly_APP için gelir seçenekleri

| Model | Kim ve ne için öder? | Avantaj ve maliyet | Öncelik |
| --- | --- | --- | --- |
| **Ücretli klinik pilotu** | Muayenehane veya küçük klinik, sınırlı sayıda hasta ve hekim için kurulum, eğitim ve 6–8 haftalık kullanım bedeli öder. | Gerçek ödeme isteği ve destek ihtiyacı ölçülür. Her pilot için çok farklı ürün geliştirmek ölçeklenmeyi zorlaştırır. | **İlk satış.** Sabit kapsam ve kapanış değerlendirmesi. |
| **Klinik panel aboneliği** | Klinik aylık veya yıllık lisans alır. Abonelik hekim paneli, izinli hasta eşleştirmesi, ekip rolleri, tarih aralığı özeti, dışa aktarma ve ürün desteğini kapsar. | Öngörülebilir gelir ve daha ölçülebilir değer sağlar. Kurumsal satış, entegrasyon ve destek zaman alır. Hekimin klinik izlem yükü pilotta ayrıca ölçülür. | **Ana gelir.** Başlangıçta kapasite paketi. |
| **İsteğe bağlı bireysel abonelik** | Hasta, ürünün sağlık açısından gerekli olmayan kolaylıklarına ödeme yapar. Örneğin görünüm kişiselleştirme veya ek kişisel grafik düzenleri. | Satın alma daha basit. Ücretsiz günlükler varken ayırt edici değer yaratmak ve ödeme dönüşümü sağlamak güç olabilir. Mağaza kesintisi, iade ve destek katkıyı azaltır. | **Sonraki deney.** Ücretli kurum modeli test edildikten sonra. |
| **Araştırma ve kamu yararı projeleri** | Üniversite, vakıf, dernek veya fon sağlayıcı belirli süreli kurulum, eğitim ve proje desteği alır. | Yerel geçerlik ve erişim çalışmalarını destekleyebilir. Proje gelirinin yenilenmesi garanti değildir. Araştırma verisine erişim ayrı onam, kurum sorumluluğu ve protokole dayanır. | **Tamamlayıcı.** Genel abonelik gelirinden ayrı takip. |
| **Hastane veya sigorta sözleşmesi** | Kurum, kontrollü bir dağıtım ve ekip iş akışı için öder. Entegrasyon ve destek ayrıca fiyatlanabilir. | Büyüyen erişim potansiyeli. Güvenlik, bilgi işlem, klinik sorumluluk, hukuki inceleme ve satın alma süresi daha yüksek. | **Daha sonra.** Küçük kliniklerde yenileme ve değer görüldükten sonra. |

### Önerilen paketler

- **Hasta ve yakını.** Yapılandırılmış günlük, kendi geçmişine erişim, temel dışa aktarma, kişisel bakım planı, temel hatırlatmalar ve hastanın açıp kapatabildiği paylaşım ücretsiz. Klinisyen daveti kapsamında, izinli yakın görünümüne ayrıca ödeme istenmez.
- **Klinik Pilot.** Bir kurum, önceden kararlaştırılmış kullanıcı kapasitesi ve 6–8 hafta. Kurulum, bir eğitim oturumu, teknik destek ve pilot sonunda ortak değerlendirme. Ücret bir kere alınır ve aboneliğe geçiş koşulu teklifin başında yazılıdır. Klinik değerlendirme ve hasta ile iletişim klinik ekibe aittir.
- **Klinik Panel.** Aylık taban ücret ve dahil hasta kapasitesi. Fazla kapasite için öngörülebilir ücret veya bir üst paket. İlk dönemde, aynı klinik içinde hekim başına ayrıca ücret alıp ekip kullanımını zorlaştırmak yerine kaç hastanın takip edilebildiğini esas al. Kapasite, ayda fiilen kaç gün kayıt verildiğine bağlanmaz. Eşleştirilmiş ve paylaşımı etkin hasta kapasitesi üzerinden sözleşmede tanımlanır.
- **Kurum.** Çoklu lokasyon, rol yönetimi, kurulum, entegrasyon ve hizmet düzeyi taahhüdü kapsamla birlikte fiyatlanır. Bunlar bağımsız teklif kalemleri olarak ele alınabilir. Klinik veya hastaya ait sağlık verisi, reklam hedefleme veya bağımsız bir gelir kaynağı olarak kullanılmaz.

Klinik abonelik bittiğinde, hastanın kendi günlüğünü ve temel dışa aktarımını kullanmaya devam etmesini öneririm. Klinik erişimi ve kurum verisinin saklama/teslim süreci sözleşmede belirlenir. Bu karar, bakım ilişkisi ve fiyat değişikliği arasında gereksiz bir bağımlılık oluşmasını önler.

## 3. Fiyat hipotezi ve birim ekonomi

Aşağıdaki rakamlar **pazar fiyatı veya gelir öngörüsü değildir**. Türkiye’de teklif görüşmesi ve başabaş hesabı için örnek varsayımlardır. KDV, satış komisyonu, tahsilat ve iadeler dahil edilmeden hesaplandı.

- Klinik paketinde ayda **3.000 TL**, 20 hasta kapasitesi dahil. Üstü için ayda **90 TL / ek kapasite** test edilebilir. Yalın karşılaştırma için benzer kliniklere aynı kapsamda **2.000, 3.000 ve 4.500 TL** gibi fiyat hipotezleri sırayla sunulabilir. Pilot bedeli ayrıca süreye ve kurulum maliyetine göre teklif edilir.
- İlk yazılı pilot teklifinin örnek kapsamı **8 hafta, bir klinik, 20 hasta kapasitesi, bir eğitim ve kapanış değerlendirmesi için toplam 6.000 TL**. Bu tutar görüşmelerde sınanacak bir teklif örneğidir. Gerçek kurulum ve destek maliyeti yakından izlenir.
- Doğrudan aylık maliyet varsayımı **klinik başına 450 TL** ve kullanımda olan kapasite başına **30 TL**. Örnek tablo, tüm gösterilen kapasitenin kullanıldığını varsayar. Klinik kurulumunun bir kerelik maliyeti pilota ayrılır.
- Örnek aylık sabit maliyet **50.000 TL**. Barındırma dışındaki yazılım bakımı, güvenlik, ürün geliştirme, satış ve idari giderler gerçek bütçede ayrı izlenmelidir. Ölçek arttığında bu varsayım yeniden ölçülür.

| Senaryo | Klinik ve klinik başına hasta | Aylık yazılım geliri | Doğrudan maliyet | Sabit gider öncesi katkı | 50.000 TL sabit gider sonrası |
| --- | --- | ---: | ---: | ---: | ---: |
| İlk grup | 5 klinik × 20 hasta | 15.000 TL | 5.250 TL | 9.750 TL | −40.250 TL |
| Orta | 15 klinik × 30 hasta | 58.500 TL | 20.250 TL | 38.250 TL | −11.750 TL |
| Genişleme | 30 klinik × 50 hasta | 171.000 TL | 58.500 TL | 112.500 TL | 62.500 TL |

30 hastalı bir klinikte örnek aylık fatura **3.900 TL** ve doğrudan maliyet **1.350 TL**. Klinik başına aylık katkı **2.550 TL**. Bu varsayımla **20 benzer klinik** 50.000 TL sabit gideri karşılar. Klinik başı katkı 1.800 TL’ye düşerse aynı hesabın başabaş noktası **28 kliniğe** çıkar. Kurulum, satış ve kaybedilen müşteriler ayrıca dahil edildiğinde eşik değişir.

**Hekim zamanının parasal karşılığı.** 30 hasta kapasiteli 3.900 TL’lik paket, ayda hasta başına 130 TL’ye karşılık gelir. Örneğin klinik ayda bu 30 hastanın tamamında görüşme hazırlığı yapıyor ve başına 4 dakika kazanıyorsa, toplam 2 saat kazanır. Bu durumda fiyatı yalnızca zaman tasarrufuyla gerekçelendirmek için kazanılan zamanın mali karşılığının yaklaşık 1.950 TL/saat olması gerekir. Bu dört dakika ölçülmüş bir sonuç değildir. Pilot, hazırlık süresinin kısalıp kısalmadığını ve yeni bir kayıt inceleme yükünün doğup doğmadığını birlikte izlemelidir.

### Bireysel abonelik neden ikinci sırada?

Örnek olarak 1.000 aylık aktif kullanıcı, 149 TL abonelik ve platform/ödeme için varsayımsal %15 kesinti düşünelim. Bu oran güncel mağaza tarifesi iddiası değildir.

| Ücretliye dönüşüm | Ücretli kullanıcı | Kesinti sonrası gelir | Tüm platforma kullanıcı başı 5 TL maliyet sonrası katkı |
| --- | ---: | ---: | ---: |
| %2 | 20 | 2.533 TL | −2.467 TL |
| %5 | 50 | 6.332,50 TL | 1.332,50 TL |

Bu hesap sabit gider, vergi ve müşteri edinme maliyeti öncesi. Ücretsiz kullanıcı tabanı büyüdükçe, kayıt ve destek maliyetlerinin ücretli dönüşümden hızlı artıp artmadığı kontrol edilir. Bireysel fiyat testi yapılacaksa ücretsiz hasta akışının değeri ve kurum kanalının yenileme verisi önce görünür olmalıdır.

## 4. İlk ücretli pilotta neyi ölçelim?

1. **Satın alanı belirle.** Bağımsız psikiyatrist ve küçük klinik yöneticisiyle ayrı görüş. Günlük veya mesajla gelen kayıtların bugün görüşmede nasıl incelendiğini, karar vereni, bütçeyi ve kurulum itirazlarını öğren. “Bu ürünü kullanır mısınız?” yanıtı yerine belirli kapsam ve bedelli pilot teklifine verilen yanıtı kaydet.
2. **Aynı paketi test et.** Aday başlangıç planı 3–5 klinikle 6–8 haftalık pilot. Teklif, davet edilebilecek hasta kapasitesi, eğitim, destek ve değerlendirme süresi baştan yazılır. İlk akış hasta günlüğü, hekimin zaman çizelgesi ve izinli paylaşım. Otomatik klinik uyarı veya sürekli hasta izleme taahhüdü verilmez.
3. **Klinik ve ticari sonuçları ayır.** Ürün için hasta aktivasyonu, ilk kayda kadar süre, dördüncü ve sekizinci hafta kayıt devamlılığı, hekim başına kayıt inceleme süresi ve destek talebi ölçülür. Ticari tarafta tekliften ücretli pilota dönüşüm, pilot sonrası ücretli yenileme, tahsilat süresi, kurulum saati ve kurum başına katkı izlenir. Atak ve yatış azalması ayrı bir araştırma sorusu olarak kalır.
4. **Yenileyen kurumla nedeni doğrula.** Görüşme hazırlığında zaman, klinik ekipte paylaşım kolaylığı veya hastanın düzenli kaydından hangisinin ödeme gerekçesi olduğunu öğren. Düşük yenileme durumunda fiyatı değiştirmeden önce sorunun kurulum, kayıt yükü, hekim iş akışı veya elde edilen değer olup olmadığını ayır.

**İlk karar:** Günlüğe ücret duvarı koymadan, aynı günlükten üretilen hekim zaman çizelgesi için küçük kliniklere net kapsamlı ücretli pilot teklif etmek. Abonelik koşullarını ilk pilotlarda ölçülen klinik kullanım, destek yükü ve gerçek yenilemelerle belirlemek.
