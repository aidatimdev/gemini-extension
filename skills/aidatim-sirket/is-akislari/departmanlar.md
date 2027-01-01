# Departmanlar

Departman işini yalnız kullanıcı takip kaydı istediğinde elle başlat. İşleri `is_listesi` ile bul, ayrıntıyı ve ilerlemeyi `is_durumu` ile izle. İşi yalnız başlatan kullanıcı aynı bağlantı üzerinden sürdürebilir veya kapatabilir. Duraklatma varsa açık işin durumunu bildir ve bekle. Adım ekleme, bağlı işlemi ilerletme veya işi kapatma.

## Ortak sıra

1. `gorev_plani` sunuluyorsa seçilen işin yetkili tesis kapsamındaki planını izle. Takibi yalnız kullanıcı istediğinde ve `takip.durum` değeri `uygun` olduğunda o birimde başlat. Tesis seçimi gerekiyorsa seçimi doğrulayıp planı yeniden al. Plan aracı sunulmuyorsa, erişilebilen `departman_listesi` ile etkin birimi, tesisi ve `baslatilabilir` iş türünü doğrula. Takip uygun değilse nedenini söyle ve varsa izinli bağımsız incelemeyi ayrı sun.
2. `is_baslat` ile doğrulanmış birim, iş türü, tesis, dönem ve tekrar anahtarı ver. Plan varsa `takip.baslatma` girdilerini esas al. Birimin kayıtlı kartı varsa `ofis_kartlari` sonucundaki `surum` değerini `kart_surumu` olarak ekle, ayrıntı [ofis kurulumunda](ofis-kurulumu.md). Aynı işi sürdürürken anahtarı koru. Var olan işi `is_durumu` ile aç.
3. Her şablon aracı çağrısından hemen sonra `is_adimi_kaydet` ile iş kimliği, sıra ve kaynak çağrının `islem_no` değerini bağla. Yerel bulgu adımında `ozet_kodu` olarak `bulgu_var`, `bulgu_yok` veya `kapsam_kismi` seç ve varsa sayımı kaydet. Kaynak çağrısı iş başladıktan sonra aynı tesiste ve işin dönemi içinde yapılır. Kasa sorgularına işin tesisini açıkça ver. Serbest metin, kişisel kayıt veya ham çıktıyı iş adımına ekleme.
4. Hazırlama adımını onaydan önce bağla. Kullanıcıya önizlemeyi göster ve açık kararını bekle. Bağlı işlemin sonucunu `islem_durumu` veya `is_durumu` ile denetle. Başarısız veya değişmiş bir onayı tamamlandı sayma. Aynı sıraya ikinci önizleme bağlama. Bağlı işlem kesin başarısızsa işi başarısız olarak kapat. Kullanıcı devam etmek isterse yeni işte yeni önizleme ve onay al.
5. Zorunlu adımlar ve varsa onay tamamlanınca `is_tamamla` aracına `sonuc: tamamlandi` gönder. Sonucu `is_durumu` ile doğrula. Açık veya belirsiz onay varken kapatma çağrısı yapma.

## İş türleri, rutin ve devir

Keşifte yalnız bağlantının yetkili olduğu iş türleri görünür. Görünmeyen işin adını, adımını veya sonucunu tahmin etme. Rol başına ek inceleme işleri, yalnız `gorev_plani` listelerse:

| Rol | İş türü | Sıra ve durma noktası |
| --- | --- | --- |
| Duru | `alacak_gonderim_cizelgesi` | `kayitli_alacak_listeleri` → `alacak_gonderim_planlari` → bulgu. Planı değiştirme, panele yönlendir. |
| Duru | `alacak_gonderim_istisnalari` | `alacak_gonderim_kayitlari` → bulgu. Yeni mesaj önizlemesi yalnız kullanıcı isterse. |
| Ekin | `mutabakat_istisnalari` | `mutabakat_listesi` → gerekirse `makbuz_bilgisi` → bulgu. |
| Ada | `fatura_on_kontrolu` | `fatura_on_kontrol` → bulgu. Toplu gider önizlemesi yalnız kullanıcı isterse. |
| Ada | `fatura_dagitim_denetimi` | `masraf_kayitlari` → `tahakkuk_listesi` → varsa `tesis_dagitim_kurallari` → bulgu. Borçlandırma önizlemesi yalnız kullanıcı isterse. |
| Aras | `nakit_acigi_incelemesi` | `nakit_risk_raporu` → bulgu. 30 günlük açıktır, tek günün ödemesi değildir. |
| İpek | `duyuru_okunma_takibi` | `duyuru_listesi` → `duyuru_okunma_ozeti` → bulgu. Yeni duyuru önizlemesi yalnız kullanıcı isterse. Liste sunucuca doğrulanmış boş sonuç verirse okunma özeti çağrılmaz, [boş sonuç kapanışı](sakin-iletisimi-ve-duyuru.md) izlenir. |

- **İsteğe bağlı önizleme.** Plan bu adımları `kullanilamiyor` gösterir. Kullanıcı o önizlemeyi açıkça isterse planı `onizleme_istendi: true` ile yeniden al. Adım yine ayrı önizleme ve ayrı açık onay ister. İş takibi, mali veya iletişim onayı yerine geçmez.
- **Rutin.** Kullanıcı günlük, haftalık veya aylık kontrol sorarsa seçili işin planını `rutin: {"siklik": "gunluk" | "haftalik" | "aylik"}` ile al. `plan.rutin.siradaki` İstanbul takviminde sıradaki üç kontrol gününü (günlükte her gün, haftalıkta pazar, aylıkta ayın son günü) ve her birinin dönemini verir. Tesis seçili ve iş hazırsa satırda `tekrar_anahtari` da bulunur. Bu bir hesaptır: zamanlayıcı, iş kaydı veya hatırlatma oluşmaz. Kullanıcıya “şu günlerde kontrol edilmeli” de, “her ay kendiliğinden yapılacak” deme. Zamanlanmış çalışma için [zamanlama akışına](is-devri-yeniden-deneme-ve-zamanlama.md) bak. Kartlı birimde kayıtlı okuma takvimi `ofis_takvimi_hazirla` ile ayrı bir işlemdir ([ofis kurulumu](ofis-kurulumu.md#kontrol-takvimi)), `gorev_plani` bunu kurmaz.
- **Dönem ve tekrar.** Rutin satırındaki dönem ve anahtar, o dönemin takipli işi için `is_baslat` girdisidir. Aynı dönemi yeniden denerken aynı anahtarı kullan. Yanıt kaybolduysa önce `is_listesi` veya bilinen iş numarasıyla `is_durumu`, sonra aynı girdilerle `is_baslat`. Planın `takip.yeniden_deneme` ve `takip.durum_kontrolu` alanları aynı kuralı verir.
- **Devir.** Plan `devir` döndürürse kaynak inceleme bitince ve kullanıcı isterse `devir.girdi_onerisi` ile (`is_turu`, doğrulanmış `tesis` ve `donem`) `gorev_plani` çağrısını yeniden yap. Devir yalnız bu üç alanı taşır. Oturum, yetki, onay, işlem numarası veya serbest metni sonraki işe taşıma. Sonraki işin takibi ve önizlemeleri kendi kararını ister.
- **Adım sayısı.** Planda kaç adım olduğunu, hangilerinin hazır veya kullanılamıyor olduğunu yalnız o çağrıdan dönen `veri.plan` adımlarından say. Bu dosyadaki, önceki yanıttaki veya başka iş türündeki adımları dönen planın yerine koyma. Farklı parametrelerle (`onizleme_istendi`, `tesis`) alınan plan aynı sayıda adım vermeyebilir.
- **Takip kapalı.** `takip.durum` `salt_okunur`, `takip_kapali`, `uygun_birim_yok` veya `arac_bekleniyor` ise iş kaydı açma. Planın okuma adımlarını bağımsız inceleme olarak yürütebilirsin, nedenini söyle.

## Paneldeki Yapılacaklar kartı

`yapilacaklar` ile bekleyen veya tamamlanan maddeleri incele. Kullanıcı yeni madde isterse metni, varsa tarihi ve kimlerin göreceğini doğrula. `yapilacak_hazirla` için `ozel: true` yalnız kullanıcıya, `ozel: false` bütün personele görünür. Açık onaydan sonra yeni maddeyi listeden doğrula. Ayrı departman iş kaydı kendiliğinden açılmaz.

## Personel kararları (mobil ve panel onayları)

Bu bölüm departman iş kaydından ayrıdır. Personelin panel veya mobil uygulamadan açtığı onay istekleri, departman liderinin ve hesap yetkilisinin karar kuyruğundadır. İş takibi (`is_baslat`) bu kuyruğu kullanmaz ve bu kuyruğa karar yazmaz.

**İki ayrı onay vardır.** Personel kararı, isteği kabul veya ret etme kararıdır ve panelde veya mobilde o anki yetkili personelindir. MCP açık onayı, bu sohbette hazırlanan kararı kaydetmek için kullanıcının verdiği ayrı onaydır. Hazırlama aracı personel kararını kaydetmez. Kullanıcı önizlemeyi onaylayınca MCP işlemi kararı panelin kendi yoluyla verir ve iki olay ayrı kaydedilir. “Onay bekleyen istek” personel kararı bekliyor demektir, MCP onayı bekliyor diye yorumlama.

**Okuma.**

- `personel_onay_istekleri`: `kutu` (`karar_bekleyen` varsayılan, `benim`, `tumu`), `durum`, `imlec` ve `limit` (en çok 50). `tumu` için hesap yetkilisi olmak gerekir. Satırlar bağlantının görebildiği tesislerle sınırlı ve maskelidir. `sonraki_imlec` varsa aynı süzgeçlerle devam et, eksik sayfayla sayı verme.
- `personel_onay_istegi`: `istek_id` (paneldeki 32 haneli referans). Maskeli iş etkisini (ör. sakinin telefon ve e-posta değişikliği, çıkış tarihi, açık borç sayısı ve tutarı, değişen pay sayısı) ve olay kanıtını verir. Telefon ve e-posta maskeli gelir, açmaya çalışma.
- Yanıttaki `mcp_kabul_hazirlanabilir` ve `mcp_ret_hazirlanabilir` değerleri kararın bu bağlantıyla hazırlanıp hazırlanamayacağını söyler. `false` ise nedenini tahmin etme, panelde karar verilmesini öner.

**Karar hazırlama.**

- `personel_istegi_kabul_hazirla` (`istek_id`): yalnız sakin iletişim bilgisi veya basit çıkış gibi mali etkisi olmayan istekler içindir. Önizlemede karar etkisini, özgün isteği ve ayrı MCP onayı gerektiğini göster.
- `personel_istegi_ret_hazirla` (`istek_id`, `gerekce`): gerekçe zorunludur (en çok 300 karakter), kullanıcıdan al, kendin uydurma. Ret, talepteki işi uygulamaz ve isteği kapatır.
- Makbuz iptal isteğinin kabulü MCP'de yoktur, panelde yapılır. Ret yalnız güncel ödeme yetkisi olan bağlantıda hazırlanır ve makbuzu ile tutarı korur. Karma etkili (ör. iletişim ile mali alan birlikte) istekler de panelde kalır.
- Karar vermeye yetkili olanlar güncel hesap yetkilisi veya ilgili tesislerin tamamında yetkili departman liderleridir. Yetki ve tesis kapsamı her istekte yeniden denetlenir. Portföy ve ödeme kapsamı iş türüne göre ayrı aranır.

**Sınırlar.** Kendi açtığın isteğe karar verilemez. Süresi geçmiş (24 saat), önizlemesi eskimiş veya panelde başka biri tarafından karara bağlanmış istek hazırlanmaz ya da onayda reddedilir. Reddedilen veya başarısız onayı kabul edildi diye aktarma, `personel_onay_istegi` ile durumu geri oku. Yeni bildirim, kimlik veya rol yetkisi verme, iletişim verisini açma ve para aktarımı bu araçlarla yapılmaz. Bildirim kuyruğuna mesaj düşmez. Karar kaydı geri okunmadan kesin sonuç bildirme.

## Tahsilat ve Borç Takibi

- **İstek.** “Bugün vadesi geçen alacakları incele ve seçtiğim sakin için takip notu hazırla.”
- **Adımlar.** Geciken alacak özetinde `alacak_listesi`, gerekirse `sakin_borcu`, ardından bulgu kaydı. Not istenirse `not_hazirla` adımını bağla ve onay bekle.
- **Özet.** Tesis, vade kesiti, kişi sayısı, araç toplamı, öncelikli kayıt ve not sonucu.

## Ödeme Takibi

- **İstek.** “Haftalık ödeme hareketlerini, sanal POS sonuçlarını ve banka eşleşmelerini incele.”
- **Adımlar.** Kasa ve ödeme özetinde `kasa_hareketleri`, dönem içindeki seçili gün için `gun_sonu_raporu` ve bulgu sırasını izle. POS ve banka iş türleri başlatılabiliyorsa şablonun döndürdüğü adımları ayrı işlerde kaydet. Gerekirse bağımsız incelemede `odeme_hareketleri`, `sanal_pos_hareket_ozeti`, `banka_hareketleri` ve `banka_eslesmeleri` kullan. POS hesabını seç ve makbuzsuz kayıtlar için ilgili filtreyi kullan. Eşleşmeyen harekette kayıtlı öneriyi göster ve sakini doğrula. Kullanıcı işlem isterse `banka_tahsilat_hazirla` ile önizle. Bu hazırlamayı şablonda varsa onay adımı olarak bağla, yoksa ayrı onay işlemi olarak yürüt.
- **Özet.** Tesis ve dönem, kasa hareketleri, POS tutarı ve komisyonu, eşleşen ve inceleme bekleyen hareketler, varsa onay ve makbuz durumu.

## Muhasebe ve Masraf

- **İstek.** “Bugünkü bu faturayı tekrar açısından kontrol et ve masraf önizlemesini hazırla.”
- **Adımlar.** Cari, kategori ve fatura tekrarını [fatura-isleme.md](fatura-isleme.md) akışında doğrula. Masraf önizlemesi işinde `masraf_hazirla` adımını bağla ve onay bekle.
- **Özet.** Tesis, cari, kategori, vade, araç toplamı, olası tekrar ve onay durumu.

## Raporlama ve Yönetim Özeti

- **İstek.** “Bugünün gün sonu özetini ve güncel kasa bakiyesini çıkar.”
- **Adımlar.** Gün sonu özeti için `gun_sonu_raporu`, `kasa_bakiyeleri` ve bulgu kaydı. Ay sonu istenirse ilgili iş türünde `aylik_bilanco` ile başla.
- **Özet.** Tesis, dönem, raporun zamanı, gelir ve gider, güncel kasa bakiyesi ve inceleme gereken fark.

## Sakin İlişkileri ve İletişim

- **İstek.** “Bugünkü bakım bilgisi için seçtiğim tesise portal duyurusu hazırla.”
- **Adımlar.** Duyuru taslağı işinde `duyuru_hazirla` adımını bağla. Kapsam, metin ve tarihleri göster, açık onay bekle ve kaydı doğrula.
- **Özet.** Tesis, duyuru başlığı, yayın aralığı, dış etki ve onay sonucu.
