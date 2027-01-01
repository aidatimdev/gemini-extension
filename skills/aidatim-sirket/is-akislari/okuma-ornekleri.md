# Okuma araçlarında geçerli girdi örnekleri

Araç listesindeki `inputSchema` her zaman esastır. Şemada olmayan alanı ekleme, gerekeni atlama. Araç veya alan görünmüyorsa çağrıyı tahmin etme, sınırı söyle. Aşağıdaki örnekler yalnız salt okumadır. Ref, ad ve `YYYY-AA-GG` tarih yer tutucuları biçimi göstermek içindir, çağrıda gerçek tarihle değiştir. Gerçek değeri `baglanti_bilgisi`, `tesis_listesi` ve `kategori_listesi` sonuçlarından al.

```
tesis_listesi {"durum":"aktif","ayrinti":true}
tesis_listesi {"arama":"Yetkin","durum":"aktif"}
kategori_listesi {"yalniz_aktif":true}
tahakkuk_listesi {"tesis":"tesis:8","kategori":"Demirbaş","tarih_turu":"tahakkuk","odeme_durumu":"tumu","donem":{"baslangic":"YYYY-AA-GG","bitis":"YYYY-AA-GG"}}
masraf_kayitlari {"donem":{"baslangic":"YYYY-AA-GG","bitis":"YYYY-AA-GG"},"tarih_turu":"vade","odeme_durumu":"odenmemis","tesisler":["tesis:8"]}
tesis_dagitim_kurallari {"tesis":"tesis:8","kategori":"Demirbaş","borc_tarihi":"YYYY-AA-GG"}
nakit_risk_raporu {"tesisler":["tesis:8"]}
gorev_plani {}
gorev_plani {"is_turu":"nakit_acigi_incelemesi","tesis":"tesis:8","rutin":{"siklik":"aylik"}}
kasa_hareketleri {"donem":{"baslangic":"YYYY-AA-GG","bitis":"YYYY-AA-GG"},"tarih_turu":"islem","tesisler":["tesis:8"]}
mesken_listesi {"tesis":"tesis:8","durum":"tumu"}
sakin_listesi {"tesis":"tesis:8","rol":"tumu"}
portfoy_ozeti {"sirala":"ad"}
duyuru_okunma_ozeti {"duyuru":"duyuru:12"}
anket_listesi {"tesis":"tesis:8","sirket_geneli":false,"durum":"acik"}
anket_sonucu {"anket":"anket:12"}
```

## Uydurma girdiyi önleyen kurallar

- **`tesis_listesi`** yalnız `arama`, `durum`, `ayrinti` ve `sayfa` alır. Ref veya `tesis` filtresi yoktur. Elindeki yalnız ref ise aramasız listeyi sayfalayıp `ref` alanıyla eşle. Ref'i `arama` diye gönderme.
- **`kategori_listesi`** yalnız `yalniz_aktif` alır. Tesis veya ad filtresi yoktur. Listeyi al, kategoriyi sonuçtan seç.
- **`nakit_risk_raporu`** tesisleri `tesisler` dizisiyle alır, `tesis` alanı yoktur. Tarih veya dönem vermez, dönem bugünden başlayan 30 gündür.
- **`tahakkuk_listesi`** ve **`masraf_kayitlari`** `donem` olmadan çalışmaz. `tarih_turu` eksenini kullanıcının sorusuna göre seç: tahakkukta `kayit`, `tahakkuk`, `vade`, giderde `kayit`, `islem`, `vade`.
- **Vade ve açık gider sayımı:** vadesi belli günde veya aralıkta olan açık fatura ya da gider sayılacaksa `masraf_kayitlari` ile `tarih_turu: vade` ve `odeme_durumu: odenmemis` kullan, bütün sayfaları aynı filtrelerle oku ve satırları say. `masraf_listesi` dönem toplamı veren rapordur, satır sayımının yerine geçmez. Vadesi boş kayıt bu sorguya girmez, ayrı bildir.
- **Kasa ve ödeme hareketi farklıdır.** `kasa_hareketleri` kasa ve gün bazında toplam verir, kasalar arası virmanı dışarıda bırakır. `odeme_hareketleri` tek tek kasa ve banka kayıtlarını listeler, `gun_sonu_raporu` virmanı giren kasada gelir, çıkan kasada gider sayar. Virmansız kasa hareketi sorulduysa `kasa_hareketleri` kullan, ayrıntıyı `odeme_hareketleri` ile aç ve üç aracın sayısını birbirine eşitleme.
- **Tarih ekseni ve tek gün:** `tarih_turu` soruya göre seçilir. Günde yapılan işlem için `islem`, o gün sisteme girilen kayıt için `kayit`. Kayıt tarihli tek günü almak için `baslangic` ve `bitis` aynı gün olur, iki sınır da dahildir. Eksen belirtilmemişse hangisini kullandığını söyle. `gun_sonu_raporu` ve `odeme_hareketleri` varsayılan ekseni `kayit`, `kasa_hareketleri` varsayılanı `islem`'dir, araçlar arası kıyasta ekseni açıkça ver.
- **Site ve blok mesken sayımı çapraz doğrulanır.** `tesis_listesi` ile site ve bloklarını (`ust` ilişkisi), `mesken_listesi` ile meskenleri bütün sayfalarıyla oku. Site verilirse yetkili alt bloklar kapsanır, bloğu ve siteyi birlikte toplama. `portfoy_ozeti` veya `tesis_ozeti` sayısı bununla uyuşmuyorsa iki değeri ve farkı bildir, birini kesin diye seçme.
- **Aktif benzersiz kişi:** `portfoy_ozeti` ve `tesis_ozeti` sakin *kaydı* sayısı verir. Bunu kişi sayısı diye sunma. Kişi sorulduysa `sakin_listesi` ile kapsamı ve sayfa bütünlüğünü teyit et, taşınmış sakinleri dahil etme, aynı kişi birden çok meskende geçiyorsa araç çıktısındaki kişi ayırt edicisiyle bir kez say. Tekilleştirme mümkün değilse “kayıt sayısı” de.
- **Duyuru okunması:** `duyuru_okunma_ozeti` iki ayrı ölçü verir: hedefteki aktif sakin sayısı ve okuma kaydı olanlar. Ayrı adlandır, hedefin tümünü okumuş sayma. Okuma kaydı bildirimin ulaştığını göstermez.
- **Borç tarihi fatura vadesi değildir.** `tesis_dagitim_kurallari` `borc_tarihi` ister, bu sakine borçlandırılacak tarihtir. Faturanın vadesini buraya yazma. Borç tarihi söylenmediyse sor.
- **Yalnız kurallar sorulduysa** fatura bilgisi tam olmasa da açık tesis, kategori ve borç tarihiyle `tesis_dagitim_kurallari` okunur. Yanıt kural ve sayıdır: kapsamdaki, muaf, oturanı olmayan, uygun mesken sayıları ve m² uygunluğu. Kişi veya daire listesi verme, tutar ve dağıtım önizlemesi uydurma.
- **Anket:** `anket_listesi` ile adayı bul, seçilen `anket:…` ile `anket_sonucu` çağır. Sonuç kimliksizdir.

## Duru'nun iki incelemesi

`alacak_gonderim_cizelgesi` ve `alacak_gonderim_istisnalari` okuduğu kayıtlar (`kayitli_alacak_listeleri`, `alacak_gonderim_planlari`, `alacak_gonderim_kayitlari`) bağlantının tüm yetkili kapsamını kullanır. Seçilen tesis bu kaynakları daraltmaz. Sonucu o tesise aitmiş gibi sunma, kapsamı `baglanti_bilgisi` ve yanıttaki `kapsam` ile yaz.

## Rutin tarihleri

- `plan.rutin.siradaki` sunucunun bugününü de içerebilir. Dönen tarihleri ve dönemleri aynen göster, kendi takviminle değiştirme.
- “Mayıs'tan başla” denirse dönen tarihleri başlangıca göre süz. Önceki ayın son günü olarak dönen satırı başlangıç ayı diye yeniden adlandırma veya o aya kaydırma. Süzülmüş liste boşsa yeni ve uzun bir plan uydurma, sınırı söyle.
- Rutin planını göstermek kayıt izni değildir. İş kaydı, zamanlayıcı veya hatırlatma kullanıcının ayrı ve açık isteği ve onayıyla yapılır. Ek işlem yapma.
