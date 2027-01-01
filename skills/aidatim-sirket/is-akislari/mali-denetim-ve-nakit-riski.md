# Mali denetim ve nakit riski

Kayıtları denetlerken: mükerrer ve yanlış tesis şüphesi, banka eşleşmelerinin doğruluğu, gecikme ve tahsilat karşılaştırması, bütçe ve gerçekleşen, önümüzdeki günlerin ödeme yükü. Bu akış okur ve bulgu üretir. Düzeltme kaydı yalnız kullanıcı isterse ilgili hazırlama aracıyla ve ayrı onayla yapılır. Kayıt düzenleme, silme ve makbuz iptali panel işidir.

## Bulgu dili

Her bulguda kaynak aracı, kapsamı (tesis, dönem, tarih ekseni) ve kayıt ref'lerini ver. **Kesin** yalnız aynı ref veya aracın kendi kesin eşleşmesidir. Aynı tutar, aynı gün veya benzer açıklama **olası** bulgudur. Eksik sayfa, yetki reddi veya başarısız sorgu varsa o bölümü “denetlenemedi” diye ayır. Sıfır bulgu ile denetlenemeyen kapsamı karıştırma.

## Mükerrer kayıt

| Kayıt | Denetim |
| --- | --- |
| Gider | `masraf_kayitlari` ile aynı cari ve `odeme_durumu: tumu`. Fatura numarası aynıysa kesin adaydır. Numara yoksa tutar ve vade benzerliği olasıdır. Dönem toplamı için `masraf_listesi` kullan. |
| Sakin tahakkuku | `tahakkuk_listesi` ile aynı tesis, kategori ve dönemde `odeme_durumu: tumu`. Aynı meskende aynı açıklama ve vade olası tekrardır. Ödenmiş satırı da say. |
| Tahsilat | `odeme_hareketleri` ve seçilen makbuz için `makbuz_bilgisi`. Aynı sakine aynı gün aynı tutar olası tekrardır. İptal durumunu `iptal_edilen_makbuzlar` ile ayır. |
| Banka | `banka_hareketleri` ile aynı hareketin kalan tutarı ve eşleşme durumu. Bir hareketin kalanı sıfırsa ikinci tahsilat önerme. |

Kullanıcı tekrarı kabul ederse hangi kaydın kalacağına kendisi karar verir. Silme veya iptal için panelin ilgili ekranını göster.

## Yanlış tesis

- Abonelik faturasında `tesis_abonelikleri` tesisin aboneliklerini verir. Abone numarası biliniyorsa `abonelik_borcu` tanımlı tesisi bulur (ödeme okuma izni ve paneldeki ödeme yetkisi gerekir). Gider başka tesiste kayıtlıysa olası yanlış tesis bulgusudur.
- Site ve blok ayrımını `tesis_listesi` içindeki `ust` ilişkisiyle denetle. Sitedeki bir gider ile alt bloktaki aynı gider birlikte varsa mükerrer ve yanlış kapsam birlikte incelenir.
- Banka tahsilatında hareketin tesisi ile makbuzdaki meskenin tesisi farklıysa olası yanlış tesis bulgusudur.
- Kaydı başka tesise taşıyan araç yoktur. Düzeltmeyi panele bırak. Yeni kayıt açarak eskiyi dengelemeye çalışma.

## Banka eşleşme denetimi

1. `banka_hareketleri` ile dönem, hesap ve yönü seç. `eslesme: eslesmemis` ve `kismi` hareketleri, `oneri` değerleriyle (`guclu`, `olasi`, `secim`) ayrı say.
2. `banka_eslesmeleri` ile kuralların durumunu ve çakışmalarını oku. Çakışan kural olası yanlış eşleşmenin nedenidir, denetim sırasında kuralı kendiliğinden değiştirme. Kullanıcı kuralı açmak, kapatmak veya düzenlemek isterse [banka hareketi akışındaki](banka-hareketi-ve-mutabakat.md) hazırlama araçlarıyla ayrı önizleme ve açık onayla yürü.
3. Otomatik işlenenler için `banka_otomatik_islem_raporu`, örnek makbuzlar için `makbuz_bilgisi`. Makbuzdaki mesken, tutar ve tarih hareketle uyuşmuyorsa bulgu yaz.
4. Güçlü öneri de adaydır. Kullanıcı bir hareket için sakini ve borcu seçerse [banka hareketi akışındaki](banka-hareketi-ve-mutabakat.md) gibi hareket başına `banka_tahsilat_hazirla` ve ayrı onay kullan. Birden çok hareketi tek onayda toplama.

## Gecikme ve tahsilat karşılaştırması

- Açık alacak `alacak_listesi` ile ve yalnız `itibariyla` anı için geçerlidir. Geçmiş bir günün açık borcunu bugünkü listeden vade süzerek çıkarma, aradaki ödemeler listeyi değiştirir. Geçmiş bir anla kıyas isteniyorsa o anın kayıtlı raporu yoksa kıyasın yapılamadığını söyle.
- İki dönemin tahsilatını `odeme_hareketleri` veya `kasa_hareketleri` ile aynı tesis kapsamı ve aynı tarih ekseniyle oku. Virmanı ve diğer gelirleri ayrı tut.
- Tahsilat oranı için aynı dönem ve kapsamda tahakkuk toplamı ve tahsilat toplamı araçtan gelmelidir. Oranı formülüyle ve iki tutarla birlikte ver. Tahakkuk sıfırsa, sayfalar eksikse veya iki tutarın kapsamı farklıysa oran verme.
- Gecikme kırılımı için `alacak_listesi` üzerinde vade aralıklarını ayrı çağır. Sayfaları toplayarak aynı kişiyi iki aralıkta sayma. Vadesi gelmemiş borcu gecikmiş sayma. Erken tahsil edilenler için `erken_tahsilat_raporu` kullan.

## Fon analizi ve kategori ayrıntısı

**Fon analizi.** `fonlama_analizi` sunuluyorsa kullan. Yalnız `rapor:oku` izni ve şirket hesap yetkilisi olan bağlantıda çalışır, yetkisiz bağlantıya sonucu başka yoldan kurma. İsteğe bağlı `tesis` ve `sayfa` ver, bağlantı kapsamı ile panelin tesis kapsamı birlikte uygulanır. Araç panelin son 12 tamamlanmış ayını ölçer: tesis puanı, A/B/C önerisi, beş ölçüt ile puanı kuran bütçe, limit, eşik ve ağırlık değerleri ve filtreli toplamlar. Bunlar panelin fon puanı ayarlarıdır, işletme bütçesi değildir, aşağıdaki bütçe karşılaştırmasına bütçe diye koyma. Tutarlar iki ondalıklı metindir, aynen aktar. Puan hesaplanamayan tesis “puansız” ayrı durumla gelir, puanı uydurma ve düşük puanlı tesisle karıştırma. A/B/C öneri niteliğindedir, kredi veya fon kararı diye sunma. Araç ölçer, kayıt değiştirmez, ayar ve ağırlık değiştirmek panel işidir. `sonraki_sayfa` varsa bütün sayfalar okunmadan sıralama veya toplam verme.

**Kategori ayrıntısı.** `mali_kategori_detayi` sunuluyorsa kategori kırılımı için `kasa_bilancosu` yerine bunu kullan. Tahsilat görünürlüğü kasa bilançosuyla aynıdır, kasa bilançosunu göremeyen bağlantı bunu da göremez. `tesis` ve `donem` zorunludur. `kategori_seviyesi` 1–3 arasıdır, verilmezse araç varsayılanını kullanır. Panel dönemi tam aylara genişletir. Bir ayın yalnız ortasındaki bir aralık istense bile sonuç o ayın bütününü kapsar. Gelen dönemi yanıttan oku ve kullanıcıya bildir. Satırlar kategori kodu ve hiyerarşisiyle gelir ve gelir, gider, zam ile bakiyeyi ayrı verir. Devir, emanet, harici hareketler ve denk farkları kategori toplamına katma, araçta ayrı satır olarak kalır. `devir` isteğe bağlıdır, devir tutarının dahil olup olmadığını yanıttaki alandan söyle. Boş sonuç “bu dönemde hareket yok” bilgisiyle gelir, hata veya yetki reddiyle karıştırma. Sayfa bitmeden kategori toplamı verme.

## Bütçe ve gerçekleşen

Aidatım kayıtlarında bütçe tutan bir araç yoksa bütçe tutarlarını kullanıcıdan (ör. onaylanmış işletme projesi) veri olarak al ve kaynağını yaz. Gerçekleşeni `aylik_bilanco` (ay veya yıl), `mali_kategori_detayi` veya `kasa_bilancosu` (kategori) ya da `masraf_listesi` ile aynı tesis ve dönemden oku. Kategorileri adla eşle, eşleşmeyenleri ayrı satırda göster. Farkı kategori başına “gerçekleşen − bütçe” olarak ver. Bütçenin kaydedildiğini veya panelde izlendiğini söyleme.

## Belirli günün ödemeleri (ör. “yarınki ödemeleri karşılar mıyız?”)

Soru tek günün gider vadesidir. `odenecek_faturalar` carinin bugünkü açık bakiyesini verir, tarih veya vade filtresi almaz. Ona tarih gönderme ve sonucunu o günün yükü sayma. `nakit_risk_raporu` 30 günlük açığı verir, tek günün ödeme gücü değildir.

1. Günü `YYYY-AA-GG` olarak belirle ve yetkili tesisleri `baglanti_bilgisi` ve `tesis_listesi` ile doğrula.
2. O günün kalan yükü: `masraf_listesi` ile `{"donem": {"baslangic": "<gün>", "bitis": "<gün>"}, "odeme_durumu": "odenmemis", "grupla": "yok", "tesisler": ["tesis:…"]}`. Bu rapor son ödeme tarihine göre süzer. `toplam.kalan` kısmi ödemelerden sonra kalan tutardır, `tutar` ödeme yükü değildir. Kayıt ayrıntısı gerekiyorsa `masraf_kayitlari` ile aynı `donem`, `"tarih_turu": "vade"` ve `"odeme_durumu": "odenmemis"` ver ve satırların `kalan` alanını kullan. `sonraki_sayfa` bitene kadar aynı filtrelerle oku.
3. Kaç fatura ya da gider olduğu soruluyorsa satırları `masraf_kayitlari` ile (`vade`, `odenmemis`, bütün sayfalar) say, toplamı `masraf_listesi`nden al ve ikisinin kapsamı aynıysa karşılaştır. Vadesi geçmiş ve hâlâ açık giderleri ayrı oku. `donem` en çok 366 gündür. Bitişi bir önceki gün olan aralıklarla aynı sorguyu yap ve ayrı başlıkta göster.
4. `takvim` ile `{"ay": "YYYY-AA", "tesis": "tesis:…"}` aynı ayın ödenmemiş vadelerini ve `kalan` tutarını tesis tesis verir. Gün ay sonuna düşüyorsa iki ayı ayrı oku. Sayımları 2. adımla karşılaştır, birini ötekine ekleme.
5. Karşılama gücü: `kasa_bakiyeleri` (en çok 10 tesis, sorgu anının kullanılabilir tutarı). Tesis tesis kullanılabilir tutarı o günün kalan yüküyle yan yana ver. Kasayı tesisler arasında toplayıp bir tesisin açığını başkasının kasasıyla kapatma.
6. Sonuç dili: Vadesi boş gider o güne girmez. Ayrı ve “vadesi belirsiz” diye bildir (`nakit_risk_raporu` varsa sayısını verir). Beklenen sakin tahsilatı (`alacak_listesi`) kesin gelir değildir, kasaya ekleme, istenirse ayrı göster. Eksik sayfa, geçici hata veya yetkisiz tesis varsa “hepsini karşılar” deme. Okunan kapsamı ve eksik kalanı söyle. Yetki tesislerin bir bölümünü kapsıyorsa sonucu yalnız o tesisler için ver, öteki tesisleri başka yolla sorgulama.

## Nakit riski (önümüzdeki 30 gün)

**Araç listesinde `nakit_risk_raporu` varsa** onu kullan. Tesis verilmezse yetkili etkin portföy incelenir. Dönem bugün ve izleyen 29 gündür. Yanıt zarfındaki `donem` (sınırlar, saat dilimi, tarih ekseni), `kaynak` ve `kapsam` bilgisini sonuçla birlikte yaz. `veri` içinden incelenen tesis sayısını, açık veren tesis sayısını (`toplam`) ve vadesi belirsiz gider sayısını ver. Her satırda kullanılabilir bakiyeyi ve bileşenlerini (kasa, avans limiti, emanet, bloke, fon, erken tahsilat), gecikmiş tedarikçi borcunu, dönem içinde vadesi gelen tedarikçi borcunu, toplam yükümlülüğü, nakit açığını ve `hesap_gerekcesi` alanını ayrı göster. Tutarları yeniden hesaplama, sırayı araçtan al. Site satırı yetkili blokları bir kez kapsar, blok satırlarını siteye ekleme. `kesildi` veya `sonraki_sayfa` varsa bütün sayfalar okunmadan sayı verme. Vadesi belirsiz giderler 30 günlük yükümlülüğe girmez, ayrı belirt. Beklenen sakin tahsilatı bu hesaba girmez. Kullanıcı sorarsa `alacak_listesi` sonucunu ayrı ve kesin gelir olmadığını belirterek ver. Mali yetki eksikse veya kaynak sorgusu başarısızsa araç hata döner: açık yok deme.

**Araç yoksa** nakit riskinin hazır raporla hesaplanamadığını söyle. İstenirse tesis tesis `kasa_bakiyeleri` (kullanılabilir tutar), `odenecek_faturalar` veya `tesis_tedarikci_borclari` (bugünkü açık tedarikçi bakiyesi), `masraf_listesi` (vade ekseninde dönem `kalan` toplamı) ve `takvim` (ödenmemiş gider vadeleri) sonuçlarını kaynaklarıyla yan yana göster. Bu kaynakların anı ve kapsamı farklıdır, tek bir “açık” tutarı üretme.

## Sentetik örnekler

“Yarınki ödemelerin hepsini karşılar mıyız?” Yetki 12 ana tesisten 5'ini kapsıyor, son sayfa alınamadı, bir giderin vadesi boş ve 35.000 TL tahsilat bekleniyor. Yanıt yalnız 5 tesis için konuşur. `masraf_listesi` ve gerekirse `masraf_kayitlari` yarının tek günlük vade dönemiyle, `kasa_bakiyeleri` aynı tesislerle okunur. Son sayfa gelmeden “hepsini karşılar” denmez. Vadesi boş gider ayrı bildirilir, 35.000 TL kasaya eklenmez. `odenecek_faturalar` için tarih filtresi önerilmez, 30 günlük açık yarının cevabı diye sunulmaz.


“Önümüzdeki 30 günde hangi tesislerin ödemeleri kasasını aşıyor?” Araç sunuluyorsa `nakit_risk_raporu` çağrılır. 150 yetkili tesisten 4'ü açık verir. Yanıt dönemi, kaynakları, dört tesisi açığa göre azalan sırada ve her birinin gecikmiş ve dönem içi tedarikçi borcunu ayrı gösterir. Sonuç sayfalanmışsa bütün sayfalar okunmadan açık veren tesis sayısı verilmez. Sakinlerden beklenen tahsilat ayrı, kesin olmayan bilgi olarak kalır.
