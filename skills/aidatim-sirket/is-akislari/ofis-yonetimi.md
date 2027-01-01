# Ofis yönetimi

Şirket yöneticisi ofisini tasarlamak veya denetlemek istediğinde mevcut yapay zekâ birimlerini ve takip işlerini kullan. Yetkili tesisleri `baglanti_bilgisi` ve `tesis_listesi` ile doğrula. Tek tesis, seçili tesisler veya bağlantının görebildiği portföy olarak kapsamı belirt.

## Ofis taslağı ve görev planı

`departman_listesi` ile bağlantının sunduğu şablonları ve birimleri eşle. Aynı şablonda birden fazla birim varsa kullanıcı seçsin. Taslakta ofis adı, kapsam, rol, varsa eşleşen birim ve kayıtlı sorumlu, tesisler, ilk iş ve beklenen çıktı yer alsın.

| Şablon | İlk iş |
| --- | --- |
| `tahsilat_borc` | Geciken alacak özeti |
| `odeme` | Kasa ve ödeme özeti |
| `muhasebe_masraf` | Fatura ön kontrolü |
| `raporlama` | Gün sonu veya ay sonu özeti |
| `sakin_iletisim` | Duyuru okunma takibi |

- Birimin `tesisler` listesini istenen kapsamla karşılaştır. `sorumlu_id` kayıtlı sorumluyu, `baslatan_id` işi açan kişiyi gösterir. `sorumlu_adi` ve `baslatan_adi` görünmeyebilir. Adı yalnız yanıt gösteriyorsa kullan, aksi halde adın görünmediğini belirt.
- `ozet.bugun_biten` İstanbul saatine göre bugün biten işlerin sayacıdır. `ozet.bekleyen_onay` ve `ozet.uyari` birimin bağlantıda görünür işleri için genel sayaçlardır. Bu iki sayacı bugüne veya istenen denetim dönemine bağlama.
- Eşleşmeyen rolü **Eşleşme yok** olarak göster. Eşleşmeyen veya `duraklatildi` durumundaki birim için izinli bağımsız okumaları kullan. Ofis taslağı sohbet çıktısıdır. Yeni birim, kalıcı kart veya takvim oluşturulduğunu söyleme. Kalıcı kart tanımı, değişikliği ve durdurması için güncel listede `ofis_kartlari` ve `ofis_karti_hazirla` varsa [ofis kurulumu akışı](ofis-kurulumu.md) ayrı ve onaylı bir işlemdir. Kartı denetim sırasında kendiliğinden oluşturma.
- `gorev_plani` sunuluyorsa önce iş türlerini listele, ardından seçilen `is_turu` ve yetkili `tesis` ile planı oku. `veri.plan` adımları ve onay noktalarını gösterir. Takip işi ancak açık istek ve uygunluk varsa [departman akışıyla](departmanlar.md) açılır. Her mali işlem, kayıt ve gönderim kendi önizlemesi ve açık onayıyla ilerler. Rutin için plan yalnız sonraki kontrol tarihlerini verir, kayıtlı bir takvim değildir. Kayıtlı takvim için [aşağıdaki bölüme](#ofis-takvimi-ve-çalışma-geçmişi) bak.

## Ofis takvimi ve çalışma geçmişi

Güncel araç listesinde `ofis_takvimleri` yoksa sunucuda ofis takvimi yoktur. Takvimi olan ya da olacak bir ofisi anlatırken dört şeyi ayrı tut ve hangisinden söz ettiğini belirt:

| Katman | Ne demek | Nereden görülür |
| --- | --- | --- |
| Görevlendirme | Kart: rol, sorumlu, tesis, iş türü, izin tavanı | `ofis_kartlari` |
| Takvim | Tek tesis ve tek iş türü için kayıtlı gün, saat ve sıklık | `ofis_takvimleri` |
| Fiili kontrol | Zamanı gelince yapılan okuma kontrolünün kaydı | `ofis_takvimleri` içindeki `gecmis` |
| İşlem | Para hareketi, tahsilat, gönderim ve kayıt. Her biri kendi önizlemesi ve açık onayıyla | `bekleyen_islemler`, `islem_durumu` |

Takvim kaydı kontrolün yapıldığı anlamına gelmez ve işlem onayı yerine geçmez. Kayıtlı takvim yalnız sunucu tetikleyicisi kurulmuş şirkette zamanında çalışır, bu her şirkette kurulu değildir ve kart sorumlusu ile onaylayan bağlantının yetkisi her çalışmada yeniden denetlenir. Takvimde `durum: etkin` ve `siradaki` dolu olması, şirketin sunucusunda tetikleyicinin çalıştığını göstermez. “Her ay sonu kendiliğinden kontrol eder” deme, yalnız çalışma kaydı olan dönemler için “şu gün çalıştı” de. Kayıt yoksa ve `siradaki` geçmişte kalmışsa kontrolün çalışmadığını veya gecikmiş olabileceğini söyle, nedeni tahmin etme. Çalışma kaydında yalnız toplu bulgu adedi, durum, zamanlar, `tekrar_anahtari` ve varsa `islem_no` bulunur. Kişi, tutar ve belge ayrıntısı bu kayıttan okunmaz, gerekirse ilgili okuma aracıyla ayrıca sorulur.

**Yönetici kararından önce açıkla.** Takvim kurma veya değiştirme önerirken şunu söyle. Takvim birim başına tektir ve kartın iş türüyle tek tesisi izler. Bu seçim aynı birimdeki diğer takip türlerini ve diğer tesisleri zamanlamaz, onlar elle başlatılır ya da ayrı birimde kurulur. İş türünü veya tesisi değiştirmek önceki çalışma geçmişini siler. Kartı güncellemek veya durdurmak takvimi `mudahale_gerekli` durumuna düşürür, sürdürmek için yeni bir ilk tarih gerekir. Kurulum adımları ve girdiler [ofis kurulumu](ofis-kurulumu.md#kontrol-takvimi) rehberindedir. Kullanıcı kararı bu bilgilerle verir, sen seçme.

**İnsan müdahalesi.** `mudahale_gerekli`, `basarisiz` veya `gecikti` kayıtları için sırayı şöyle izle:

1. `ofis_takvimleri` ile kaydı ve son çalışma kayıtlarını, `ofis_kartlari` ile kartın güncel sürümünü ve durumunu oku. `neden` alanı varsa aynen göster.
2. Kart sürümü takvimdeki `kart_surumu` değerinden farklıysa ya da kart `duraklatildi` ise farkı anlat. Sorumlu, tesis veya yetki daralması sunucunun verdiği mesajdan öteye yorumlanmaz.
3. Yönetici isterse takvim `surdur` (yeni `ilk_tarih`) veya `guncelle` ile yeniden hazırlanır, yeni önizleme ve yeni onay alınır. İstemezse `duraklat` önerilebilir. Eski önizleme onaylatılmaz.
4. Bulgu çıkmış kontrol `mudahale_gerekli` kaydı ve `neden: incelenecek_bulgu` ile görünür, takvim `etkin` kalabilir. `bulgu_sayisi` yalnız adettir. Ayrıntı ve işlem ilgili araçla, ayrı onayla yürür. `gecikti` ve `atlandi` dönemlerinde kontrol yapılmamıştır, yapıldı deme.

Salt okuma bağlantıda takvim hazırlanmaz, okuma sürer. Hesap yetkilisi olmayan kişinin bağlantısında takvimler hiç okunmaz, bunu takvim yok diye yorumlama.

## Ofisi denetle

Dönem belirtilmemişse sor. Açıkça genel özet istenirse dönem süzgeci kullanmadan, bağlantının görebildiği işleri kapsadığını açıklayarak ilerle. `donem`, işin kayıtlı dönemiyle başlangıç ve bitiş günleri dahil kesişimi seçer. Bugün bitenleri veya vadesi geçenleri belirlemek için bu süzgeci kullanma.

### Sayım

- Güncel `tools/list` içinde `ofis_ozeti` varsa isteğe bağlı `birim_id`, `tesis` ve `donem` ile kullan. `birimler` satırlarında `birim_id`, `ad`, birimin `durum` değeri, `toplam` ve `durumlar` bulunur. Altı iş durumunun sayısını birim toplamlarıyla, birim toplamlarını ve durum sütunlarını genel `toplam` ve `durumlar` ile karşılaştır. Süzgece uyan, görünür ve sıfır işli birimleri göster. Ayrıntı gerekiyorsa yalnız ilgili işleri listele.
- Araç sunulmuyorsa veya sayılar uyuşmuyorsa görünür birimleri `departman_listesi` ile al. `is_listesi` aracını aynı kapsam için bir kez başlat. Gerekli `birim_id`, `tesis` ve `donem` alanlarını kullan ve `durum` alanını gönderme. `sonraki_sayfa` bitene kadar aynı süzgeçle devam et. Araç tek tesis alır. Ayrı tesis sorguları gerekirse her sorgunun toplamını ayrı doğrula ve birleşimde tekil iş say.
- Yedek sayımda `veri.isler` içindeki her `id` bir kez sayılır. İşleri `birim_id` ve `durum` üzerinden grupla. Altı durum `acik`, `adimda`, `onay_bekliyor`, `tamamlandi`, `basarisiz` ve `iptal` değerleridir. Tekil iş sayısını `veri.toplam` ve grup toplamlarıyla karşılaştır. Süzgece uyan görünür birimlerde sıfırı da göster. Kesinti, yinelenen sayfa, değişen toplam veya uyuşmayan sayım varsa sonucu kısmi diye belirt.

### Karar, aksama ve kanıt

- **Benden karar bekleyenler.** Aday işlerde `is_durumu` ile bağlı işlemi oku ve `islem_no` üzerinden bağlantıda sunulan `bekleyen_islemler` yanıtıyla eşleştir. Bu kullanıcının kararını beklediği doğrulanan işlemi göster. Listede eşleşme, tek başına onay verme yetkisini doğrulamaz. Yürütülen işlem veya başka bir yetkiliyi beklediği bildirilen işlem için kullanıcıdan karar isteme.
- **Karar yetkisi doğrulanmadı.** `bekleyen_islemler` sunulmazsa, işlem görünmezse veya bağlantı kararı kimin verebileceğini doğrulamıyorsa bu başlığı kullan. Eksik satırdan, başlatandan, birim sorumlusundan veya panel yolundan karar yetkisi çıkarma.
- **Özet ve onay yolu.** `is_durumu` son adımı ve bağlı onay durumunu verir. Özet için izinli `bekleyen_islemler` veya aynı işlem için izinli `islem_durumu` yanıtındaki `islem.ozet` alanını kullan. Onay yolunu yalnız ilgili izinli yanıtta bildirildiği biçimde göster. Onay belirtecini paylaşma.
- **Aksayanlar.** Başarısız işleri, duraklatılmış birimleri ve beklenen takip işi eksikse bunu göster. Takvim araçları sunuluyorsa `mudahale_gerekli` takvimleri ve `basarisiz` veya `gecikti` çalışma kayıtlarını da bu başlığa ekle. Açık veya süren iş için gecikme iddiası ancak kaynakla doğrulanır. `iptal` ayrı kapanış durumudur.
- **Kanıt.** Kaynak aracı, süzgeçleri ve `sunucu_saati` değerini yaz. Gerektiğinde yalnız yanıtta görünen iş kimliğini ve son adımı kullan. Tamamlanan işin etkisini ilgili kaynak kaydıyla doğrula. `sonuc_belirsiz` veya kesinti varsa nedeni belirt. Aynı işlem bağlantıda erişilebiliyorsa `islem_durumu` ile izle ve belirsizlik giderilene kadar işlemi yeniden hazırlama. Boş listeyi, erişim sınırını ve geçici hatayı ayrı bildir.

## Yönetici özeti

```text
Ofis denetimi · <görünen kapsam> · <dönemle kesişen işler veya genel özet> · <sunucu saati>
Birim başına ve genel iş sayısı · açık | adımda | onay bekliyor | tamamlandı | başarısız | iptal
Benden karar bekleyenler · <doğrulanmış işlem ve izinli özet>
Karar yetkisi doğrulanmadı · <bulgu ve neden>
Aksayanlar ve belirsiz sonuçlar · <durum ve dayanak>
Takvim ve çalışma kayıtları · <birim, tesis, iş türü, sıradaki zaman, son kayıt durumu>
Sonucun kanıtı ve sonraki adım · <kaynak kayıt veya tek kontrol adımı>
```

> **Yönetici:** “Tüm ofisimi denetle. Benden karar bekleyenler, aksayanlar ve sonucun kanıtı ne? Genel bir özet ver.”
>
> **Asistan:** “Özet, erişebildiğim tesislerdeki kayıtlı takip işlerini kapsıyor. Bir önizleme bu bağlantıda kararınızı bekliyor. Diğer bekleyen iş için karar yetkisi doğrulanmadı. Başarısız işin son adımını ve tamamlanan işin doğrulama kaynağını özete ekledim.”
