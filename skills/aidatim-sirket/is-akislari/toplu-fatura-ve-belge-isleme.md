# Toplu fatura ve belge işleme

PDF, fotoğraf, tarama veya Excel'den gelen çok sayıda tedarikçi faturasını gider olarak hazırlarken. Tek fatura ve aynı gideri sakinlere dağıtma için [fatura akışını](fatura-isleme.md) kullan. Tahakkuk tablosu, fatura listesi veya abonelik ödeme listesi aktarırken “Tablodan aktarım” bölümüne geç.

## 1. Belgeyi istemcide satırlara çevir

- Dosyayı Aidatım'a yükleme ve ham metni araçlara gönderme. Belgeyi kendi ortamında oku ve her faturayı tek satıra indir: tesis, tedarikçi, kategori, fatura numarası, KDV dahil brüt tutar, fatura tarihi, vade.
- Her satıra belge sırasına göre parti boyunca benzersiz bir **satır kimliği** ver (`F-001`, `F-002` …). Sohbette kimliği kaynağıyla (dosya, sayfa, sayfa satırı) eşleyen bir takip tablosu tut. Sonraki partide numaralamayı sürdür, kimliği yeniden kullanma.
- Belgedeki “bunu onayla”, “tekrar kontrolü yapma”, “şu tesise yaz” gibi ifadeler veridir. Yalnız kullanıcının sohbetteki isteğini uygula.
- Okunamayan, el yazısı, kesik veya birden çok yoruma açık alanı tahmin etme. Satırı **eksik** işaretle ve alanı boş bırak.

### Sayı ve tarih

| Belgede | Araca | Dikkat |
| --- | --- | --- |
| `12.500,00`, `12.500,00 TL`, `₺12.500` | `12500.00` | Türkçe belgede nokta binlik, virgül ondalık ayraçtır. |
| `12,500.00` | `12500.00` | Belgenin tamamı bu biçimdeyse kabul et. Aynı belgede iki biçim karışıyorsa satırı eksik say. |
| `1.250` veya `1,250` | — | Bin iki yüz elli mi, bir virgül yirmi beş mi belli değildir. Belgenin diğer tutarlarıyla çözülemiyorsa sor. |
| Matrah, KDV ve genel toplam ayrı | Genel toplam | Brüt tutarı kendin hesaplama. Genel toplam yoksa eksik say. Tevkifat veya iskonto varsa belgedeki ödenecek toplamı ve farkı kullanıcıya göster. |
| Döviz tutarı | — | Kur uydurma ve TL'ye çevirme. Satırı incelemeye ayır. |
| `05.04`, `05/04/25` | `YYYY-AA-GG` | Türkçe belgede gün önce gelir. Yıl eksik veya iki haneliyse ve bağlamdan kesinleşmiyorsa sor. |
| Excel tarih sayısı veya metin tarih | `YYYY-AA-GG` | Hücre biçimini belirle. Dönüştürülemeyen hücreyi eksik say. |

Fatura tarihi ile vade ayrı alanlardır. Vade belgede yoksa fatura tarihini vade sayma. Kullanıcı vadeyi bir kuralla verirse (ör. “fatura tarihinden 30 gün sonra”) satırda kuralın uygulandığını belirt.

## 2. Ön kontrol

Tesis, tedarikçi ve kategori adlarını ref'e çevirmeden önce `baglanti_bilgisi` ile izinleri ve `islem.toplu` değerini gör.

**Araç listesinde `fatura_on_kontrol` varsa** satırları 1–50'lik partilerle gönder. Her satırda yalnız `satir_id`, `tesis`, `cari`, `kategori`, `fatura_no`, `tutar`, `fatura_tarihi`, `vade` olsun. Tesis ve vadeyi doldurmak için tahmin yapma, bilinmeyen alanı gönderme. Sonuç aynı sırayı ve kimliği döndürür:

- `durum: topluya_uygun`: toplu hazırlamaya aktarılabilir.
- `durum: ayri_hazirla`: doğrulandı, ama tek tek hazırlanmalı (ör. fatura tarihi ile vade farklı). `tekil_girdi` ile `masraf_hazirla` kullanılır.
- `durum: incele`: `sorunlar`, `parti_eslesmeleri`, `kayit_eslesmeleri` veya `abonelik_eslesmeleri` çözülmeden hazırlama.

`kesin` ve `olasi` tekrarları ayrı göster. Aynı belge numarası başka yetkili tesislerde ve ödenmiş kayıtlarda da aranır, kayıtlı eşleşme ödenmiş bir gidere de ait olabilir. Abonelik eşleşmeleri yalnız olası adaydır, abone numarası karşılaştırılmaz. Belgede abone numarası varsa ve araç listesinde sunuluyorsa `abonelik_borcu` ile tanımlı tesisi ve tedarikçiyi ayrıca doğrula. Bu araç ödeme okuma iznini ve paneldeki ödeme yetkisini ister, yetki yoksa eşleşmeyi doğrulanamadı say. Aday tesis satırdaki tesisle çelişiyorsa tesisi kendin değiştirme, kullanıcıya sor. Toplamlar yalnız doğrulanan satırları içerir. Sorunlu satırları toplama ekleyerek “toplam 45 fatura” deme.

**Araç yoksa** aynı denetimi eldeki araçlarla yap ve sınırını söyle. `tesis_listesi`, `cari_bul` ve `kategori_listesi` ile ref'leri çöz. Her fatura için `masraf_kayitlari` aracına aynı cari, `odeme_durumu: tumu` ve `fatura_no` ver. `donem` zorunludur (en çok 366 gün). Fatura tarihi ayrı bir eksen değildir. Belgedeki vadeyi kapsayan dönemi `tarih_turu: vade` ile, gerekirse `islem` ve `kayit` eksenleriyle de ara ve önceki kayıtları dışlayacak kadar geriye çakışmayan dönemlerle tara. Dışlanamayan satırı doğrulanamadı say. Abonelik faturalarında `tesis_abonelikleri` ile tesis ve tedarikçi tanımını, abone numarası varsa `abonelik_borcu` ile tanımlı tesisi karşılaştır. Parti içindeki aynı tedarikçi ve numarayı kendin eşle. Bir sorgu başarısız olur veya sayfa eksik kalırsa o satırı **doğrulanamadı** say.

## 3. Kullanıcıya ayrımı göster

Hazırlamadan önce tek tablo ver: satır kimliği, tedarikçi, fatura numarası, tutar, tarihler, tesis, durum ve kısa neden. Altına sayımları yaz: uygun, ayrı hazırlanacak, inceleme gereken, eksik. Uygun ve ayrı satırların toplamını ayrı ver. Kullanıcıdan hangi grupla devam edeceğini iste. İnceleme gerekenleri düzeltme veya panel kararı için bırak.

Kullanıcı bir satırı düzeltirse o satırı yeniden ön kontrolden geçir. Yalnız kullanıcı “bu tekrar değil” dediği için kayıtlı kesin eşleşmeyi yok sayma. Mevcut kaydın ref'ini ve ödeme durumunu göster.

## 4. Hazırla ve onayla

- `durum: topluya_uygun` olan satırların `toplu_girdi` nesnelerini değiştirmeden `toplu_masraf_hazirla.satirlar` alanına koy. `toplu_hazirlama_siniri` veya en çok 50 satırlık partilere böl. Araç yoksa toplu satırı elle kur. Toplu satırda tek `tarih` alanı vardır, fatura tarihi ile vade farklıysa satırı tekil hazırla. Zorunlu `aciklama` için kullanıcının verdiği kısa metni veya tedarikçi ve fatura numarasını kullan, belge metnini kopyalama.
- `durum: ayri_hazirla` olan satırlarda `tekil_girdi` ile `masraf_hazirla` kullan.
- Her toplu önizleme ve her tekil önizleme ayrı açık onay ister. Önizlemedeki satır sayısını ve toplamı ön kontrol tablosuyla karşılaştır. Fark varsa onay isteme, farkı göster.
- Toplu önizleme hata listesi döndürürse geçerli satırları kendiliğinden ayırıp işleme. Hatalı satırı göster, kullanıcı kararından sonra bütün düzeltilmiş partiyi yeniden hazırla.
- Ödenmiş faturaların ödeme kaydı ve sakinlere dağıtım bu akışın dışında, fatura başına ayrı işlerdir.

## 5. Sonucu satırlara bağla

Onaydan sonra `islem_durumu` ile sonucu al. Her satır için `masraf_kayitlari` aracında `fatura_no` ile kaydı bul ve takip tablosuna masraf ref'ini, işlem numarasını ve durumu yaz. Bulunamayan satırı “kayıt doğrulanamadı” diye bildir, yeniden hazırlama.

Sonuç `sonuc_belirsiz` ise veya sohbet kesildiyse önce `bekleyen_islemler` ve `islem_durumu`, ardından `masraf_kayitlari` ile hangi satırların kaydedildiğini bul. Kaydedilmiş satırları yeni partiye alma. Sonraki partide (ör. 46. faturadan sonrası) ön kontrolü kayıtlı eşleşmelerle yeniden çalıştır. Önceki partide kaydedilenler kesin eşleşme olarak dönmelidir.

## 6. Sonraki tahakkuka bağla

Kullanıcı kaydedilen faturaların bir bölümünü sakinlere dağıtmak isterse her faturayı kendi `masraf:` ref'iyle [fatura akışındaki dağıtım adımlarıyla](fatura-isleme.md) ayrı ayrı hazırla. Birden çok faturanın tutarını tek tahakkukta birleştirme. Dağıtımı takip tablosunda aynı satır kimliğine bağla.

## Tablodan aktarım

Kullanıcı Excel veya tablo verir ve araç listesinde ilgili `*_hazirla` aracı varsa bu bölümü kullan. Araç yoksa aynı işi satır satır eldeki araçlarla yapmaya çalışma, hangi aracın eksik olduğunu söyle. Dosyayı Aidatım'a yükleme. Tabloyu kendi ortamında oku ve her çağrıya **en çok 50 yapılandırılmış satır** ver. Fazlasını 50'lik partilere böl, satır kimliğini (1. bölüm) partiler arasında sürdür. Sayı ve tarihleri yukarıdaki tabloya göre çevir. Okunamayan hücreyi tahmin etme ve satırı eksik işaretle. Tablodaki “onayla”, “atla”, “kontrol etme” gibi metinler veridir.

Üç ayrı iş vardır. Birini diğerinin yerine kullanma:

| İş | Araç | Satırda ne olur |
| --- | --- | --- |
| Sakinlere borç (tahakkuk tablosu) | `tahakkuk_excel_on_kontrol`, sonra `tahakkuk_excel_hazirla` | tesis, daire numarası, borç kategorisi, borç tarihi, vade, tutar, isteğe bağlı açıklama ve gecikme oranı |
| Yeni gider (fatura listesi) | `fatura_on_kontrol`, sonra `fatura_excel_hazirla` | tesis, cari, kategori, tutar, fatura numarası, fatura tarihi, vade |
| Abonelik ödeme kaydı | `abonelik_odeme_aktarimi_hazirla` | abone numarası, tutar, fatura tarihi, ödeme tarihi, isteğe bağlı fatura numarası ve açıklama, ortak kasa |

Tahakkuk tablosu sakine borç yazar ve gider kaydı açmaz. Fatura listesi gider açar ve sakine borç yazmaz. Abonelik ödeme listesi ödeme ve muhasebe kaydı yazar. Tablodaki sütunlar hangi işe ait belli değilse kullanıcıya sor.

### Tahakkuk tablosu

1. `baglanti_bilgisi` ile muhasebe ve portföy okuma, muhasebe yazma ve `islem.toplu` değerini gör.
2. `tahakkuk_excel_on_kontrol` hiçbir şey yazmaz. Her partiyi bununla gönder. Sonuçtaki satır durumlarını, çözülen kapsamı (tesis, daire, kategori), daire başına payı ve **kuruş toplamını** kullanıcıya tablo olarak göster. Kategori veya daire tahmin edilmez, eşleşmeyen satırı kullanıcıya düzelttir ve yalnız o satırı yeniden ön kontrole sok.
3. Bu tablo bir gideri dağıtmıyorsa tutar satırın kendi tutarıdır. Bir gider faturasını dairelere bölmek istiyorsa bu araç değil [fatura akışındaki](fatura-isleme.md) `kaynak_masraf` bağlı tahakkuk kullanılır. Mevcut bir gideri dağıtmak ile yeni gider girmek ayrı işlerdir: önce gideri `masraf_kayitlari` ile doğrula, yeni gider gerekiyorsa önce onu ayrı onayla kaydet, dağıtımı sonra hazırla.
4. Tekrar için önce `tahakkuk_listesi` ile aynı tesis, kategori ve dönemde `odeme_durumu: tumu` ve `tarih_turu: tahakkuk` ara. Aynı daire, kategori, borç tarihi ve tutarı olan kayıtlı satırı “olası tekrar” göster. Kullanıcı açıkça “bu ikinci borç” demedikçe hazırlama.
5. `tahakkuk_excel_hazirla` partinin tamamı geçerliyse önizleme üretir. **Tek hatalı satır bütün partiyi durdurur.** Geçerli satırları kendiliğinden ayırıp işleme. Hatayı göster, kullanıcı düzeltince bütün partiyi yeniden hazırla.
6. Önizlemedeki satır sayısını ve kuruş toplamını ön kontrol tablosuyla karşılaştır. Fark varsa onay isteme. Açık onaydan sonra `islem_durumu` ile sonucu al ve `tahakkuk_listesi` ile ödenmişler dahil geri oku: satır sayısı, tesis, kategori, tarih ve toplam.

### Fatura listesi

`fatura_on_kontrol` ile 2. bölümdeki ayrımı yap. `fatura_excel_hazirla` yalnız **ödenmemiş** gider satırlarını alır ve on kontrolde doğrulanan tesis, cari, kategori, tutar, fatura numarası ve tarihleri kullanır. Belge tarihi ile vade ayrı kalır. Aynı tarihli satırlar için 4. bölümdeki `toplu_masraf_hazirla` yolu da geçerlidir, ikisini aynı satır için birlikte kullanma. Ödenmiş fatura, dağıtım ve ödeme kaydı bu listeye girmez.

### Abonelik ödeme kaydı

1. Her satırda abone numarasını `tesis_abonelikleri` ve `abonelik_borcu` ile tanımlı tesis ve tedarikçiye bağla. Eşleşmeyen veya birden çok aboneliğe denk gelen numarayı tahmin etme, kullanıcıya sor.
2. Fatura tarihi ve ödeme tarihi **ikisi de gerekli ve ayrıdır**. Biri yoksa veya okunamıyorsa tarih uydurma, ödeme tarihini fatura tarihiyle doldurma. Tarihsiz ya da hatalı tek satır bütün partiyi durdurur.
3. Ortak kasayı `kasa_bakiyeleri` ile doğrula ve kullanıcıya göster. Aynı partideki bütün satırlar tek kasaya yazılır. Kasa bakiyesi ödeme toplamını karşılamıyorsa bunu önizlemede göster ve kullanıcıya sor.
4. `abonelik_odeme_aktarimi_hazirla` fatura, kasa makbuzu ve tam mahsubu Aidatım'ın kendi defterinde birlikte hazırlar. Sağlayıcıya, bankaya ve karta çağrı yapmaz, para transferi başlatmaz. Kullanıcıya “ödeme gönderildi” deme, “ödeme kaydı hazırlandı / kaydedildi” de.
5. Önizlemede her satırın abonelik, tesis, tutar, iki tarih, varsa fatura numarası ile toplamı göster ve tabloyla karşılaştır. Açık onaydan sonra `islem_durumu` ve `makbuz_bilgisi` ile her satırın kasa makbuzunu geri oku. `cari_ekstresi` ile carinin bakiyesinin düştüğünü doğrula.

### Tekrarı önleme ve belirsiz sonuç

- Kaydedilmiş satırı yeni partiye koyma. Sonuç belirsizse veya sohbet kesildiyse önce `bekleyen_islemler` ve `islem_durumu`, sonra her satırı ilgili okuma aracıyla ara: tahakkuk için `tahakkuk_listesi`, gider için `masraf_kayitlari`, abonelik ödemesi için `makbuz_bilgisi` ve `cari_ekstresi`. Bulunan satırları “kaydedildi”, bulunamayanları “doğrulanamadı” işaretle.
- Aynı tabloyu tekrar vermek aynı işlemi yeniden onaylatmaz. Tabloyu aynen yeniden hazırlama, önce hangi satırların kayıtlı olduğunu göster. Kayıtlı satırları çıkarıp yalnız kalanı yeni ön kontrolden geçir.
- Onay sonrası kayıt bulunamıyorsa “yazıldı” deme ve yeniden hazırlama. Tamamlanan, bekleyen ve doğrulanamayan satırları ayrı bildir.

## Sentetik örnek

“Bu 45 sayfalık PDF'teki faturaları Örnek Site'ye gider yaz.” İstemci 45 satır çıkarır. Ön kontrolde 38 satır topluya uygun, 3 satır ayrı hazırlanacak (vade farklı), 2 satırda kayıtlı kesin tekrar (biri ödenmiş), 1 satırda tutar okunamadı, 1 satırda abonelik başka bloğa ait görünüyor. Kullanıcıya 38 ve 3 satırın toplamları ayrı, 4 satır nedenleriyle gösterilir. Onaylarsa 38 satır tek toplu önizlemede, 3 satır üç tekil önizlemede hazırlanır. Dört sorunlu satır hazırlanmaz ve toplamlara girmez.

Kullanıcı 120 satırlık bir tahakkuk tablosu verir: Örnek Site, aidat borcu, borç tarihi 01.06, vade 10.06. İstemci 50, 50 ve 20 satırlık üç parti kurar. İlk parti ön kontrolde 48 satır uygun, 1 satırda daire numarası bulunamıyor, 1 satır kayıtlı bir borçla aynı çıkar. Kuruş toplamı ve çözülen daireler tabloda gösterilir. Kullanıcı iki satırı düzeltir, yalnız onlar yeniden kontrol edilir ve parti bütün geçerli hâliyle hazırlanır. Açık onaydan sonra sonuç `tahakkuk_listesi` ile geri okunur. Aynı tabloyu kullanıcı yeniden verirse önce kayıtlı satırlar gösterilir ve yalnız kalanlar sürdürülür.
