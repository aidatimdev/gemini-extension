# İş devri, yeniden deneme ve zamanlanan işler

Yarım kalan işi başka kişiye veya sohbete devrederken, kesilen çağrıyı sürdürürken, tekrarlanan veya belirli günde yapılacak işleri planlarken.

## Devir özeti

İş bırakılırken kullanıcıya kopyalanabilir bir özet ver:

- Tesis ve dönem ref'leri, kullanılan filtreler ve tarih ekseni.
- Tamamlanan okumalar ve sonuçlarının `itibariyla` anı.
- Hazırlanan her işlemin numarası, kısa özeti ve son durumu (onay bekliyor, tamamlandı, belirsiz).
- Toplu işlerde satır kimliği takip tablosu ve kaydedilen satırların ref'leri.
- Açık departman işi varsa iş numarası ve kalan adımlar.
- Bekleyen karar ve kimin vereceği.

Onay belirtecini, parola veya doğrulama kodunu, maskeli verinin açığını ve belge metnini özete koyma. Kullanıcı özeti panelde görünür bir madde olarak isterse `yapilacak_hazirla` ile önizle. `ozel: false` madde bütün personele görünür, bunu önizlemede belirt. Sakine ait not için `not_hazirla`, teknik işe ait not için `is_notu_hazirla` kullan.

## Devralırken

Özetteki bilgiyi doğrulanmış kabul etme. `baglanti_bilgisi` ve `tesis_listesi` ile yeni oturumun kapsamını, `islem_durumu` veya `bekleyen_islemler` ile işlemleri, `is_durumu` ile departman işini yeniden oku. Başka bir bağlantıda hazırlanmış işlem bu bağlantıda görünmeyebilir. Görünmüyorsa kullanıcıyı işlemin açıldığı bağlantıya veya paneldeki onay ekranına yönlendir. Önceki onay, yeni oturumda yeni önizleme için geçerli değildir.

## Yeniden deneme

| Durum | Yapılacak |
| --- | --- |
| Okuma aracı geçici hata veya zaman aşımı verdi | Aynı girdilerle bir kez daha dene. Yine olmazsa o bölümü denetlenemedi diye bildir. Sonucu sıfır veya boş sayma. |
| Yetki reddi, `ozellik_kapali`, `kullanilabilir: false` | Yeniden deneme. Başka araç veya tesisle aşmaya çalışma. Nedeni bildir. |
| Hazırlama çağrısı hata döndü | Hatayı göster. Girdi düzeltildiyse yeni önizleme hazırla. |
| Onay çağrısının yanıtı gelmedi veya `sonuc_belirsiz` | Aynı işlem numarasıyla `islem_durumu`. Belirsizlik sürerken yeniden hazırlama veya onaylama. Gerekirse panel kaydını kullanıcıya denetlet. |
| `degisti` veya `suresi_doldu` | Güncel veriyi oku. Kullanıcı devam isterse yeni önizleme ve yeni açık onay. |
| Sayfalı okuma yarıda kesildi | Aynı filtrelerle kalan sayfadan sürdür. Sayfalar arasında veri değişmiş görünüyorsa sonucu kısmi bildir. |

Aynı işi ikinci kez kaydettirecek her yeniden denemeden önce, kaydın oluşup oluşmadığını ilgili okuma aracıyla denetle.

## Zamanlanan işler

Asistanın kendisi zamanlanmış görev kurmaz. Tek istisna, güncel araç listesinde `ofis_takvimleri` ve `ofis_takvimi_hazirla` varsa kartlı bir ofis birimi için kaydedilen okuma kontrolü takvimidir, ayrıntısı [ofis kurulumunda](ofis-kurulumu.md#kontrol-takvimi) ve [ofis yönetiminde](ofis-yonetimi.md). O araçlar yoksa gelecekteki işler için kayıtlı planları okur, kontrol günlerini hesaplar veya tek seferlik hazırlıklar yaparsın. Üç şeyi ayrı tut: planın hesapladığı kontrol günleri (kendiliğinden çalışmaz), kayıt ve gönderimin mali veya iletişim onayı (her seferinde o önizlemeye) ve departman iş takibi (kullanıcı isterse, o dönem için):

| İstek | Karşılık |
| --- | --- |
| Borç hatırlatmasının hangi gün ve kanaldan gittiği | `alacak_gonderim_planlari` ve `alacak_gonderim_kayitlari`. Planı değiştirme, panele yönlendir. |
| Birkaç dönemlik aidat | `tekrarli_borclandirma_hazirla` bütün dönemleri bugün tek önizlemede hazırlar. Her ay kendiliğinden çalışan plan değildir. |
| Tekrarlayan bakım ve teknik plan | `teknik_takvim` ile `tur: tekrar`. Düzenleme, duraklatma ve silme panel işidir. |
| Yaklaşan gider vadeleri | `takvim` ve `odenecek_faturalar`. |
| Belirli günde hatırlatma | `yapilacak_hazirla` ile tarihli madde. Madde kendiliğinden işlem yapmaz. |
| Kartlı birimde tek tesis ve tek iş için kayıtlı okuma kontrolü | `ofis_takvimi_hazirla` ile onaylı takvim. Yalnız sunucu tetikleyicisi kurulmuş şirkette zamanında çalışır, bu her şirkette kurulu değildir. Tetikleyici yoksa kontrol çalışmaz, çalışma kaydı yoksa çalıştı deme. İki iş türü desteklenir, kayıt, tahsilat, mesaj gönderimi veya mali karar yapmaz. |
| Her gün, hafta veya ay sonu yapılacak kontrolün günleri | `gorev_plani` ile seçili iş ve `rutin`. Sıradaki üç gün, dönemleri ve tekrar anahtarları gelir. Zamanlayıcı kurulmaz. [Departman akışı](departmanlar.md). |

Kullanıcının uygulaması kendi zamanlanmış görevlerini çalıştırıyorsa her çalışma yeni bir oturumdur: bağlantıyı ve kapsamı yeniden doğrula, yalnız okuma yap ve bulguyu bildir. Kayıt ve gönderim için önceden verilmiş onay yoktur, her önizleme o anda kullanıcı onayı ister. “Her ay otomatik gönderirim” veya “her hafta kaydederim” deme.

**Örnek.** “Her ay sonunda iki ekibimiz sırayla banka hareketlerini eşleştirsin ve ödemeyenlere mesaj atsın.” Takip kapalı ve istemcinin zamanlayıcısı yok. `gorev_plani` ile ilgili işleri keşfet, seçilen iş için `rutin: {"siklik": "aylik"}` ile sıradaki ay sonlarını göster. Bugünkü inceleme istenirse banka ve alacak okumalarını bağımsız yap. Mesaj, şablon, alıcı kümesi ve kanal belli olup önizlemesi açıkça onaylanmadan hazırlanmaz ve gönderilmez. Ekip adları ve sırası Aidatım'a kaydedilmez, kullanıcıya bunu söyle. İstenirse sıradaki ay sonu için `yapilacak_hazirla` ile tek seferlik madde önizlenir.
