# Ofis kurulumu

Hesap yetkilisi ofisindeki bir rolü kalıcı kart olarak tanımlamak, değiştirmek veya durdurmak istediğinde. Kart, mevcut bir ofis birimine bağlı kayıtlı görev tanımıdır: hangi rol, hangi tesisler, hangi iş türü, kim sorumlu ve asistan en fazla ne yapabilir. Kart yeni yetki vermez. Bağlantının ve sorumlunun zaten sahip olduğu sınırları daraltır. Kartın kendisi çalışma saati taşımaz. Saat ayarlı kontrol, karta bağlanan ayrı bir takvim kaydıdır ve [aşağıdaki bölümde](#kontrol-takvimi) anlatılır.

## Kartlar mevcut mu, bu sunucuda sunuluyor mu

`ofis_kartlari`, `ofis_kart_secenekleri` ve `ofis_karti_hazirla` yalnız güncel araç listesinde görünüyorsa kullan. Görünmüyorsa sunucu bu özelliği henüz sunmuyordur. Kart olduğunu ima etme, kullanıcıya bu sunucuda kartların bulunmadığını söyle ve [ofis yönetimi](ofis-yonetimi.md) akışındaki birim ve görev planı okumalarıyla devam et. Yetki eksikse aracı başka yoldan aşmaya çalışma.

## Önce mevcut durumu oku

1. `baglanti_bilgisi` ile bağlantının yazma iznini ve tesis kapsamını gör. Salt okuma bağlantıda kart oluşturma, değiştirme veya durdurma önerme. Kartları görmeyi yine sürdür.
2. `ofis_kartlari` ile kayıtlı kartları oku. Tek birim için `birim_id` ver. Her kartta `birim_id`, `sablon`, `sablon_surumu`, `ad`, `sorumlu_id`, `tesisler`, `is_turu`, `rol`, `cikti_beklentisi`, `izin_tavani`, `surum` ve `durum` bulunur. `durum` yalnız `etkin` veya `duraklatildi` olur. `duraklatildi` kartın kaydı durdurulmuş olabileceği gibi sorumlunun tesis erişimi kaybolmuş ya da bir tesis kapanmış da olabilir. Sunucu bu durumlardan hangisi olduğunu ayırmaz, nedeni tahmin etme. `surum` her kayıtta bir artar ve kartın sürüm denetimidir, aşağıda iki yerde kullanılır.
3. Kartın tesislerinin tamamını görebilen her bağlantı kartı okur. Başka istemciden bağlanan aynı hesap aynı `birim_id` ve `surum` değerlerini görür. Tesislerin yalnız bir kısmını görebilen bağlantıda kart hiç görünmez. Bunu kart yok diye yorumlama. Bağlantının kapsamı dar olabilir, bunu söyle.
4. Birim var ama kartı yoksa bu hatalı bir durum değildir. Ofis birimi eski biçimde kullanılıyordur. Karta dönüştürmek için aşağıdaki hazırlama adımını izle.

## Yeni kart tanımı

Yalnız hesap yetkilisi bağlantısı kart tanımlar. `ofis_karti_hazirla` yazma iznini, yani herhangi bir modülde `:yaz` kapsamını ister. Yetkili olmayan, destek kipindeki veya salt okuma bağlantıda sunucu bu çağrıyı reddeder. Kartı başka birinin yetkisiyle veya onun adına hazırlama, yalnız o anki bağlantının sahibi olarak çalış. Reddi ve iletisini olduğu gibi bildir.

`ofis_kart_secenekleri` şablonları, seçilebilir personeli ve tesisleri verir.

- Yalnız etkin ve bağlantının görebildiği tesisler listelenir.
- `tesisler` verirsen personel listesi bu tesislerin hepsine erişebilenlerle daralır.
- `sorumlu_id` verirsen tesis listesi o kişinin erişebildikleriyle daralır.
- Personel adları bağlantının veri kipine göre maskelenir. Maskeli adı çözmeye çalışma, yanında kimliği göster.
- Sonuç sayfalıdır. `sonraki_sayfa` varsa aynı girdilerle sürdür.

Kullanıcıdan şu alanları iste ve eksik olanı varsayma:

| Alan | Anlamı |
| --- | --- |
| `ad` | Birimin görünen adı |
| `sorumlu_id` | Seçeneklerde çıkan mevcut personel |
| `tesisler` | Seçeneklerde çıkan tesis referansları (`tesis:8` biçimi) |
| `is_turu` | `gorev_plani` ile doğrulanan iş türü |
| `rol` | Rolün tek cümlelik açıklaması |
| `cikti_beklentisi` | Kullanıcının her çalışmada ne görmek istediği |
| `izin_tavani` | `salt_okuma` veya `hazirlama` |

`salt_okuma` kartı yalnız okuma adımlarını içerir, onay gerektiren adımlar plandan çıkar. `hazirlama` kartı aynı işte önizleme hazırlayabilir, ancak her kayıt yine kendi önizlemesi ve açık onayıyla ilerler. Kullanıcının ifadesi belirsizse düşük olanı, yani `salt_okuma` değerini öner ve nedenini söyle. Ad, rol ve çıktı beklentisi düz metin olmalıdır, `<`, `>` ve kontrol karakteri içeremez. Oluşturma, güncelleme ve sürdürmede sunucu sorumluyu, tesisleri, iş türünü ve izin tavanını birlikte denetler. Sürdürmede de bu denetim yeniden yapılır. Uymayanı reddeder, duraklatmada denetim yoktur. Sorumluya yetki vermek bu akışın işi değildir. Seçilen kişi seçilen tesislerin tamamına zaten erişemiyorsa sunucu kartı reddeder. Kullanıcıya yetki vermeyi veya panelde yetki değiştirmeyi önerme, yalnız başka bir kişi ya da daha dar tesis seçmeyi öner.

`ofis_karti_hazirla` ile kaydı hazırla:

- **Yeni birim.** `eylem: olustur`, `sablon` ve yukarıdaki yedi alanın hepsi. `surum` verme.
- **Birim zaten var, kartı yok.** `eylem: olustur`, `birim_id`, `surum: 0` ve yedi alanın hepsi. Şablonun birimi zaten varsa `sablon` ile yeni birim açmaya çalışma, sunucu önce birim kimliğini seçmeni ister.
- **Güncelleme.** `eylem: guncelle`, `birim_id`, `ofis_kartlari` sonucundaki güncel `surum` ve değişecek alanlar. En az bir alan gerekir.
- **Durdurma ve sürdürme.** `eylem: duraklat` veya `surdur`, `birim_id` ve güncel `surum`. Başka alan gönderme.

Yanıttaki `onizleme.onceki` ve `onizleme.yeni` yan yana gösterilir. Kayıt bu çağrıyla oluşmaz, yanıtta kartın kendisi değil yalnız önizleme ve onay bilgisi döner. Tesis adları, sorumlunun maskeli adı ve yeni sürüm dahil `onay.ozet` metnini aynen göster, açık onay bekle. Kartı bu çağrı kaydetmez. Onay tek seferliktir ve yalnız bu önizlemeye aittir. Aynı belirteçle ikinci kart oluşmaz, başka bir kart için yeni önizleme ve yeni onay gerekir. Onay yolu ve sonuç işleme becerideki genel kayıt ve gönderim onayı kurallarıyla aynıdır. Başarıda etkilenen tür `ofis_karti` ve kimlik birim kimliğidir. Kaydı `ofis_kartlari` ile yeniden okuyup alanları, sürümü ve durumu önizlemeyle karşılaştır.

## Çakışma ve yarım kalan işlem

- `degisti` veya sürüm uyuşmazlığı: başka biri ya da başka bir istemci kartı değiştirmiştir. `ofis_kartlari` ile güncel kartı oku, farkı göster, kullanıcı hâlâ istiyorsa yeniden hazırla ve yeni onay al. Eski önizlemeyi onaylatma.
- Açık takip işi varken kart içeriği değiştirilemez. Sunucu bunu reddeder. `is_listesi` ile açık işi göster ve bitirilmesini ya da kapatılmasını iste. Kullanıcı isterse yalnız durdurma eylemini ayrıca önerebilirsin. Bu, açık işi kapatmaz, yalnız kartın kaydını durdurur. Açık işi kendin kapatma veya başkasının işini sürdürme.
- Onay bekleyen önizleme unutulmuşsa `bekleyen_islemler` ile bul. Kart zaten istenen durumdaysa sunucu bunu reddeder, değişiklik yok diye bildir. Kullanıcı vazgeçtiyse `islemi_iptal_et` ile kapat. İşlem `sonuc_belirsiz` ise `islem_durumu` ile izle, belirsizlik sürerken yeniden hazırlama.
- Yanıt kaybolduysa önce `ofis_kartlari` ile kartın bugünkü hâlini oku, sonra karar ver. Aynı kartı ikinci kez oluşturma.

## Kartla iş başlatma

Kullanıcı kartlı bir birimde takip işi isterse önce `ofis_kartlari`, sonra `gorev_plani` ile kartın `is_turu` ve tesisini oku. Birim `duraklatildi` durumundaysa yeni iş açılmaz, nedenini söyle. Kartı olan birimde `is_baslat` çağrısına kartın `is_turu` değerini ve `ofis_kartlari` sonucundaki `surum` değerini `kart_surumu` olarak ver. Bunlar olmadan veya eski sürümle sunucu işi reddeder. Kartı olmayan birimde `kart_surumu` gönderme. Kart sürümü eskimişse kartı yeniden oku ve güncel sürümü kullan. Kartın iş türü dışında iş açmaya çalışma. İşi yeniden denerken aynı `tekrar_anahtari` ve aynı kart sürümünü kullan. Anahtar başka sürüm veya kapsamla kullanılırsa sunucu reddeder, yeni bir anahtar üretme. Kart `salt_okuma` ise plandaki onay adımlarını öneri olarak sunma. Sıra [departman akışındaki](departmanlar.md) gibi sürer. Kartın takvimi varsa bu işin yerine geçmez, takvim yalnız okuma kontrolü kaydeder ([takvim bölümü](#kontrol-takvimi)).

## Kontrol takvimi

`ofis_takvimleri` ve `ofis_takvimi_hazirla` yalnız güncel araç listesinde görünüyorsa kullan. Görünmüyorsa bu sunucuda takvim yoktur. Takvim kurulduğunu veya kontrolün belirli saatte çalışacağını söyleme, sıradaki kontrol günlerini yalnız `gorev_plani` ile hesaplatabilirsin ([departman akışı](departmanlar.md)). Takvim ayarı tek başına çalışma garantisi değildir. Kayıtlı takvim yalnız sunucu tetikleyicisi kurulmuş şirkette zamanında çalışır. Bu tetikleyici her şirkette kurulu değildir, yalnız seçilmiş şirkette çalışır. Tetikleyici olmayan şirkette takvim kaydedilebilir ama kontrol kendiliğinden çalışmaz. Araçlar tetikleyicinin kurulu ve açık olduğunu göstermez. Tetikleyici kurulu olsa bile kart sorumlusunun ve onaylayan bağlantının yetkisi ile tesis kapsamı her çalışmada yeniden denetlenir, daralırsa kontrol yapılmaz. “Kendiliğinden çalışır” demek için çalışma kaydı görmüş olman gerekir, aşağıda anlatıldığı gibi.

Takvim, kartın iş türünü belirli bir tesis için belirli günde ve İstanbul saatinde yalnız okuma olarak kontrol etme kaydıdır. Karttan ayrı, aynı birimin içinde tutulur. Ad, rol veya sorumlu değiştirmez, yeni yetki vermez.

**Kapsam ve tek kayıt kuralı.** Yönetici kararından önce şunları açıkça söyle:

- Birim başına en çok bir takvim vardır. Takvim tek tesis ve tek iş türü içindir, ikinci tesis veya ikinci iş için aynı birimde ikinci takvim açılmaz. İkinci tesis için ayrı bir birim ve kart gerekir.
- Takvimin iş türü kartın iş türüyle aynı olmak zorundadır. Desteklenen iş türü iki tanedir: `nakit_acigi_incelemesi` (raporlama birimi) ve `mutabakat_istisnalari` (ödeme birimi). Tahsilat, fatura veya duyuru takibi gibi diğer takip türleri için takvim kurulamaz, bunlar [departman akışıyla](departmanlar.md) elle başlatılır.
- Kartlı birimde `is_baslat` zaten kartın iş türüyle sınırlıdır. Takvim bu sınırı genişletmez. Başka bir takip türü istenirse başka birimde yürür, aynı birimin takvimi onu da kapsamaz.
- Takvimin tesisi veya iş türü değişirse önceki hedefin çalışma geçmişi silinir. Önizlemenin `uyarilar` alanı bunu yazar, göster.
- Kartı güncellemek veya durdurmak, etkin takvimi otomatik olarak `mudahale_gerekli` durumuna düşürür. Takvim yeni kart sürümüne ancak sürdürme ile bağlanır. Kartı değiştirmeden önce yöneticiye bunu söyle.

**Okuma.** `ofis_takvimleri` hesap yetkilisine kartların takvimlerini verir. Tek birim için `birim_id` ver. Her kayıtta `birim_id`, `surum` (takvimin sürümü), `kart_surumu`, `sorumlu_id`, `tesis`, `is_turu`, `siklik`, `ilk_tarih`, `saat`, `siradaki`, `durum` ve en fazla 12 kayıtlık `gecmis` bulunur, en yeni kayıt başta. `durum` `etkin`, `duraklatildi` veya `mudahale_gerekli` olur. Duraklatılmış veya müdahale gereken takvimde `siradaki` boştur. Kartın ve takvim tesisinin tamamını göremeyen bağlantıda kayıt listede görünmez. Bunu takvim yok diye yorumlama. Salt okuma bağlantıda da okunabilir, ancak değiştirilemez. Hesap yetkilisi dışındaki bağlantıda sunucu okumayı reddeder, reddi aynen bildir.

**Hazırlama.** `ofis_takvimi_hazirla` yazma izni ister ve yalnız hesap yetkilisi bağlantısında çalışır. Kart gibi takvim de bu çağrıyla kaydedilmez, yalnız önizleme ve onay bilgisi döner.

| Eylem | Girdi |
| --- | --- |
| `olustur` | `birim_id`, `kart_surumu`, `surum: 0`, `tesis`, `is_turu`, `siklik`, `ilk_tarih`, `saat` |
| `guncelle` | Aynı beş alanın hepsi ve takvimin güncel `surum` değeri. Değişmeyeni de yeniden yaz |
| `duraklat` | Yalnız `birim_id`, `kart_surumu` ve `surum`. Başka alan gönderme |
| `surdur` | Bunlara ek olarak yeni `ilk_tarih` |

- `kart_surumu` `ofis_kartlari` sonucundaki güncel sürümdür, `surum` ise `ofis_takvimleri` sonucundaki takvim sürümüdür. İkisini karıştırma.
- `siklik` `gunluk`, `haftalik` veya `aylik` olur. Saat `SS:DD` biçiminde İstanbul yerel saatidir.
- `ilk_tarih` bugünden sonra ve bir yıl içinde olmalıdır, saat dahil geçmişte kalamaz. Haftalıkta pazar, aylıkta ayın son günü seçilir. Uymayan tarihi sunucu reddeder. Tarih önerirken `gorev_plani` ile `rutin` alanından gelen günleri kullan, kendi takvimini hesaplama.
- Sürdürmede yeni tarih, önceki çalışmanın işlediği son dönemden sonra olmalıdır.
- Onayda sunucu kartı, sorumluyu, tesisi, iş izinlerini ve iki sürümü yeniden denetler. Kart etkin değilse, sorumlu tesise erişemiyorsa, tesis kapalıysa ya da çalışma sürerken değişiklik istenirse `durum_cakismasi` döner. `ofis_kartlari` ve `ofis_takvimleri` ile güncel durumu oku, farkı göster, yalnız kullanıcı hâlâ istiyorsa yeni önizleme hazırla.
- Onay tek seferlik ve yalnız bu önizlemeyedir. Onay yolu ve sonuç işleme genel kayıt onayı kurallarıyla aynıdır. Başarıda etkilenen tür `ofis_takvimi`, kimlik birim kimliğidir. Sonra `ofis_takvimleri` ile yeniden oku, alanları, sürümü ve `siradaki` değerini önizlemeyle karşılaştır.

**Onaylayan kişiye bağlılık.** Takvim onaylayan yöneticinin bağlantısıyla ve kartın sorumlusunun izinleriyle kesişen kapsamda çalışır. Yönetici başka birinin yerine takvim onaylamaz. Bağlantı kapanırsa ya da yetki veya kapsam daralırsa kontrolün çalışacağını varsayma. Sonucu `durum` ve çalışma kaydı gösterir, nedeni tahmin etme.

**Takvimin yaptığı ve yapmadığı.** Zamanı geldiğinde yalnız tanımlı okuma kontrolü çalışır (`nakit_acigi_incelemesi` için nakit risk raporu, `mutabakat_istisnalari` için mutabakat listesi). Kayda toplu bulgu adedi, durum, zamanlar, `tekrar_anahtari` ve varsa `islem_no` düşer. Takvim para hareketi, tahsilat, mesaj gönderimi veya kayıt onayı yapmaz ve onay vermez. Bulgu çıkarsa kayıt yalnız adedi ve işlem numarasını tutar, kişi, tutar ve belge ayrıntısı tutmaz. İşlem ayrıca hazırlanır ve her seferinde kendi önizlemesi ile açık onayını ister. Takvim kişisel veri içeren gönderim, mesaj veya mali karar kendiliğinden yapmaz. Takvimin çalışma kaydı ile departman takip işi iki ayrı kayıttır, birini diğerinin kanıtı sayma.

Çalışma kaydındaki `durum` değerleri:

| Durum | Anlamı |
| --- | --- |
| `calisti` | Kontrol çalıştı ve bulgu çıkmadı. `bulgu_sayisi` sıfırdır |
| `atlandi` | Zamanlayıcı birden fazla dönemi kaçırmış, eski dönemler `atlanan_adet` ile tek satırda sayılır. Bu dönemlerde kontrol yapılmadı |
| `gecikti` | Dönem planlanan saatten en az 30 dakika sonra yakalandı. Bu dönemin kontrolü yapılmadı |
| `basarisiz` | Kontrol tamamlanamadı ya da sonucu doğrulanamadı, `neden` alanına bak |
| `mudahale_gerekli` | İki ayrı durumda görülür. Kontrol çalıştı ve incelenecek bulgu çıktı (`neden: incelenecek_bulgu`, `bulgu_sayisi` toplu adettir, takvim `etkin` kalır). Ya da kart, bağlantı veya kapsam değişti ya da önceki çalışma yarıda kaldı, takvim de `mudahale_gerekli` olur ve durur. Nedeni `neden` alanından oku, yönetici karar verir |

`gecmis` boşken veya `siradaki` geçmişte kaldığı halde yeni kayıt yokken zamanlayıcının çalıştığını söyleme. Nedeni bilmiyorsan bilmediğini söyle, kontrolün yapılıp yapılmadığını yalnız kayıtlar gösterir. Takvimin çalışması hiçbir işlem için onay yerine geçmez.

## Kısa örnekler

```
ofis_kart_secenekleri {"tesisler":["tesis:8"]}
ofis_kartlari {}
ofis_karti_hazirla {"eylem":"duraklat","birim_id":4,"surum":2}
ofis_takvimleri {"birim_id":4}
ofis_takvimi_hazirla {"eylem":"olustur","birim_id":4,"kart_surumu":3,"surum":0,"tesis":"tesis:8","is_turu":"nakit_acigi_incelemesi","siklik":"aylik","ilk_tarih":"YYYY-AA-GG","saat":"09:00"}
is_baslat {"birim_id":4,"kart_surumu":3,"is_turu":"<kartın iş türü>","tesis":"tesis:8","donem":{"baslangic":"YYYY-AA-GG","bitis":"YYYY-AA-GG"},"tekrar_anahtari":"<8-64 karakter>"}
```

> **Yönetici:** “Tahsilat rolü için Yetkin Sitesi'nde geciken alacakları her hafta izleyen bir kart istiyorum. Sorumlusu Duru olsun, sadece okusun.”
>
> **Asistan:** “Önce uygun personeli ve Yetkin Sitesi'ni seçeneklerden doğrulayacağım. Kart yalnız okuma izniyle, geciken alacak iş türü ve tek tesisle hazırlanacak. Önizlemede önceki ve yeni hâli göreceksiniz. Onayınızdan önce kayıt oluşmaz. Haftalık otomatik çalışma bu kartın parçası değildir, yalnız iş türü ve sorumlu tanımlanır.”

> **Yönetici:** “Raporlama kartımız her ay sonu nakit açığı kontrolü yapsın, sabah dokuzda.”
>
> **Asistan:** “Kartın iş türü nakit açığı incelemesi, takvim de aynısını izler. Bu birimde tek takvim tutulur ve tek tesis için kurulur. Başka tesis veya başka takip türü aynı takvime girmez. Kartı sonradan değiştirirseniz takvim müdahale bekler. Kontrol yalnız okur, para veya onay işlemi yapmaz. Ay sonu tarihini hesaplatıp takvim önizlemesini hazırlayayım. Onayınızdan önce kayıt oluşmaz. Sunucuda zamanlayıcı çalışıyorsa ilk kontrol kaydı o saatte düşer, çalıştığını kayıttan doğrularız.”

> **Yönetici:** “Kartı durdurmak istiyorum ama açık bir işi var.”
>
> **Asistan:** “Durdurma açık işi kapatmaz. Kartın kaydı durur, yeni iş başlatılamaz. Açık işi ayrıca sonuçlandırmanız gerekir. Durdurma önizlemesini hazırlayayım mı?”

## Yönetici özeti

```text
Ofis kartı · <birim adı> · <eylem> · <sunucu saati>
Önceki → yeni · rol, sorumlu, tesisler, iş türü, izin tavanı, sürüm
Onay durumu · bekliyor | tamamlandı | reddedildi | belirsiz
Doğrulama · ofis_kartlari ile okunan sürüm ve durum
```
